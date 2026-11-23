# Quarkus

### 1. Что такое Quarkus

**Quarkus** — Java-фреймворк от Red Hat, оптимизированный для JVM и GraalVM Native Image. Кросс-платформенный, реактивный, Kubernetes-first фреймворк для Ahead-of-Time компиляции в нативные исполняемые файлы. Базируется на CDI (Contexts and Dependency Injection, JSR 299/365) и MicroProfile.

**Ключевые особенности:**
- **Kubernetes-first**: конфигурация, observability, health, metrics, graceful shutdown спроектированы под контейнер.
- **Extension model**: функциональность добавляется через расширения, каждое — отдельный модуль с AOT-подготовкой.
- **Dev mode** (`mvn quarkus:dev`): hot-reload кода без перезапуска JVM, live reload конфигурации, dev UI.
- **Native Image**: поддержка GraalVM Native Image через AOT processing и reachability metadata.
- **CDI-based**: DI через CDI, аннотации `@Inject`, `@ApplicationScoped`, `@RequestScoped`.
- **MicroProfile-совместим**: `@Transactional`, `@Inject`, `@Observes`.

**Почему Quarkus:**
- **Малое потребление памяти** в нативном режиме (~20-50 MB).
- **Быстрый старт** в нативном режиме (~50-200 мс).
- **Реактивный core**: Vert.x в основе — non-blocking I/O.
- **Простота**: меньше магии, AOT-подготовка делает поведение предсказуемым.

```java
// Простой REST endpoint
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/hello")
public class GreetingResource {

    @GET
    public String hello() {
        return "Hello World";
    }
}
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Quarkus Application] --> B["JVM mode<br/>fast start<br/>hot reload"]
    A --> C["Native Image mode<br/>50-200ms start<br/>20-50MB RAM"]
    B --> D["Kubernetes / Cloud"]
    C --> D
    E["MicroProfile + CDI"] --> A
    F["Vert.x (non-blocking)"] --> A
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A,E,F n0
    class B,C n1
    class D n2
```

**Follow-up:**
- «Почему Quarkus лучше для Kubernetes?» → Native image: быстрый старт (~50-200 мс), малая память (~20-50 MB), высокая плотность.
- «В чём разница CDI vs Spring DI?» → CDI: стандарт JSR, меньше магии, AOT-friendly. Spring DI: больше магии, больше фич.

### 2. Quarkus vs Spring Boot

| | Quarkus | Spring Boot |
|---|---|---|
| **DI framework** | CDI (JSR 299/365) + MicroProfile | Spring DI |
| **Core** | Vert.x (non-blocking) | Spring MVC / WebFlux |
| **AOT / Native** | First-class (GraalVM Native Image) | Поддержка (Spring AOT) |
| **Dev mode** | `mvn quarkus:dev` (hot reload) | `spring-boot:devtools` (restart) |
| **Configuration** | MicroProfile Config | `@Value`/`@ConfigurationProperties` |
| **Transactions** | `@Transactional` (MicroProfile) | `@Transactional` (Spring) |
| **Memory (native)** | ~20-50 MB | ~20-50 MB (Spring AOT) |
| **Startup (native)** | ~50-200 мс | ~50-200 мс (Spring AOT) |

**Когда Quarkus:**
- Kubernetes-first, native image, microservices, serverless, малое потребление памяти.

**Когда Spring Boot:**
- Large enterprise apps, monolith, большая экосистема.

**Ключевые архитектурные различия:**
- **Threading model**: Quarkus — Vert.x event loop (non-blocking), Spring Boot — Tomcat thread pool (blocking).
- **DI mechanism**: CDI — стандарт JSR, AOT-friendly. Spring DI — больше магии (AOP, proxy).
- **AOT processing**: Quarkus — обязательный. Spring Boot — опциональный.

**Follow-up:**
- «Какой threading model у Quarkus?» → Vert.x event loop: один поток обрабатывает тысячи запросов одновременно.
- «Какой threading model у Spring Boot?» → Tomcat thread pool: один поток на запрос.

### 3. Что такое extension в Quarkus

**Extension** — модуль Quarkus, который добавляет определённую функциональность (HTTP, database, security, messaging). Каждое расширение — отдельный Maven/Gradle артефакт с AOT-подготовкой.

**Примеры:**
- `rest` / `rest-reactive-routes` — REST endpoints.
- `hibernate-orm` — JPA/Hibernate.
- `kafka-client` / `smallrye-reactive-messaging-kafka` — Kafka.
- `security` / `oidc` / `jwt` — security.
- `micrometer` / `opentelemetry` — observability.

**Как работает:**
1. **Build-time processing**: Quarkus AOT-обработчик анализирует классы приложения и расширения.
2. **Bean discovery**: генерируется BeanArchiveProcessor (регистрация CDI beans).
3. **Static initialization**: анализируются `@Inject`, `@Observes`, `@ApplicationScoped`.
4. **Code generation**: генерируется static initialization code (без рефлексии в рантайме).
5. **Native image**: AOT processing + GraalVM native-image компиляция.

**Показатели:**
- **Build time**: 10-30 сек (JVM), 10-30 мин (native).
- **Memory footprint**: ~20-50 MB (native), ~100-300 MB (JVM).
- **Startup time**: ~50-200 мс (native), ~1-3 сек (JVM).

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>
```

**Follow-up:**
- «Как работает AOT processing?» → Build-time: Quarkus анализирует классы, генерирует статический код (без рефлексии в рантайме).
- «Какой build time?» → 10-30 сек (JVM), 10-30 мин (native).

### 4. Как работает Dev Mode

**Dev Mode** (`mvn quarkus:dev`) — режим разработки с hot-reload без перезапуска JVM:
- **Live code reload**: изменение Java-файла → компиляция → перезагрузка класса.
- **Live config reload**: изменение `application.properties` → применение изменений на лету.
- **Dev UI** (`http://localhost:8080/q/dev`): просмотр бинов, конфигурации, routes, extensions.
- **Live reload для тестов**: запуск JUnit-тестов без перезапуска приложения.

**Как работает hot-reload:**
1. Quarkus dev mode запускает приложение в dev-класслоадере.
2. При изменении файла: перекомпиляция → замена класса в classloader → обновление CDI-бинов.
3. **Singleton-бины**: при изменении класса Quarkus пересоздаёт экземпляр (с потерей состояния).
4. **Request-scoped бины**: новый экземпляр на каждый запрос (состояние не теряется).
5. Для native image: dev mode не работает.

**Когда dev mode не работает:**
- Изменение CDI scopes (нужен полный перезапуск).
- Изменение конфигурации, влияющей на classpath.
- Изменение native-image-specific annotations.

