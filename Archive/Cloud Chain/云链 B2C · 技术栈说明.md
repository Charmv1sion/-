# 云链 B2C · 技术栈说明

> 本文档由代码仓库实际内容整理（pom.xml / application.yml / 源码结构），不是设计构想。
> 最后核对：仓库共 9 个 Maven 模块 + 1 个 Vue 前端 + 12 个 SQL 脚本。

---

## 一、项目概览

一套 **Spring Cloud Alibaba 微服务 B2C 商城**：

```
浏览器 (Vue 3 / :9963)
   │  /api/*  (Vite 代理)
   ▼
网关 :9964  ── JWT 验签 ── 注入 X-User-Id / X-User-Name / X-Client-Ip
   │
   ├── B2C-user      :9965   注册登录、验证码、地址、个人中心
   ├── B2C-coupon    :9966   优惠券、签到、抽奖、事件领券
   ├── B2C-product   :9967   分类 / SPU / SKU / 库存 / 购物车 / 搜索
   ├── B2C-order     :9968   下单、核价、支付、发货、退款、状态机
   ├── B2C-seckill   :9969   秒杀排队（Redis + Lua + MQ）
   └── B2C-seller    (未配置) 卖家中心（空壳）
   
基础设施：Nacos(8848) · MySQL · Redis(6379) · RabbitMQ(5672) · Elasticsearch(9200)
```

---

## 二、版本矩阵

| 项                         | 版本             | 说明                                   |
| ------------------------- | -------------- | ------------------------------------ |
| JDK                       | **25**         | `maven.compiler.source/target = 25`  |
| Spring Boot               | **3.5.14**     | 父 POM 的 `spring-boot-starter-parent` |
| Spring Cloud              | **2025.0.0**   | BOM 导入                               |
| Spring Cloud Alibaba      | **2025.0.0.0** | BOM 导入                               |
| MyBatis-Plus              | **3.5.17**     | 另需 `mybatis-plus-jsqlparser` 提供分页    |
| Redisson                  | **3.45.0**     | 父 POM `dependencyManagement` 统一版本    |
| Hutool                    | **5.8.46**     | JWT / 验证码 / 摘要 / JSON                |
| Elasticsearch REST Client | **8.11.3**     | 与虚拟机 ES 版本对齐                         |
| Lombok                    | 1.18.42        | 全模块                                  |
| 构建工具                      | Maven（多模块）     | 本地仓库 `D:/maven/repository`           |

---

## 三、模块与端口

| 模块            | 端口   | 规模         | 职责                                                |
| ------------- | ---- | ---------- | ------------------------------------------------- |
| `B2C_gateway` | 9964 | 4 类        | WebFlux 网关：路由、JWT 验签、身份透传、白名单                     |
| `B2C_user`    | 9965 | 42 类       | 注册登录、图形/邮箱验证码、收货地址、账号资料                           |
| `B2C_coupon`  | 9966 | 38 类       | 优惠券模板与领取、签到、抽奖、MQ 异步发券                            |
| `B2C_product` | 9967 | 55 类       | 分类树、SPU/SKU、库存、购物车、搜索索引                           |
| `B2C_order`   | 9968 | 58 类       | 下单、核价、优惠券、支付、发货、退款、状态机                            |
| `B2C_seckill` | 9969 | 4 类 + 1 测试 | 秒杀抢购排队、异步派单、库存回补                                  |
| `B2C_seller`  | —    | 1 类        | 卖家中心，**空壳**                                       |
| `B2C_entity`  | —    | 30 实体      | 纯 POJO（`@TableName` / `@TableLogic` / `@Version`） |
| `B2C_common`  | —    | 29 类       | 跨服务契约、统一响应、业务异常、JWT、MQ 常量                         |

---

## 四、后端技术栈

### 4.1 服务治理

| 组件                            | 用途      | 落地方式                                                                                                          |
| ----------------------------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| **Nacos Discovery**           | 服务注册    | 全部服务注册到 `CLOUD_CHAIN` / namespace `724ff025-…`                                                                |
| **Nacos Config**              | 配置中心    | 数据源统一放 `db.yml`：`spring.config.import: optional:nacos:db.yml`                                                 |
| **Spring Cloud LoadBalancer** | 客户端负载均衡 | 网关与 Feign 均使用 `lb://服务名`                                                                                      |
| **Spring Cloud OpenFeign**    | 服务间调用   | 契约集中在 `B2C_common/contract/`                                                                                  |
| **Spring Cloud Gateway**      | 统一入口    | `spring-cloud-starter-gateway-server-webflux`，自定义 `AuthFilter`                                                |
| **Sentinel**                  | 限流降级    | `B2C_seckill` 编程式限流：`SphU` + `FlowRuleManager`，资源 `flash.claim`，QPS 由 `seckill.grab.qps` 控制（默认 100），被限流返回 429 |

