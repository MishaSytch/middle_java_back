# Встроенные web-серверы в Java: Tomcat, Jetty, Undertow, Netty

Разбор встроенных серверов на уровне middle+: модели потоков, внутренние механизмы (NIO, worker threads), переключение в Spring Boot, настройка пулов, TLS/проксирование, graceful shutdown и выбор сервера под сценарий.

---

### 1. Что такое встроенный (embedded) сервер и зачем он нужен

**Embedded-сервер** — web-сервер, который запускается внутри процесса JVM как библиотека, а не как отдельный процесс или WAR-деплой. Spring Boot включает сервер в сам JVM-процесс: `spring-boot-starter-web` подтягивает `tomcat-embed-core`, и контейнер стартует вместе с приложением.

**Ключевые отличия от классического деплоя:**

| Признак | Embedded (Spring Boot) | Классический (WAR на внешний Tomcat) |
|---------|------------------------|--------------------------------------|
| Процесс | Сервер внутри JVM приложения | Приложение внутри сервера (WAR) |
| Деплой | `java -jar app.jar` | `tomcat/bin/startup.sh` + WAR в `webapps/` |
| Конфигурация | `application.yml` + Java config | `context.xml`, `server.xml` |
| Жизненный цикл | Приложение управляет сервером (start/stop) | Сервер управляет приложением (lifecycle callbacks) |
| Версии | Версия сервера = версия в `pom.xml` | Версия сервера = установленная в машине |
| K8s / Docker | 1 процесс, 1 порт | Требует внешний контейнер сервера |

**Почему embedded — стандарт для микросервисов:**
- Один контейнер = один сервис (принцип 12-factor). Нет «сервер как отдельный слой».
- Контроль версий: библиотека закреплена в зависимостях, не зависит от окружения.
- Грациозное управление: приложение само запускает и останавливает сервер (important для graceful shutdown в K8s).
- Нет конфликта контекстов: Spring создаёт `ServletContext` сам и управляет его жизненным циклом.

```java
// Spring Boot 3.2+: встроенный Tomcat — зависимость, не внешний процесс
// spring-boot-starter-web → tomcat-embed-core + tomcat-embed-el
// Никакого WAR: приложение — исполняемый JAR со встроенным main()
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        // SpringApplication.run() → создаёт ServletContext →
        //   → находит на classpath Tomcat (EmbeddedTomcat) →
        //   → запускает accept-loop на серверном порту (default 8080)
        SpringApplication.run(App.class, args);
    }
}
```

**Follow-up (что спросит интервьюер):**
- «Можно ли задеплоить Spring Boot как WAR на внешний Tomcat?» → Можно, но теряется контроль над версией сервера и graceful shutdown. Для mикросервисов — anti-pattern.
- «Что происходит при `SpringApplication.run()`?» → `ApplicationContext` → `WebServerFactory` (находит embedded-сервер на classpath) → `WebServer.start()` → Tomcat создаёт `Connector` на порту.
- «Почему embedded-сервер лучше для Docker?» → Один процесс, один порт, `ENTRYPOINT` запускает JAR — нет внешнего контейнера Tomcat.

---

### 2. Какие серверы поддерживает Spring Boot и как выбрать

Spring Boot поддерживает **четыре** встроенных сервера. Выбор определяется классами на classpath (автоконфигурация).

| Сервер | Classpath-класс | Модель потоков | Типовой сценарий |
|--------|-----------------|----------------|------------------|
| **Tomcat** (default) | `org.apache.catalina.startup.Tomcat` | Thread-per-request + NIO | Универсальный, большинство REST-приложений |
| **Jetty** | `org.eclipse.jetty.server.Server` | Thread-per-request + NIO / Http2 | Long-lived соединения, WebSocket |
| **Undertow** | `io.undertow.Undertow` | NIO-first, thread-per-task | Высокая плотность, Quarkus (Quarkus = Undertow) |
| **Reactor Netty** | `reactor.netty.http.server.HttpServer` | Event-loop (non-blocking) | WebFlux, reactive, high-concurrency |

**Как Spring Boot выбирает сервер:**

```java
// WebServerFactoryCustomizerBeanPostProcessor + WebApplicationType.deduceFromClasspath()
// 1. Есть RouterFunction + Reactor? → REACTIVE → Reactor Netty
// 2. Есть DispatcherServlet + ServletContext? → SERVLET → Tomcat / Jetty / Undertow
// 3. Нет web-классов? → NONE → CLI / batch
//
// Для SERVLET-типа порядок приоритета (Spring Boot 3):
//   Tomcat (default, если есть на classpath)
//   → Jetty (если есть org.eclipse.jetty.server.Server)
//   → Undertow (если есть io.undertow.Undertow)
```

**Практический выбор:**

| Сценарий | Рекомендация | Почему |
|----------|-------------|--------|
| Обычный REST (Spring MVC) | **Tomcat** (default) | Максимальная совместимость, стабильность, огромное комьюнити |
| High-throughput, много соединений | **Undertow** | NIO-first: меньше thread overhead, выше плотность |
| WebSocket / SSE / long-lived | **Jetty** | Лучшая поддержка HTTP/2 push и WebSocket |
| Reactive (WebFlux) | **Reactor Netty** | Non-blocking event-loop, thread-per-connection не нужен |
| Quarkus | **Undertow** (Vert.x для non-blocking) | Quarkus = Undertow по умолчанию |

