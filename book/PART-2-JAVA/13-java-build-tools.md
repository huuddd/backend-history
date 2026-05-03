# 13 — Java Build Tools

## 1. Bối cảnh lịch sử: ba thế hệ

**Thế hệ 1 — Make và shell** (1980s-1990s): build C/C++ dự án Java thô sơ dùng Makefile. Không hiểu Java. Mỗi project viết custom rule. Lỗi dễ, không portable.

**Thế hệ 2 — Ant** (2000-2010): Apache Ant, XML-based. Tiến bộ: hiểu Java, task built-in (javac, jar, copy). Đặc điểm **imperative** — bạn viết "do this, then that". Không dependency management — jar checked-in.

Ant + Ivy (2004) thêm dependency management, nhưng UX không đẹp — hai tool, hai config.

**Thế hệ 3 — Maven** (2004+): declarative XML, convention-first, Maven Central, single tool. Rất thành công cho Java enterprise.

**Thế hệ 3.5 — Gradle** (2012+): Groovy/Kotlin DSL, incremental build, build cache, plugin ecosystem. Official Android build tool từ 2013.

**Thế hệ 4 — Bazel (Google), Pants (Twitter), Buck (Meta)**: scale cho monorepo triệu dòng. Hermetic (reproducible build), remote cache, remote execution. Overkill cho single app; essential cho Google-scale.

Năm 2024, reality Java ecosystem: **~70% Maven, ~25% Gradle, 5% khác** (theo StackOverflow survey và JetBrains). Chọn Maven cho simplicity + stability; Gradle cho flexibility + Android.

## 2. Vấn đề cốt lõi: build không đơn giản

Một "build" không chỉ là compile. Với một Java service production:
1. Resolve dependency từ repository.
2. Compile source, apply annotation processor (Lombok, MapStruct).
3. Process resource (filter, copy).
4. Run unit test.
5. Package JAR (embedded resource, manifest, nested jars for Spring Boot).
6. Run integration test.
7. Build Docker image.
8. Publish artifact.
9. Deploy (optional).

Mỗi bước có config, có plugin, có failure mode. Build tool là orchestrator — execute đúng thứ tự, cache đúng, parallel khi có thể, fail fast khi sai.

Thêm yêu cầu:
- **Reproducible**: same source → same output, bất kể machine.
- **Incremental**: thay đổi 1 file → rebuild 1 file, không toàn bộ.
- **Parallel**: tận dụng multi-core.
- **Cacheable**: output cache giữa machine (CI, team).

Các tool hiện đại (Gradle, Bazel) tối ưu 4 yêu cầu cuối; Maven adequate cho 1-2 yêu cầu đầu nhưng yếu hơn về cache/incremental.

## 3. Cơ chế

### 3.1. Maven lifecycle

Maven có 3 lifecycle:
- **default**: build, test, package, install, deploy.
- **clean**: xóa `target/`.
- **site**: generate project documentation.

Each lifecycle có **phase** tuần tự:

```
default: validate → initialize → generate-sources → process-sources → 
         generate-resources → process-resources → compile → 
         process-classes → generate-test-sources → process-test-sources →
         generate-test-resources → process-test-resources → 
         test-compile → process-test-classes → test → 
         prepare-package → package → pre-integration-test → 
         integration-test → post-integration-test → verify → 
         install → deploy
```

Gọi một phase chạy mọi phase trước nó. `mvn package` chạy validate → ... → package.

**Plugin** bind goal vào phase. `maven-compiler-plugin:compile` bind vào `compile` phase. `maven-surefire-plugin:test` bind vào `test`.

Default binding cho packaging `jar`:
- compile → compiler:compile
- test-compile → compiler:testCompile
- test → surefire:test
- package → jar:jar
- install → install:install
- deploy → deploy:deploy

Override bằng `<plugins>` trong `<build>`.

### 3.2. Maven dependency resolution

Dependency tree resolve theo:

1. **Direct dependencies** — declared trong `<dependencies>`.
2. **Transitive dependencies** — dependency của dependency.
3. **Conflict resolution** — cùng artifact khác version:
   - Default: **"nearest wins"** (version gần root trong tree).
   - Override: `<dependencyManagement>` ở parent hoặc BOM.
   - Exclude: `<exclusion>` trong dependency entry.