### 4.2 数据访问

- **MySQL 8**：所有服务共用一个库 `b2c`（数据源由 Nacos `db.yml` 下发）
- **MyBatis-Plus 3.5.17**
  - `@TableName` 显式表名，全局 `table-prefix: b2c_`
  - `@TableLogic` 逻辑删除（`deleted` 0/1）
  - `@Version` 乐观锁（需 `OptimisticLockerInnerInterceptor`）
  - `PaginationInnerInterceptor` 分页（`DbType.MYSQL`，`maxLimit` 限制）
  - `LambdaQueryWrapper` 条件构造
- **例外**：`B2C_seckill` 使用 **JdbcTemplate + TransactionTemplate** 手写 SQL（追求对 SQL 与事务的完全控制）

### 4.3 缓存与并发

| 场景 | 实现 |
|---|---|
| 图形验证码 / 邮箱验证码 | Redis String + TTL + 尝试次数 |
| 接口限流 | Redis + Lua 原子脚本（分层：1h/1 天/封禁） |
| 登录会话 | access token（JWT，30m）+ refresh token（UUID + HttpOnly Cookie + Redis，1h / 7d） |
| 下单防重 | Redis 令牌状态机 `READY → PROCESSING → orderNo`（Lua 原子） |
| 秒杀库存 | Redis Hash（`stock / start / end / limit / phase / r:{userId}`）+ 三段 Lua（`CLAIM / RELEASE / INIT`） |
| 分布式锁 | **Redisson**（优惠券发放、秒杀预热/派单/补偿） |

### 4.4 消息（RabbitMQ）

| 业务 | 交换机 | 队列/路由 |
|---|---|---|
| 订单生命周期 | `b2c.order.exchange` | `b2c.order.wait.30m`（TTL 30 分钟 → 超时关单）、`timeout`、`resource` 及两个重试队列 |
| 优惠券发放 | `b2c.domain.exchange` | `b2c.user.signin.queue`、`b2c.coupon.reward.queue` |
| 秒杀派单 | 复用 `b2c.order.exchange` | 路由键 `flash.create`，异步触发建单 |

统一配置：`publisher-confirm-type: correlated`、手动 ack、prefetch 限制、失败重试。

### 4.5 搜索

- **Elasticsearch 8.11.3 REST Client**（`B2C_product`）
- `ProductSearchService` 负责索引读写，`ProductIndexChanged` 负责变更通知

---

## 五、认证与安全

```
浏览器 ──Authorization: Bearer <accessToken>──▶ 网关
                                                 │ 验签（Hutool JWT / HS256）
                                                 │ 失败 → 401 JSON
                                                 │ 成功 → 注入 X-User-Id / X-User-Name / X-Client-Ip
                                                 ▼
                                              下游服务（不再解析 token）
```

- **JWT**：Hutool `JWTUtil`，HS256，密钥 `auth.jwt-secret` 全服务必须一致
- **双令牌**：access token（短，无状态）+ refresh token（长，HttpOnly Cookie，仅 `/refresh` 路径携带）
- **密码**：`BCryptPasswordEncoder`（`spring-security-crypto`）
- **图形验证码**：Hutool `LineCaptcha`
- **邮箱验证码**：`spring-boot-starter-mail` + QQ SMTP
- **内部接口约定**：`/internal/**` 只给服务间调用，不放网关白名单

---

## 六、前端

| 项 | 内容 |
|---|---|
| 框架 | Vue **3.5**（`<script setup>` 单文件组件） |
| 构建 | Vite **7** |
| UI | Element Plus **2.11** + `@element-plus/icons-vue` |
| HTTP | Axios **1.12**，`baseURL: '/api'`，由 Vite 代理到网关 9964 |
| 结构 | 单页应用，约 23 个组件：商品目录、购物车、结算、订单、优惠券、地址、卖家导入等 |
| 路由/状态 | **未使用 vue-router / pinia**，靠组件切换与组件内状态 |
| 测试 | `node --test tests/seller-import.test.js` |

---

## 七、工程化

| 内容 | 说明 |
|---|---|
| 构建 | `mvn -o -DskipTests package`（父 POM 聚合 9 个模块） |
| 冒烟脚本 | `scripts/Test-CouponClaim.ps1`、`scripts/Test-OrderCheckout.ps1` |
| 数据库脚本 | `sql/02~12`：用户地址、优惠券、商品、商品种子、订单、优惠券下单、订单工作流、店铺分类、抽奖、卖家、秒杀 |
| 容器化 | **无** Docker / docker-compose |
| CI | **无** |
| 自动化测试 | 仅 `B2C_seckill` 一个集成测试 + 前端一个 node 测试 |

