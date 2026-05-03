# 11 — Spring Boot Internals

## 1. Bối cảnh lịch sử: từ J2EE quái vật đến Spring Boot opinionated

Năm 2002, Rod Johnson — một consultant người Úc làm tại các ngân hàng lớn — xuất bản cuốn sách 700 trang "**Expert One-on-One J2EE Design and Development**". Thông điệp: J2EE (Java 2 Enterprise Edition), chuẩn enterprise của Sun, **quá phức tạp cho gần như mọi use case thực tế**. Entity EJB (Enterprise JavaBean) cần XML descriptor dài, application server khổng lồ (WebLogic, WebSphere), deploy cycle hàng giờ, test gần như không thể. Johnson argue: **POJO (Plain Old Java Object)** + lightweight container có thể làm 95% những gì J2EE làm, với 5% complexity.

Kèm sách, Johnson release code mẫu 30,000 dòng — khung lightweight IoC container. Cộng đồng pick up code này, grow thành **Spring Framework** chính thức release 1.0 năm 2004. Spring chống lại J2EE với triết lý: DI qua POJO, config XML tối thiểu (sau này annotation), AOP, transaction declarative, abstraction cho JDBC/ORM/messaging. Đến 2010, Spring thắng J2EE gần như tuyệt đối. Các sản phẩm J2EE application server thu hẹp, nhiều người bỏ luôn.

Nhưng Spring 1.x-3.x có một vấn đề: vẫn cần config. Một Spring web app cơ bản cần `web.xml`, `applicationContext.xml`, `dispatcher-servlet.xml`, `persistence.xml`, v.v. Mới vào Spring cần 3 ngày để hiểu config trước khi viết dòng nghiệp vụ đầu.

Năm 2014, **Spring Boot 1.0**. Ý tưởng: **convention over configuration, và auto-configuration**. Bạn add `spring-boot-starter-web`, Boot tự detect web app, auto-config Tomcat embedded, Jackson, DispatcherServlet. Bạn không viết XML. Bạn viết:

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

Ba dòng. Một web app chạy. Spring Boot trở thành standard de facto cho Java backend trong 2-3 năm. Năm 2024, phỏng vấn Java backend gần như luôn có câu Spring Boot.

## 2. Vấn đề cốt lõi: tại sao Spring tồn tại

Spring giải quyết ba vấn đề của enterprise Java:

**Object creation và wiring**: enterprise app có hàng trăm service, repository, config. Thủ công `new X(new Y(new Z()))` không scale — mỗi thay đổi phải cập nhật nhiều chỗ. IoC container nhận trách nhiệm wire graph bean.

**Cross-cutting concern**: transaction, security, logging, caching — cần áp dụng cho nhiều method. Không muốn viết try/catch/commit/rollback ở mọi service method. AOP (Aspect-Oriented Programming) cho phép declarative: annotate method với `@Transactional`, framework generate proxy xử lý.

**Abstraction over infrastructure**: JDBC API verbose, JMS verbose, HTTP client verbose. Spring cung cấp `JdbcTemplate`, `JmsTemplate`, `RestTemplate` (later `WebClient`) — wrap boilerplate, expose clean API.

Boot thêm tầng nữa: **reduce config ceremony**. Tất cả starter, auto-configuration là để một app từ zero đến running trong vài phút thay vì vài ngày.

## 3. Cơ chế hoạt động

### 3.1. @SpringBootApplication là gì

Một annotation, ba annotation bên trong:

```java
@Target(TYPE) @Retention(RUNTIME)
@SpringBootConfiguration        // = @Configuration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { ... })
public @interface SpringBootApplication { }
```

- `@Configuration`: class này là source of bean definition. Method annotated `@Bean` sẽ create bean.
- `@EnableAutoConfiguration`: trigger auto-configuration mechanism (mô tả dưới).
- `@ComponentScan`: scan package hiện tại và sub-package cho `@Component`, `@Service`, `@Repository`, `@Controller`.

Placement: ở root package. `@ComponentScan` mặc định scan package của class được annotated. Đặt `Application` trong `com.example.app` → scan toàn bộ `com.example.app.*`. Đây là lý do convention là đặt main class ở root.

### 3.2. Auto-configuration mechanism

