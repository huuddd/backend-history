# 10 — Java Project Structure

## 1. Bối cảnh lịch sử: từ make, Ant, Maven đến Gradle

Những năm 1990, Java dự án build bằng `javac` trực tiếp hoặc Makefile. Makefile không biết về Java — không hiểu classpath, không hiểu dependency graph class-to-class. Bạn phải liệt kê file, gọi `javac`, copy resource — tất cả tự viết.

Năm 2000, **Apache Ant** xuất hiện — build tool viết bằng Java, config qua XML. Tiến bộ: hiểu Java, portable hơn Make. Nhưng Ant không có dependency management: mỗi dự án tự quản lý jar trong `lib/` directory, check vào git, upgrade thủ công. Với một app dùng 50 thư viện, đây là nightmare.

Năm 2004, **Maven** ra đời. Triết lý: **convention over configuration** + **central repository**. Maven áp đặt cấu trúc thư mục chuẩn (`src/main/java`, `src/test/java`, `target/`), và giới thiệu **Maven Central** — repository trung tâm nơi library publish với `groupId:artifactId:version`. Bạn chỉ khai báo dependency, Maven download transitively. Với hệ sinh thái JAR khổng lồ, đây là cách mạng.

Năm 2012, **Gradle** ra đời — config bằng Groovy DSL (sau này Kotlin DSL) thay XML. Gradle hỗ trợ incremental build (chỉ rebuild cái thay đổi), build cache (reuse output giữa build), và là official build tool của Android. Đánh đổi: complexity cao hơn, debug harder.

Năm 2024, cả hai cùng tồn tại. Maven thống trị backend Java enterprise (Spring Boot khuyến khích cả hai, default là Maven cho starter). Gradle thống trị Android và polyglot project. Không có winner.

## 2. Vấn đề cốt lõi: dependency hell và classpath

Java không có import từ source code khác (như C include); nó có **classpath** — danh sách directory và JAR nơi JVM tìm class. Vấn đề:

**Transitive dependency**: library A cần B v1, B v1 cần C v2. Library D cần C v3. Classpath có cả C v2 và C v3 — JVM load cái nào? Thường là cái đầu tiên thấy. Hành vi không xác định, bug silent.

**Version conflict resolution**: Maven mặc định "nearest wins" (version gần root trong dependency tree). Gradle mặc định "highest wins". Cả hai không luôn đúng.

**JAR hell**: khi classpath có duplicate class (từ shading, repackaging, hoặc conflict), JVM load ngẫu nhiên. Bug: "method không tồn tại" dù thấy trong IDE.

Build tool giải quyết bằng: (1) resolve dependency tree tĩnh, (2) expose tree để bạn biết được cái gì trên classpath, (3) cho mechanism override (exclude, dependencyManagement). Nhưng root cause — classpath là flat namespace — vẫn còn.

Java 9 (2017) đưa ra **module system (Jigsaw)**: explicit declare exported package, required module. Giải pháp technical đẹp. Adoption chậm — 7 năm sau, phần lớn project vẫn classpath.

## 3. Cơ chế: layout, classpath, và startup

### 3.1. Maven convention

```
my-project/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/       ← source code
│   │   │   └── com/example/
│   │   └── resources/  ← config, template, yaml
│   └── test/
│       ├── java/       ← test source
│       └── resources/
└── target/              ← build output (git-ignored)
    ├── classes/         ← compiled .class
    ├── test-classes/
    └── *.jar
```

Tại sao convention: Maven biết `src/main/java` là source, `src/main/resources` là classpath resource, `target/classes` là compiled output. **Không cần config**. Nếu bạn follow convention, `pom.xml` trivial.

Trái ngược Ant: mỗi project có layout khác, `build.xml` phải list path explicit. Mỗi developer chuyển project cần học layout mới. Convention biến điều đó thành zero-thinking.

### 3.2. pom.xml — thực sự là gì

