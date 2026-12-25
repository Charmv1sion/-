# 云链 B2C · 状态机全景

> 由代码实际逻辑整理（`OrderWorkflowService` / `OrderStockService` / `CouponUseServiceImpl` / `FlashQueue` / `OrderOutboxService`）。
> 图中数字是落库的枚举值，箭头上的文字是触发动作（对应 `b2c_order_status_log.action`）。

**已渲染的图片版：**

| 图                  | 文件                   |
| ------------------ | -------------------- |
| 下单全流程（含资源预占、支付、补偿） | [[order-flow.png]]   |
| 订单主状态流转            | [[order-status.png]] |

> 源文件是同目录下的 `.mmd`，改完可用 `mmdc -i xxx.mmd -o xxx.png -b white --scale 2` 重新生成。

---

## 1. 主干：订单主状态 `order_status`

```mermaid
stateDiagram-v2
    direction LR

    [*] --> 待支付_10: CREATE 建单
    待支付_10 --> 待发货_20: PAY 支付验签通过
    待支付_10 --> 已关闭_50: CANCEL / TIMEOUT_CLOSE / CREATE_FAILED
    待发货_20 --> 待收货_30: SHIP_ALL 全部子单已发货
    待收货_30 --> 已完成_40: CONFIRM_RECEIPT 确认收货

    已完成_40 --> [*]
    已关闭_50 --> [*]
```

| 状态 | 含义 | 可执行动作 |
|---|---|---|
| `10` 待支付 | 已建单，尚未付款 | 支付、取消、超时关闭 |
| `20` 待发货 | 已付款，资源确认中/已确认 | 商家发货、申请退款 |
| `30` 待收货 | 所有子单均已发货 | 确认收货、申请退款 |
| `40` 已完成 | 用户确认收货 | 申请退款（售后） |
| `50` 已关闭 | 取消 / 超时 / 建单失败 | **终态，不可逆** |

关键约束（`OrderWorkflowService`）：

- 只有 `10` 能取消或超时关单（`expire` 还会被 `detail()` 惰性触发）
- 支付要求 `order_status=10` **且** `resource_status=1`（资源必须已就绪）
- 发货要求 `order_status=20` **且** `resource_status=5` **且** 子单状态 `20`
- 收货要求 `order_status=30` **且** `resource_status=5`

---

## 2. 副轨：订单资源状态 `resource_status`

订单跨 3 个服务预占资源（库存 / 优惠券 / 秒杀名额），用独立字段记录补偿进度：

```mermaid
stateDiagram-v2
    direction LR

    [*] --> 准备中_0: createDraft 建单

    准备中_0 --> 就绪_1: 库存与优惠券锁定成功
    准备中_0 --> 释放中_2: 资源失败 / 取消 / 超时
    就绪_1 --> 确认中_4: 支付成功
    就绪_1 --> 释放中_2: 取消 / 超时

    确认中_4 --> 已确认_5: MQ CONFIRM 扣减库存·核销券
    释放中_2 --> 已释放_3: MQ RELEASE 退回库存·释放券

    已确认_5 --> [*]
    已释放_3 --> [*]
```

| 值 | 含义 | 写入点 |
|---|---|---|
| `0` | 准备中（还没占资源） | `createDraft` |
| `1` | 就绪（库存 + 券已锁定） | `reserveDraft` |
| `2` | 释放中 | `closeInside` |
| `3` | 已释放 | `resourceAction("RELEASE")` |
| `4` | 确认中 | `paidInside` |
| `5` | 已确认 | `resourceAction("CONFIRM")` |

> 为什么要两条轨：`order_status` 表达业务进度，`resource_status` 表达跨服务收尾。只有两者同时就位才能进入下一步。

---

## 3. 一张图看完整下单链路

