JDK、JRE、JVM 区别？
JDK 包含 JRE 和开发工具；JRE 包含 JVM 和运行库；JVM 负责执行字节码。

Java 跨平台原理？
Java 源码编译为字节码，由不同平台 JVM 解释/编译执行，实现“一次编写，到处运行”。

Java 基本数据类型及大小？
byte 1、short 2、int 4、long 8、float 4、double 8、char 2、boolean 大小未明确规定。

包装类和基本类型区别？
包装类是对象，可为 null，可调用方法；基本类型效率高。

Integer 缓存范围？
默认 -128~127，Integer.valueOf() 会复用缓存对象。

== 和 equals() 区别？
== 比较基本值或引用地址；equals() 默认比较地址，常被重写为比较内容。

为什么重写 equals() 要重写 hashCode()？
保证 equals 相等的对象 hashCode 也相等，避免 HashMap/HashSet 行为异常。

String 为什么不可变？
value 数组 final 且不暴露修改，保证线程安全、可缓存 hash、常量池安全。

String、StringBuilder、StringBuffer 区别？
String 不可变；StringBuilder 可变非线程安全；StringBuffer 可变线程安全。

String 常量池是什么？
存放字符串字面量，相同字面量可复用

final 的作用？
修饰类不可继承，方法不可重写，变量不可重新赋值。

static 的作用？
修饰成员属于类而非实例，可修饰变量、方法、代码块、内部类。

权限修饰符范围？
private < default < protected < public。

重载和重写区别？
重载同名校验参数列表，编译期；重写子类覆盖父类方法，运行期多态。

构造器能被重写吗？
不能重写，但能重载；子类通过 super 调父类构造器。

抽象类和接口区别？
抽象类可有构造器、成员变量、普通方法；接口偏能力约定，Java 8 后可有默认/静态方法。

多态的实现条件？
继承/实现、重写、父类引用指向子类对象。

继承初始化顺序？
父类静态 → 子类静态 → 父类实例变量/代码块 → 父构造 → 子实例变量/代码块 → 子构造。

this 和 super 区别？
this 当前对象，super 父类对象引用；构造器中只能首行调用。

内部类有哪些？
成员内部类、静态内部类、局部内部类、匿名内部类。

枚举的特点？
类型安全、固定实例，可带字段方法，天然单例场景常用。

可变参数本质？
编译为数组，必须放参数列表最后。

自动装箱拆箱？
基本类型与包装类自动转换。

Java 是值传递还是引用传递？
Java 只有值传递；对象传递的是引用地址的副本。

异常体系？
Throwable 分 Error 和 Exception；Exception 分受检和非受检。

受检异常和运行时异常区别？
受检异常必须处理或声明；RuntimeException 不强制。

try-catch-finally 执行顺序？
正常执行 try，异常进 catch，finally 通常必执行；System.exit() 可不执行。

final、finally、finalize 区别？
final 修饰符；finally 异常块；finalize 对象回收前方法，已不推荐。

throw 和 throws 区别？
throw 抛异常对象；throws 声明方法可能抛出的异常。

如何自定义异常？
继承 Exception 或 RuntimeException，提供构造器。

Object 常用方法？
equals、hashCode、toString、getClass、wait/notify。

集合体系？
Collection 分 List、Set、Queue；Map 独立键值对体系。

ArrayList 和 LinkedList 区别？
ArrayList 数组随机访问快；LinkedList 链表增删快、随机访问慢。

ArrayList 扩容机制？
默认 10，扩容约 1.5 倍，使用 Arrays.copyOf。

HashMap 底层原理？
数组 + 链表 + 红黑树；key 哈希定位桶，冲突链表/树化。

HashMap JDK7 和 JDK8 区别？
JDK7 数组+链表头插；JDK8 尾插，链表长度≥8 且容量≥64 树化。

HashMap 为什么线程不安全？
并发扩容、put 可能丢数据或结构异常；并发用 ConcurrentHashMap。

ConcurrentHashMap 原理？
JDK7 分段锁；JDK8 CAS + synchronized 锁桶头，多线程安全。