---

## 八、关键设计（亮点）

1. **网关统一认证，下游零解析**
   token 只验一次，下游直接读 `X-User-Id`；`AuthHeaders` 统一定义头名，避免各服务各写一套。

2. **跨服务契约集中管理**
   `B2C_common/contract/` 下 20+ 个 record，Feign 调用双方共用同一类型，不会因为各写一份而漂移。

3. **金额全程服务端计算**
   前端只传 `skuId + quantity`；单价来自商品服务，优惠来自优惠券服务，金额统一 `BigDecimal`（2 位小数、HALF_UP），优惠分摊用"分"做整数运算保证 `Σ行 = 订单`。

4. **库存三段式 + 条件更新**
   `available_stock / locked_stock / sold_stock` 三列分工，扣减使用
   `UPDATE ... SET available_stock = available_stock - ? WHERE available_stock >= ?`，
   影响行数为 0 即库存不足，配合锁定表幂等键防重复。

5. **订单域完整**
   状态机（10/20/30/40/50）+ 状态流水表 + Outbox + MQ 延迟队列（超时关单）+ 支付网关抽象（`PaymentGateway`）。

6. **秒杀链路**
   Redis Hash 承载活动库存与限购；三段 Lua 保证原子性；三个定时任务分别负责预热、派单、补偿；请求体指纹（SHA-256）解决"同一凭证内容变化"的幂等问题。

7. **秒杀限流**
   `FlashApi` 用 Sentinel 编程式限流（`SphU` + `FlowRuleManager`），资源 `flash.claim` 的 QPS 由 `seckill.grab.qps` 控制（默认 100），被限流直接返回 429。

---

## 九、已知问题与待办

| # | 问题 | 影响 |
|---|---|---|
| 1 | `B2C_seller` 是空壳（包名 `com.b2c`、`main` 非 public、只有 `@SpringBootConfiguration`、yml 为空） | 服务无法启动 |
| 2 | 所有服务共用单库 `b2c` | 服务边界靠约定；秒杀已直接 JOIN 订单/库存表，拆库成本高 |
| 3 | 网关依赖 `B2C_common` | common 若引入 `spring-webmvc` 会导致网关（WebFlux）启动失败 |
| 4 | 限流规则在 `FlashApi` 构造器里硬加载 | 改 QPS 需重启；规则不持久化到 Nacos，多实例各自加载 |
| 5 | 前端无路由与状态管理 | 组件增多后页面跳转与跨组件状态难以维护 |
| 6 | 无容器化 / CI | 9 个服务手动启动，环境一致性依赖本机 |
| 7 | JDK 25 + Boot 3.5.14 组合较新 | 第三方 Agent / 插件兼容性需验证 |

---

## 十、启动顺序（本地）

```bash
# 1) 基础设施（虚拟机 192.168.220.129）
#    Nacos 8848 / MySQL 3306 / Redis 6379 / RabbitMQ 5672 / ES 9200

# 2) 建表（按需）
mysql -u root -p b2c < sql/02_user_address_region.sql
# … 依次 03 ~ 12

# 3) 构建
cd B2C_parent
mvn -o -DskipTests clean package

# 4) 启动（顺序不严格，但网关要等业务服务注册后才有路由）
java -jar B2C_user/target/B2C_user-1.0-SNAPSHOT.jar
java -jar B2C_product/target/B2C_product-1.0-SNAPSHOT.jar
java -jar B2C_coupon/target/B2C_coupon-1.0-SNAPSHOT.jar
java -jar B2C_order/target/B2C_order-1.0-SNAPSHOT.jar
java -jar B2C_seckill/target/B2C_seckill-1.0-SNAPSHOT.jar
java -jar B2C_gateway/target/B2C_gateway-1.0-SNAPSHOT.jar

# 5) 前端
cd B2C_front && npm install --cache .npm-cache && npm run dev   # http://localhost:9963
```

---

## 十一、目录速查

```
CloudChain/
├── B2C_entity/          实体（被所有服务依赖）
├── B2C_common/          契约、响应、异常、JWT、MQ 常量
├── B2C_parent/          Maven 父工程
│   ├── B2C_gateway/     网关
│   ├── B2C_user/        用户
│   ├── B2C_coupon/      优惠券
│   ├── B2C_product/     商品
│   ├── B2C_order/       订单
│   ├── B2C_seckill/     秒杀
│   └── B2C_seller/      卖家（空壳）
├── B2C_front/           Vue 3 前端
├── sql/                 02~12 建表脚本
└── scripts/             PowerShell 冒烟测试
```