```java
// Переключение: исключите Tomcat, добавьте Jetty
// pom.xml:
// <exclusion> org.apache.tomcat.embed:tomcat-embed-core </exclusion>
// <dependency> org.springframework.boot:spring-boot-starter-jetty </dependency>
// → Автоконфигурация найдёт Jetty и создаст JettyServletWebServerFactory
```

**Follow-up (что спросит интервьюер):**
- «Почему Tomcat — default?» → Исторически самый популярный, максимальная совместимость с Servlet API, стабильность.
- «Можно ли использовать два сервера одновременно?» → Нет, один `WebServer` на приложение. Но можно настроить `WebServerFactory` для кастомного сервера.
- «Какой сервер использует Quarkus?» → Undertow (blocking) + Vert.x (non-blocking). Quarkus выбирает режим на основе аннотаций.

---

### 3. Tomcat: архитектура и модель потоков

**Tomcat** — reference implementation Servlet API. В Spring Boot используется как `tomcat-embed-core` (embedded-версия). Архитектура построена вокруг трёх уровней:

**Уровень 1 — Connector (сетевой слой):**
- Принимает TCP-соединения на порту (default 8080).
- Режимы: **BIO** (Thread-per-Connection, legacy), **NIO** (default, Java NIO), **NIO2** (Java 7+ AIO).
- В NIO-режиме: `Acceptor` принимает соединения, `Poller` отслеживает готовность данных через `Selector`.

**Уровень 2 — Processor (разбор HTTP):**
- Читаит raw bytes, парсит HTTP request (headers, body).
- Создаёт `ServletRequest` / `ServletResponse`.
- Передаёт в `Container`.