Hashtable 和 HashMap 区别？
Hashtable 方法 synchronized、不允许 null 键值；HashMap 允许一个 null key。

TreeMap 特点？
红黑树实现，按 key 排序，可自然排序或 Comparator。

HashSet 原理？
基于 HashMap，元素作 key，value 为固定对象。

LinkedHashMap 特点？
继承 HashMap，维护插入或访问顺序，可实现 LRU。

List、Set、Map 区别？
List 有序可重复；Set 不可重复；Map 键值对，key 不可重复。

泛型的作用？
编译期类型检查，避免强制转换，提高代码复用和安全性。

IO 分类？
按方向输入/输出；按单位字节/字符；按角色节点/处理流。

字节流和字符流区别？
字节流处理任意数据；字符流处理文本并涉及编码。

BIO、NIO、AIO 区别？
BIO 阻塞；NIO 非阻塞多路复用；AIO 异步回调。

什么是序列化？
对象转字节流；实现 Serializable，反序列化恢复对象。

如何高效读写文件？
使用缓冲流 BufferedInputStream/BufferedReader。

创建线程的方式？
继承 Thread、实现 Runnable、实现 Callable+Future、线程池。

Runnable 和 Callable 区别？
Callable 有返回值、可抛异常；Runnable 无返回值。

线程状态？
NEW、RUNNABLE、BLOCKED、WAITING、TIMED_WAITING、TERMINATED。

sleep 和 wait 区别？
sleep 不释放锁；wait 释放锁，需在 synchronized 中使用。

synchronized 原理？
基于对象 monitor，修饰方法/代码块，保证原子性、可见性、有序性。

Lock 和 synchronized 区别？
Lock 可中断、可超时、可公平、需手动释放；synchronized 自动释放。

volatile 作用？
保证可见性和有序性，不保证原子性。

CAS 是什么？
比较并交换。

线程池核心参数？
corePoolSize、maximumPoolSize、keepAliveTime、unit、workQueue、threadFactory、handler。

线程池执行流程？
核心线程 → 队列 → 最大线程 → 拒绝策略。

死锁四个条件？
互斥、占有且等待、不可剥夺、循环等待；破坏任一条件可避免。

ThreadLocal 原理？
每个线程有 ThreadLocalMap，以 ThreadLocal 为 key，实现线程隔离。

常见并发工具类？
CountDownLatch、Semaphore。

原子类原理？
基于 CAS + volatile，如 AtomicInteger。

进程、线程、协程区别？
进程资源隔离；线程共享进程资源；协程用户态轻量调度。

什么是反射？
运行时获取类信息并创建对象、调用方法、访问字段。

反射优缺点？
灵活但性能较低、破坏封装、安全风险。

动态代理作用？
运行时生成代理对象，增强目标方法，如 AOP。

JDK 代理和 CGLIB 区别？
JDK 需接口，基于 Proxy；CGLIB 继承生成子类，不能代理 final。

注解是什么？
元数据，可被编译器、框架通过反射读取。

Stream 特点？
声明式处理集合，惰性求值，不修改源数据。

函数式接口？
只有一个抽象方法的接口，如 Function、Consumer、Supplier、Predicate。

接口默认方法？
Java 8 接口可有 default 方法，便于接口演进。

JVM 内存区域？
程序计数器、虚拟机栈、本地方法栈、堆、方法区/元空间。

堆和栈区别？
栈线程私有存栈帧；堆线程共享存对象，GC 主要区域。

对象创建过程？
类加载检查 → 分配内存 → 零值初始化 → 设置对象头 → 执行构造器。

类加载过程？
加载、验证、准备、解析、初始化。

双亲委派模型？
类加载先委派父加载器，父无法加载再自己加载，保证核心类安全。

栈溢出原因？
递归过深或栈帧过大，抛 StackOverflowError。

Java 程序编译运行过程？
javac 编译为 class 字节码，JVM 类加载、解释/JIT 编译执行。

常见设计模式及单例？
单例、工厂、代理、策略、观察者等；单例可用枚举、静态内部类、双重检查锁实现。