Magic của Boot nằm ở `@EnableAutoConfiguration`. Về kỹ thuật:

1. `@EnableAutoConfiguration` import `AutoConfigurationImportSelector`.
2. Selector đọc tất cả file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` từ mọi jar trên classpath.
3. Mỗi file là list class name của auto-configuration. Ví dụ:
   ```
   org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
   org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
   org.springframework.boot.autoconfigure.kafka.KafkaAutoConfiguration
   ...
   ```
4. Mỗi class là `@Configuration` với **conditional annotation**:
   ```java
   @Configuration
   @ConditionalOnClass(DataSource.class)               // chỉ áp dụng nếu có DataSource trên classpath
   @ConditionalOnMissingBean(DataSource.class)         // chỉ nếu user chưa define
   @EnableConfigurationProperties(DataSourceProperties.class)
   public class DataSourceAutoConfiguration {
       @Bean
       @ConditionalOnMissingBean
       public DataSource dataSource(DataSourceProperties props) {
           return DataSourceBuilder.create()
               .url(props.getUrl())
               .username(props.getUsername())
               .password(props.getPassword())
               .build();
       }
   }
   ```

**Conditional evaluation**: Boot evaluate mỗi condition. Nếu conditions all pass, configuration được activate → bean được register. Nếu user đã define own DataSource, `@ConditionalOnMissingBean` fail → Boot skip auto-config, dùng của user.

Kết quả: bạn add `spring-boot-starter-data-jpa` → JPA auto-configured. Add `spring-boot-starter-data-redis` → Redis client auto-configured. Không code gì ngoài application.properties để cung cấp URL, user, password.

**Debug auto-config**: `--debug` flag hoặc `/actuator/conditions` endpoint show positive/negative matches, lý do tại sao một auto-config được/không được apply. Essential khi bạn nghĩ "tại sao bean này không inject".

### 3.3. ApplicationContext lifecycle

`ApplicationContext` là Spring container. Hierarchy interface:

```
BeanFactory              (core: getBean, lazy init)
  ↑
ApplicationContext       (thêm: events, i18n, resource, auto-wiring)
  ↑
ConfigurableApplicationContext  (thêm: refresh, close, environment)
  ↑
AnnotationConfigServletWebServerApplicationContext  (web servlet)
AnnotationConfigReactiveWebServerApplicationContext (web reactive)
```

`SpringApplication.run()` chính là chuỗi:

1. Create context instance.
2. Prepare environment (load `application.properties`, `application.yml`, profile, env var).
3. Apply initializers.
4. Log startup info.
5. **refresh()** — phần nặng:
   - Instantiate `BeanDefinitionRegistry`.
   - Invoke `BeanFactoryPostProcessor`: chỉnh bean definition trước instantiation. `ConfigurationClassPostProcessor` ở đây — parse `@Configuration` class, `@ComponentScan`, `@Bean` method.
   - Register `BeanPostProcessor`: hook chạy khi bean được instantiate.
   - Instantiate singleton bean theo dependency order:
     - Constructor injection: Spring inject dependency qua constructor.
     - Property injection: set field qua reflection hoặc setter.
     - `InitializingBean.afterPropertiesSet()` hoặc `@PostConstruct`.
     - `BeanPostProcessor.postProcessAfterInitialization()`: AOP proxy create ở đây.
   - Fire `ContextRefreshedEvent`.
6. Start embedded server (Tomcat/Jetty/Netty).
7. Fire `ApplicationReadyEvent`.

### 3.4. Bean lifecycle chi tiết

```
Bean definition parsed      ← @Configuration, @Component scan
         ↓
Instantiation (constructor) ← Spring calls constructor
         ↓
Dependency injection        ← @Autowired fields, setters
         ↓
Aware interface callback    ← BeanNameAware.setBeanName, ApplicationContextAware...
         ↓
BeanPostProcessor before    ← @PostConstruct triggered here (via CommonAnnotationBeanPostProcessor)
         ↓
InitializingBean / @PostConstruct / init-method
         ↓
BeanPostProcessor after     ← AOP proxy wrap here
         ↓
Ready to use
         ↓
[At shutdown]
         ↓