**Уровень 3 — Container (обработка запроса):**
- `StandardEngine` → `StandardHost` → `StandardContext` → `StandardWrapper`.
- `StandardWrapper` вызывает `Servlet.service()` (DispatcherServlet).
- **Worker Thread** из пула (`server.tomcat.threads.max`, default 200) обрабатывает запрос.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    C["Клиент (TCP)"] --> AC["Acceptor (1 thread)"]
    AC --> P["Poller (NIO Selector)"]
    P --> W["Worker Thread Pool<br/>(max=200, min-spare=10)"]
    W --> D["DispatcherServlet"]
    D --> H["Controller / Handler"]
    H --> W
    W --> R["HTTP Response → клиент"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class C,AC n0
    class P n1
    class W,D,H n2
    class R n1
```

**Ключевые параметры (application.yml):**

```yaml
server:
  tomcat:
    threads:
      max: 200            # максимум worker threads (по умолчанию 200)
      min-spare: 10       # минимум постоянно живых worker threads (default 10)
    max-connections: 8192 # максимум одновременных соединений (NIO: 8192, BIO: 10000)
    accept-count: 100     # размер backlog очереди, когда все max-connections заняты
    connection-timeout: 20000  # таймаут чтения HTTP-запроса (мс, default 20s)
    keep-alive-timeout: 60000  # таймаут keep-alive соединения (мс, default 60s)
    max-keep-alive-requests: 200 # max запросов на keep-alive соединение (default 200)
```

**Что происходит при исчерпании пула:**
1. Все 200 worker threads заняты.
2. Новые запросы ждут в **accept-count** очереди (default 100).
3. Если accept-count исчерпан → `Connection refused` (клиент получает ошибку).
4. **Решение:** увеличить `max` (но не безгранично — каждый thread = ~1MB stack), или сделать обработчики non-blocking (WebFlux / virtual threads).

```java
// Customizer для тонкой настройки (Spring Boot 3):
@Bean
TomcatConnectorCustomizer tomcatCustomizer() {
    return connector -> {
        connector.setProperty("maxHttpHeaderSize", "32768"); // 32KB headers
        connector.setProperty("relaxedQueryChars", "[]{}|\\^[]"); // special chars в query
    };
}
```

**Follow-up (что спросит интервьюер):**
- «Что такое accept-count и когда он исчерпывается?» → Очередь TCP-соединений, когда `max-connections` занят. Исчерпывается при sudden traffic spike → 503 / connection refused.
- «Чем NIO отличается от BIO в Tomcat?» → BIO: 1 thread на соединение (затратное). NIO: `Selector` отслеживает множество соединений одним thread, worker threads вызываются только при готовых данных.
- «Почему не увеличивать threads до 1000?» → Каждый thread ~1MB stack memory, context-switch overhead. Лучше non-blocking или virtual threads.

---

### 4. Jetty: архитектура и особенности

**Jetty** — альтернативный Servlet-контейнер. Основные отличия от Tomcat:

| Аспект | Tomcat | Jetty |
|--------|--------|-------|
| Модель | Thread-per-request (NIO Poller) | Thread-per-request (NIO) / event-driven (Jetty 12) |
| HTTP/2 | Поддержка (ALPN) | Поддержка + HTTP/2 push (deprecated) |
| WebSocket | JSR-356 | Собственная реализация + JSR-356 |
| Memory footprint | Выше | Ниже (меньше overhead) |
| Long-lived conn | Хорошо | Лучше (оптимизировано) |
| Quarkus | Нет | Нет (Quarkus = Undertow) |

**Архитектура Jetty 12 (Spring Boot 3.2+):**
- **Event-driven core**: Jetty 12 перешёл на полностью non-blocking архитектуру.
- **Event Executor**: pool потоков для non-blocking операций.
- **Request**: обрабатывается event-driven, без выделенного thread на запрос (в non-blocking режиме).
- **Sloppy mode**: в Servlet-режиме — Thread-per-request (совместимость с Servlet API).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    C["Клиент (TCP)"] --> S["Selector (NIO)"]
    S --> E["Event Executor Pool"]
    E --> R["Request (event-driven)"]
    R --> D["DispatcherServlet"]
    D --> H["Controller"]
    H --> R
    R --> RESP["Response → клиент"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class C,S n0
    class E,R,D,H n2
    class RESP n1
```

**Ключевые параметры:**

```yaml
server:
  jetty:
    threads:
      max: 200            # максимум worker threads
      min: 8              # минимум worker threads (default 8)
      idle-timeout: 60    # таймаут простаивающего thread (сек)
    connection-idle-timeout: 30000  # таймаут idle соединения (мс)
    max-http-header-size: 8192      # max размер headers (байты)
    acceptors: 2          # количество Acceptor threads (default 1)
    selectors: 2          # количество Selector threads (default = CPU cores)
```

**Когда выбрать Jetty:**
- **Long-lived соединения** (WebSocket, SSE): Jetty оптимизирован для поддержания множества активных соединений без утечки памяти.
- **Низкий memory footprint**: Jetty использует меньше памяти на соединение.
- **HTTP/2 с push**: Jetty исторически лучше поддерживает HTTP/2 server push (хотя push deprecated в HTTP/2 spec).

```java
// Переключение на Jetty в Spring Boot:
// 1. Исключить Tomcat:
//    <exclusion>org.apache.tomcat.embed:tomcat-embed-core</exclusion>
// 2. Добавить Jetty starter:
//    <dependency>
//        <groupId>org.springframework.boot</groupId>
//        <artifactId>spring-boot-starter-jetty</artifactId>
//    </dependency>
// → Spring Boot создаёт JettyServletWebServerFactory вместо TomcatServletWebServerFactory
```

**Follow-up (что спросит интервьюер):**
- «Чем Jetty 12 отличается от Jetty 11?» → Jetty 12 — полностью event-driven, без Thread-per-request в non-blocking режиме. Jetty 11 — Thread-per-request.
- «Почему Jetty лучше для WebSocket?» → Оптимизированная обработка long-lived соединений, меньший memory overhead, собственная WebSocket-реализация.
- «Что такое acceptors и selectors в Jetty?» → Acceptors — потоки, принимающие TCP-соединения. Selectors — потоки, отслеживающие готовность данных через NIO Selector.

---

### 5. Undertow: архитектура и преимущества

**Undertow** — NIO-first web-сервер от JBoss (Red Hat). Используется в Quarkus и WildFly. Основные преимущества:

| Аспект | Описание |
|--------|----------|
| **NIO-first** | По умолчанию non-blocking, без fallback на thread-per-request |
| **Плотность** | Обслуживает больше соединений на один thread (меньше overhead) |
| **Quarkus** | Quarkus = Undertow (blocking) + Vert.x (non-blocking) |
| **HTTP/2** | Нативная поддержка HTTP/2 (ALPN) |
| **Memory** | Меньший memory footprint при высокой нагрузке |

**Архитектура Undertow:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    C["Клиент (TCP)"] --> XNIO["XNIO (NIO engine)"]
    XNIO --> SEL["Selector (per CPU core)"]
    SEL --> IO["IO thread (non-blocking)"]
    IO --> TASK["Task → Worker Thread"]
    TASK --> D["DispatcherServlet"]
    D --> H["Controller"]
    H --> TASK
    TASK --> RESP["Response → клиент"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class C,XNIO,SEL n0
    class IO,TASK,D,H n2
    class RESP n1
```

**Ключевые отличия от Tomcat:**

1. **XNIO** — собственный NIO-движок (не зависит от Java NIO API напрямую).
2. **Selector per CPU core** — балансировка нагрузки между ядрами.
3. **Task-based processing** — запрос обрабатывается как задача, не привязан к thread.
4. **Конфигурация** — меньше параметров, но тоньше настройка через Java API.

**Ключевые параметры:**

```yaml
server:
  undertow:
    threads:
      io: 4              # количество IO threads (default = CPU cores)
      worker: 256        # количество worker threads (default = 8 × CPU cores)
    buffer-size: 1024    # размер буфера (байты, default 1024)
    direct-buffers: true # использовать direct memory (по умолчанию true)
    max-connections: 8192 # max соединений
    idle-timeout: 60     # таймаут idle соединения (сек)
```

**Когда выбрать Undertow:**
- **Высокая плотность соединений**: больше запросов на один thread.
- **Quarkus**: Undertow — native server для Quarkus.
- **High-throughput REST**: меньше overhead на запрос.
- **Java 21 virtual threads**: Undertow отлично работает с virtual threads (non-blocking + virtual = максимум масштабируемости).

```java
// Переключение на Undertow в Spring Boot:
// 1. Исключить Tomcat:
//    <exclusion>org.apache.tomcat.embed:tomcat-embed-core</exclusion>
// 2. Добавить Undertow starter:
//    <dependency>
//        <groupId>org.springframework.boot</groupId>
//        <artifactId>spring-boot-starter-undertow</artifactId>
//    </dependency>
// → Spring Boot создаёт UndertowServletWebServerFactory
```

**Follow-up (что спросит интервьюер):**
- «Почему Undertow NIO-first, а Tomcat — Thread-per-request?» → Undertow спроектирован для non-blocking: IO threads не блокируются, worker threads вызваны только для CPU-bound задач.
- «Что такое XNIO?» → Слой абстракции NIO от JBoss: управляет Selector, соединениями, буферами. Не зависит от Java NIO API.
- «Как Undertow работает с virtual threads?» → Virtual threads могут использоваться как worker threads: non-blocking IO + virtual threads = минимум контекст-переключений.

---

### 6. Сравнение серверов: таблица для middle+

| Критерий | Tomcat | Jetty | Undertow | Reactor Netty |
|----------|--------|-------|----------|---------------|
| **Модель** | Thread-per-request (NIO) | Thread-per-request / event-driven | NIO-first, task-based | Event-loop (non-blocking) |
| **Default в Spring Boot** | ✅ | ❌ | ❌ | ✅ (WebFlux) |
| **Servlet API** | ✅ | ✅ | ✅ | ❌ |
| **HTTP/2** | ✅ (ALPN) | ✅ + push | ✅ (ALPN) | ✅ |
| **WebSocket** | ✅ JSR-356 | ✅ JSR-356 + own | ✅ | ✅ |
| **Memory (idle)** | Средний | Ниже | Ниже | Минимум |
| **Memory (high load)** | Растёт (threads) | Стабильно | Стабильно | Стабильно |
| **Throughput (CPU-bound)** | Высокий | Высокий | Выше | — (non-blocking) |
| **Throughput (I/O-bound)** | Средний | Выше | Выше | Максимум |
| **Long-lived conn** | Хорошо | Лучше | Хорошо | Лучше всего |
| **Virtual threads** | ✅ (3.2+) | ✅ (3.2+) | ✅ | ✅ |
| **Quarkus** | ❌ | ❌ | ✅ | ✅ (Vert.x) |
| **Сложность настройки** | Низкая | Средняя | Средняя | Высокая |
| **Мaturity / stability** | Максимальная | Высокая | Высокая | Высокая |

**Практические рекомендации:**

```text
┌─────────────────────────────────────────────────────────────────┐
│  Сценарий                     →  Рекомендация                   │
├─────────────────────────────────────────────────────────────────┤
│  Обычный REST (Spring MVC)    →  Tomcat (default, не меняйте)   │
│  Высокая плотность, I/O-bound →  Undertow                       │
│  WebSocket / SSE long-lived   →  Jetty                          │
│  Reactive (WebFlux)           →  Reactor Netty (обязательно)    │
│  Quarkus                      →  Undertow (default)             │
│  Java 21 + virtual threads    →  Tomcat / Undertow + VT         │
└─────────────────────────────────────────────────────────────────┘
```

**Важно:** для большинства Spring MVC приложений **Tomcat — лучший default**. Переключение на Jetty/Undertow оправдано только при конкретных сценариях (high-density, WebSocket, Quarkus). Не меняйте сервер «просто потому что можно» — это усложняет поддержку без явной выгоды.

```java
// Проверка, какой сервер используется (через Actuator):
// GET /actuator/info → "server": "tomcat" / "jetty" / "undertow"
// Или через логи при старте:
//   "Tomcat started on port 8080"
//   "Jetty started on port 8080"
//   "Undertow started on port 8080"
//   "Netty started on port 8080"
```

**Follow-up (что спросит интервьюер):**
- «Почему не менять Tomcat на Undertow автоматически?» → Tomcat — default с максимальной совместимостью. Переключение — только при конкретной потребности (throughput, WebSocket, Quarkus).
- «Какой сервер для high-concurrency I/O-bound?» → Reactor Netty (non-blocking) или Undertow (NIO-first). Tomcat с virtual threads — компромисс.
- «Можно ли комбинировать сервера?» → Нет, один `WebServer` на приложение. Но можно настроить кастомный `WebServerFactory`.

---

### 7. NIO vs BIO: как работает не-блокирующий I/O

**BIO (Blocking I/O)** — каждый поток блокируется на чтении/записи. Пока поток ждёт данные, он бесполезен.

**NIO (Non-Blocking I/O)** — поток проверяет готовность данных без блокировки. Если данные не готовы — поток переключается на другую задачу.

**Как работает NIO в серверах:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    subgraph BIO ["BIO (Thread-per-Connection)"]
        direction TB
        T1["Thread 1: connect → read (BLOCK)"]
        T2["Thread 2: connect → read (BLOCK)"]
        T3["Thread 3: connect → read (BLOCK)"]
    end
    subgraph NIO ["NIO (Selector + Worker)"]
        direction TB
        SEL["Selector: monitors 1000 channels"]
        SEL --> READY["Ready channels: read/write"]
        READY --> W1["Worker 1: process request"]
        READY --> W2["Worker 2: process request"]
    end
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class T1,T2,T3 n2
    class SEL n0
    class READY,W1,W2 n1
```

**Java NIO API (используется внутри серверов):**

```java
// Упрощённая модель того, что делает Tomcat/Jetty/Undertow внутри:
// 1. ServerSocketChannel — принимает TCP-соединения (non-blocking)
// 2. Selector — отслеживает множество каналов одним потоком
// 3. Когда данные готовы → worker thread обрабатывает запрос

// Java NIO: Selector не блокируется, пока нет ready-каналов
Selector selector = Selector.open();
ServerSocketChannel serverChannel = ServerSocketChannel.open();
serverChannel.configureBlocking(false);
serverChannel.bind(new InetSocketAddress(8080));
serverChannel.register(selector, SelectionKey.OP_ACCEPT);

while (true) {
    int readyChannels = selector.select(); // блокируется только если нет ready
    if (readyChannels == 0) continue;
    Set<SelectionKey> keys = selector.selectedKeys();
    Iterator<SelectionKey> iter = keys.iterator();
    while (iter.hasNext()) {
        SelectionKey key = iter.next();
        iter.remove();
        if (key.isAcceptable()) {
            // Принять новое соединение
            SocketChannel client = serverChannel.accept();
            client.configureBlocking(false);
            client.register(selector, SelectionKey.OP_READ);
        } else if (key.isReadable()) {
            // Прочитать данные (non-blocking)
            SocketChannel client = (SocketChannel) key.channel();
            ByteBuffer buffer = ByteBuffer.allocate(1024);
            int bytesRead = client.read(buffer); // не блокируется
            // → передать в worker thread для обработки
        }
    }
}
```

**Ключевые отличия NIO от BIO:**

| Аспект | BIO | NIO |
|--------|-----|-----|
| Поток на соединение | 1 thread на 1 соединение | 1 thread на 1000+ соединений |
| Блокировка | Thread блокируется на read/write | Thread не блокируется (poll/select) |
| Масштабирование | Ограничено OS threads (~10000) | Ограничено memory + CPU (100000+) |
| Overhead | Высокий (context switch) | Низкий (select + worker) |
| Сложность | Простая (synchronous) | Сложная (event-driven) |

**Виртуальные потоки + NIO:**
- Java 21 virtual threads + NIO = **thread-per-request с non-blocking I/O**.
- Virtual thread блокируется на I/O → unmounts с carrier → carrier освобождается.
- Результат: простота синхронного кода + эффективность non-blocking.

```java
// Spring Boot 3.2+: virtual threads + Tomcat (NIO)
// spring.threads.virtual.enabled=true
// → Tomcat создаёт virtual thread на каждый запрос
// → Virtual thread блокируется на DB call → unmounts → carrier свободен
// → Результат: 10000+ одновременных запросов без 10000 OS threads
```

**Follow-up (что спросит интервьюер):**
- «Почему NIO сложнее BIO?» → Event-driven модель: нужно управлять Selector, обработчиками, состояниями. BIO — линейный synchronous код.
- «Что такое carrier thread pinning?» → Virtual thread в `synchronized`-блоке не может unmount → carrier заблокирован. Решение: `ReentrantLock`.
- «Как NIO работает в Reactor Netty?» → Event-loop: 1 thread на CPU core, обрабатывает 1000+ соединений. Нет worker threads — всё non-blocking.

---

### 8. Настройка thread pool: как подобрать параметры

**Правильная настройка thread pool — критична для производительности.** Слишком мало threads → запросы ждут. Слишком много → context-switch overhead + memory exhaustion.

**Формула подбора (для I/O-bound задач):**

```text
Optimal threads = CPU cores × (1 + wait_time / compute_time)
```

- **I/O-bound** (wait >> compute): много threads (100-500).
- **CPU-bound** (compute >> wait): мало threads (≈ CPU cores).

**Tomcat параметры:**

```yaml
server:
  tomcat:
    threads:
      max: 200        # максимум worker threads
      min-spare: 10   # минимум постоянно живых threads
    max-connections: 8192
    accept-count: 100
```

**Jetty параметры:**

```yaml
server:
  jetty:
    threads:
      max: 200
      min: 8
      idle-timeout: 60
    acceptors: 1
    selectors: 2
```

**Undertow параметры:**

```yaml
server:
  undertow:
    threads:
      io: 4           # IO threads (default = CPU cores)
      worker: 256     # worker threads (default = 8 × CPU cores)
    buffer-size: 1024
```

**Практические рекомендации:**

| Сценарий | max threads | Почему |
|----------|-------------|--------|
| CPU-bound (вычисления) | CPU cores × 2 | Не больше — context-switch overhead |
| I/O-bound (DB, HTTP) | 200-500 | Много I/O — threads ждут |
| Mixed | 200 (default) | Баланс |
| High-throughput + VT | virtual threads | Нет фиксированного пула |

**Мониторинг thread pool:**

```java
// Actuator: GET /actuator/metrics/tomcat.threads.current
// Метрики:
// - tomcat.threads.current: текущее количество занятых threads
// - tomcat.threads.max: максимум
// - tomcat.threads.busy: доля занятых (current / max)
//
// Если busy > 80% → pool исчерпан → увеличивать max или делать non-blocking
```

**Алгоритм подбора:**

```text
1. Замерить baseline: threads.busy при типичной нагрузке
2. Если busy < 50% → можно уменьшить max (экономия memory)
3. Если busy > 80% → увеличить max или сделать non-blocking
4. Мониторинг: Grafana dashboard на tomcat.threads.busy
5. Load test: jmeter / gatling → найти точку saturation
```

```java
// Load test: проверить, сколько запросов обрабатывает сервер
// JMeter: 100 concurrent users, 60 seconds
// Метрики:
// - Throughput (req/sec)
// - P95 latency
// - Thread pool utilization
// → Найти точку, где latency начинает расти (saturation)
```

**Follow-up (что спросит интервьюер):**
- «Как определить, что thread pool исчерпан?» → `tomcat.threads.busy > 80%` + рост latency + `connection refused` (accept-count исчерпан).
- «Почему не ставить max=1000?» → Каждый thread ~1MB stack. 1000 threads = ~1GB memory + context-switch overhead. Лучше non-blocking или virtual threads.
- «Как подбирать threads для I/O-bound?» → `CPU cores × (1 + wait/compute)`. Для DB: wait=10ms, compute=1ms → `cores × 11`.

---

### 9. TLS/SSL termination и reverse proxy

**TLS termination** — где происходит расшифровка HTTPS. Два варианта:

**Вариант 1: TLS в сервере (Tomcat/Jetty/Undertow):**

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: changeit
    key-store-type: PKCS12
    key-alias: my-alias
    # Или отдельные ключ и сертификат:
    # key-store: classpath:server.crt
    # key-store-type: PEM
```

**Вариант 2: TLS на reverse proxy (Nginx / Envoy / K8s Ingress):**

```text
Клиент (HTTPS:443) → Nginx (TLS termination) → Tomcat (HTTP:8080)
```

```nginx
# Nginx: TLS termination + proxy
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate     /etc/ssl/certs/api.crt;
    ssl_certificate_key /etc/ssl/private/api.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8080;  # → Tomcat (HTTP)
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
    }
}
```

**Как Spring Boot узнаёт, что запрос был HTTPS:**

```java
// Tomcat/Jetty/Undertow: ForwardedHeaderFilter (Spring Boot auto-config)
// Читает X-Forwarded-Proto, X-Forwarded-For, X-Forwarded-Host
// → request.isSecure() = true
// → request.getRemoteAddr() = X-Forwarded-For (не proxy IP)
//
// Без ForwardedHeaderFilter:
//   request.isSecure() = false (Tomcat видит HTTP от Nginx)
//   request.getRemoteAddr() = IP Nginx (не реальный клиент)
```

**Критические headers для reverse proxy:**

| Header | Назначение | Пример |
|--------|-----------|--------|
| `X-Forwarded-For` | Реальный IP клиента | `1.2.3.4, 10.0.0.1` |
| `X-Forwarded-Proto` | Протокол клиента (http/https) | `https` |
| `X-Forwarded-Host` | Host из запроса клиента | `api.example.com` |
| `X-Forwarded-Port` | Порт клиента | `443` |
| `X-Request-Id` | Trace ID для корреляции | `550e8400-e29b-41d4-a716-446655440000` |

```java
// Проверка: request.isSecure() работает только с ForwardedHeaderFilter
// Или с server.forward-headers-strategy=native (Tomcat)