```bash
# Запуск dev mode
mvn quarkus:dev

# Запуск с профилем
mvn quarkus:dev -Dquarkus.profile=dev
```

**Follow-up:**
- «Что происходит при изменении singleton-бина?» → Quarkus пересоздаёт экземпляр (с потерей состояния).
- «Что происходит при изменении request-scoped бина?» → Новый экземпляр на каждый запрос (состояние не теряется).

### 5. Как работает AOT processing

**AOT (Ahead-Of-Time) processing** — генерация статического кода в момент сборки, который исполняется без рефлексии в рантайме.

**Процесс:**
1. **Compilation**: Maven/Gradle компилирует Java-код.
2. **Build-time processing**: Quarkus extension анализирует:
   - CDI beans (`@ApplicationScoped`, `@RequestScoped`, `@Singleton`).
   - REST endpoints (`@GET`, `@POST`, `@Path`).
   - Database entities (`@Entity`, `@Table`).
   - Configuration properties (`@ConfigProperty`).
   - Event listeners (`@Observes`).
3. **Static code generation**:
   - Для каждого CDI bean: генерируется конструктор + injection-код.
   - Для REST endpoints: генерируется route-mapping код.
   - Для configuration: генерируется property-binding код.
4. **Native Image** (опционально): GraalVM native-image компилирует AOT-код в нативный binary.

**Отличия:**
- **Quarkus**: AOT — обязательный (нет рефлексии в рантайме).
- **Spring Boot**: AOT — опциональный (можно работать в JVM mode с рефлексией).