```xml
<project>
  <groupId>com.example</groupId>       <!-- namespace -->
  <artifactId>my-service</artifactId>   <!-- tên project -->
  <version>1.0.0-SNAPSHOT</version>     <!-- SNAPSHOT = dev, sẽ thay -->
  <packaging>jar</packaging>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.4</version>
  </parent>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
      <!-- version được inherited từ parent BOM -->
    </dependency>
  </dependencies>
</project>
```

Key concept:
- **GAV coordinate** (groupId:artifactId:version): unique identifier cho mọi artifact trên Maven Central.
- **Parent POM**: inherit config. Spring Boot starter parent quản lý version của ~200 library — bạn không phải chọn version tương thích thủ công.
- **BOM (Bill of Materials)**: POM-only, chỉ chứa `<dependencyManagement>` section định nghĩa version cho các dependency. Import via `<scope>import</scope>`.
- **SNAPSHOT version**: mutable — mỗi build push mới overwrite. Dùng cho development. Release version immutable.

### 3.3. Dependency scope

- **compile** (default): trên classpath mọi lúc — compile, test, runtime.
- **provided**: trên classpath compile và test, nhưng không bundle. Dùng cho servlet-api (Tomcat cung cấp), lombok (compile-only).
- **runtime**: không classpath compile, nhưng có lúc runtime. Ví dụ JDBC driver — code compile với JPA interface, driver chỉ cần có lúc chạy.
- **test**: chỉ classpath test. JUnit, Mockito.
- **system**: JAR ngoài repository. Antipattern, tránh.
- **import** (chỉ cho `<type>pom</type>`): import BOM.

### 3.4. Classpath thực tế khi chạy

Sau build, khi chạy Spring Boot fat JAR:

```bash
java -jar my-service-1.0.0.jar
```

Fat JAR (executable jar) chứa:
```
my-service-1.0.0.jar
├── META-INF/
│   └── MANIFEST.MF          ← Main-Class: JarLauncher
├── BOOT-INF/
│   ├── classes/             ← code của bạn
│   │   └── com/example/...
│   ├── lib/                 ← nested JARs
│   │   ├── spring-core-6.x.x.jar
│   │   ├── spring-web-6.x.x.jar
│   │   └── ...
│   └── classpath.idx
└── org/springframework/boot/loader/    ← JarLauncher code
    └── JarLauncher.class
```

Quá trình:
1. JVM exec `java`, load `my-service.jar`, đọc MANIFEST.
2. Main-Class là `org.springframework.boot.loader.JarLauncher`.
3. JarLauncher setup **nested classloader** có thể đọc class từ jar-in-jar (đây là cơ chế Spring Boot custom; JVM default không biết đọc jar nested).
4. JarLauncher find `Start-Class` trong MANIFEST — đó là `Application` class của bạn.
5. Invoke `Application.main(args)`.

Fat JAR approach thắng "WAR deploy into Tomcat" vì:
- Một artifact, một process. Không cần app server installed.
- Embedded server (Tomcat, Jetty, Netty) bên trong. Config trong application.properties.
- Container-friendly: `docker run my-service:1.0`, không cần base image với Tomcat.

Trade-off: fat JAR thường 40-100MB. Layer của Docker image phải re-download nếu bất kỳ dependency nào đổi → slow CI. Spring Boot 2.3+ hỗ trợ **layered jar**: tách thành layer (dependencies, spring-boot-loader, snapshot-dependencies, application). Dockerfile có thể `COPY --from=builder layer-*` riêng — cache hiệu quả.

### 3.5. Spring Boot application startup

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

Thực hiện:

1. JVM start, load Application class, call main.
2. `SpringApplication.run()`:
   - Create `SpringApplication` instance, configure primarySources.
   - **Determine application type**: WEB_SERVLET (có `DispatcherServlet` trên classpath), WEB_REACTIVE (có WebFlux), hay NONE. Kiểu quyết định context type sau.
   - Load `META-INF/spring.factories` và `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` từ tất cả jar trên classpath → list auto-configuration class.
   - **ApplicationContext create**: AnnotationConfigServletWebServerApplicationContext (servlet) hoặc AnnotationConfigReactiveWebServerApplicationContext (reactive).