```mermaid
flowchart TD
    S([用户提交订单]) --> C["建单<br/>order_status = 10<br/>resource_status = 0"]

    C --> R{"预占资源<br/>库存 · 优惠券"}

    R -->|"库存不足 / 券不可用"| F1["关单<br/>order_status = 50<br/>action = CREATE_FAILED"]
    R -->|成功| OK["stock_lock = 0 已锁定<br/>coupon = 1 已锁定<br/>resource_status = 1 就绪"]

    OK --> Z{"应付金额 = 0 ?"}
    Z -->|是| AUTO["自动支付<br/>order_status = 20<br/>resource_status = 4"]
    Z -->|否| W{"等待支付"}

    W -->|"超过 30 分钟"| F2["关单<br/>order_status = 50<br/>resource_status = 2 释放中"]
    W -->|"用户取消"| F2
    W -->|"支付验签通过"| P["order_status = 20 待发货<br/>resource_status = 4 确认中<br/>payment = 1 成功"]

    P -->|"MQ CONFIRM"| P5["resource_status = 5 已确认<br/>stock_lock = 1 已扣减<br/>coupon = 2 已使用"]
    AUTO -->|"MQ CONFIRM"| P5

    F2 -->|"MQ RELEASE"| F3["resource_status = 3 已释放<br/>stock_lock = 2 已释放<br/>coupon = 0 未使用 / 3 已过期"]

    P5 --> SH["商家按子单发货<br/>sub_order = 30<br/>全部子单发货 → order_status = 30 待收货"]
    SH --> D["用户确认收货<br/>order_status = 40 已完成"]

    F1 --> END1([结束])
    F3 --> END1
    D --> END1([完成])
```

---

## 4. 子订单 `b2c_order_sub.order_status`

与主单同构，但**发货按子单推进**：

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 10_待支付
    10_待支付 --> 20_待发货: 主单支付成功
    20_待发货 --> 30_待收货: 该商家发货
    30_待收货 --> 40_已完成: 主单确认收货
    10_待支付 --> 50_已关闭: 主单关闭
    20_待发货 --> 50_已关闭: 主单关闭
    40_已完成 --> [*]
    50_已关闭 --> [*]
```

> 主单 `30` 的条件是**所有**子单都到 `30`（`subs.selectCount(ne 30) == 0`）。

---

## 5. 库存锁定 `b2c_order_stock_lock.lock_status`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0_已锁定: 下单锁库存
    0_已锁定 --> 1_已扣减: 支付确认 CONFIRM<br/>available→locked→sold
    0_已锁定 --> 2_已释放: 取消/超时 RELEASE<br/>locked→available
    1_已扣减 --> [*]
    2_已释放 --> [*]
```

流转全部用**条件更新**保证幂等：

```sql
UPDATE b2c_order_stock_lock SET lock_status = 1
WHERE order_item_id = ? AND lock_status = 0
```

影响 0 行 = 已处理过，直接跳过。库存三列同步变化：

| 动作 | available_stock | locked_stock | sold_stock |
|---|---|---|---|
| 锁库存 | `-n`（需 `>= n`） | `+n` | — |
| 确认扣减 | — | `-n`（需 `>= n`） | `+n` |
| 释放 | `+n` | `-n`（需 `>= n`） | — |

---

## 6. 优惠券

### 6.1 用户券 `b2c_user_coupon.status`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0_未使用: 领取
    0_未使用 --> 1_已锁定: 下单锁券（条件更新 status=0）
    1_已锁定 --> 2_已使用: 支付确认核销
    1_已锁定 --> 0_未使用: 释放（券仍在有效期）
    1_已锁定 --> 3_已过期: 释放（券已过期）
    0_未使用 --> 3_已过期: 定时过期
    2_已使用 --> [*]
    3_已过期 --> [*]
```

> 细节：释放时代码会判断有效期——已过期的券**不会**被"复活"成可用券。

### 6.2 用券记录 `b2c_coupon_order_use.status`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0_处理中: 开始锁券
    0_处理中 --> 1_已锁定: 锁券成功
    1_已锁定 --> 2_已核销: 支付确认
    0_处理中 --> 3_已释放: 锁券失败/取消
    1_已锁定 --> 3_已释放: 取消/超时
    2_已核销 --> [*]
    3_已释放 --> [*]
```

> 这张表的 `3` 是**防晚到消息**的：释放后即使锁券消息迟到，也会被 `status=3` 挡住，不会重新占用。

---

## 7. 秒杀

### 7.1 抢购请求 `b2c_seckill_request.state`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> INIT: 请求落库
    INIT --> ACCEPTED: Lua 抢到配额
    INIT --> FAILED: 活动未开始/已结束/额度不足/限购
    ACCEPTED --> CREATED: MQ 派单，订单已创建
    ACCEPTED --> FAILED: 排队超时（5 分钟）
    CREATED --> READY: 订单资源已就绪
    CREATED --> RELEASED: 订单关闭且资源已释放
    READY --> RELEASED: 订单关闭且资源已释放
    FAILED --> RELEASED: 补偿回补
    READY --> [*]
    RELEASED --> [*]
```

### 7.2 活动 `b2c_seckill_campaign.status + phase`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PREPARED: 创建活动 status=1
    PREPARED --> ACTIVE: 到达 starts_at
    ACTIVE --> SOLD_OUT: 库存售罄
    ACTIVE --> ENDED: 到达 ends_at
    PREPARED --> ENDED: 活动被停用 status=0
    SOLD_OUT --> ENDED: 到达 ends_at
    ENDED --> [*]
```