DisposableBean / @PreDestroy / destroy-method
```

Hiểu order này giúp debug: nếu `@Autowired` field null trong constructor — đúng, injection sau constructor. Nếu lifecycle callback không chạy — check annotation (@PostConstruct, không @PostInit).

### 3.5. AOP proxy

Declare `@Transactional` trên method:
```java
@Service
class OrderService {
    @Transactional
    public Order place(Order order) { ... }
}
```

Spring không magically rewrite method. Thay vào đó, Spring tạo **proxy**:

1. Khi Spring instantiate OrderService, `BeanPostProcessor` (`AbstractAutoProxyCreator`) check advisor cần apply. `@Transactional` có associated advisor.
2. Spring tạo proxy wrap OrderService instance. Hai cách:
   - **JDK dynamic proxy**: nếu OrderService implement interface (OrderService implements IOrderService), Spring tạo object implement IOrderService, delegate to real OrderService.
   - **CGLIB proxy**: nếu không interface, Spring tạo subclass, override method. Cần CGLIB library (Spring bundled).
3. Khi code gọi `orderService.place(order)`, proxy intercept, apply advice (begin transaction, then real method, then commit/rollback).

**Pitfall nổi tiếng**: self-invocation không đi qua proxy.
```java
class OrderService {
    @Transactional
    public void method1() { ... }

    public void method2() {
        this.method1();  // KHÔNG transactional! Gọi trực tiếp, không qua proxy
    }
}
```
Vì `this` là object thực, không phải proxy. Fix: inject self via `@Autowired OrderService self; self.method1();`, hoặc refactor.

### 3.6. Spring MVC dispatch

```
HTTP request
   ↓
Servlet container (Tomcat)
   ↓
DispatcherServlet.doDispatch()
   ↓
HandlerMapping → (handler, interceptor chain)
   ↓
Interceptor.preHandle()
   ↓
HandlerAdapter.handle() → Controller method
   ↓
ReturnValueHandler → ViewName or ResponseBody
   ↓
ViewResolver (if not @ResponseBody)
   ↓
View.render() or MessageConverter (JSON)
   ↓