**Показатели:**
- **Build time**: 10-30 сек (JVM), 10-30 мин (native).
- **Memory footprint**: ~20-50 MB (native), ~100-300 MB (JVM).
- **Startup time**: ~50-200 мс (native), ~1-3 сек (JVM).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["Java source"] --> B["Maven compile"]
    B --> C["Quarkus AOT processing"]
    C --> D["Static code generated"]
    D --> E{"Native?"}
    E -->|"JVM mode"| F["JAR (fast start)"]
    E -->|"Native"| G["GraalVM native-image"]
    G --> H["Executable binary"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A,B,C,D n0
    class E n2
    class F n1
    class G,H n3
```

**Follow-up:**
- «Что генерируется для CDI bean?» → Конструктор + injection-код.
- «Что генерируется для REST endpoint?» → Route-mapping код.

### 6. Что такое GraalVM Native Image

**GraalVM Native Image** — компиляция Java-приложения в самодостаточный нативный бинарный файл (ELF на Linux, Mach-O на macOS) без JVM.

**Преимущества:**
- **Быстрый старт**: ~50-200 мс.
- **Малая память**: ~20-50 MB.
- **Плотность**: больше инстансов в контейнер.
- **Serverless**: идеален для AWS Lambda, Google Cloud Run, Azure Functions.

**Ограничения:**
- **Долгая сборка**: 10-30 мин.
- **Рефлексия**: нужно декларировать через reachability metadata.
- **Dynamic proxy**: ограниченная поддержка.
- **JNI**: ограниченная поддержка.
- **Debugging**: сложнее (native binary, нет JVM tools).
- **GC**: Generational GC, не JVM GC.

**Как работает:**
1. **Build-time**: Quarkus AOT processing генерирует статический код.
2. **Analysis**: GraalVM native-image анализирует reachable classes, methods, fields.
3. **Compilation**: код компилируется в нативный binary (ELF/Mach-O).
4. **Runtime**: no class loading, no JIT, no reflection (кроме декларированного).

**Reachability metadata:**
```json
{
  "name": "com.example.MyClass",
  "methods": [
    { "name": "init", "parameterTypes": [] },
    { "name": "getValue", "parameterTypes": [] }
  ]
}
```

```bash
# Сборка native image
./mvnw -Dnative package

# Запуск
./target/your-app-1.0.0-native
```

**Follow-up:**
- «Какой build time?» → 10-30 мин.
- «Какой memory footprint?» → ~20-50 MB.

### 7. Как настроить native image

**Конфигурация:**
```properties
# application.properties
quarkus.native.enabled=true
quarkus.native.native-image-xmx=4G
quarkus.native.additional-reflect-classes=com.example.MyClass,com.example.OtherClass
quarkus.native.additional-build-args=-H:IncludeResources=.*
```

**Reachability metadata (JSON-файл):**
```json
{
  "name": "com.example.MyClass",
  "methods": [
    { "name": "init", "parameterTypes": [] },
    { "name": "getValue", "parameterTypes": [] }
  ],
  "fields": [
    { "name": "value" }
  ]
}
```

**Показатели:**
- **Build time**: 10-30 мин.
- **Memory footprint**: ~20-50 MB.
- **Startup time**: ~50-200 мс.
- **Binary size**: ~50-100 MB.

**Follow-up:**
- «Как декларировать рефлексию?» → Reachability metadata (JSON-файл или `quarkus.native.additional-reflect-classes`).
- «Какой binary size?» → ~50-100 MB.

### 8. Что такое CDI и как работает DI

**CDI (Contexts and Dependency Injection, JSR 299/365)** — стандарт Java EE для DI и управления жизненным циклом бинов. Quarkus использует CDI как основной DI-механизм.

**Ключевые концепции:**
- **Bean**: объект, управляемый CDI контейнером.
- **Scope**: область видимости (lifecycle) бина.
- **Qualifier**: уточнение, какой именно бин внедрять.
- **Event**: механизм публикации/подписки.
- **Producer/Disposer**: создание/уничтожение бинов.

```java
import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.POST;

@ApplicationScoped
public class OrderService {

    @Inject
    private OrderRepository orderRepo;

    public Order createOrder(OrderRequest req) {
        return orderRepo.save(new Order(req));
    }
}

@Path("/orders")
public class OrderResource {

    @Inject
    private OrderService orderService;

    @POST
    public Order create(OrderRequest req) {
        return orderService.createOrder(req);
    }
}
```

**CDI vs Spring DI:**
- **CDI**: standard (JSR), меньше магии, AOT-friendly, instance control (scope).
- **Spring DI**: больше магии (AOP, proxy), dependency control (annotation-based).

**Follow-up:**
- «Какой scope у OrderService?» → `@ApplicationScoped` (singleton).
- «Какой scope у OrderResource?» → `@RequestScoped` (по умолчанию для JAX-RS).

### 9. Какие scopes есть в CDI

| Scope | Lifecycle |
|-------|-----------|
| **`@Dependent`** | Новый экземпляр на каждый `@Inject` |
| **`@RequestScoped`** | Один экземпляр на HTTP-запрос |
| **`@SessionScoped`** | Один экземпляр на HTTP-сессию |
| **`@ApplicationScoped`** | Один экземпляр на приложение (singleton) |
| **`@ConversationScoped`** | Один экземпляр на «разговор» (multi-request) |

**`@Dependent`** (по умолчанию):
```java
@Dependent
public class PrototypeService {
    // Новый экземпляр на каждый @Inject
}
```

**`@RequestScoped`**:
```java
@RequestScoped
public class UserSession {
    // Один экземпляр на HTTP-запрос
    // Уничтожается при завершении запроса
}
```

**`@ApplicationScoped`** (singleton):
```java
@ApplicationScoped
public class ConfigService {
    // Один экземпляр на всё приложение
    // Создаётся при старте, уничтожается при shutdown
}
```

**Пограничные случаи:**
- **`@RequestScoped` вне HTTP**: если использовать в non-HTTP контексте (Kafka consumer) — `ContextNotActiveException`. Решение: `@Dependent` или `@ApplicationScoped`.
- **`@ConversationScoped`**: требует explicit begin/end (`@Begin`, `@End`). Без этого — `ContextNotActiveException`.
- **Nested scopes**: `@RequestScoped` внутри `@ApplicationScoped` — работает. `@ApplicationScoped` внутри `@RequestScoped` — не работает.

**Follow-up:**
- «Что произойдёт, если использовать `@RequestScoped` в Kafka consumer?» → `ContextNotActiveException`.
- «Как начать `@ConversationScoped`?» → `@Begin`.

### 10. Как работают CDI events

**CDI events** — механизм публикации/подписки.

**Публикация:**
```java
import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderService {

    @Inject
    Event<OrderCreatedEvent> orderCreatedEvent;

    public void createOrder(Order order) {
        orderRepo.save(order);
        orderCreatedEvent.fire(new OrderCreatedEvent(order.getId(), order.getTotal()));
    }
}
```

**Подписка (sync):**
```java
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class OrderEventListener {

    public void onOrderCreated(@Observes OrderCreatedEvent event) {
        log.info("Order created: {}", event.orderId());
    }
}
```

**Async events:**
```java
import jakarta.enterprise.event.ObservesAsync;

@ApplicationScoped
public class AsyncOrderListener {

    public void onOrderCreatedAsync(@ObservesAsync OrderCreatedEvent event) {
        // Выполняется в отдельном потоке (из пула)
        log.info("Async: processing order {}", event.orderId());
    }
}
```

**Transaction-события:**
```java
import jakarta.transaction.TransactionPhase;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class TransactionalOrderListener {

    public void onOrderCreated(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderCreatedEvent event) {
        // Только после commit
        paymentService.charge(event.total());
    }
}
```

**Показатели:**
- **Sync events**: выполняются в том же потоке.
- **Async events**: выполняются в отдельном потоке (из пула `cdi.async-pool`).
- **Transaction events**: выполняются только после commit/rollback.

**Follow-up:**
- «В каком потоке выполняются sync events?» → В том же потоке, синхронно.
- «В каком потоке выполняются async events?» → В отдельном потоке (из пула `cdi.async-pool`).

### 11. Как настроить REST endpoints

Quarkus поддерживает два подхода к REST:

**1. REST (JAX-RS):**
```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.validation.Valid;

@Path("/api/orders")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class OrderResource {

    @Inject
    private OrderService orderService;

    @GET
    @Path("/{id}")
    public Order getOrder(@PathParam("id") Long id) {
        return orderService.findById(id);
    }

    @POST
    public Order create(@Valid OrderRequest req) {
        return orderService.create(req);
    }
}
```

**2. REST Reactive Routes (functional style):**
```java
import io.quarkus.vertx.http.runtime.Route;
import io.quarkus.vertx.http.runtime.RoutingContext;
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class OrderRoutes {

    @Inject
    OrderService orderService;

    @Route(path = "/api/orders/{id}", methods = "GET")
    public Uni<Order> getOrder(RoutingContext ctx) {
        Long id = ctx.pathParam("id");
        return orderService.findById(id)
            .onItem().ifAbsent().fail(new NotFoundException());
    }
}
```

**Показатели:**
- **REST (JAX-RS)**: синхронный API.
- **REST Reactive Routes**: функциональный стиль, non-blocking API.

**Follow-up:**
- «Какой API у REST (JAX-RS)?» → Синхронный.
- «Какой API у REST Reactive Routes?» → Non-blocking (Mutiny `Uni`/`Multi`).

### 12. Как настроить database (Hibernate ORM)

**Hibernate ORM** (JPA) в Quarkus:
```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

**Конфигурация:**
```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=postgres
quarkus.datasource.password=postgres
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb
quarkus.hibernate-orm.database.generation=drop-and-create
quarkus.hibernate-orm.log.sql=true
```

**Entity:**
```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String customer;
    private BigDecimal total;
}
```

**Repository (Panache):**
```java
import io.quarkus.hibernate.orm.panache.PanacheEntity;

@Entity
public class Order extends PanacheEntity {

    private String customer;
    private BigDecimal total;

    public static List<Order> findActive() {
        return find("status = ?1", "ACTIVE").list();
    }
}
```

**Service:**
```java
import jakarta.transaction.Transactional;

@ApplicationScoped
public class OrderService {

    @Transactional
    public Order createOrder(OrderRequest req) {
        Order order = new Order();
        order.customer = req.customer();
        order.total = req.total();
        order.persist();
        return order;
    }
}
```

**Показатели:**
- **Panache**: упрощённый API поверх Hibernate.
- **Performance**: Panache — чуть медленнее, чем чистый JPA.
- **Пограничный случай**: `@Transactional` на `private`/`final` методах — не работает (прокси).

**Follow-up:**
- «Что такое Panache?» → Упрощённый API поверх Hibernate, меньше boilerplate.
- «Как работает `@Transactional` на `private` методе?» → Не работает (прокси).

### 13. Как настроить reactive database (Hibernate Reactive)

**Hibernate Reactive** — non-blocking JPA для Quarkus:
```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-reactive-panache</artifactId>
</dependency>
```

**Конфигурация:**
```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=postgres
quarkus.datasource.password=postgres
quarkus.hibernate-reactive.database.generation=drop-and-create
```

**Entity:**
```java
import io.quarkus.hibernate.reactive.panache.HibernateReactivePanacheEntity;

@Entity
public class Order extends HibernateReactivePanacheEntity {

    @Id
    private Long id;

    private String customer;
    private BigDecimal total;
}
```

**Repository:**
```java
import io.smallrye.mutiny.Uni;

@Entity
public class Order extends HibernateReactivePanacheEntity {

    public static Uni<Order> findById(Long id) {
        return find("id = ?1", id).firstResult();
    }

    public static Uni<List<Order>> findAll() {
        return listAll().collect().asList();
    }
}
```

**Service:**
```java
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class OrderService {

    @Transactional
    public Uni<Order> createOrder(OrderRequest req) {
        Order order = new Order();
        order.customer = req.customer();
        order.total = req.total();
        return order.persist().chain(() -> order);
    }
}
```

**Показатели:**
- **Non-blocking**: не блокирует поток.
- **Performance**: Hibernate Reactive — быстрее, чем Hibernate ORM (в non-blocking scenarios).

**Follow-up:**
- «Какой API у Hibernate Reactive?» → Non-blocking (Mutiny `Uni`/`Multi`).
- «Как работает `@Transactional` на reactive methods?» → Работает, нужно использовать `Uni`/`Multi` возвращаемые типы.

### 14. Как настроить transactions

Quarkus использует MicroProfile `@Transactional`:

```java
import jakarta.transaction.Transactional;

@ApplicationScoped
public class OrderService {

    @Transactional
    public Order createOrder(OrderRequest req) {
        Order order = new Order();
        order.customer = req.customer();
        order.total = req.total();
        order.persist();
        return order;
    }

    @Transactional(Transactional.TxType.REQUIRED)
    public void updateOrder(Long id, OrderRequest req) {
        // REQUIRED (default): если TX активна — присоединиться, если нет — создать
    }

    @Transactional(Transactional.TxType.REQUIRES_NEW)
    public void audit(OrderCreatedEvent event) {
        // REQUIRES_NEW: всегда новая транзакция
    }
}
```

**Разница Spring vs MicroProfile:**
- **Spring**: `@Transactional(rollbackFor = ...)`, `@Transactional(timeout = ...)`.
- **MicroProfile**: `@Transactional(TxType.REQUIRED)`, `@Transactional(timeout = 30)`.
- **Общее**: self-invocation не работает (прокси).

**Показатели:**
- **REQUIRED**: самый частый use case.
- **REQUIRES_NEW**: для audit logs, notification.
- **Пограничный случай**: `@Transactional` на `private`/`final` методах — не работает.

**Follow-up:**
- «Что означает `TxType.REQUIRED`?» → Если TX активна — присоединиться, если нет — создать.
- «Что означает `TxType.REQUIRES_NEW`?» → Всегда новая транзакция.

### 15. Как настроить configuration

Quarkus использует MicroProfile Config:

**`@ConfigProperty`** — одна настройка:
```java
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
public class AppProperties {

    @ConfigProperty(name = "app.timeout", defaultValue = "30")
    int timeout;

    @ConfigProperty(name = "app.name", defaultValue = "my-app")
    String name;
}
```

**`@ConfigMapping`** — дерево настроек:
```java
import org.eclipse.microprofile.config.ConfigMapping;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;

@ConfigMapping(prefix = "app")
public interface AppConfig {

    String name();

    @Min(1)
    int timeout();

    @NotNull
    Pool pool();

    interface Pool {
        int maxSize();
        int timeout();
    }
}
```

**Relaxed binding:**
```
app.maxConnections=100
app.max-connections=100
app.max_connections=100
APP_MAX_CONNECTIONS=100
# Все 4 варианта равнозначны
```

**Пограничный случай**: `@ConfigProperty` без `defaultValue` + property отсутствует — `IllegalArgumentException` при старте.

**Follow-up:**
- «Что такое relaxed binding?» → `maxConnections` = `max-connections` = `max_connections` = `MAX_CONNECTIONS`.
- «Что произойдёт, если property отсутствует и нет `defaultValue`?» → `IllegalArgumentException` при старте.

### 16. Как настроить security

Quarkus поддерживает несколько security-расширений:

**1. Basic Auth:**
```java
import org.eclipse.microprofile.security.RolesAllowed;

@Path("/admin")
@RolesAllowed("ADMIN")
public class AdminResource {

    @GET
    public String hello() {
        return "Hello, admin!";
    }
}
```

**2. JWT:**
```java
import org.eclipse.microprofile.jwt.JsonWebToken;

@Path("/profile")
public class ProfileResource {

    @JsonWebToken
    private JsonWebToken token;

    @GET
    public String hello() {
        return "Hello, " + token.getName() + "!";
    }
}
```

**3. OAuth2/OIDC:**
```properties
quarkus.oidc.auth-server-url=https://auth.example.com
quarkus.oidc.client-id=my-client
quarkus.oidc.client-secret=my-secret
quarkus.oidc.redirect-uris=http://localhost:8080/callback
```

**4. RBAC:**
```java
import org.eclipse.microprofile.security.RolesAllowed;
import org.eclipse.microprofile.security.DenyAll;
import org.eclipse.microprofile.security.PermitAll;

@Path("/api")
public class ApiResource {

    @PermitAll
    @GET
    public String publicEndpoint() {
        return "Public";
    }

    @RolesAllowed("USER")
    @GET
    @Path("/user")
    public String userEndpoint() {
        return "User";
    }

    @DenyAll
    @GET
    @Path("/forbidden")
    public String forbiddenEndpoint() {
        return "Forbidden";
    }
}
```

**Пограничный случай**: JWT validation — нужно настроить `quarkus.jwt.verify.public-key` или `quarkus.jwt.verify.public-key-location`.

**Follow-up:**
- «Какой security-механизм для internal services?» → Basic Auth.
- «Какой security-механизм для external users?» → OAuth2/OIDC.

### 17. Как настроить observability

Quarkus поддерживает Micrometer и OpenTelemetry:

**Micrometer:**
```properties
quarkus.micrometer.enabled=true
```

**Health checks:**
```java
import io.quarkus.health.ReadinessHealth;
import io.quarkus.health.LivenessHealth;

@ApplicationScoped
public class AppHealthCheck {

    @ReadinessHealth
    public HealthCheck readiness() {
        return HealthCheck.up();
    }

    @LivenessHealth
    public HealthCheck liveness() {
        return HealthCheck.up();
    }
}
```

**Custom metrics:**
```java
import io.micrometer.core.instrument.MeterRegistry;
import jakarta.inject.Inject;

@ApplicationScoped
public class CustomMetrics {

    @Inject
    MeterRegistry registry;

    public void incrementOrderCreated() {
        registry.counter("order.created").increment();
    }
}
```

**OpenTelemetry:**
```properties
quarkus.opentelemetry.enabled=true
quarkus.opentelemetry.tracer.exporter=otlp
quarkus.opentelemetry.metrics.exporter=otlp
```

**Показатели:**
- **Micrometer**: metrics.
- **OpenTelemetry**: tracing, metrics, logging.
- **Health checks**: `@ReadinessHealth` (Kubernetes readiness probe), `@LivenessHealth` (Kubernetes liveness probe).

**Follow-up:**
- «Какой endpoint для Prometheus?» → `/q/metrics`.
- «Что означает `@ReadinessHealth`?» → Kubernetes readiness probe (убирает pod из Service при DOWN).

### 18. Как настроить Kafka

Quarkus поддерживает Kafka через `quarkus-kafka-client` и `smallrye-reactive-messaging-kafka`:

**Kafka Client (sync):**
```java
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import jakarta.inject.Inject;

@ApplicationScoped
public class KafkaProducerService {

    @Inject
    KafkaProducer<String, String> producer;

    public void send(String topic, String key, String value) {
        producer.send(new ProducerRecord<>(topic, key, value));
    }
}
```

**Reactive Messaging:**
```java
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Outgoing;
import jakarta.inject.Inject;

@ApplicationScoped
public class KafkaService {

    @Inject
    @Channel("orders-out")
    Emitter<String> ordersOut;

    @Outgoing("orders-out")
    public void sendOrder(String orderId) {
        ordersOut.send(orderId);
    }

    @Incoming("orders-in")
    public void receiveOrder(String orderId) {
        log.info("Received order: {}", orderId);
    }
}
```

**Конфигурация:**
```properties
mp.messaging.outgoing.orders-out.connector=smallrye-kafka
mp.messaging.outgoing.orders-out.topic=orders

mp.messaging.incoming.orders-in.connector=smallrye-kafka
mp.messaging.incoming.orders-in.topic=orders
mp.messaging.incoming.orders-in.group.id=order-group
```

**Пограничный случай**: `@Outgoing`/`@Incoming` должны быть на `@ApplicationScoped` бинах.

**Follow-up:**
- «Какой API у Kafka Client?» → Sync API, блокирует поток.
- «Какой API у Reactive Messaging?» → Non-blocking API.

### 19. Как настроить gRPC

Quarkus поддерживает gRPC через `quarkus-grpc`:

**Proto file:**
```protobuf
syntax = "proto3";

package com.example.orders;

service OrderService {
    rpc CreateOrder (CreateOrderRequest) returns (Order);
}

message CreateOrderRequest {
    string customer = 1;
    double total = 2;
}

message Order {
    int64 id = 1;
    string customer = 2;
    double total = 3;
}
```

**Service implementation:**
```java
import io.grpc.stub.StreamObserver;
import com.example.orders.OrderServiceGrpc;

@ApplicationScoped
public class OrderServiceImpl extends OrderServiceGrpc.OrderServiceImplBase {

    @Override
    public void createOrder(CreateOrderRequest request, StreamObserver<Order> responseObserver) {
        Order order = OrderService.createOrder(request);
        responseObserver.onNext(order);
        responseObserver.onCompleted();
    }
}
```

**Пограничный случай**: `ManagedChannel` нужно создать через producer (Quarkus не провайдит автоматически).

**Follow-up:**
- «Какой protocol у gRPC?» → Binary protocol, faster than JSON.
- «Как создать `ManagedChannel`?» → Через producer.

### 20. Как настроить JMS

Quarkus поддерживает JMS через `quarkus-jms`:

```java
import jakarta.jms.Queue;
import jakarta.jms.Session;
import jakarta.jms.MessageProducer;
import jakarta.jms.QueueConnectionFactory;
import jakarta.inject.Inject;

@ApplicationScoped
public class JmsService {

    @Inject
    QueueConnectionFactory queueConnectionFactory;

    public void sendOrder(String orderId) throws Exception {
        Queue queue = queueConnectionFactory.createQueue("orders-queue");
        try (Session session = queueConnectionFactory.createConnection().createSession(false, Session.AUTO_ACKNOWLEDGE);
             MessageProducer producer = session.createProducer(queue)) {
            producer.send(session.createTextMessage(orderId));
        }
    }
}
```

**Конфигурация:**
```properties
quarkus.jms.username=quarkus
quarkus.jms.password=quarkus
quarkus.jms.connection-factory=java:jee/ConnectionFactory
```

**Пограничный случай**: `Queue` нужно получить через `QueueConnectionFactory`, не через CDI.

**Follow-up:**
- «Как получить `Queue`?» → Через `QueueConnectionFactory`.
- «Какой API у JMS?» → Sync API.

### 21. Как настроить graceful shutdown

Quarkus поддерживает graceful shutdown:

**Конфигурация:**
```properties
# Graceful shutdown настраивается через Kubernetes terminationGracePeriodSeconds
```

**Custom shutdown hook:**
```java
import io.quarkus.runtime.ShutdownContext;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class ShutdownService {

    void onShutdown(@Observes ShutdownContext context) {
        log.info("Shutting down...");
        connectionPool.close();
        kafkaConsumer.commitOffsets();
        log.info("Shutdown complete");
    }
}
```

**Kubernetes interaction:**
- `terminationGracePeriodSeconds` (K8s) — определяет, сколько времени K8s ждёт завершения pod.
- **Readiness probe**: при `READINESS_STATE = DOWN` — K8s убирает pod из Service.
- **Liveness probe**: при сбое — K8s рестартует контейнер.

**Пограничный случай**: если запрос занимает больше, чем `terminationGracePeriodSeconds` — K8s убивает pod.

**Follow-up:**
- «Как настроить graceful shutdown?» → Через Kubernetes `terminationGracePeriodSeconds`.
- «Что произойдёт, если запрос занимает больше, чем timeout?» → K8s убивает pod.

### 22. Как настроить health checks

Quarkus поддерживает health checks:

**Built-in:**
```properties
quarkus.health.enabled=true
```

**Custom:**
```java
import io.quarkus.health.ReadinessHealth;
import io.quarkus.health.LivenessHealth;

@ApplicationScoped
public class DatabaseHealthCheck {

    @ReadinessHealth
    public HealthCheck readiness() {
        try {
            dbConnection.ping();
            return HealthCheck.up();
        } catch (Exception e) {
            return HealthCheck.down(e);
        }
    }

    @LivenessHealth
    public HealthCheck liveness() {
        return HealthCheck.up();
    }
}
```

**External service:**
```java
import io.quarkus.health.ReadinessHealth;

@ApplicationScoped
public class ExternalApiHealthCheck {

    @ReadinessHealth
    public HealthCheck readiness() {
        try {
            long latency = externalClient.ping();
            return HealthCheck.up().withDetail("latencyMs", latency);
        } catch (Exception e) {
            return HealthCheck.down(e).withDetail("reason", e.getMessage());
        }
    }
}
```

**Показатели:**
- **`@ReadinessHealth`**: K8s readiness probe (убирает pod из Service при DOWN).
- **`@LivenessHealth`**: K8s liveness probe (рестартует контейнер при сбое).

**Follow-up:**
- «Что означает `@ReadinessHealth`?» → K8s readiness probe.
- «Что означает `@LivenessHealth`?» → K8s liveness probe.

### 23. Как настроить metrics

Quarkus поддерживает metrics через Micrometer:

**Custom metrics:**
```java
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.Timer;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderMetrics {

    @Inject
    MeterRegistry registry;

    private final Counter orderCreatedCounter;
    private final Timer orderLatencyTimer;

    public OrderMetrics(MeterRegistry registry) {
        this.registry = registry;
        this.orderCreatedCounter = registry.counter("order.created");
        this.orderLatencyTimer = registry.timer("order.latency");
    }

    public void incrementOrderCreated() {
        orderCreatedCounter.increment();
    }

    public void recordOrderLatency(Duration duration) {
        orderLatencyTimer.record(duration);
    }
}
```

**Prometheus endpoint:**
```properties
quarkus.micrometer.enabled=true
# Endpoint: /q/metrics
```

**Follow-up:**
- «Какой endpoint для Prometheus?» → `/q/metrics`.
- «Как создать counter?» → `registry.counter("name")`.

### 24. Как настроить OpenTelemetry

Quarkus поддерживает OpenTelemetry:

**Конфигурация:**
```properties
quarkus.opentelemetry.enabled=true
quarkus.opentelemetry.tracer.exporter=otlp
quarkus.opentelemetry.metrics.exporter=otlp
quarkus.opentelemetry.logs.exporter=otlp
quarkus.opentelemetry.otel.exporter.otlp.endpoint=http://localhost:4317
```

**Custom spans:**
```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import jakarta.inject.Inject;

@ApplicationScoped
public class TracedService {

    @Inject
    Tracer tracer;

    public void createOrder(OrderRequest req) {
        Span span = tracer.spanBuilder("order.create").startSpan();
        try (Scope scope = span.makeCurrent()) {
            span.setAttribute("order.id", req.id());
        } catch (Exception e) {
            span.recordException(e);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

**Показатели:**
- **OpenTelemetry**: tracing, metrics, logging.
- **OTLP endpoint**: `http://localhost:4317` (default).

**Follow-up:**
- «Какой OTLP endpoint?» → `http://localhost:4317`.
- «Как создать span?» → `tracer.spanBuilder("name").startSpan()`.

### 25. Как настроить virtual threads

Quarkus поддерживает virtual threads (JEP 444, Java 21):

**Конфигурация:**
```properties
quarkus.threads.virtual.enabled=true
```

**Эффект:**
- Quarkus создаёт virtual thread per request.
- **Database connections**: не меняются (bottleneck — не threads).

**Ограничения:**
- **`synchronized`**: pinning (carrier thread не освобождается).
- **`ThreadLocal`**: работает, но создаётся на каждый поток (миллионы).
- **JNI**: pinning.

**Пограничный случай**: `ThreadLocal` — memory overhead (миллионы потоков).

**Follow-up:**
- «Что такое pinning?» → `synchronized`, JNI блокируют carrier thread.
- «Какой memory overhead у `ThreadLocal`?» → Миллионы потоков.

### 26. Как настроить testing

Quarkus поддерживает testing через `quarkus-junit5`:

**Unit test:**
```java
import org.junit.jupiter.api.Test;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
public class OrderServiceTest {

    @Inject
    OrderService orderService;

    @Test
    public void testCreateOrder() {
        Order order = orderService.createOrder(new OrderRequest("John", 100.0));
        assertThat(order.id()).isNotNull();
    }
}
```

**Mockito:**
```java
import org.junit.jupiter.api.Test;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.junit.mockito.InjectMock;
import jakarta.inject.Inject;
import static org.mockito.Mockito.when;
import static org.mockito.ArgumentMatchers.any;

@QuarkusTest
public class OrderServiceMockTest {

    @InjectMock
    OrderRepository orderRepo;

    @Inject
    OrderService orderService;

    @Test
    public void testCreateOrderWithMock() {
        when(orderRepo.save(any())).thenReturn(new Order(1L, "John", 100.0));
        Order order = orderService.createOrder(new OrderRequest("John", 100.0));
        assertThat(order.id()).isEqualTo(1L);
    }
}
```

**Показатели:**
- **`@QuarkusTest`**: запускает приложение (slow, но realistic).
- **`@QuarkusUnitTest`**: не запускает приложение (fast, unit-level).
- **`@InjectMock`**: Mockito mock, заменяет CDI bean.

**Follow-up:**
- «Что делает `@QuarkusTest`?» → Запускает приложение.
- «Что делает `@InjectMock`?» → Mockito mock, заменяет CDI bean.

### 27. Как настроить REST client

Quarkus поддерживает REST client:

**REST Client (JAX-RS):**
```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.RestClientInterface;

@Path("/api/orders")
@Produces(MediaType.APPLICATION_JSON)
@RestClientInterface
public interface OrderClient {

    @GET
    @Path("/{id}")
    Order getOrder(Long id);

    @POST
    Order create(OrderRequest req);
}
```

**Конфигурация:**
```properties
mp.rest.client.endpoints.orderClient.url=http://localhost:8081
```

**REST Reactive Client:**
```java
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.RestClientInterface;

@Path("/api/orders")
@Produces(MediaType.APPLICATION_JSON)
@RestClientInterface
public interface ReactiveOrderClient {

    @GET
    @Path("/{id}")
    Uni<Order> getOrder(Long id);
}
```

**Показатели:**
- **REST Client (JAX-RS)**: sync API.
- **REST Reactive Client**: non-blocking API (Mutiny `Uni`/`Multi`).

**Follow-up:**
- «Какой API у REST Client?» → Sync API.
- «Какой API у REST Reactive Client?» → Non-blocking API.

### 28. Как настроить reactive programming

Quarkus поддерживает reactive programming через Mutiny:

**Uni (0 или 1 элемент):**
```java
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api/orders")
public class OrderResource {

    @Inject
    OrderService orderService;

    @GET
    @Path("/{id}")
    public Uni<Order> getOrder(Long id) {
        return orderService.findById(id)
            .onItem().ifAbsent().fail(new NotFoundException());
    }
}
```

**Multi (0 или больше элементов):**
```java
import io.smallrye.mutiny.Multi;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api/orders")
public class OrderResource {

    @Inject
    OrderService orderService;

    @GET
    public Multi<Order> getAllOrders() {
        return orderService.findAll();
    }
}
```

**Combining:**
```java
import io.smallrye.mutiny.Uni;

public Uni<Order> createOrder(OrderRequest req) {
    return orderService.validate(req)
        .chain(() -> orderService.create(req))
        .chain(order -> orderService.audit(order))
        .onFailure().recoverWithItem(ex -> fallbackOrder);
}
```

**Пограничный случай**: `Uni`/`Multi` — lazy evaluation (выполняется при subscription).

**Follow-up:**
- «Что такое Uni?» → 0 или 1 элемент.
- «Что такое Multi?» → 0 или больше элементов.

### 29. Как настроить reactive messaging

Quarkus поддерживает reactive messaging:

**Emitter (producer):**
```java
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderProducer {

    @Inject
    @Channel("orders-out")
    Emitter<String> ordersOut;

    public void sendOrder(String orderId) {
        ordersOut.send(orderId);
    }
}
```

**Consumer (incoming):**
```java
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
public class OrderConsumer {

    @Incoming("orders-in")
    public void receiveOrder(String orderId) {
        log.info("Received order: {}", orderId);
    }
}
```

**Конфигурация:**
```properties
mp.messaging.outgoing.orders-out.connector=smallrye-kafka
mp.messaging.outgoing.orders-out.topic=orders

mp.messaging.incoming.orders-in.connector=smallrye-kafka
mp.messaging.incoming.orders-in.topic=orders
mp.messaging.incoming.orders-in.group.id=order-group
```

**Пограничный случай**: `@Outgoing`/`@Incoming` должны быть на `@ApplicationScoped` бинах.

**Follow-up:**
- «Что такое Emitter?» → Producer (отправляет сообщения).
- «Что такое `@Incoming`?» → Consumer (получает сообщения).

### 30. Как настроить AOP

Quarkus поддерживает AOP через CDI Interceptors:

**Interception binding:**
```java
import jakarta.interceptor.InterceptionBinding;
import java.lang.annotation.*;

@InterceptionBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD, ElementType.TYPE})
public @interface Auditable {
}
```

**Interceptor:**
```java
import jakarta.interceptor.Interceptor;
import jakarta.interceptor.AroundInvoke;
import jakarta.interceptor.InvocationContext;

@Interceptor
@Auditable
public class AuditInterceptor {

    @AroundInvoke
    public Object audit(InvocationContext ctx) throws Exception {
        log.info("AUDIT: {} called", ctx.getMethod().getName());
        Object result = ctx.proceed();
        log.info("AUDIT: {} returned {}", ctx.getMethod().getName(), result);
        return result;
    }
}
```

**Применение:**
```java
@ApplicationScoped
@Auditable
public class OrderService {

    public Order createOrder(OrderRequest req) {
        return orderRepo.save(new Order(req));
    }
}
```

**Пограничный случай**: self-invocation не работает (прокси).

**Follow-up:**
- «Что такое CDI Interceptors?» → Стандарт JSR, AOT-friendly.
- «Как работает self-invocation?» → Не работает (прокси).

### 31. CDI: @Qualifier, @Produces с @Disposes, @Any

**`@Qualifier`** — уточнение, какой именно бин внедрять:
```java
import jakarta.inject.Inject;
import jakarta.inject.Qualifier;

@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER, ElementType.TYPE})
public @interface Database {
    String value();
}

@ApplicationScoped
@Database("postgres")
public class PostgresDataSource {
    // ...
}

@ApplicationScoped
@Database("mysql")
public class MysqlDataSource {
    // ...
}

@ApplicationScoped
public class OrderService {

    @Inject
    @Database("postgres")
    DataSource dataSource;
}
```

**`@Produces` с `@Disposes`**:
```java
import jakarta.enterprise.inject.Produces;
import jakarta.enterprise.inject.Disposes;

@ApplicationScoped
public class DataSourceProducer {

    @Produces
    @Singleton
    public DataSource produceDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://localhost:5432/mydb")
            .username("postgres")
            .password("postgres")
            .build();
    }

    @Disposes
    public void disposeDataSource(DataSource dataSource) {
        dataSource.close();
    }
}
```

**`@Any`** — инъекция всех бинов определённого типа:
```java
import jakarta.inject.Any;
import jakarta.inject.Inject;

@ApplicationScoped
public class ServiceRegistry {

    @Inject
    @Any
    Map<Annotation, OrderService> allServices;

    public void listServices() {
        allServices.forEach((qualifier, service) -> {
            log.info("Service: {}", service.getClass().getName());
        });
    }
}
```

**Пограничный случай**: `@Any` возвращает `Map<Annotation, T>`, а не `List<T>`.

**Follow-up:**
- «Что возвращает `@Any`?» → `Map<Annotation, T>`.
- «Как использовать `@Qualifier`?» → `@Inject @Database("postgres") DataSource dataSource`.

### 32. CDI events: @Priority, async pool, transaction phases

**`@Priority`** — порядок выполнения listeners:
```java
import jakarta.annotation.Priority;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class HighPriorityListener {

    @Priority(100)
    public void onOrderCreated(@Observes OrderCreatedEvent event) {
        log.info("HIGH PRIORITY: {}", event.orderId());
    }
}

@ApplicationScoped
public class LowPriorityListener {

    @Priority(500)
    public void onOrderCreated(@Observes OrderCreatedEvent event) {
        log.info("LOW PRIORITY: {}", event.orderId());
    }
}
```

**Async pool configuration:**
```properties
quarkus.cdi.async-pool-size=20
quarkus.cdi.async-pool-timeout=30s
```

**Transaction phases:**
```java
import jakarta.transaction.TransactionPhase;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
public class TransactionPhasesListener {

    public void beforeTx(@Observes(during = TransactionPhase.BEFORE_ACTIVE) OrderCreatedEvent event) {
        log.info("Before TX: {}", event.orderId());
    }

    public void afterCommit(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderCreatedEvent event) {
        log.info("After commit: {}", event.orderId());
        paymentService.charge(event.total());
    }

    public void afterRollback(@Observes(during = TransactionPhase.AFTER_FAILURE) OrderCreatedEvent event) {
        log.info("After rollback: {}", event.orderId());
    }
}
```

**Пограничный случай**: `@ObservesAsync` + `@Priority` — работает, но порядок не гарантируется (async pool).

**Follow-up:**
- «Как настроить async pool?» → `quarkus.cdi.async-pool-size=20`.
- «Какие transaction phases?» → `BEFORE_ACTIVE`, `AFTER_SUCCESS`, `AFTER_FAILURE`.

### 33. Как настроить caching

Quarkus поддерживает caching через `quarkus-cache`:

**Конфигурация:**
```properties
quarkus.cache.caches.my-cache.expiry-interval=3600
quarkus.cache.caches.my-cache.maximum-size=1000
```

**Использование:**
```java
import org.eclipse.microprofile.cache.Cached;
import org.eclipse.microprofile.cache.CacheType;

@ApplicationScoped
public class ProductService {

    @Cached(name = "my-cache", cacheType = CacheType.LOCAL)
    public Product getProduct(Long id) {
        return productRepo.findById(id);
    }
}
```

**Показатели:**
- **`@Cached`**: кэширование метода.
- **Cache types**: `LOCAL` (in-memory), `DIST` (distributed).

**Follow-up:**
- «Какие cache types?» → `LOCAL` (in-memory), `DIST` (distributed).
- «Как настроить expiry?» → `quarkus.cache.caches.my-cache.expiry-interval=3600`.

### 34. Как настроить validation

Quarkus поддерживает validation через Bean Validation:

**`@Valid` на параметрах:**
```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.Positive;

@Path("/api/orders")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public class OrderResource {

    @POST
    public Order create(@Valid OrderRequest req) {
        return orderService.create(req);
    }
}

public record OrderRequest(
    @NotEmpty String customer,
    @Positive double total
) {}
```

**Validation exception handler:**
```java
import jakarta.validation.ConstraintViolationException;
import jakarta.ws.rs.core.Response;
import jakarta.ws.rs.ext.ExceptionMapper;
import jakarta.ws.rs.ext.Provider;
import jakarta.validation.ConstraintViolation;

@Provider
public class ValidationExceptionMapper implements ExceptionMapper<ConstraintViolationException> {

    @Override
    public Response toResponse(ConstraintViolationException ex) {
        Map<String, String> errors = new HashMap<>();
        for (ConstraintViolation<?> violation : ex.getConstraintViolations()) {
            errors.put(violation.getPropertyPath().toString(), violation.getMessage());
        }
        return Response.status(400).entity(errors).build();
    }
}
```

**Пограничный случай**: в record аннотации на полях не переносятся на конструктор (нужен `@Valid` на параметре метода).

**Follow-up:**
- «Как валидировать record?» → `@Valid` на параметре метода.
- «Как обработать `ConstraintViolationException`?» → `ExceptionMapper`.

### 35. Как настроить logging

Quarkus поддерживает logging через SmallRye Logging:

**Конфигурация:**
```properties
quarkus.log.level=INFO
quarkus.log.category."com.example.service".level=DEBUG
quarkus.log.file.enable=true
quarkus.log.file.path=logs
quarkus.log.file.filename=app.log
```

**JSON logging:**
```properties
quarkus.log.json.enable=true
```

**MDC:**
```java
import org.slf4j.MDC;

@ApplicationScoped
public class OrderService {

    public Order createOrder(OrderRequest req) {
        MDC.put("orderId", req.id());
        try {
            log.info("Creating order: {}", req.id());
        } finally {
            MDC.remove("orderId");
        }
        return order;
    }
}
```

**Показатели:**
- **SmallRye Logging**: аналог SLF4J/Logback.
- **JSON logging**: для log aggregation (ELK, Datadog).
- **MDC**: для correlation ID.

**Follow-up:**
- «Как включить JSON logging?» → `quarkus.log.json.enable=true`.
- «Как использовать MDC?» → `MDC.put("orderId", req.id())`.

### 36. Property sources и их порядок

Quarkus использует MicroProfile Config с несколькими property sources:

**Порядок priority (от высшего к низшему):**
1. **System properties** (`-Dkey=value`)
2. **Environment variables** (`KEY=value`)
3. **application.properties** (в `src/main/resources`)
4. **application.properties** (в `src/test/resources`)
5. **Hardcoded defaults** (в коде)

**Пример:**
```properties
# application.properties
app.timeout=60

# Запуск:
java -Dapp.timeout=30 -jar app.jar
# Результат: app.timeout=30
```

**Relaxed binding:**
```
app.maxConnections=100
app.max-connections=100
app.max_connections=100
APP_MAX_CONNECTIONS=100
# Все 4 варианта равнозначны
```

**Пограничный случай**: если property отсутствует и нет `defaultValue` — `IllegalArgumentException` при старте.

**Follow-up:**
- «Какой порядок property sources?» → System properties > env vars > application.properties > defaults.
- «Что такое relaxed binding?» → `maxConnections` = `max-connections` = `max_connections` = `MAX_CONNECTIONS`.

---

## Common Pitfalls (частые ошибки)

| # | Ошибка | Симптомы | Решение |
|---|--------|----------|---------|
| 1 | **Self-invocation** в `@Transactional` / `@Cached` | Аннотация игнорируется | Разделить на разные бины, или self-injection |
| 2 | **Circular dependency** | `UnsatisfiedResolutionException` | Рефакторинг, `@Lazy` |
| 3 | **`@Transactional` на `private` / `final`** | Аннотация игнорируется | Сделать метод `public`, убрать `final` |
| 4 | **Checked exception без `rollbackFor`** | TX коммитится вместо rollback | `rollbackFor = MyException.class` |
| 5 | **`@ConfigProperty` без дефолта + property отсутствует** | `IllegalArgumentException` при старте | `@ConfigProperty(name = "key", defaultValue = "value")` |
| 6 | **Prototype бин в singleton** | Одна ссылка на весь lifecycle | `@Dependent` scope |
| 7 | **`@Inject` без producer** | `UnsatisfiedResolutionException` | Создать producer или зарегистрировать бин |
| 8 | **Native image + рефлексия** | `ClassNotFoundException` в native mode | Reachability metadata |
| 9 | **Dev mode + изменение CDI scope** | Hot-reload не работает | Полный перезапуск приложения |
| 10 | **`@RequestScoped` без HTTP-запроса** | `ContextNotActiveException` | Использовать `@ApplicationScoped` или `@Dependent` |

---

## Quarkus vs Spring Boot: миграция

| # | Концепция | Spring Boot | Quarkus |
|---|----------|-------------|---------|
| 1 | **DI framework** | Spring DI | CDI (JSR 299/365) |
| 2 | **Starter** | Spring Boot starter | Quarkus extension |
| 3 | **Configuration** | `@Value` / `@ConfigurationProperties` | `@ConfigProperty` / `@ConfigMapping` |
| 4 | **Transactions** | `@Transactional` (Spring) | `@Transactional` (MicroProfile) |
| 5 | **Events** | Spring Events | CDI events |
| 6 | **Security** | Spring Security | MicroProfile Security / Elytron |
| 7 | **Observability** | Spring Boot Actuator | Micrometer / OpenTelemetry |
| 8 | **AOP** | Spring AOP (proxy) | CDI Interceptors |
| 9 | **Native Image** | Spring AOT (опционально) | GraalVM Native Image (first-class) |
| 10 | **Dev mode** | `spring-boot:devtools` | `mvn quarkus:dev` (hot reload) |
| 11 | **Java minimum** | Java 17 (LTS) | Java 17 (LTS) |
| 12 | **Core** | Spring MVC / WebFlux | Vert.x (non-blocking) |