3. **ApplicationContext refresh** (phần nặng):
   - `BeanFactoryPostProcessor` chạy: `ConfigurationClassPostProcessor` scan `@Configuration`, process `@ComponentScan`, `@Import`, `@Bean` method.
   - Component scan: quét package, reflect class, detect `@Component`, `@Service`, `@Repository`, `@Controller`.
   - Register bean definitions vào `BeanFactory`.
   - Instantiate singleton bean theo dependency order (DI topology sort).
   - Apply `BeanPostProcessor` (AOP proxy creation, auto-wired injection).
4. **Embedded web server start** (Tomcat default): bind port, accept connections.
5. Application ready.

Tổng: 1-5 giây cho app nhỏ, 10-30+ giây cho enterprise app lớn. Mọi `@Configuration` class được load, reflection cost cao, `ClassPath*` scanning tốn. Đây là nguyên nhân chính "Java slow to start" — không phải JVM, là framework abstraction.

GraalVM native-image giải quyết bằng AOT: compile toàn bộ graph Spring bean tại build time, runtime chỉ execute. Startup xuống 100-300ms. Spring Native (Spring Boot 3+) là mainstream support.

### 3.6. Layered architecture phổ biến

```
com.example.myapp/
├── Application.java
├── controller/    hoặc web/          ← HTTP layer
├── service/                          ← Business logic
├── repository/    hoặc persistence/  ← Data access
├── domain/        hoặc model/        ← Entity, value object
│   ├── entity/
│   └── dto/
└── config/                           ← @Configuration beans
```

Triết lý: **Separation of Concerns**. Controller xử lý HTTP (parse request, validate, format response), service xử lý business rule, repository xử lý database. Mỗi layer chỉ gọi layer dưới. Testability: mock repository để test service; mock service để test controller.

Alternative modern: **package-by-feature** thay vì package-by-layer.
```
com.example.myapp/
├── user/
│   ├── UserController.java
│   ├── UserService.java
│   ├── UserRepository.java
│   └── User.java
├── order/
│   ├── OrderController.java
│   └── ...
```

Mỗi feature cohesive, dependency giữa feature rõ ràng qua package boundary. Khi feature grow lớn, dễ extract thành microservice.

Package-by-feature phù hợp domain-driven design, monolith well-structured sắp tách. Package-by-layer vẫn phổ biến vì quen thuộc.

## 4. Quyết định thiết kế

### 4.1. Dependency Injection — tại sao IoC

Không DI:
```java
class OrderService {
    private UserRepository repo = new JpaUserRepository(
        new HikariDataSource(...));
}
```
`OrderService` biết cách construct `UserRepository` và `DataSource`. Hard-coupled. Test OrderService cần real DataSource hoặc complex mock setup.

Với DI:
```java
@Service
class OrderService {
    private final UserRepository repo;
    public OrderService(UserRepository repo) { this.repo = repo; }
}
```
Container inject. Test: `new OrderService(mockRepo)` — simple. Swap implementation: impl khác (memory, mock, different DB) — chỉ đổi bean definition, không code.

DI không "just magic". Về bản chất là **inversion of control**: thay vì class tự tạo dependency, để container inject. Giảm coupling. Tăng testability.

Constructor injection preferred over field injection: (1) dependency rõ ràng, (2) final field → immutable, (3) dễ test không cần Spring context.

### 4.2. @ComponentScan vs explicit @Bean

`@ComponentScan` scan package, pick up `@Component` annotated class → auto-register bean. Convenient.

Explicit `@Bean` trong `@Configuration`:
```java
@Bean
DataSource dataSource() {
    return new HikariDataSource(config);
}
```

Trade-off:
- Component scan: ít boilerplate, implicit — có thể miss dependency khi package wrong.
- Explicit @Bean: rõ ràng mọi bean. Tốt cho factory với logic complex (create, configure, wrap).

Production: mix. `@Service`, `@Repository`, `@Controller` — component scan. Infrastructure (DataSource, ObjectMapper, WebClient) — explicit `@Bean`.