HTTP response
```

Ở mỗi tầng, có extension point. `HandlerInterceptor` intercept trước/sau handler. `HandlerMethodArgumentResolver` parse request vào method param (e.g., `@RequestBody` → Jackson deserialize). `ResponseBodyAdvice` modify response trước serialize.

Đây là power: mọi aspect của HTTP pipeline customizable. Cũng là complexity: "tại sao response của tôi có extra field" có thể là một `@ResponseBodyAdvice` ở library nào đó.

## 4. Trade-off và quyết định thiết kế

### 4.1. Spring magic vs explicit code

Spring mang nhiều magic: component scan, auto-wire, auto-config, AOP proxy. Tốt khi work. Khó debug khi không.

Ví dụ: bean không được inject. Lý do có thể:
- Class không trong scan package.
- Missing `@Component` annotation.
- Condition của auto-config không pass (missing dependency class).
- Profile filter loại.
- Bean same type, ambiguous — cần `@Primary` hoặc `@Qualifier`.

Mỗi khả năng là path debug riêng. "Turn on debug output" là essential skill với Spring Boot.

Khác với Go (explicit imports, explicit function call), Spring đánh đổi **productivity khi work** cho **cost khi debug**.

### 4.2. Reflection cost và Spring Native

Spring dùng reflection nặng: inspect annotation, invoke method, proxy dynamic. Reflection chậm hơn direct call 10-100× cho single call, nhưng cached sau lần đầu — overall acceptable.

Tuy nhiên reflection là **antithesis của AOT compilation**. GraalVM native-image không thể compile reflective call to native machine code vì không biết target tại build time.

**Spring Native / Spring AOT**: framework support AOT. Trong build time, Spring process toàn bộ bean graph, generate equivalent code không dùng reflection, compile qua GraalVM → native binary. Startup 100ms, memory 50-100MB (vs JVM 300-500MB).

Trade-off: build time dài hơn (GraalVM compile chậm, vài phút). Một số feature mất (dynamic classloader, scripting). Cho lambda, microservice start nhanh, worth.

### 4.3. Blocking (MVC) vs Reactive (WebFlux)

Spring MVC: Servlet API, thread-per-request. 200 concurrent request → 200 thread.

Spring WebFlux: Reactor (reactive stream), Netty event loop. 200 concurrent request → vài thread (event loop worker).

Trade-off:
- MVC: code đơn giản, dễ debug, blocking API mature (JDBC, JPA).
- WebFlux: scale tốt hơn nhiều, nhưng complex (Mono/Flux, backpressure), cần non-blocking drivers (R2DBC cho DB — chưa mature như JDBC).

**Loom thay đổi cuộc chơi**: virtual thread cho phép blocking code scale như reactive. 2024+, nhiều shop quay lại MVC với virtual thread, bỏ WebFlux — code đơn giản hơn, benefit scale vẫn đạt.

WebFlux vẫn có chỗ: streaming (SSE, WebSocket), pipeline có transformation phức tạp, backpressure-sensitive. Nhưng không còn là "default cho high-scale" nữa.

## 5. Entry point: request flow end-to-end

Request: `POST /api/orders` với JSON body.

1. TCP connection to Tomcat port 8080.
2. Tomcat thread pool worker pick up connection.
3. Worker parse HTTP, create `HttpServletRequest`, `HttpServletResponse`.
4. Tomcat dispatch to registered servlet — `DispatcherServlet`.
5. DispatcherServlet:
   - `RequestMappingHandlerMapping` match URL `/api/orders` + method POST → `OrderController.createOrder`.
   - Apply `HandlerInterceptor.preHandle` (security check, logging).
6. `RequestMappingHandlerAdapter.invokeHandlerMethod`:
   - Resolve method argument: `@RequestBody Order order` → Jackson deserialize JSON body.
   - `@Valid` trigger Bean Validation — check constraints.
   - Invoke OrderController.createOrder(order).
7. Controller call `orderService.create(order)`.
8. `orderService` is proxy (vì `@Transactional`). Proxy.beginTransaction() → real method.
9. Real method call `orderRepository.save(order)`.
10. orderRepository là JPA proxy (Spring Data JPA generate implementation). persist entity, flush to JDBC.
11. JDBC execute SQL via HikariCP connection.
12. Return through chain. Proxy.commit() on success.
13. Return value (Order object) → `HandlerMethodReturnValueHandler`:
    - `@ResponseBody` → Jackson serialize to JSON.
14. DispatcherServlet write response body.
15. Tomcat send HTTP response, return to pool.

Tổng: 10-50ms typical. Observable qua Sleuth/Micrometer trace — mỗi bước có span.

## 6. Kết nối với các phần khác

Khi đọc **Spring WebFlux** (chương 12), bạn sẽ thấy kiến trúc rất khác — Netty event loop, Reactor publisher/subscriber, non-blocking. Cùng DI container, khác execution model.

Khi đọc **Postgres / JPA** (chương 27), `@Transactional` là Spring abstraction trên `Connection.setAutoCommit(false)` + Connection.commit/rollback. Isolation level, propagation — tất cả config được via annotation.

Khi đọc **Kafka** (chương 21-24), Spring Kafka expose `@KafkaListener` annotation — implementation tương tự `@RequestMapping`, method được invoke khi message đến.

Khi đọc **Kubernetes** (chương 33), Spring Boot Actuator expose `/actuator/health` endpoint. Kubernetes probe hit, check bean health, return 200/503. Liveness probe → restart pod. Readiness probe → remove from service.

---

Spring Boot hai mươi năm là câu chuyện về "fight complexity with convention". Bắt đầu từ Spring Framework — phản ứng với J2EE quái vật. Tiến hóa thành Spring Boot — phản ứng với Spring XML ceremony. Nay là Spring Native — phản ứng với JVM startup overhead.

Mỗi version giữ triết lý: **POJO-based, DI-first, convention-driven, opinionated defaults, escape hatch khi cần**. Đây là lý do Spring Boot thắng — không phải vì đẹp nhất, mà vì nó tôn trọng developer time ở quy mô lớn.

Nếu bạn làm Java backend năm 2025 và không dùng Spring Boot, bạn đang trong 10%. Không có gì sai — Micronaut, Quarkus là alternative tốt cho serverless/native. Nhưng với monolith cỡ vừa và microservice backend, Spring Boot là lựa chọn mặc định vì đúng lý do: ecosystem rộng, community lớn, documentation đầy đủ, tuyển dụng dễ. Boring technology thắng exciting ở scale tổ chức.