// application.yml:
server:
  forward-headers-strategy: native  # Tomcat: ForwardedHeaderFilter
  # Или: framework (Spring Boot: ForwardedHeaderFilter)
```

**BFF / Edge-серверы:**
- В микросервисах TLS termination — на **Ingress** (K8s) или **ALB** (AWS).
- Внутри кластера — HTTP (не HTTPS): экономия CPU на TLS handshake.
- **mTLS** (mutual TLS) — для east-west traffic (сервис ↔ сервис): каждый сервис проверяет сертификат другого.

```text
┌─────────────────────────────────────────────────────────┐
│  К8s Ingress (TLS termination)                         │
│  Клиент (HTTPS:443) → Ingress → Service (HTTP:80)      │
│                                                        │
│  Внутри кластера:                                      │
│  Service A (HTTP) → Service B (HTTP)                   │
│  Или: Service A (mTLS) → Service B (mTLS)             │
└─────────────────────────────────────────────────────────┘
```

**Follow-up (что спросит интервьюер):**
- «Почему TLS termination на Nginx, а не в Tomcat?» → Nginx оптимизирован для TLS handshake (C-реализация). Tomcat (Java) медленнее на TLS. Nginx — single point, проще ротация сертификатов.
- «Что произойдёт без X-Forwarded-Proto?» → `request.isSecure() = false` → Spring Security может отклонить запрос (HTTPS required). CORS-проверки тоже сломаются.
- «Как настроить mTLS в K8s?» → Istio / Linkerd: mesh-прокси (Envoy) делает mTLS east-west. Приложения не знают о TLS — прозрачно.

---

### 10. Graceful shutdown embedded-сервера

**Graceful shutdown** — корректное завершение работы без потери активных запросов. Критично для K8s (SIGTERM).

**Как работает в Spring Boot 3:**

```yaml
server:
  shutdown: graceful
  # Timeout для завершения активных запросов:
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