> `phase` 不是手写的，由 `FlashSettlement` 定时任务按时间窗和库存**计算**后回写。

### 7.3 秒杀库存池 `b2c_seckill_item.pool_state`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> LEGACY: 历史数据
    LEGACY --> OPEN: 启用为秒杀库存池
    OPEN --> ARCHIVED: 活动结束，归档
    OPEN --> RETURNED: 活动结束，剩余退回普通库存
    ARCHIVED --> [*]
    RETURNED --> [*]
```

---

## 8. 基础设施

### 8.1 Outbox 事件 `b2c_event_outbox.status`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 0_新建: record()
    0_新建 --> 1_投递中: 抢占（乐观锁）
    1_投递中 --> 2_已投递: 收到 publisher confirm ack
    1_投递中 --> 3_待重试: 异常 / ack 超时 / 卡住 2 分钟
    3_待重试 --> 1_投递中: 到 next_retry_at
    2_已投递 --> [*]
```

> 退避策略：`min(60, 2^retryCount)` 秒；`status=4` 在代码里被 `retry()` 引用但**从未写入**（预留）。

### 8.2 提交令牌（Redis `order:submit-token`）

```mermaid
stateDiagram-v2
    direction LR
    [*] --> READY: GET /orders/submit-token
    READY --> PROCESSING: 首次提交（Lua 原子）
    PROCESSING --> DONE: 下单成功，值写入 orderNo
    PROCESSING --> READY: 下单失败，令牌回退
    DONE --> [*]
```

> `PROCESSING` 只有 2 分钟兜底 TTL，防止进程崩溃把用户永久锁死。

---

## 9. 枚举速查

| 表 / 字段 | 取值 |
|---|---|
| `b2c_order.order_status` | 10 待支付 / 20 待发货 / 30 待收货 / 40 已完成 / 50 已关闭 |
| `b2c_order.resource_status` | 0 准备中 / 1 就绪 / 2 释放中 / 3 已释放 / 4 确认中 / 5 已确认 |
| `b2c_order_sub.order_status` | 同主单 10/20/30/40/50 |
| `b2c_payment.payment_status` | 0 待支付 / 1 成功 / 2 已关闭 / 3 失败 |
| `b2c_order_refund.status` | 0 待处理 / 1 / 2 / 3 / 4（DDL 约束 0~4） |
| `b2c_order_delivery.delivery_status` | 10 已发货 / 20 运输中 / 30 已签收 |
| `b2c_order_stock_lock.lock_status` | 0 已锁定 / 1 已扣减 / 2 已释放 |
| `b2c_product_spu.status` | 0 草稿 / 1 待审核 / 2 已上架 / 3 已下架 / 4 审核失败 / 5 已售罄 |
| `b2c_user_coupon.status` | 0 未使用 / 1 已锁定 / 2 已使用 / 3 已过期 / 4 已作废 |
| `b2c_coupon_order_use.status` | 0 处理中 / 1 已锁定 / 2 已核销 / 3 已释放 |
| `b2c_seckill_request.state` | INIT / ACCEPTED / CREATED / READY / FAILED / RELEASED |
| `b2c_seckill_campaign.status` | 0 停用 / 1 启用 |
| `b2c_seckill_campaign.phase` | PREPARED / ACTIVE / SOLD_OUT / ENDED |
| `b2c_seckill_item.pool_state` | LEGACY / OPEN / ARCHIVED / RETURNED |
| `b2c_event_outbox.status` | 0 新建 / 1 投递中 / 2 已投递 / 3 待重试 |

---

## 10. 实现缺口（按严重度）

| # | 问题 | 后果 |
|---|---|---|
| 1 | **退款状态机只实现了 `0`**：`applyRefund` 写入 0 后无处推进，而发货检查 `status in (0,1,4)` 就会拒绝 | 申请退款后订单**永久无法发货**，也无法退款，形成死锁 |
| 2 | 支付状态只有 `1`（`PendingPaymentGateway` 占位） | 无法记录支付失败/关闭，无真实渠道 |
| 3 | 发货状态只有 `10`（无物流回调） | 无法体现"运输中/已签收" |
| 4 | SPU `1 待审核 / 4 审核失败 / 5 售罄` 无代码路径 | 上下架只有 2 ⇄ 3 |
| 5 | Outbox `status=4` 被引用但从不写入 | 死代码 |
