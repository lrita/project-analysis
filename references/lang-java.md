# 语言适配:Java / Kotlin

## 1. 识别标志

- **源文件扩展名**:`.java` `.kt`(Kotlin)`.scala`(Scala,同 JVM 生态可参照)
- **构建/清单文件**:`pom.xml`(Maven)、`build.gradle`/`build.gradle.kts`/`settings.gradle`(Gradle)
- **共存信号**:`package` 声明、注解(`@`)、`src/main/java` 目录结构。

## 2. 典型模块布局

- Maven/Gradle 标准布局:`src/main/java`(源)、`src/main/resources`(配置)、`src/test/java`(测试)。
- 多模块:每个模块一个子目录 + 各自 `pom.xml`/`build.gradle`;父 POM 聚合。
- 模块边界:Maven/Gradle module + Java package;Spring 项目常按 controller/service/repository/domain 分层。

## 3. API 入口形式

- Spring MVC/WebFlux:`@RestController` + `@RequestMapping`/`@GetMapping`/`@PostMapping`。
- JAX-RS:`@Path`/`@GET`/`@POST`。gRPC:`.proto` + 生成的 stub + `@GrpcService`。
- 扫描:grep `@RestController`/`@RequestMapping`/`@Path`/`@GrpcService`;看 `application.yml` 的 server 配置。

## 4. 对象生命周期的语言化体现

- **常驻对象**:Spring 单例 Bean(默认 scope=singleton)、`@Component`/`@Service`/`@Repository`、`static` 字段、连接池(HikariCP)、线程池(`ThreadPoolExecutor`)。由 IoC 容器管理生命周期。
- **请求上下文对象**:`@RequestScope`/`@SessionScope` Bean、Controller 方法里 new 的 DTO、`HttpServletRequest`;ThreadLocal 承载的请求上下文(如 Spring `RequestContextHolder`、MDC)。
- **异步更新数据**:`@Scheduled` 定时刷新的缓存/配置、`@Cacheable`、配置中心(Nacos/Apollo)热更新的 Bean。读写隔离:`volatile`、并发容器、`AtomicReference` 替换不可变快照。

## 5. 并发/执行模型

- 模型:多线程 + 线程池;Servlet 容器每请求一线程;WebFlux/协程为异步非阻塞。
- 术语:JMM(Java 内存模型)、happens-before、`volatile` 可见性、`synchronized` 互斥。
- 同步原语:`synchronized`、`ReentrantLock`/`ReadWriteLock`、`java.util.concurrent`(`ConcurrentHashMap`/`Atomic*`/`CountDownLatch`)。
- 陷阱:非线程安全单例 Bean 持有可变状态、ThreadLocal 未清理导致内存泄漏(尤其线程池复用)、`@Async` 与事务边界。

## 6. 构建·依赖·测试工具

- 构建:Maven(`mvn package`)、Gradle(`gradle build`);产物 `.jar`/`.war`。
- 依赖:`pom.xml` `<dependencies>` / `build.gradle` `dependencies {}`;传递依赖看 `mvn dependency:tree`。
- 测试:JUnit 5、TestNG、Mockito、Spring Boot Test;`mvn test`/`gradle test`。
- 统计:排除 `target/`、`build/`、生成的源码(如 MapStruct、QueryDSL、protobuf)。