**Последовательность shutdown:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    SIG["SIGTERM (K8s)"] --> STOP["1. Stop accepting new connections"]
    STOP --> WAIT["2. Wait for active requests<br/>(timeout: 30s)"]
    WAIT --> PRE["3. @PreDestroy callbacks"]
    PRE --> CLOSE["4. Close web server"]
    CLOSE --> EXIT["5. Exit 0"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class SIG n0
    class STOP,WAIT n2
    class PRE,CLOSE n1
    class EXIT n0
```

**Что происходит на каждом этапе:**

1. **Stop accepting**: сервер перестаёт принимать новые TCP-соединения. Активные соединения продолжают работать.
2. **Wait**: ждёт завершения активных запросов (до `timeout-per-shutdown-phase`). Если запрос не завершится за timeout → принудительное завершение.
3. **@PreDestroy**: вызов `@PreDestroy` для всех бинов → закрытие DB-пулов, Kafka-консьюмеров, HTTP-клиентов.
4. **Close server**: закрытие `Connector`, освобождение порта.
5. **Exit**: JVM завершается (exit 0).

**K8s: terminationGracePeriodSeconds:**

```yaml
# K8s Deployment:
spec:
  terminationGracePeriodSeconds: 60  # K8s ждёт 60 сек после SIGTERM
  # → Spring Boot: 30 сек (timeout-per-shutdown-phase) + 30 сек buffer
  # → Если не завершился за 60 сек → K8s убивает (SIGKILL)
```

**Проблемы и решения:**

| Проблема | Причина | Решение |
|----------|---------|---------|
| Запросы теряются при деплое | Нет graceful shutdown | `server.shutdown=graceful` |
| K8s убивает процесс (SIGKILL) | `terminationGracePeriodSeconds` < Spring timeout | Увеличить K8s timeout |
| Kafka consumer не завершается | Consumer не unsubscribed | `@PreDestroy` → `consumer.close()` |
| DB connection не закрывается | Connection pool не closed | `@PreDestroy` → `dataSource.close()` |

```java
// Пример @PreDestroy для корректного shutdown:
@Component
public class GracefulShutdownHook {
    private final JdbcTemplate jdbcTemplate;
    private final Consumer<String, String> kafkaConsumer;

    public GracefulShutdownHook(JdbcTemplate jdbcTemplate,
                                Consumer<String, String> kafkaConsumer) {
        this.jdbcTemplate = jdbcTemplate;
        this.kafkaConsumer = kafkaConsumer;
    }

    @PreDestroy
    public void shutdown() {
        // 1. Закрыть Kafka consumer (unsubscribe)
        kafkaConsumer.close(Duration.ofSeconds(10));
        // 2. Закрыть DB connections
        // (HikariCP закрывается автоматически через Spring lifecycle)
        // 3. Логирование
        log.info("Graceful shutdown completed");
    }
}
```

**Follow-up (что спросит интервьюер):**
- «Что произойдёт при SIGKILL?» → Процесс убивается мгновенно, без @PreDestroy, без graceful shutdown. Активные запросы теряются. K8s посылает SIGKILL после `terminationGracePeriodSeconds`.
- «Как настроить graceful shutdown для Kafka consumer?» → `@PreDestroy` → `consumer.close(Duration)` → consumer unsubscribed, offset committed.
- «Почему graceful shutdown важен для K8s?» → K8s делает rolling update: SIGTERM → grace period → SIGKILL. Без graceful — потеря запросов при каждом деплое.

---

### 11. Как Spring Boot создаёт и настраивает web-сервер (internals)

**Полный путь от `SpringApplication.run()` до запущенного Tomcat:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    RUN["SpringApplication.run()"] --> CTX["1. Create ApplicationContext"]
    CTX --> DEDUCE["2. WebApplicationType.deduceFromClasspath()"]
    DEDUCE --> SERVLET{"Servlet classes?"}
    SERVLET -->|yes| FACTORY["3. WebServerFactoryCustomizer"]
    SERVLET -->|no| NONE["NONE (CLI)"]
    FACTORY --> BEAN["4. WebServerFactory bean<br/>(TomcatServletWebServerFactory)"]
    BEAN --> REFRESH["5. ApplicationContext.refresh()"]
    REFRESH --> ONS["6. onRefresh() → createWebServer()"]
    ONS --> START["7. Tomcat.start()"]
    START --> PORT["8. Connector on port 8080"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class RUN,CTX,DEDUCE n0
    class SERVLET n2
    class FACTORY,BEAN,REFRESH,ONS,START n1
    class PORT, NONE n0
```

**Ключевые классы:**

| Класс | Роль |
|-------|------|
| `WebApplicationType` | Определяет тип: SERVLET / REACTIVE / NONE |
| `ServletWebServerFactory` | Interface: создаёт `WebServer` |
| `TomcatServletWebServerFactory` | Tomcat: создаёт `EmbeddedTomcat` |
| `JettyServletWebServerFactory` | Jetty: создаёт `JettyWebServer` |
| `UndertowServletWebServerFactory` | Undertow: создаёт `UndertowWebServer` |
| `WebServerFactoryCustomizer` | Interface: кастомизация перед стартом |
| `EmbeddedTomcat` | Tomcat: `start()` → создаёт Connector на порту |

**Как Spring Boot находит сервер:**

```java
// WebApplicationType.deduceFromClasspath():
// 1. Есть RouterFunction + AnnotationConfigServletWebServerApplicationContext?
//    → REACTIVE (WebFlux)
// 2. Есть DispatcherServlet + ServletContext?
//    → SERVLET (Spring MVC)
// 3. Нет web-классов?
//    → NONE

// Для SERVLET:
// TomcatServletWebServerFactory (default, если tomcat-embed на classpath)
// → JettyServletWebServerFactory (если jetty на classpath)
// → UndertowServletWebServerFactory (если undertow на classpath)
```

**Кастомизация через `WebServerFactoryCustomizer`:**

```java
@Bean
public WebServerFactoryCustomizer<TomcatServletWebServerFactory> tomcatCustomizer() {
    return factory -> {
        // Настройка перед createWebServer():
        factory.addConnectorCustomizers(connector -> {
            connector.setPort(8080);
            connector.setProperty("maxHttpHeaderSize", "32768");
        });
        factory.addTomcatConnectors(customizer -> {
            // Кастомные параметры Tomcat
        });
    };
}
```

**Lifecycle: кто управляет сервером:**

```text
SpringApplication.run()
  → ApplicationContext refresh
    → onRefresh()
      → createWebServer()  // создаёт WebServer
        → factory.getWebServer(context)
          → EmbeddedTomcat.start()
            → Tomcat Connector на порту
      → WebServer.start()   // сервер принимает запросы
  → Приложение работает
  → (SIGTERM)
    → ApplicationContext.close()
      → WebServer.stop()
        → Tomcat Connector закрыт
      → @PreDestroy
  → JVM exit
```

**Follow-up (что спросит интервьюер):**
- «Как добавить кастомный web-сервер?» → Реализовать `ServletWebServerFactory` + `WebServerFactoryCustomizer`. Spring Boot найдёт через `@ConditionalOnClass`.
- «Что такое `WebServerFactoryCustomizer`?» → Interface для кастомизации сервера перед `createWebServer()`. Вызывается на этапе refresh, до start.
- «Как Spring Boot определяет, что сервер — Tomcat?» → `@ConditionalOnClass(Tomcat.class)` + `@ConditionalOnMissingClass(Jetty.class)`. Если есть Tomcat и нет Jetty → Tomcat.

---

### 12. Практические сценарии и troubleshooting

**Сценарий 1: Connection refused при sudden traffic spike**

```text
Симптом: 503 / "Connection refused" при 1000+ одновременных запросах
Причина: Tomcat thread pool исчерпан (max=200), accept-count (100) тоже занят
Диагностика:
  - GET /actuator/metrics/tomcat.threads.busy → 100%
  - Logs: "The maximum number of connections has been reached"
Решение:
  1. Увеличить max: server.tomcat.threads.max=500
  2. Или: virtual threads (spring.threads.virtual.enabled=true)
  3. Или: non-blocking (WebFlux / Reactor Netty)
  4. Load test: jmeter → найти saturation point
```

**Сценарий 2: Высокая latency при idle connections**

```text
Симптом: P95 latency 50ms, но load low
Причина: Keep-alive connections держат thread pool (idle threads не освобождаются)
Диагностика:
  - tomcat.threads.current = 100, но QPS = 10
  - Idle connections: server.tomcat.keep-alive-timeout=60000 (60s)
Решение:
  1. Уменьшить keep-alive-timeout: 10000 (10s)
  2. Увеличить max-keep-alive-requests: 100 (меньше соединений на thread)
  3. Или: virtual threads (idle VT не держат carrier)
```

**Сценарий 3: ОOM при большом количестве соединений**

```text
Симптом: java.lang.OutOfMemoryError: unable to create new native thread
Причина: Слишком много OS threads (Tomcat max=1000 + DB pool + Kafka)
Диагностика:
  - jstack → 5000+ threads
  - Memory: thread stacks = 5000 × 1MB = 5GB
Решение:
  1. Уменьшить max threads: 200
  2. Virtual threads: нет OS thread per request
  3. Non-blocking: Reactor Netty (event-loop, нет worker threads)
  4. Настроить -Xss (stack size): -Xss512k (меньше stack per thread)
```

**Сценарий 4: TLS handshake timeout**

```text
Симптом: 502 Bad Gateway, latency spike на HTTPS
Причина: TLS handshake в Tomcat (Java) медленный
Диагностика:
  - Nginx logs: "upstream timeout"
  - Tomcat: TLS handshake = 50ms (Java) vs Nginx = 2ms (C)
Решение:
  1. TLS termination на Nginx (не в Tomcat)
  2. Tomcat — HTTP внутри кластера
  3. Или: mTLS через Istio (Envoy — C, быстрый TLS)
```

**Сценарий 5: Graceful shutdown не работает**

```text
Симптом: Запросы теряются при K8s деплое
Причина: Нет server.shutdown=graceful или K8s terminationGracePeriodSeconds < timeout
Диагностика:
  - Logs: "SIGTERM received" → "Forcing shutdown" (не graceful)
  - K8s: terminationGracePeriodSeconds=30, Spring timeout=30s (нет buffer)
Решение:
  1. server.shutdown=graceful
  2. spring.lifecycle.timeout-per-shutdown-phase=20s
  3. K8s terminationGracePeriodSeconds=45s (20s + buffer)
  4. @PreDestroy → consumer.close(), dataSource.close()
```

```java
// Monitoring: какие метрики отслеживать для web-сервера
// Micrometer:
// - tomcat.threads.current / tomcat.threads.max
// - tomcat.threads.busy (доля занятых)
// - http.server.requests (count, duration)
// - http.server.requests.active (активные запросы)
// - jvm.threads.threads (всего threads в JVM)
//
// Grafana dashboard:
// - Thread pool utilization (gauge)
// - Request latency P50/P95/P99 (histogram)
// - Active connections (gauge)
// - Error rate (count)
//
// Alerting:
// - threads.busy > 80% → WARNING
// - threads.busy > 95% → CRITICAL
// - P95 latency > 1s → WARNING
// - Error rate > 1% → CRITICAL
```

**Follow-up (что спросит интервьюер):**
- «Как диагностировать thread pool exhaustion?» → `tomcat.threads.busy` metric + `jstack` (thread dump) + logs. Если busy=100% + connection refused → pool исчерпан.
- «Почему virtual threads решают OOM?» → Virtual thread не = OS thread. 10000 virtual threads < 1000 OS threads. Memory: VT ≈ 64KB vs OS thread ≈ 1MB.
- «Как настроить monitoring для web-сервера?» → Micrometer: `tomcat.threads.*`, `http.server.requests.*`. Grafana: thread pool, latency, errors. Alerting: busy>80%, P95>1s.