Ví dụ:
```xml
<!-- App directly depends: -->
A (needs C v1)
B (needs C v2)

<!-- C v1 wins vì đi qua A (depth 1) gần hơn C v2 qua B-B-C (depth 2)? -->
<!-- Không — nearest theo tree: A-C v1 depth 1, B-C v2 depth 1 -->
<!-- Tiebreaker: declaration order -->
```

Inspect: `mvn dependency:tree` hiển thị tree resolved. `mvn dependency:tree -Dverbose` show conflict.

**Effective POM**: merge của POM + parent + profile active. `mvn help:effective-pom` hiển thị.

### 3.3. Gradle task graph

Gradle không có fixed lifecycle. Có **task graph**:

```groovy
// build.gradle (Groovy DSL)
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.4'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

Plugin `java` add task: `compileJava`, `processResources`, `classes`, `jar`, `test`, `build`. Mỗi task declare input và output. Gradle build DAG (directed acyclic graph) của task dependency.

Run: `gradle build`. Gradle:
1. Build task graph.
2. Determine up-to-date tasks (input không đổi từ lần chạy trước).
3. Skip up-to-date, execute còn lại parallel when possible.

**Configuration cache**: Gradle cache task graph config itself. Subsequent runs không re-evaluate build.gradle. Order of magnitude speedup.

**Build cache**: cache task output keyed by input hash. Shared across machine (remote cache). Team build time giảm đáng kể — CI run cache, dev pull.

### 3.4. Incremental compile

Gradle `compileJava` là incremental:
1. Hash each source file.
2. Compare to cache.
3. Compile changed + files that depend on changed (via ABI analysis — only recompile if change affect public API).

Maven? Default không incremental tốt. Community plugin và Takari plugin có, nhưng ecosystem không standard.

Thực tế: Gradle rebuild nhỏ (10 file) ~ vài giây. Maven rebuild = full recompile, có thể 30-60s cho dự án lớn.

### 3.5. Annotation processing

Lombok, MapStruct, Immutables, Micronaut — framework dùng annotation processor generate code tại compile time.

```java
@Data  // Lombok
class User {
    private String name;
    // Lombok generate: getName, setName, equals, hashCode, toString
}
```

Annotation processor:
1. Compiler parse source, detect annotation.
2. Invoke registered processor.
3. Processor generate additional source file.
4. Compiler compile original + generated.

Maven: `<annotationProcessorPaths>` trong compiler plugin. Gradle: `annotationProcessor` configuration.

Khi IDE không thấy Lombok method: add Lombok plugin vào IDE (IntelliJ, VSCode) — IDE dùng separate compilation, cần plugin để enable annotation processor.

### 3.6. Build lifecycle for Spring Boot

```bash
mvn package
```

Steps:
1. Download dependency (first time).
2. Compile: `src/main/java/*` → `target/classes/*.class`.
3. Process resource: copy `src/main/resources/*` → `target/classes/*`. Filter placeholders nếu config.
4. Compile test, run test (Surefire).
5. Package jar: `target/my-app-1.0.0.jar` chứa classes + resources + manifest.
6. **Spring Boot Maven Plugin** rewrap: jar thành executable fat jar. Nested dependencies vào `BOOT-INF/lib/`. Main-Class = JarLauncher.

Output: executable `java -jar target/my-app-1.0.0.jar`.

Layered jar (Spring Boot 2.3+):
```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <layers>
            <enabled>true</enabled>
        </layers>
    </configuration>
</plugin>
```

Command: `java -Djarmode=tools -jar app.jar extract --layers`. Tạo 4 layer: `dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application`. Dockerfile:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY dependencies/ ./
COPY spring-boot-loader/ ./
COPY snapshot-dependencies/ ./
COPY application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

Layer dependency thay đổi ít → Docker cache. Layer application thay đổi mỗi commit → small diff. Pull 20KB instead of 100MB mỗi deploy.

## 4. Trade-off và quyết định thiết kế

### 4.1. Maven XML vs Gradle DSL

Maven XML: verbose, nhưng **declarative và predictable**. IDE support tốt, không cần hiểu ngôn ngữ build script. Code review dễ.

Gradle DSL: concise, **executable code**. Flexible (điều kiện, loop, tùy chỉnh). Nhưng: mỗi build script là code — bug, complexity, harder review.

Team rule: Gradle script nên **declarative** nhất có thể. Nếu bạn có 500 dòng logic trong `build.gradle`, refactor thành plugin.

### 4.2. Version catalog

Multi-module project với nhiều module cùng dùng library:

Maven BOM: `<dependencyManagement>` import BOM. Module chỉ declare groupId:artifactId, version inherit.

Gradle 7+ version catalog: `gradle/libs.versions.toml`:
```toml
[versions]
spring-boot = "3.3.4"
postgresql = "42.7.3"

[libraries]
spring-web = { module = "org.springframework.boot:spring-boot-starter-web", version.ref = "spring-boot" }
postgres = { module = "org.postgresql:postgresql", version.ref = "postgresql" }
```

Module:
```groovy
dependencies {
    implementation libs.spring.web
    implementation libs.postgres
}
```

Upgrade: chỉ sửa `libs.versions.toml`. Type-safe (IDE autocomplete). Lý tưởng cho monorepo.

### 4.3. Dependency scope

Maven scope (compile, provided, runtime, test) — đã mô tả chương 10.

Gradle configuration phong phú hơn:
- `implementation`: dependency ẩn khỏi consumer. Ưu tiên dùng.
- `api`: dependency expose qua public API. Cẩn thận — dùng nghĩa là "library của tôi public dùng class từ đây".
- `compileOnly`: compile-only, không runtime (e.g., Lombok).
- `runtimeOnly`: runtime-only, không compile (e.g., JDBC driver).
- `testImplementation`, `testCompileOnly`, `testRuntimeOnly`: test variants.

Rule: `implementation` default. `api` chỉ khi thực sự leak type. Giảm dependency hell cho consumer.

### 4.4. Reproducible build

Cùng source → cùng binary output? Nếu timestamp, order của class trong JAR, Java version khác — output khác. Reproducible build đảm bảo bit-exact output.

Maven: `<project.build.outputTimestamp>` config timestamp cố định. Surefire plugin hỗ trợ deterministic ordering.

Gradle: từ 7.0 hỗ trợ reproducible archive — `archiveReproducible`.

Why care: security supply chain (verify jar khớp source), audit, Docker layer caching. Standard ngành đang move toward reproducible.

## 5. Entry point: CI/CD pipeline

GitHub Actions example:
```yaml
name: Build

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
          cache: 'maven'          # cache ~/.m2/repository

      - name: Build
        run: mvn -B -ntp verify

      - name: Build Docker
        run: docker build -t my-app:${{ github.sha }} .

      - name: Push
        run: docker push ...
```

Key optimizations:
- **Dependency cache**: `~/.m2` cache giữa run. Resolve từ local nhanh hơn Maven Central.
- **Build cache** (Gradle): `~/.gradle/caches` cache + remote build cache.
- **Docker layer cache**: BuildKit cache giữa run qua `cache-from`/`cache-to`.
- **Parallel**: matrix build cho multi-JDK test.

Production CI thường 5-15 phút cho Java app medium. Optimization tốt giảm xuống 1-3 phút. Difference: dev feedback cycle, code reviewer satisfaction.

## 6. Kết nối với các phần khác

Khi đọc **Docker** (chương 31), Dockerfile build app container. Layer caching map với build tool output. Multi-stage build: stage 1 JDK compile, stage 2 JRE runtime → image nhỏ.

Khi đọc **Kubernetes** (chương 33), deploy artifact là Docker image tag. CI publish image, CD (ArgoCD, Flux) update manifest và pull image vào cluster.

Khi đọc **Go build system** (chương 18), so sánh: Go có `go build` single command, không build tool config. Static binary output. No classpath, no fat jar. Triết lý opposite Java.

Khi đọc **Observability** (chương 38), build time metric quan trọng — p50, p95 build time. Slow build → dev productivity drop. Metric này thường không track, nhưng nên.

---

Build tool là thứ developer ít khi nghĩ tới đến khi nó chậm hoặc bị break. Nhưng đối với team 20 người, build time thêm 5 phút = 100 phút/ngày waste. Một năm = 400 giờ. Đủ để justify investment vào tooling.

Rule:
- Small project, solo dev: Maven simple, stable, "it just works".
- Medium project, small team, Android: Gradle flexible, faster builds.
- Monorepo, mega-scale: Bazel/Pants, nhưng chỉ khi team > 50 và scale > triệu dòng.

Build tool không sexy, nhưng efficient build tool là productivity multiplier lớn nhất cho team size đúng. Mỗi khi bạn sửa một dòng code và chờ build, bạn đang thanh toán một khoản nợ kỹ thuật. Invest trong tooling là trả nợ đó.