### 4.3. Monorepo vs Polyrepo

Monorepo: một git repo cho nhiều service. Maven multi-module project.
Polyrepo: mỗi service một repo.

Monorepo ưu:
- Single source of truth.
- Refactor across service dễ (atomic commit).
- Shared lib version synced.

Monorepo nhược:
- Repo lớn, clone chậm.
- Build tool phải hỗ trợ (Bazel, Gradle composite build).
- Access control thô (ai xem được cái gì).

Google, Meta, Uber: monorepo. Most startup: polyrepo. Không winner — chọn theo team size và tooling.

## 5. Entry point: Maven build lifecycle

```bash
mvn clean package
```

Các phase Maven chạy:

1. **validate**: kiểm tra POM valid.
2. **compile**: compile source (`src/main/java` → `target/classes`).
3. **test-compile**: compile test (`src/test/java` → `target/test-classes`).
4. **test**: chạy unit test với Surefire plugin.
5. **package**: tạo JAR (`target/*.jar`).
6. **verify**: integration test (Failsafe plugin).
7. **install**: copy JAR vào local Maven repo (`~/.m2/repository/`).
8. **deploy**: upload lên remote repo.

Mỗi phase có goal (plugin action) bound. `mvn package` chạy tất cả phase từ validate đến package. `mvn -DskipTests package` skip test phase.

**Maven resolve dependency**:
1. Parse POM, build tree.
2. Resolve "effective POM" (merge parent, profile active).
3. Check local repo `~/.m2/repository/` cho mỗi GAV.
4. Nếu missing, download từ Maven Central (`repo1.maven.org`), lưu local.
5. Tạo classpath từ resolved artifacts.

Dependency resolution có thể tốn nhiều phút trên fresh machine. Local repo cache giúp build thứ hai chỉ giây.

Production tip: dùng Nexus hay Artifactory làm **corporate Maven proxy** — mirror Central, cache internal, control version allowed. Build reproducible không phụ thuộc Central availability.

## 6. Kết nối với các phần khác

Khi đọc **Spring Boot Internals** (chương 11), bạn sẽ thấy auto-configuration là Spring đọc `META-INF/spring/...imports` file của mỗi jar trên classpath. Classpath order ảnh hưởng — đây là chỗ "classloader hierarchy" từ chương 7 có matter.

Khi đọc **Docker** (chương 31), layered jar của Spring Boot map 1:1 với Docker layer — exploit Docker cache để rebuild nhanh. Best practice: layer phụ thuộc trước (thay đổi ít), code app sau (thay đổi mỗi commit).

Khi đọc **Go Project Structure** (chương 18), so sánh: Go không có classpath, không có framework DI. `go.mod` định nghĩa module, compiler resolve tại build. Binary tĩnh output, không JAR, không fat-jar. Triết lý "keep simple" — trade-off là ít flexibility.

Khi đọc **Kubernetes deployment** (chương 33), fat JAR + Dockerfile đơn giản là cách deploy Spring Boot standard. `java -jar` là ENTRYPOINT, env var là config. Truyền `-Xmx` qua `JAVA_OPTS`. Graceful shutdown cần handle SIGTERM.

---

Maven convention có thể không sexy, nhưng đã tiết kiệm hàng triệu giờ developer so với Ant. Standard hóa cách build Java cho phép ecosystem grow: Maven Central có hơn 10 triệu artifact tính đến 2024. Spring Boot ecosystem hoạt động vì mọi module follow chung convention.

Java project structure thoạt nhìn bureaucratic — nhiều thư mục, nhiều annotation, nhiều XML. Nhưng mỗi thứ là phản ứng với scale thực tế: codebase triệu dòng, team trăm người, deploy nhiều năm. Convention giảm cognitive load; annotation cho declarative config; layered architecture isolates concern. Khi bạn debug một Spring Boot app ba tầng, biết thức structure — `@RestController` gọi `@Service` gọi `@Repository` — nghĩa là bạn biết nơi để đặt breakpoint, nơi để mock, nơi để log. Đây là hiệu năng của convention.
