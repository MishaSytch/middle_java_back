# Spring / Spring Boot

### 1. Что такое Dependency Injection и IoC

**IoC (Inversion of Control — инверсия контроля)** — принцип, при котором управление жизненным циклом объектов (создание, связывание, уничтожение) переносится из кода приложения во внешний контейнер. Контейнер решает, когда и как создать объект, и передаёт ему готовые зависимости.

**Dependency Injection (DI)** — конкретная реализация IoC, при которой объект получает зависимости извне (от контейнера Spring). Контейнер управляет созданием бинов и их связыванием, внедряя зависимости в поля, конструктор или сеттеры. Это обеспечивает слабую связанность, упрощает тестирование (зависимости можно подменить моками) и делает код гибким.

**IoC vs DI:** IoC — широкий принцип, DI — один из способов реализации. Другой способ — Service Locator (объект сам запрашивает зависимости через `context.getBean()`), который нарушает слабую связанность.

**Trade-offs:**
- DI через Spring: мощно, декларативно, но магическое поведение (AOP-прокси) затрудняет отладку.
- Без DI (Service Locator): проще, но скрытые зависимости, сложнее тестировать.
- Constructor vs field injection: constructor = final fields + explicit, field = проще, но null-состояние.

```java
// ❌ Без DI: объект создаёт свои зависимости сам
public class OrderService {
    private final UserRepository userRepo = new UserRepositoryImpl();
    private final PaymentService paymentService = new PaymentServiceImpl();
}

// ✅ С DI: зависимости внедряются извне
@Service
public class OrderService {
    private final UserRepository userRepo;
    private final PaymentService paymentService;

    public OrderService(UserRepository userRepo, PaymentService paymentService) {
        this.userRepo = userRepo;
        this.paymentService = paymentService;
    }
}
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    subgraph container [Spring IoC Container]
        direction TB
        A[OrderService] --> B[UserRepository]
        A --> C[PaymentService]
        C --> D[PaymentGateway]
    end
    E[Client] -->|"calls"| A
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n1
    class D n2
    class E n0
```

### 2. В чём разница между constructor, setter и field injection

- **Constructor injection**: зависимости передаются через параметры конструктора. Поля могут быть `final`, объект не может быть создан в неполном состоянии.
- **Setter injection**: зависимости передаются через вызовы setter-методов после создания объекта. Подходит для опциональных или переконфигурируемых зависимостей.
- **Field injection**: зависимости внедряются напрямую в поля с помощью `@Autowired`. Поля не могут быть `final`, объект можно создать без зависимостей (они будут `null`).


```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TD
    subgraph lifecycle [Bean Lifecycle]
        direction TB
        A[1. Instantiation] --> B[Constructor Injection]
        B --> C[2. Property Population]
        C --> D[3. Aware interfaces]
        D --> E[4. BPP before init]
        E --> F["5. @PostConstruct"]
        F --> G[6. BPP after init]
        G --> H[7. Ready for use]
        H --> I[8. Destruction]
    end
    J[Constructor injection — поля final, объект полный сразу]
    K[Setter injection — вызов setter'ов, опциональные зависимости]
    L["Field injection — @Autowired на полях, через рефлексию"]
    J -.-> B
    K -.-> C
    L -.-> C
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n4 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n2
    class D n3
    class E n4
    class F n4
    class G n4
    class H n4
    class I n4
    class J n1
    class K n2
    class L n3
```

```java
// ✅ Constructor injection — поля final
@Service
public class OrderService {
    private final OrderRepository repo;
    public OrderService(OrderRepository repo) {
        this.repo = repo;
    }
}

// Setter injection — опциональные зависимости
@Service
public class ReportService {
    private MailSender mailSender;
    @Autowired(required = false)
    public void setMailSender(MailSender mailSender) {
        this.mailSender = mailSender;
    }
}

// ❌ Field injection — скрывает null-состояние
@Service
public class BadService {
    @Autowired
    private OrderRepository repo; // null до инициализации
}
```

### 3. Какой тип injection рекомендуется использовать и почему

Рекомендуется **constructor injection**. Причины:
- Позволяет объявить поля `final`, гарантируя неизменяемость и невозможность создания объекта в неполном состоянии.
- Явно показывает обязательные зависимости в сигнатуре конструктора.
- Упрощает модульное тестирование: зависимости можно передать напрямую в конструкторе без рефлексии и Spring-контекста.
- Компилятор гарантирует, что все обязательные зависимости переданы.

Spring официально признаёт только конструкторную и setter-инъекцию как правильные варианты; field injection считается устаревшей практикой.

```java
// ✅ Constructor injection — recommended
@Service
public class OrderService {
    private final OrderRepository repo;
    private final PaymentService payment;

    public OrderService(OrderRepository repo, PaymentService payment) {
        this.repo = repo;
        this.payment = payment;
    }
}

// ❌ Field injection — avoids final, null state
@Service
public class BadOrderService {
    @Autowired
    private OrderRepository repo;
}
```


### 4. Что такое Bean в Spring

**Bean (бин)** — это объект, который создаётся, настраивается и управляется Spring IoC-контейнером. Важно различать два понятия:
- **BeanDefinition** — **определение** бина (метаданные: класс, scope, dependencies, init/destroy methods). BeanDefinition регистрируется в `BeanDefinitionRegistry` при парсинге конфигурации.
- **Bean instance** — **экземпляр**, созданный по определению. Для singleton — один на весь контекст; для prototype — новый при каждом `getBean()`.

В отличие от обычного Java-объекта, созданного через `new`, жизненным циклом бина управляет Spring: он создаёт экземпляр, внедряет зависимости, вызывает методы инициализации и уничтожения. Бины определяются через аннотации (`@Component`, `@Service` и т.д.) или в конфигурационных классах (`@Bean`).

```java
// BeanDefinition vs Bean instance
@Configuration
public class AppConfig {
    // BeanDefinition: метаданные (класс, scope, dependencies)
    @Bean
    public OrderService orderService() {
        // Bean instance: экземпляр, созданный по определению
        return new OrderService();
    }
}
```


### 5. Как создать Bean в Spring

Основные способы:
- **Аннотации стереотипов**: `@Component`, `@Service`, `@Repository`, `@Controller` на классе — Spring найдёт их при сканировании компонентов.
- **`@Bean` в `@Configuration`-классе**: метод, помеченный `@Bean`, возвращает объект, который регистрируется как бин. Позволяет создавать бины для сторонних классов, которые нельзя аннотировать.
- **XML-конфигурация** (устаревший подход): `<bean id="..." class="..."/>`.

```java
// Способ 1: Аннотация стереотипа
@Service
public class OrderService { ... }

// Способ 2: @Bean в @Configuration
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }
}
```


### 6. Что такое Bean Lifecycle

Bean Lifecycle (жизненный цикл бина) — последовательность этапов от создания до уничтожения под управлением Spring-контейнера. Spring предоставляет хуки (callback-методы), позволяющие вмешаться в процесс на определённых стадиях: `@PostConstruct`, `@PreDestroy`, `InitializingBean.afterPropertiesSet()`, `DisposableBean.destroy()`, custom init/destroy-method.

Жизненный цикл включает 8 этапов: Instantiation, Property Population, Aware interfaces, BeanPostProcessor.beforeInit, Initialization, BeanPostProcessor.afterInit, Ready for use, Destruction.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    A[1. Instantiation] --> B[Constructor Injection]
    B --> C["2. Property Population — setter / field injection"]
    C --> D[3. Aware interfaces — BeanNameAware, ApplicationContextAware]
    D --> E[4. BeanPostProcessor.postProcessBeforeInitialization]
    E --> F["5. Initialization — @PostConstruct / afterPropertiesSet / init-method"]
    F --> G[6. BeanPostProcessor.postProcessAfterInitialization]
    G --> H[7. Ready for use]
    H --> I["8. Destruction — @PreDestroy / destroy / destroy-method"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n4 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937

    class A n0
    class B n1
    class C n2
    class D n3
    class E n3
    class F n3
    class G n3
    class H n4
```

### 7. Какие этапы жизненного цикла Bean (полное описание)

**1. Instantiation** — контейнер создаёт экземпляр бина. Вызывается конструктор: безаргументный (setter/field injection) или с аргументами (constructor injection).

**2. Property Population** — Spring внедряет зависимости через setter-методы (`@Autowired` на setter) или напрямую в поля (`@Autowired` на поле, через рефлексию), а также разрешает `@Value` (подстановка значений из конфигурации, системных свойств, переменных окружения). 

Поля не могут быть `final`. Здесь внедряются **все** зависимости, помеченные `@Autowired` на полях/сеттерах, а не только «опциональные»: если вы смешали конструкторную и полевую инъекцию, то то, что указано в конструкторе, внедряется на шаге 1 (Instantiation), а то, что в поле — на этом шаге. Обязательность/опциональность регулируется не местом инъекции, а флагом `required = false` или использованием `Optional<T>`. Технически эта инъекция выполняется `AutowiredAnnotationBeanPostProcessor` внутри `populateBean()` (метод `postProcessProperties()`, в старых версиях — `postProcessPropertyValues()`), то есть **до** вызова `BeanPostProcessor.postProcessBeforeInitialization()`.

**3. Aware interfaces** — Spring проверяет, реализует ли бин интерфейсы-«осведомлённые»:
- `BeanNameAware.setBeanName(String)` — бин узнаёт своё имя в контейнере.
- `BeanFactoryAware.setBeanFactory(BeanFactory)` — бин получает ссылку на BeanFactory.
- `ApplicationContextAware.setApplicationContext(ApplicationContext)` — бин получает ссылку на ApplicationContext.

Вызовы выполняются в порядке: BeanNameAware → BeanFactoryAware → ApplicationContextAware.

**4. BeanPostProcessor.postProcessBeforeInitialization()** — вызывается для **каждого** зарегистрированного BeanPostProcessor. Обратите внимание: обработка `@Autowired` и `@Value` **НЕ** происходит здесь — она выполняется раньше, на этапе 2 (Property Population), через `postProcessProperties()` (см. выше). На этапе 4 работает `CommonAnnotationBeanPostProcessor`, который перехватывает и вызывает **`@PostConstruct`** (JSR-250) — именно поэтому `@PostConstruct` фактически запускается внутри этого шага, а не как отдельный пункт инициализации.

**5. Initialization** — собственно инициализация бина. Вызывается **по порядку**:
1. `@PostConstruct`-аннотированный метод (JSR-250). Технически он запускается на **предыдущем** шаге (4) — внутри `CommonAnnotationBeanPostProcessor.postProcessBeforeInitialization()`, но по смыслу относится к началу инициализации.
2. `afterPropertiesSet()` — если бин реализует `InitializingBean`.
3. Custom init-method — метод, указанный в `@Bean(initMethod = "...")` или XML `<bean init-method="...">`.

Используются для загрузки кэша, открытия соединений, проверки конфигурации.

**6. BeanPostProcessor.postProcessAfterInitialization()** — вызывается для **каждого** BeanPostProcessor, после инициализации. Ключевой момент: именно здесь **Spring AOP** оборачивает бин в прокси (если есть `@Transactional`, `@Async`, `@Cacheable` и т.д.). Возвращаемый объект может отличаться от исходного (прокси вместо оригинала).

**7. Ready for use** — бин полностью инициализирован и доступен для использования. Контейнер возвращает этот экземпляр при `getBean()`. Для singleton — один экземпляр на весь контекст.

**8. Destruction** — при закрытии контекста (`context.close()` / shutdown hook):
1. `@PreDestroy`-аннотированный метод (JSR-250).
2. `destroy()` — если бин реализует `DisposableBean`.
3. Custom destroy-method — `@Bean(destroyMethod = "...")` или XML `<bean destroy-method="...">`.

Используются для освобождения ресурсов: закрытие соединений, остановка потоков, очистка кэша. Для **prototype** scope контейнер **не** вызывает destruction (бин не отслеживается после создания).


```java
@Service
public class OrderService {
    @PostConstruct
    public void init() {
        // Вызывается на этапе 5
    }

    @PreDestroy
    public void destroy() {
        // Вызывается на этапе 8
    }
}
```

### 8. Что такое BeanPostProcessor

`BeanPostProcessor` — это интерфейс Spring, позволяющий вмешаться в процесс инициализации бина до и после вызова методов инициализации. Он предоставляет два метода:
- `postProcessBeforeInitialization()`: вызывается до `@PostConstruct` и `afterPropertiesSet()`.
- `postProcessAfterInitialization()`: вызывается после инициализации; именно здесь Spring AOP оборачивает бины в прокси.

`BeanPostProcessor` — ключевой механизм, на котором построены многие функции Spring (аннотации, AOP, `@Transactional` и т.д.).

```java
@Component
public class MyBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        // Вызывается до @PostConstruct
        return bean;
    }
    
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        // Вызывается после инициализации
        return bean;
    }
}
```


### 9. Что делают методы с аннотацией @PostConstruct и @PreDestroy

- **`@PostConstruct`**: метод вызывается **после** создания экземпляра бина и внедрения всех зависимостей, но **до** того, как бин станет доступен для использования. Используется для инициализации (например, загрузки кэша, открытия ресурсов).
- **`@PreDestroy`**: метод вызывается **перед уничтожением** бина при закрытии контекста. Используется для освобождения ресурсов (закрытия соединений, остановки потоков).

Обе аннотации — стандарт JSR-250, считаются best practice для lifecycle-колбэков в современном Spring.

```java
@Service
public class ConnectionPoolService {
    private Pool pool;

    @PostConstruct
    public void init() {
        // Вызывается после внедрения зависимостей
        pool = new Pool();
        pool.connect();
    }

    @PreDestroy
    public void destroy() {
        // Вызывается при закрытии контекста
        pool.close();
    }
}
```


### 10. Что такое scope Bean

Scope (область видимости) бина определяет, как долго живёт бин и сколько экземпляров создаётся для одного определения бина в контейнере. Разные scope позволяют управлять жизненным циклом бина в зависимости от потребностей приложения.

Например, `singleton` — один экземпляр на весь контейнер (по умолчанию), `prototype` — новый экземпляр при каждом `getBean()`, `request` — один экземпляр на HTTP-запрос.

```java
// Singleton scope (по умолчанию)
@Service
@Scope("singleton")
public class ConfigService {
    // Один экземпляр на весь контейнер
}

// Prototype scope
@Component
@Scope("prototype")
public class TempService {
    // Новый экземпляр при каждом getBean()
}
```


### 11. Какие scope существуют в Spring

Spring поддерживает шесть scope:
- **`singleton`** (по умолчанию): один экземпляр на контейнер.
- **`prototype`**: новый экземпляр при каждом запросе бина.
- **`request`**: один экземпляр на HTTP-запрос (только web-aware контекст).
- **`session`**: один экземпляр на HTTP-сессию (web-aware).
- **`application`**: один экземпляр на `ServletContext` (web-aware).
- **`websocket`**: один экземпляр на WebSocket-сессию (web-aware).

Последние четыре доступны только в веб-приложениях.

```java
// Request scope
@Component
@Scope("request")
public class UserRequestContext {
    // Один экземпляр на HTTP-запрос
}

// Session scope
@Component
@Scope("session")
public class UserSession {
    // Один экземпляр на HTTP-сессию
}
```


### 12. В чём разница между singleton и prototype scope

- **`singleton`**: Spring создаёт **ровно один** экземпляр бина на весь контейнер и возвращает его при каждом запросе. Подходит для stateless-сервисов, репозиториев. Spring управляет полным жизненным циклом (включая `@PreDestroy`).
- **`prototype`**: Spring создаёт **новый экземпляр** при каждом запросе бина. Контейнер не управляет полным жизненным циклом: после создания и внедрения зависимостей он не вызывает `@PreDestroy` и не отслеживает экземпляр. Подходит для stateful, короткоживущих объектов.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    subgraph singleton [singleton — one instance for container lifetime]
        direction TB
        S1[Container creates instance] --> S2[Ready]
        S2 --> S3["getBean() #1 → same ref"]
        S2 --> S4["getBean() #2 → same ref"]
        S2 --> S5["@PreDestroy on shutdown"]
    end
    subgraph prototype ["prototype — new instance per get()"]
        direction TB
        P1["getBean() #1"] --> P2[new instance A]
        P3["getBean() #2"] --> P4[new instance B]
        P2 -.->|no @PreDestroy| P5[GC]
        P4 -.->|no @PreDestroy| P5
    end
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class S1,S2 n0
    class S3,S4 n1
    class S5 n3
    class P1,P3 n0
    class P2,P4 n2
    class P5 n1
```


### 13. Что такое прокси в Spring

Прокси (proxy, объект-заместитель) — объект, который оборачивает целевой бин и перехватывает вызовы его методов. Spring использует прокси для реализации сквозной функциональности (транзакции, безопасность, кэширование, логирование). Клиентский код вызывает методы прокси, который выполняет дополнительную логику до или после делегирования вызова реальному объекту.

Прокси создаётся на этапе `BeanPostProcessor.postProcessAfterInitialization()`. Spring использует два механизма: JDK dynamic proxy (если бин реализует интерфейс) и CGLIB proxy (создаёт подкласс, если интерфейсов нет). Можно принудительно указать CGLIB через `proxyTargetClass = true`.

```java
// Spring создаёт прокси для @Transactional-бинов
@Service
public class OrderService {
    @Transactional
    public void createOrder(Order order) {
        // Прокси: открытие TX → вызов метода → commit
        orderRepository.save(order);
    }
}

// Клиент видит прокси, а не оригинальный объект
OrderService service = context.getBean(OrderService.class);
// service instanceof OrderService → true
// service.getClass() → $Proxy (JDK) или OrderServiceImpl$$EnhancerBySpringCGLIB (CGLIB)
```


### 14. Когда Spring создаёт прокси

Spring создаёт прокси для бина, когда обнаруживает, что к нему нужно применить AOP-advice (например, `@Transactional`, `@Cacheable`, `@Async`, методы с `@Around` и т.д.). Прокси создаётся на этапе `BeanPostProcessor.postProcessAfterInitialization()`. Spring AOP использует два механизма:
- JDK dynamic proxy: если целевой объект реализует хотя бы один интерфейс.
- CGLIB proxy: если целевой объект не реализует интерфейсов, создаётся подкласс целевого класса во время выполнения.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Bean with AOP annotation] --> B{Implements interface?}
    B -->|"Yes"| C["JDK Dynamic Proxy<br/>(implements same interface)"]
    B -->|"No"| D["CGLIB Proxy<br/>(subclass of target class)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n3
    class C n1
    class D n2
```

Можно принудительно указать CGLIB через `proxyTargetClass = true`.

```java
// JDK Dynamic Proxy — если бин реализует интерфейс
public interface OrderService {
    void createOrder(Order order);
}

@Service
public class OrderServiceImpl implements OrderService {
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}

// CGLIB Proxy — если бин НЕ реализует интерфейс
@Service
public class UserService {
    @Cacheable("users")
    public User findById(Long id) {
        return userRepository.findById(id);
    }
}
```


### 15. Что такое AOP (Aspect-Oriented Programming)

AOP (Aspect-Oriented Programming, аспектно-ориентированное программирование) — парадигма, позволяющая вынести сквозную функциональность (логирование, транзакции, безопасность, кэширование) в отдельные модули — аспекты. Spring AOP реализует AOP через прокси: аспект определяет, где (pointcut) и что (advice) должно быть выполнено.

Spring AOP поддерживает пять видов advice: `@Before` (до выполнения), `@After` (после выполнения), `@Around` (вокруг выполнения), `@AfterReturning` (после успешного возврата), `@AfterThrowing` (после выброса исключения).

```java
@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint jp) {
        log.info("Before: {}", jp.getSignature());
    }
    
    @After("execution(* com.example.service.*.*(..))")
    public void logAfter(JoinPoint jp) {
        log.info("After: {}", jp.getSignature());
    }
    
    @Around("execution(* com.example.service.*.*(..))")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();
        log.info("Elapsed: {} ms", System.currentTimeMillis() - start);
        return result;
    }
}
```


### 16. Что такое аспект, advice, pointcut, join point

- **Aspect** (аспект): модуль, инкапсулирующий сквозную функциональность (класс с `@Aspect`).
- **Advice** (совет): действие, выполняемое аспектом (`@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`).
- **Pointcut** (срез): выражение, определяющее, какие методы перехватываются (например, `execution(* com.example.service.*.*(..))`).
- **Join point** (точка соединения): конкретный момент выполнения программы (вызов метода), к которому может быть применён advice.

```java
@Aspect
@Component
public class TransactionAspect {
    @Around("execution(* com.example.service.*.*(..))")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        log.info("TX start: {}", pjp.getSignature());
        try {
            Object result = pjp.proceed();
            log.info("TX commit");
            return result;
        } catch (Exception e) {
            log.info("TX rollback");
            throw e;
        }
    }
}
```


### 17. Что делает аннотация @Transactional

`@Transactional` — декларативная аннотация Spring, которая оборачивает выполнение метода в **транзакцию**. Spring через AOP-прокси автоматически:
1.  Открывает транзакцию перед вызовом метода.
2.  Выполняет метод.
3.  Выполняет `commit`, если метод завершился успешно, или `rollback`, если возникло unchecked-исключение (по умолчанию).

Разработчик избавляется от ручного управления транзакциями (`begin`, `commit`, `rollback`).

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder(Order order) {
        // Если метод завершится успешно — commit
        // Если будет unchecked-исключение — rollback
        orderRepo.save(order);
        paymentService.charge(order.getTotal());
    }

    @Transactional(readOnly = true)
    public Order findOrder(Long id) {
        return orderRepo.findById(id).orElseThrow();
    }

    @Transactional(rollbackFor = CustomException.class)
    public void updateOrder(Order order) {
        // Rollback не только при unchecked, но и при CustomException
        orderRepo.save(order);
    }
}
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method call] --> B[Open TX]
    B --> C[Execute method]
    C --> D{Exception?}
    D -->|No| E[COMMIT]
    D -->|Unchecked| F[ROLLBACK]
    D -->|Checked| E
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n0
    class C n1
    class D n2
    class E n1
    class F n3
```


### 18. Почему @Transactional не работает при self-invocation

Spring AOP реализован через **прокси**. Когда метод `A` вызывает метод `B` **того же класса** через `this.B()`, вызов происходит **напрямую у целевого объекта**, минуя прокси. Прокси не участвует, поэтому транзакционная логика (открытие/закрытие транзакции) не применяется — `@Transactional` на методе `B` **игнорируется**. Это одна из самых распространённых причин «неработы» `@Transactional`.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Client] -->|"through proxy"| B["Proxy: TX opens"]
    B --> C["Target.createOrder()"]
    C -->|"this.saveOrder()"| D["Target.saveOrder() — NO TX"]
    E[Client] -->|"through proxy"| F["Proxy: TX opens"]
    F --> G["Target.saveOrder() — TX works"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A,E n0
    class B,F n1
    class C,G n0
    class D n2
```

```java
@Service
public class OrderService {

    // ❌ Self-invocation: @Transactional не сработает
    public void createOrder(Order order) {
        this.saveOrder(order); // Вызов напрямую, минуя прокси
    }

    @Transactional
    private void saveOrder(Order order) {
        // Транзакция НЕ будет открыта!
        orderRepo.save(order);
    }
}
```


### 19. Как решить проблему с self-invocation

Основные решения:
1.  **Разделить на разные бины** (рекомендуемый): вынести метод с `@Transactional` в отдельный сервис и внедрить его в вызывающий класс.
2.  **Внедрить самого себя (self-injection)**: внедрить прокси своего бина через `@Autowired` (или `@Lazy`) и вызывать метод через прокси-ссылку.
3.  **Использовать `AopContext.currentProxy()`**: получить текущий прокси и вызвать метод через него (требует `@EnableAspectJAutoProxy(exposeProxy = true)`).
4.  **Перейти на AspectJ** (без прокси): режим `@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)` компилирует/загружает аспекты в байт-код, и self-invocation работает.

На практике чаще всего выбирают **разделение на разные бины** как наиболее чистый архитектурный подход.

```java
// ✅ Решение 1: Разделить на разные бины
@Service
public class OrderService {

    private final OrderTransactionService transactionService;

    public OrderService(OrderTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void createOrder(Order order) {
        // Вызов через прокси другого бина — @Transactional сработает
        transactionService.saveOrder(order);
    }
}

@Service
public class OrderTransactionService {

    @Transactional
    public void saveOrder(Order order) {
        // Транзакция будет открыта
        orderRepo.save(order);
    }
}

// ✅ Решение 2: Self-injection через @Lazy
@Service
public class OrderService {

    @Autowired
    @Lazy
    private OrderService self; // Внедряем прокси самого себя

    public void createOrder(Order order) {
        self.saveOrder(order); // Вызов через прокси
    }

    @Transactional
    public void saveOrder(Order order) {
        orderRepo.save(order);
    }
}
```


### 20. Что такое автоконфигурация в Spring Boot

**Автоконфигурация** — это механизм Spring Boot, который автоматически настраивает приложение на основе **наличия классов в classpath**, **существующих бинов** и **свойств конфигурации**. Вместо ручного объявления каждого бина (DataSource, TransactionManager, ViewResolver и т.д.) Spring Boot анализирует зависимости и применяет разумные настройки по умолчанию, следуя принципу «**convention over configuration**». Условия применения автоконфигураций задаются через `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` и другие.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart 
    A["@SpringBootApplication"] --> B["@EnableAutoConfiguration"]
    B --> C["AutoConfigurationImportSelector"]
    C --> D["Read AutoConfiguration.imports<br/>(all JARs in classpath)"]
    D --> E["~150 candidates collected"]
    E --> F["@Conditional filters<br/>(OnClass, OnProperty, OnWebApplication...)"]
    F --> G["Ordering: @AutoConfigureBefore/After"]
    G --> H["ConfigurationClassParser<br/>registers surviving beans"]
    H --> I[BeanDefinitionRegistry]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A,B n0
    class C,D n2
    class E n1
    class F n3
    class G n1
    class H,I n2
```

**Как работает «под капотом»**:

1. **`@EnableAutoConfiguration`** на `@SpringBootApplication` триггерит `@Import(AutoConfigurationImportSelector.class)`.
2. **`AutoConfigurationImportSelector`** вызывает `getAutoConfigurationEntry()`, который:
   - Читает файл **`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`** (Spring Boot 3.x) или **`META-INF/spring.factories`** (Spring Boot 2.x) из **каждого** JAR в classpath. Формат: `org.springframework.boot.autoconfigure.EnableAutoConfiguration=class1,class2,...`.
   - Собирает **все** кандидаты на автоконфигурацию (в Spring Boot 3.x — ~150 классов: `WebMvcAutoConfiguration`, `DataSourceAutoConfiguration`, `JpaAutoConfiguration`, `SecurityAutoConfiguration` и т.д.).
   - Применяет **фильтры** (`@ConditionalOnClass`, `@ConditionalOnWebApplication` и т.д.) — большинство кандидатов отбрасывается сразу (нет класса в classpath → не применяется).
   - Упорядочивает оставшиеся по `@AutoConfiguration(before=..., after=...)` / `@AutoConfigureBefore` / `@AutoConfigureAfter`.
3. **`ConfigurationClassParser`** обрабатывает оставшиеся `@Configuration`-классы (уже с `@Conditional`):
   - Для каждого `@Bean`-метода проверяет `@Conditional`-аннотации.
   - **`@ConditionalOnMissingBean`** — проверяет, уже ли пользователь определил бин этого типа. Если да — **не** регистрирует автоконфигурацию (пользователь имеет приоритет).
   - **`@ConditionalOnProperty`** — проверяет значение в `Environment` (application.properties, env vars, args).
4. **BeanDefinitionRegistry** регистрирует прошедшие фильтрацию бины в контекст.

**Ключевой принцип**: автоконфигурация **никогда** не перетирает пользовательские бины. `@ConditionalOnMissingBean` гарантирует, что если пользователь определил свой `DataSource` — автоконфигурация Spring Boot **не создаст** свой.

```java
// Пример: что происходит при добавлении spring-boot-starter-web
// 1. В classpath появляются: spring-web, spring-webmvc, tomcat-embed-core, jackson
// 2. AutoConfigurationImportSelector находит: WebMvcAutoConfiguration, HttpMessageConvertersAutoConfiguration, ...
// 3. @ConditionalOnClass(DispatcherServlet.class) → true (spring-webmvc в classpath)
// 4. @ConditionalOnWebApplication(type = SERVLET) → true
// 5. @ConditionalOnMissingBean(DispatcherServlet.class) → true (пользователь не определил)
// 6. Result: Spring Boot автоматически создаёт DispatcherServlet, ViewResolver, MessageConverters
```


### 21. Как работает @SpringBootApplication

`@SpringBootApplication` — это **составная аннотация**, объединяющая три ключевые аннотации:
- **`@Configuration`**: помечает класс как источник определений бинов.
- **`@EnableAutoConfiguration`**: включает механизм автоконфигурации Spring Boot.
- **`@ComponentScan`**: запускает сканирование компонентов в пакете, где находится главный класс, и во всех подпакетах.

Размещение главного класса в **корневом пакете** проекта гарантирует, что `@ComponentScan` найдёт все компоненты приложения.

```java
@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```

Можно разложить составную аннотацию на её части:

```java
@Configuration
@EnableAutoConfiguration
@ComponentScan
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```


### 22. Что такое starter в Spring Boot

**Starter** — это набор удобных зависимостей, который можно добавить в проект (через Maven/Gradle) и получить **готовый набор библиотек** для определённой функциональности (web, JPA, security, test и т.д.). Starter избавляет от необходимости вручную подбирать совместимые версии библиотек.

Например, `spring-boot-starter-web` подтягивает Spring MVC, встроенный Tomcat, Jackson и всё необходимое для создания REST-приложения. Автоконфигурация затем автоматически настраивает компоненты на основе присутствующих starter'ов.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```groovy
// build.gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```


### 23. Что делает аннотация @ComponentScan

`@ComponentScan` указывает Spring, в каких **пакетах** искать компоненты (классы с `@Component` и его специализациями: `@Service`, `@Repository`, `@Controller`), чтобы зарегистрировать их как бины. Без указания пакетов сканируется пакет класса, на котором стоит аннотация, и все его подпакеты. `@SpringBootApplication` уже включает `@ComponentScan`, поэтому в типичном Spring Boot-приложении отдельно её указывать не нужно.

```java
@Configuration
@ComponentScan("com.example.app") // ❌ явное указание — обычно не нужно
public class AppConfig {
    // Spring сканирует com.example.app и все подпакеты
}

@SpringBootApplication // ✅ уже включает @ComponentScan — корневой пакет сканируется автоматически
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```


### 24. Что такое @Configuration класс

`@Configuration` — это аннотация, помечающая класс как **источник определений бинов** для Spring-контекста. Внутри такого класса методы, помеченные `@Bean`, возвращают объекты, которые регистрируются как бины. `@Configuration`-классы сами являются бинами и обрабатываются контейнером особым образом: вызовы `@Bean`-методов внутри класса перехватываются (через CGLIB-прокси), чтобы гарантировать, что возвращается **один и тот же экземпляр** бина (singleton), даже если метод вызывается несколько раз.

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return DataSourceBuilder.create().url("jdbc:postgresql://localhost/db").build();
    }

    @Bean
    public JdbcTemplate jdbcTemplate(DataSource ds) { // ✅ получает бин dataSource()
        return new JdbcTemplate(ds);
    }

    // ✅ CGLIB-прокси: вызов dataSource() внутри класса возвращает один и тот же экземпляр
}
```


### 25. В чём разница между @Component, @Service, @Repository, @Controller

Все четыре аннотации — это **специализации `@Component`**, и все они регистрируют класс как Spring-бин. Разница — в **семантике** и **дополнительном поведении**:
- **`@Component`**: общая аннотация для любого Spring-управляемого компонента.
- **`@Service`**: помечает компонент **бизнес-слоя** (service layer). Дополнительного поведения не добавляет, но улучшает читаемость и семантику.
- **`@Repository`**: помечает компонент **слоя доступа к данным** (DAO). Добавляет **автоматическую трансляцию** исключений persistence-слоя в `DataAccessException` Spring.
- **`@Controller`**: помечает компонент **веб-слоя** (контроллер Spring MVC). Дополнительно связывает класс с механизмом обработки HTTP-запросов.

Рекомендуется использовать специализированные аннотации вместо `@Component`, чтобы явно обозначить роль класса.

```java
@Repository
public class UserRepository {
    // ✅ трансляция JPA-исключений в DataAccessException
}

@Service
public class UserService {
    // ✅ бизнес-слой — нет дополнительного поведения, только семантика
}

@Controller
public class UserController {
    // ✅ веб-слой — обработка HTTP-запросов
}
```


### 26. Что делает аннотация @Autowired

`@Autowired` — аннотация Spring, указывающая контейнеру **внедрить зависимость** в поле, конструктор или setter. По умолчанию внедрение происходит **по типу** (`byType`): Spring ищет бин, тип которого соответствует требуемому. Если подходящий бин не найден, по умолчанию выбрасывается `NoSuchBeanDefinitionException` (можно изменить через `required = false`). Может применяться к конструкторам, полям, setter-методам и методам конфигурации.

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    // ✅ внедрение через конструктор — предпочтительный способ
    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    // ❌ внедрение в поле — хуже для тестирования
    // @Autowired
    // private PaymentService paymentService;
}
```


### 27. Что делать, если есть несколько бинов одного типа

Если в контейнере есть **несколько бинов** одного типа, `@Autowired` по типу не может выбрать один и выбрасывает `NoUniqueBeanDefinitionException`. Решения:
- Использовать **`@Qualifier("beanName")`** вместе с `@Autowired`, чтобы указать **имя** нужного бина.
- Использовать **`@Primary`** на одном из бинов, чтобы сделать его кандидатом по умолчанию.
- Внедрять **коллекцию** (`List<MyService>`, `Map<String, MyService>`), чтобы получить все бины этого типа и выбрать нужный вручную.

```java
@Service
public class ReportService {

    // ✅ @Qualifier — выбор по имени
    @Autowired
    @Qualifier("pdfReportGenerator")
    private ReportGenerator reportGenerator;

    // ✅ @Primary — кандидат по умолчанию
    // (на одном из бинов ReportGenerator стоит @Primary)

    // ✅ Внедрение всех бинов — Map имя → бин
    @Autowired
    private Map<String, ReportGenerator> allGenerators;
}
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["@Autowired DataSource"] --> B{Multiple beans?}
    B -->|"No — single"| C[Inject by type]
    B -->|"Yes"| D{Resolution strategy}
    D -->|"@Qualifier(name)"| E[Inject named bean]
    D -->|"@Primary"| F[Inject @Primary bean]
    D -->|"List / Map"| G[Inject all beans]
    D -->|"None"| H[NoUniqueBeanDefinitionException]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B,D n2
    class C,E,F,G n1
    class H n3
```


### 28. Что такое @Qualifier

`@Qualifier` — аннотация, которая используется **совместно с `@Autowired`** (или `@Inject`) для уточнения, **какой именно бин** должен быть внедрён, когда кандидатов несколько. Значением аннотации является **имя бина** (или его qualifier). Это позволяет разрешить неоднозначность, возникающую при наличии нескольких бинов одного типа. Qualifier может быть как строкой, так и кастомным аннотированным типом.

```java
@Service
public class NotificationService {

    // ✅ @Qualifier по имени бина
    @Autowired
    @Qualifier("emailNotifier")
    private Notifier notifier;

    // ✅ @Qualifier по кастомному qualificator
    @Autowired
    @Qualifier("sms")
    private Notifier smsNotifier;
}

@Component
@Qualifier("email") // ✅ кастомный qualifier
public class EmailNotifier implements Notifier {
    // ...
}
```


### 29. Что такое profiles в Spring

**Profiles** — это механизм Spring, позволяющий **логически группировать** определения бинов и конфигурации и **активировать их только в определённых средах** (например, `dev`, `test`, `prod`). Компоненты или конфигурационные классы, помеченные `@Profile("prod")`, регистрируются только тогда, когда профиль `prod` активен. Активные профили задаются через `spring.profiles.active` (в `application.properties`, переменной окружения или аргументе командной строки). Это позволяет иметь разные настройки (URL базы данных, уровни логирования, заглушки внешних сервисов) для разных сред без изменения кода. Поддерживаются выражения: `@Profile({"dev","test"})` (активен любой из), `@Profile("!prod")` (активен, если `prod` не активен).

```java
// Разные DataSource для разных сред — @Profile на @Bean-методах
@Configuration
public class DataSourceConfig {

    @Bean
    @Profile("dev")
    public DataSource devDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://localhost:5432/app_dev")
            .username("dev")
            .password("dev")
            .build();
    }

    @Bean
    @Profile("prod")
    public DataSource prodDataSource() {
        return DataSourceBuilder.create()
            .url(System.getenv("DB_URL"))
            .username(System.getenv("DB_USER"))
            .password(System.getenv("DB_PASS"))
            .build();
    }
}

// Запуск с активным профилем:
// java -jar app.jar --spring.profiles.active=dev
// → зарегистрируется только devDataSource()
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["--spring.profiles.active=dev"] --> B{Profile active?}
    B -->|"dev"| C[DevDataSourceConfig registered]
    B -->|"prod"| D[ProdDataSourceConfig registered]
    B -->|"other"| E[No DataSource config from profiles]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n3
    class C n1
    class D n2
    class E n1
```


### 30. Какие propagation-режимы транзакций есть в @Transactional

`@Transactional` управляет не только тем, будет ли транзакция, но и тем, как она соотносится с уже активной транзакцией. Параметр `propagation` определяет это поведение:

- **`REQUIRED`** (по умолчанию): если транзакция активна — присоединиться к ней; если нет — создать новую. Самый частый случай.
- **`REQUIRES_NEW`**: всегда создать новую транзакцию, даже если уже есть активная. Предыдущая — приостанавливается. Используется, когда нужно записать данные независимо от внешнего отката (например, аудиторский лог — должен сохраниться, даже если бизнес-операция откачется).
- **`NESTED`**: создать вложенную транзакцию через SAVEPOINT. Откат вложенной — откатить до SAVEPOINT, внешний продолжается.
- **`SUPPORTS`**: если есть транзакция — работать в ней; если нет — работать без.
- **`NOT_SUPPORTED`**: приостановить текущую и работать без транзакции.
- **`MANDATORY`**: обязательно работать в транзакции, если её нет — выбросить `TransactionRequiredException`.
- **`NEVER`**: обязательно работать без транзакции, если она есть — выбросить.

```java
@Transactional
public void createOrder(Order order) {
    // REQUIRED — работаем в этой транзакции
    orderRepo.save(order);
    // REQUIRES_NEW — новая транзакция: audit сохранится даже если createOrder откатится
    auditService.recordOrderCreated(order.getId());
    // Если здесь произойдёт unchecked exception — order не сохранится,
    // НО audit уже закоммичен (REQUIRES_NEW)
    paymentService.charge(order.getTotal());
}

@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordOrderCreated(Long orderId) {
        auditRepo.save(new AuditEvent("ORDER_CREATED", orderId));
    }
}
```

**REQUIRED** (по умолчанию):

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method call] --> B{TX active?}
    B -->|Yes| C[Join existing TX]
    B -->|No| D[Create new TX]
    C --> E[Work]
    D --> E
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n1
    class E n0
```

**REQUIRES_NEW**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Outer TX active] --> B[Suspend outer TX]
    B --> C[Create new TX]
    C --> D["Work + commit independently"]
    D --> E[Resume outer TX]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n1
    class D n2
    class E n0
```

**NESTED**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Outer TX] --> B[SAVEPOINT sp1]
    B --> C[Nested work]
    C --> D{Error?}
    D -->|No| E[RELEASE sp1]
    D -->|Yes| F[ROLLBACK TO sp1]
    F --> G[Outer TX continues]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n1
    class D n3
    class E n2
    class F n2
    class G n0
```

**SUPPORTS**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method call] --> B{TX active?}
    B -->|Yes| C[Join existing TX]
    B -->|No| D[Work without TX]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n0
```

**NOT_SUPPORTED**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Outer TX active] --> B[Suspend outer TX]
    B --> C[Work without TX]
    C --> D[Resume outer TX]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n2
    class D n0
```

**MANDATORY**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method call] --> B{TX active?}
    B -->|Yes| C[Join existing TX]
    B -->|No| D[Throw TransactionRequiredException]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n3
```

**NEVER**:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method call] --> B{TX active?}
    B -->|No| C[Work without TX]
    B -->|Yes| D[Throw IllegalTransactionStateException]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n3
```


### 31. Что такое isolation level и как его задать через @Transactional

Isolation level (уровень изоляции) определяет, как параллельно выполняющиеся транзакции видят изменения друг друга. В `@Transactional` задаётся параметром `isolation`:

- **`ISOLATION_DEFAULT`** (по умолчанию) — уровень, установленный в БД.
- **`ISOLATION_READ_UNCOMMITTED`** — читает недозволенные данные (dirty read). Почти не используется.
- **`ISOLATION_READ_COMMITTED`** — читает только закоммиченные данные. **По умолчанию в PostgreSQL**.
- **`ISOLATION_REPEATABLE_READ`** — все SELECT в одной транзакции видят один снимок. **По умолчанию в MySQL (InnoDB)**.
- **`ISOLATION_SERIALIZABLE`** — полная изоляция, максимум корректности, минимум параллелизма.

**Для собеса:** PostgreSQL по умолчанию `READ_COMMITTED` (каждый SELECT видит данные на момент начала SELECT), MySQL (InnoDB) по умолчанию `REPEATABLE_READ` (все SELECT в TX видят снимок на момент первого SELECT). Разница важна при мигрировании между БД.

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public BigDecimal calculateInventory(String warehouseId) {
    // Все SELECT внутри этой транзакции увидят одинаковое состояние inventory
    return inventoryRepo.sumByWarehouse(warehouseId);
}

@Transactional(isolation = Isolation.SERIALIZABLE)
public void transferInventory(String from, String to, int qty) {
    // Максимальная корректность — но возможны serialization_failure при конфликте
    inventoryRepo.decrement(from, qty);
    inventoryRepo.increment(to, qty);
}
```


### 32. Что делает readOnly = true в @Transactional

`readOnly = true` — оптимизация для методов, которые только читают данные. Влияет на **три уровня** одновременно:

**1. Уровень JDBC (Connection/Statement)**:
- `Connection.setReadOnly(true)` — сообщает БД, что транзакция только на чтение.
- **PostgreSQL**: не пишет в WAL (Write-Ahead Log) — меньше I/O, быстрее commit. Не берёт `ROW EXCLUSIVE` lock (берёт только `ACCESS SHARE` — не блокирует другие читальщики).
- **MySQL (InnoDB)**: не записывает в redo log, не берёт write-блокировки. Оптимизирует query plan (может использовать read-only index scan вместо index + heap).
- **H2 / HSQLDB** (in-memory): минимальный эффект (данные в памяти), но семантика сохраняется.

**2. Уровень JPA/Hibernate (Persistence Context)**:
- **Dirty checking выключен**: Hibernate **не** сканирует сущности в Persistence Context при flush. В нормальном режиме Hibernate при каждом `flush()` сравнивает текущее состояние сущности с snapshot (initial state) — это O(N) сравнений. При `readOnly = true` эта проверка **пропускается** — экономия CPU и памяти.
- **Оптимизация загрузки**: Hibernate может использовать `SELECT ... FOR NONE` вместо `SELECT ... FOR UPDATE` (не берёт pessimistic lock).
- **L2 Cache (Second Level Cache)**: при `readOnly = true` Hibernate может кэшировать сущности в L2-кэше (EHCache, Infinispan), потому что гарантировано, что они не изменятся в рамках этой транзакции. В write-режиме кэширование рискованно (могут измениться).
- **Fetch optimization**: Hibernate может агрессивнее использовать batch fetching и join fetching, потому что не нужно отслеживать изменения.

**3. Уровень семантики (для разработчика и ревью)**:
- Явно показывает, что метод **не должен** изменять состояние.
- Если внутри `readOnly = true` метода кто-то вызовет `save()` / `remove()` — Hibernate **не** выполнит запись (в PostgreSQL — ошибка `read-only transaction`, в Hibernate — silently ignored или exception при flush).
- Упрощает code review: видно, что это read-only операция.

**Когда НЕ использовать `readOnly = true`**:
- Если метод **может** модифицировать данные (даже редко) — не ставь `readOnly`.
- Если метод вызывает другие сервисы, которые пишут в БД — не ставь `readOnly` (или убедись, что они используют `REQUIRES_NEW`).
- Если используется **pessimistic locking** (`@Lock(PESSIMISTIC_WRITE)`) — конфликтует с `readOnly`.

```java
@Service
public class OrderService {
    // ❌ Неправильно: метод только читает, но транзакция «на запись»
    @Transactional
    public List<Order> findRecentOrders() {
        return orderRepo.findRecent();
    }

    // ✅ Правильно: readOnly — оптимизация + семантика
    @Transactional(readOnly = true)
    public List<Order> findRecentOrders() {
        return orderRepo.findRecent();
    }

    // ✅ Правильно: readOnly для сложного read-only запроса с join'ами
    @Transactional(readOnly = true)
    public Map<Long, List<OrderItem>> getOrderItemsWithDetails(List<Long> orderIds) {
        // Hibernate не делает dirty checking для 1000+ сущностей
        // PostgreSQL не пишет WAL, не берёт write-locks
        return orderItemRepo.findByOrderIdIn(orderIds).stream()
            .collect(Collectors.groupingBy(OrderItem::getOrderId));
    }
}
```


### 33. Как задать timeout для @Transactional

Параметр `timeout` (в секундах) ограничивает время жизни транзакции. Если транзакция не завершилась за отведённое время — Spring откатывает её и выбрасывает `TransactionTimedOutException`. Полезно для защиты от «висящих» транзакций (зависшие внешние сервисы, медленные SQL-запросы).

Timeout начинает отсчёт с момента создания транзакции (или присоединения к ней). Если метод вызывается из другой транзакции с более коротким timeout — используется **меньший** из двух.

```java
@Transactional(timeout = 5) // 5 секунд
public void callExternalPayment(String orderId) {
    // Если внешний платёжный сервис завис на 10 сек — транзакция откатится
    // через 5 сек, освобождая блокировки БД
    externalPaymentClient.charge(orderId);
    orderRepo.markPaid(orderId);
}

// Таймаут на уровне класса
@Transactional(timeout = 30)
public class OrderService {
    // Все @Transactional-методы будут ограничены 30 сек
    public void processOrder(Order order) {
        // ...
    }
}
```


### 34. Как @Transactional ведёт себя с @Async

`@Async` и `@Transactional` работают вместе, но важно понимать, **в каком потоке** создаётся транзакция:
- **`@Async` + `@Transactional` на одном методе**: метод выполняется в **async-потоке** (из пула), транзакция создаётся **в этом же async-потоке**. Вызывающий поток не участвует в TX.
- **`@Transactional` на вызывающем методе + `@Async` на вызываемом**: TX создаётся в **вызывающем (основном) потоке**. Async-метод выполняется в другом потоке — **без** транзакции (если `@Transactional` не стоит на нём).
- **Само-вызов @Async не работает** — как и @Transactional (прокси не участвует).
- **Типичный паттерн**: `@Async` на оркестраторе, `@Transactional` на каждом шаге отдельно — чтобы одна ошибка не откатывала весь async-поток.

```java
@Service
public class OrderEventService {
    @Async
    public void processOrderCreated(OrderCreatedEvent event) {
        // Каждый шаг — своя транзакция, каждая независима
        notifyService.notify(event.getOrderId());        // своя транзакция
        inventoryService.reserve(event.getOrderId());   // своя транзакция
        analyticsService.track(event.getOrderId());     // своя транзакция
    }
}

@Service
public class NotifyService {
    @Transactional
    public void notify(Long orderId) {
        // Если этот шаг упадёт — только он откатится, остальные выполнятся
        notificationRepo.save(new Notification(orderId, "ORDER_CREATED"));
    }
}
```

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Main thread] -->|"@Async"| B[Thread-1 from pool]
    B --> C["notify() — own TX"]
    B --> D["reserve() — own TX"]
    B --> E["track() — own TX"]
    C -->|fail| F[Only notify rolls back]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n1
    class E n1
    class F n3
```


### 35. Что происходит, если в @Transactional-метод пробросить checked exception

По умолчанию `@Transactional` откатывает транзакцию **только при unchecked исключениях** (`RuntimeException`, `Error`). Checked exceptions (`Exception` и его наследники) **не вызывают откат** — транзакция успешно завершается (`commit`), что часто является багом.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Method throws] --> B{Exception type}
    B -->|"RuntimeException"| C["ROLLBACK (default)"]
    B -->|"Checked (no rollbackFor)"| D[COMMIT — bug!]
    B -->|"Checked (rollbackFor set)"| E[ROLLBACK]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n3
    class E n1
```

Решение: явно указать, какие исключения должны вызывать откат:
- **`rollbackFor = MyException.class`** — откат при этом исключении.
- **`noRollbackFor = MyException.class`** — НЕ откатывать при этом исключении (редко используется).

```java
@Transactional(rollbackFor = PaymentException.class)
public void pay(Order order) throws PaymentException {
    // PaymentException — checked exception
    // Без rollbackFor транзакция бы закоммитилась, а order был бы частично сохранён
    orderRepo.save(order);
    if (paymentClient.charge(order.getTotal()) == 0) {
        throw new PaymentException("Недостаточно средств");
    }
    orderRepo.markPaid(order.getId());
}
```


### 36. Как работает порядок advice в AOP и как его контролировать

Когда к методу применяется несколько advice (например, `@Around` для логирования + `@Around` для метрик + `@After` для аудита), они выполняются в определённом порядке. Spring управляет этим через:
- **`@Order`** на аспекте: меньший номер — более высокий приоритет (выполняется первым при входе, последним при выходе).
- **`Ordered`** интерфейс: аналог `@Order`, но через реализацию.
- **Без явного порядка**: Spring определяет порядок по алфавиту имени класса (нестабильно — лучше всегда явный).

Порядок для `@Around` (самый частый advice):
1. **Вход**: advice с меньшим `@Order` выполняется первым (оборачивает снаружи).
2. **Выход**: advice с меньшим `@Order` выполняется последним (самый внешний).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["@Order(1) Logging — in"] --> B["@Order(2) Metrics — in"]
    B --> C[Target method]
    C --> D["@Order(2) Metrics — out"]
    D --> E["@Order(1) Logging — out"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n2
    class D n1
    class E n0
```

```java
@Aspect
@Order(1) // Выполняется первым при входе, последним при выходе
public class LoggingAspect {
    @Around("execution(* com.example.service..*(..))")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        Object result = pjp.proceed();
        log.info("{} took {} ms", pjp.getSignature(), (System.nanoTime() - start) / 1_000_000);
        return result;
    }
}

@Aspect
@Order(2) // Внутренний — выполняется вторым при входе, первым при выходе
public class MetricsAspect {
    @Around("execution(* com.example.service..*(..))")
    public Object metric(ProceedingJoinPoint pjp) throws Throwable {
        try {
            return pjp.proceed();
        } finally {
            metricsRegistry.increment(pjp.getSignature().toShortString());
        }
    }
}
```


### 37. Какие pointcut-выражения поддерживает Spring AOP

Pointcut (срез) — выражение, определяющее, какие методы перехватываются. Основные виды:

- **`execution(...)`** — по сигнатуре метода:
  ```
  execution(* com.example.service..*(..))    — все методы в package service и подпакетах
  execution(public int com.example.*.get*(..)) — public int get*() в классах уровня example
  execution(* save*(..))                    — все методы, начинающиеся с save
  ```
- **`within(...)`** — все методы внутри класса:
  ```
  within(com.example.service..*)             — все методы всех классов в package service
  ```
- **`@annotation(...)`** — методы с конкретной аннотацией:
  ```
  @annotation(com.example.Auditable)         — все методы с @Auditable
  ```
- **`args(...)`** — по типам параметров:
  ```
  args(java.lang.String, ..)                 — методы, первый параметр — String
  ```
- **`this(...)` / `target(...)`** — по типу прокси / целевого объекта.
- **Комбинирование**: `&&` (AND), `||` (OR), `!` (NOT).

```java
@Aspect
public class AuditAspect {
    // Методы с @Audit в package com.example + методы save*() в repo
    @Pointcut("@annotation(com.example.Audit) || execution(* com.example.repo..save*(..))")
    public void auditPointcut() {}

    @AfterReturning(pointcut = "auditPointcut()", returning = "result")
    public void audit(JoinPoint jp, Object result) {
        log.info("AUDIT: {} returned {}", jp.getSignature(), result);
    }
}
```


### 38. Чем Spring AOP отличается от AspectJ

Spring AOP и AspectJ реализуют одну идею (aspect-oriented programming), но технически разные:

| | Spring AOP | AspectJ |
|---|---|---|
| **Механизм** | Proxy (JDK dynamic proxy или CGLIB) | Compile-time / load-time weaving |
| **Pointcut** | Только **вызовы методов** | Любые **join points**: вызовы, поля, конструкторы |
| **Self-invocation** | Не работает (прокси обходятся) | Работает (вшит в байт-код) |
| **Настройка** | `@EnableAspectJAutoProxy` | AspectJ compiler (`ajc`) или load-time weaving |
| **Зависимость** | Spring AOP (легкий) | aspectjrt + aspectjweaver |
| **Производительность** | Небольшой overhead (прокси) | Нулевой overhead (вшит в байт-код) |
| **Сложность** | Проще | Сложнее (нужен aspectj-компилер) |

Для 95% задач Spring AOP достаточно. AspectJ нужен, когда:
- Нужны pointcut на поля/конструкторы.
- Self-invocation должна работать.
- Нужен нулевой overhead на горячих путях.

```java
// Spring AOP — прокси, self-invocation не работает
@Service
public class OrderService {
    @Transactional
    public void createOrder(Order order) {
        // ❌ self-invocation: @Transactional не сработает
        validateAndSave(order);
    }

    @Transactional
    private void validateAndSave(Order order) {
        // Проги не участвует — транзакция не создаётся
        orderRepo.save(order);
    }
}

// AspectJ — weaving в байт-код, self-invocation работает
// Требуется aspectj-компилер (ajc) или load-time weaving
@Aspect
public class TransactionAspect {
    @Around("execution(* com.example.service..*(..))")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        // ✅ self-invocation работает — advice вшит в байт-код
        return pjp.proceed();
    }
}
```


### 39. Как использовать @Aspect и @Order в одном классе

Можно объединить несколько advice в одном аспекте и управлять порядком внутри:

```java
@Aspect
@Order(1)
public class OrderProcessingAspect {

    @Pointcut("execution(* com.example.service..create*(..))")
    public void createOrderPointcut() {}

    // Логирование — самый внешний слой
    @Around("createOrderPointcut()")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        log.info("Creating order: {}", pjp.getArgs()[0]);
        return pjp.proceed();
    }

    // Метрики — после логирования
    @AfterReturning(pointcut = "createOrderPointcut()", returning = "result")
    public void metric(JoinPoint jp, Object result) {
        metricsRegistry.increment("order.created");
    }

    // Обработка ошибок — самый внутренний
    @AfterThrowing(pointcut = "createOrderPointcut()", throwing = "ex")
    public void onException(JoinPoint jp, Throwable ex) {
        log.error("Order creation failed", ex);
        metricsRegistry.increment("order.created.error");
    }
}
```


### 40. В чём разница между @Value и @ConfigurationProperties

- **`@Value("${key}")`**: внедряет **одну конкретную** настройку в поле или параметр конструктора. Подходит для простых случаев (одна строка, один число). Поддерживает выражения с дефолтами: `@Value("${app.timeout:30}")`.
- **`@ConfigurationProperties`**: **привязывает** целое дерево настроек из `application.properties`/`yml` к типу (POJO или record). Поддерживает **binding** (связывание) иерархических свойств, валидацию (`@Validated` + JSR-303), prefix.

```java
// @Value — одна настройка
@Component
public class App {
    @Value("${app.timeout:30}")
    private int timeout;
}

// @ConfigurationProperties — дерево настроек
@ConfigurationProperties(prefix = "app")
@Validated
public record AppConfig(
    @NotNull String name,
    @Min(1) @Max(300) int timeout,
    @Valid Pool pool
) {}

@Configuration
@EnableConfigurationProperties(AppConfig.class)
public class AppConfigRegistrar {}

// application.properties:
// app.name=my-app
// app.timeout=60
// app.pool.max-size=20
// app.pool.timeout=30
```


### 41. Как работает binding и relaxed binding в @ConfigurationProperties

**Relaxed binding** — механизм Spring Boot, позволяющий указывать одно и то же свойство разными способами записи. Все следующие формы эквивалентны для `app.maxConnections`:

```
app.maxConnections=100
app.max-connections=100
app.max_connections=100
app.MAXCONNECTIONS=100
```

Правила:
- **`application.properties`**: `app.max-connections=100` или `app.maxConnections=100` — оба работают.
- **`application.yml`**: `app.maxConnections: 100` или `app.max-connections: 100` — оба работают.
- **Переменные окружения**: `APP_MAX_CONNECTIONS=100` (капс + подчёркивание).
- **Аргументы командной строки**: `--app.max-connections=100`.

Binding (связывание) происходит через `Binder` API: Spring преобразует плоскую иерархию свойств (`app.pool.max-size`) в вложенную структуру (`AppConfig.Pool.maxSize`).

```java
@ConfigurationProperties(prefix = "app")
public record AppConfig(String name, Pool pool) {
    public record Pool(int maxSize, int timeout) {}
}

// application.yml:
// app:
//   name: my-app
//   pool:
//     max-size: 20      # → AppConfig.Pool.maxSize = 20
//     timeout: 30       # → AppConfig.Pool.timeout = 30
```

### 42. Какие @Conditional аннотации есть и когда их использовать

`@Conditional` — механизм Spring Boot, позволяющий регистрировать бин только при выполнении определённого условия. Условия проверяются **в момент парсинга** `@Configuration`-классов (до создания бинов), через `ConfigurationCondition` → `ConditionEvaluator`.

**Основные аннотации**:

| Аннотация | Проверяет | Типичное использование |
|-----------|-----------|----------------------|
| `@ConditionalOnClass` | Класс в classpath (`ClassLoader.loadClass()`) | Автоконфигурация: «применяется только если библиотека добавлена» |
| `@ConditionalOnMissingClass` | Класс **нет** в classpath | Исключение: «не применять если библиотека есть» |
| `@ConditionalOnBean` | Бин уже зарегистрирован в `BeanFactory` | Зависимые конфигурации |
| `@ConditionalOnMissingBean` | Бин **не** зарегистрирован | **Самый частый**: «не перетирать пользовательский бин» |
| `@ConditionalOnProperty` | Значение в `Environment` (properties/env/args) | Feature flags: `app.feature.enabled=true` |
| `@ConditionalOnExpression` | SpEL-выражение → `true` | Сложные условия: `#{!env.getProperty('x').isEmpty()}` |
| `@ConditionalOnWebApplication` | Тип приложения: SERVLET / REACTIVE / ANY | Web-специфичные конфигурации |
| `@ConditionalOnNotWebApplication` | Приложение **не** web | CLI-специфичные конфигурации |
| `@ConditionalOnSingleCandidate` | Ровно один бин (или один `@Primary`) | Внедрение по типу без `@Qualifier` |

**Как проверяются «под капотом»**:

- **`@ConditionalOnClass`**: вызывает `ClassUtils.isPresent(className, classLoader)`. **Важно**: проверяет **наличие класса**, а не **бина**. Если JAR нет в classpath — условие `false`. Может быть `value` (positive) или `name` (string, для опциональных зависимостей, чтобы не ClassNotFoundException).
- **`@ConditionalOnMissingBean`**: вызывает `beanFactory.getBeanNamesForType(type)`. Если массив непустой — условие `false`. Проверяет **типы**, **имена** и **qualifiers** (можно указать `@ConditionalOnMissingBean(name = "myBean")` или `@ConditionalOnMissingBean(type = "com.example.MyService")`).
- **`@ConditionalOnProperty`**: вызывает `environment.getProperty(name)` и сравнивает с `havingValue` (или просто проверяет наличие, если `havingValue` не задан). Поддерживает `matchIfMissing = true` (условие `true` если свойство отсутствует).
- **`@ConditionalOnWebApplication`**: проверяет `WebApplicationType` (determined during `SpringApplication` startup: SERVLET если есть `DispatcherServlet` + `ServletContext`, REACTIVE если есть `RouterFunction` + `ReactiveWebServerApplicationContext`).

**Порядок проверки и ограничения**:
- `@Conditional` проверяется **однократно** при парсинге `@Configuration`. Если условие изменилось после — бин **не** пересоздаётся.
- `@ConditionalOnMissingBean` **чувствителен к порядку**: если два `@Configuration`-класса оба используют `@ConditionalOnMissingBean(DataSource.class)`, то кто **первый** в порядке парсинга — тот и победит. Для управления порядком используйте `@AutoConfigureBefore` / `@AutoConfigureAfter`.
- **Нельзя** использовать `@Conditional` на `@ComponentScan`-компонентах (только на `@Configuration` / `@Bean`).

```java
@Configuration
@ConditionalOnClass(RedisTemplate.class)
@ConditionalOnProperty(name = "app.redis.enabled", havingValue = "true", matchIfMissing = true)
public class RedisConfig {
    @Bean
    @ConditionalOnMissingBean(name = "redisTemplate")
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        return template;
    }

    @Bean
    @ConditionalOnSingleCandidate(StringRedisTemplate.class)
    public RedisCacheManager cacheManager(StringRedisTemplate template) {
        // Применяется только если есть ровно один StringRedisTemplate (или один @Primary)
        return RedisCacheManager.builder(template.getConnectionFactory()).build();
    }
}
```

### 43. Как работают PropertySource и их порядок

Spring Boot загружает свойства из нескольких источников в определённом порядке. Источник с **более высоким приоритетом** перетирает значения из источника с более низким:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    A["1. Command-line args (--key=value)"] -->|"overrides"| B["2. OS Environment Variables"]
    B -->|"overrides"| C["3. application-{profile}.properties"]
    C -->|"overrides"| D["4. application.properties"]
    D -->|"overrides"| E["5. @PropertySource"]
    E -->|"overrides"| F["6. Default properties"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n4 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n5 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n2
    class D n3
    class E n4
    class F n5
```

1. **Аргументы командной строки** (`--key=value`) — самый высокий приоритет.
2. **Переменные окружения** (`KEY=value`).
3. **`application-{profile}.properties`/`yml`** (для активного профиля).
4. **`application.properties`/`yml`**.
5. **`@PropertySource`** (в конфигурационных классах).
6. **Default properties** (в `spring-boot` — самые низкие).

```java
// src/main/resources/application.properties
app.name=dev-app
app.timeout=30

// src/main/resources/application-prod.properties
app.name=prod-app
app.timeout=60

// Запуск: java -jar app.jar --spring.profiles.active=prod --app.timeout=120
// Результат:
// app.name = prod-app        (из application-prod.properties)
// app.timeout = 120          (из аргументов командной строки — перетирает prod)
```

### 44. Как добавить свой PropertySource

Можно добавить собственный источник свойств через `@PropertySource`:

```java
@Configuration
@PropertySource("classpath:custom.properties")     // Файл в classpath
@PropertySource("file:/etc/app/external.properties") // Внешний файл
public class CustomConfig {
    // Spring добавит этот источник в PropertySources
}
```

Или программно через `Environment`:

```java
@Configuration
public class DynamicConfig {
    @Bean
    public PropertySource<?> dynamicProperties() {
        return new MapPropertySource("dynamic", Map.of(
            "app.feature.enabled", "true",
            "app.debug", "false"
        ));
    }
}
```

### 45. Что такое @ControllerAdvice и @ExceptionHandler

`@ControllerAdvice` — аннотация для **глобальной обработки исключений** во всех контроллерах. Вместо того чтобы оборачивать каждый endpoint в try-catch, вы объявляете один класс с `@ControllerAdvice` и методы `@ExceptionHandler` — Spring автоматически перехватывает выбрасываемые исключения и применяет соответствующий обработчик.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TD
    A[HTTP Request] --> B[Controller method]
    B --> C{Exception?}
    C -->|No| D[Normal response 200]
    C -->|Yes| E["@ControllerAdvice"]
    E --> F{"Match @ExceptionHandler<br/>(by exception type)"}
    F --> G["handleValidation → 400"]
    F --> H["handleNotFound → 404"]
    F --> I["handleGeneric → 500"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A,B n0
    class C,F n2
    class D n1
    class E n3
    class G,H,I n3
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Обработка валидационных ошибок (Bad Request)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Invalid input");
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
           .forEach(fe -> errors.put(fe.getField(), fe.getDefaultMessage()));
        pd.setProperty("errors", errors);
        return ResponseEntity.badRequest().body(pd);
    }

    // Обработка «не найдено»
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleNotFound(ResourceNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        pd.setTitle(ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(pd);
    }

    // Обработка всех остальных исключений
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGeneric(Exception ex) {
        log.error("Unexpected error", ex);
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.INTERNAL_SERVER_ERROR);
        pd.setTitle("Internal server error");
        pd.setProperty("traceId", MDC.get("traceId"));
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(pd);
    }
}
```

### 46. Что такое ProblemDetail (RFC 7807)

**ProblemDetail** — стандартная структура ошибок в HTTP (RFC 7807, «Application Error Problem Details»). В Spring Boot 3 это класс `org.springframework.http.ProblemDetail`, который сериализуется в JSON по стандарту:

```json
{
  "type": "https://example.com/errors/not-found",
  "title": "Resource not found",
  "status": 404,
  "detail": "Order with id 123 not found",
  "instance": "/api/orders/123",
  "traceId": "abc123"
}
```

Поля:
- **`type`** — URI, идентифицирующий тип проблемы.
- **`title`** — краткое описание.
- **`status`** — HTTP статус.
- **`detail`** — детали (опционально).
- **`instance`** — URI конкретного ресурса.
- **Дополнительные поля** — через `setProperty()`.

```java
@ExceptionHandler(OrderNotFoundException.class)
public ProblemDetail handleNotFound(OrderNotFoundException ex) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    pd.setType(URI.create("https://example.com/errors/order-not-found"));
    pd.setTitle("Order not found");
    pd.setProperty("orderId", ex.getOrderId());
    return pd;
}
```

### 47. Как работает Bean Validation (JSR 380) в Spring Boot

Bean Validation — стандарт JSR 380 (Hibernate Validator — референс-реализация) для декларативной валидации объектов. В Spring Boot используется через:
- **`@Valid` / `@Validated`** на параметрах контроллера — валидация при десериализации DTO.
- **`@Validated`** на уровне класса (в сочетании с `@ControllerAdvice`) — групповая валидация.
- **Группы валидации** (`@Validated(CreateGroup.class)`) — разные правила для разных операций.

```java
public record CreateOrderRequest(
    @NotNull @Positive Long productId,
    @Min(1) @Max(100) int quantity,
    @Email @Size(max = 255) String customerEmail,
    @Future LocalDateTime deliveryDate
) {}

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @PostMapping
    public ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrderRequest req) {
        // Если валидация не прошла — MethodArgumentNotValidException → @ExceptionHandler
        OrderDto result = orderService.create(req);
        return ResponseEntity.status(HttpStatus.CREATED).body(result);
    }
}
```

### 48. Что такое Actuator и как настроить endpoints

**Actuator** — модуль Spring Boot, который предоставляет **готовые эндпоинты для мониторинга и управления** приложением в production:
- **`/actuator/health`** — состояние приложения (UP/DOWN) + детализация по компонентам.
- **`/actuator/metrics`** — метрики (JVM, HTTP, DB, Kafka и т.д.).
- **`/actuator/info`** — информация (версия, git commit).
- **`/actuator/env`** — активные свойства (чувствительный — лучше закрыть).
- **`/actuator/beans`** — список всех бинов.
- **`/actuator/mappings`** — все URL-маппинги.
- **`/actuator/loggers`** — управление уровнями логирования в рантайме.

Настройка в `application.properties`:
```properties
# Включить нужные эндпоинты
management.endpoints.web.exposure.include=health,info,metrics
# Закрыть чувствительные
management.endpoints.web.exposure.exclude=env,beans
# Безопасность: авторизация для чувствительных
management.endpoint.health.show-details=when-authorized
management.endpoints.web.base-path=/internal/actuator
```

```java
// Кастомный health check
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        boolean up = paymentClient.ping();
        return up ? Health.up().withDetail("latencyMs", 42).build()
                  : Health.down().withDetail("reason", "timeout").build();
    }
}
```

### 49. Как настроить логирование в Spring Boot

Spring Boot использует **SLF4J** (API) + **Logback** (реализация) по умолчанию. Конфигурация через `logback-spring.xml` (специфично для Spring) или `application.properties`:

```properties
# application.properties
logging.level.root=INFO
logging.level.com.example.service=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.file.name=logs/app.log
logging.pattern.file=%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
```

```xml
<!-- logback-spring.xml (в src/main/resources) -->
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/app-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} [%X{traceId}] - %msg%n</pattern>
        </encoder>
    </appender>

    <logger name="com.example.service" level="DEBUG"/>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

**MDC (Mapped Diagnostic Context)** — механизм SLF4J для хранения контекста (traceId, userId, requestId) в каждом лог-записи. Заполняется через `MDC.put("traceId", ...)` и подставляется в pattern через `[%X{traceId}]`.

### 50. Как работает @Async и как настроить ExecutorService

`@Async` — аннотация для асинхронного выполнения методов. По умолчанию Spring использует `SimpleAsyncTaskExecutor` (создаёт новый поток для каждой задачи — **не рекомендуется** для production). Лучше настроить пул потоков:

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[Caller thread] -->|"@Async"| B[Thread pool<br/>core=10, max=20, queue=100]
    B --> C["Thread async-1: task A"]
    B --> D["Thread async-2: task B"]
    B --> E["Thread async-3: task C"]
    B -->|queue full| F["CallerRunsPolicy:<br/>run in caller thread"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C,D,E n1
    class F n3
```

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}

@Service
public class NotificationService {
    @Async("taskExecutor") // Явно указать имя пула
    public void sendEmail(String to, String subject) {
        // Выполняется в отдельном потоке из пула
        log.info("Sending email to {} (thread: {})", to, Thread.currentThread().getName());
        emailClient.send(to, subject);
    }
}
```

**Важные нюансы:**
- `@Async` работает только на **публичных** методах.
- Self-invocation не работает (прокси обходятся).
- Возвращает `CompletableFuture<T>` (или `Future<T>`), а не `T` — для получения результата.
- **Исключения** в @Async-методах теряются (никто не слушает `CompletableFuture`), если не перехвачены через `AsyncUncaughtExceptionHandler`.

```java
// Обработка исключений в @Async
@Bean
public AsyncUncaughtExceptionHandler asyncExceptionHandler() {
    return (throwable, method, params) ->
        log.error("Async method {} failed", method.getName(), throwable);
}
```

### 51. Что такое Spring Context и как работает его инициализация

**Spring ApplicationContext** — контейнер, который управляет жизненным циклом всех бинов приложения. При запуске Spring Boot происходит:

1. **Загрузка конфигурации**: `SpringApplication.run()` → создание `AnnotationConfigApplicationContext`.
2. **Component scanning**: поиск бинов по пакетам (`@ComponentScan`).
3. **Обработка `@Configuration`**: `ConfigurationClassParser` парсит классы, `PropertySourcesPlaceholderConfigurer` (BFP) обрабатывает `@PropertySource`/`@Value`-заглушки. CGLIB-прокси для `@Configuration`-классов (гарантия singleton для `@Bean`-методов).
4. **Регистрация бинов**: создание экземпляров, внедрение зависимостей (constructor injection на этапе instantiation, setter/field injection + `@Value` на этапе property population через `AutowiredAnnotationBeanPostProcessor`).
5. **Вызов хуков инициализации**: `@PostConstruct` (через `CommonAnnotationBeanPostProcessor`), `InitializingBean.afterPropertiesSet()`, custom init-method.
6. **BeanPostProcessor.postProcessAfterInitialization()**: применение AOP-прокси (`@Transactional`, `@Async`, `@Cacheable`).
7. **Приложение готово**: контроллеры слушают HTTP, сервисы готовы к работе.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TD
    A[SpringApplication.run] --> B[Load Configuration]
    B --> C[Component Scan]
    C --> D["Register @Configuration Classes"]
    D --> E[Instantiate Beans]
    E --> F[Inject Dependencies]
    F --> G[BeanPostProcessor Before Init]
    G --> H["@PostConstruct / afterPropertiesSet"]
    H --> I["BeanPostProcessor After Init<br/>AOP Proxies"]
    I --> J[Application Ready]
    J --> K[Web Server Starts]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n4 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n5 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n6 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n7 fill:#e5f7ed,stroke:#92c4ad,stroke-width:2px,color:#1f2937
    classDef n8 fill:#e5f7ed,stroke:#92c4ad,stroke-width:2px,color:#1f2937
    classDef n9 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n1
    class C n2
    class D n3
    class E n4
    class F n5
    class G n6
    class H n7
    class I n8
    class J n9
    class K n9
```

**Graceful shutdown**: при остановке (SIGTERM, `application.stop()`) Spring:
1. Останавливает принимать новые HTTP-запросы.
2. Даёт время активным запросам завершиться (`server.shutdown=graceful`).
3. Вызывает `@PreDestroy` для всех бинов.
4. Закрывает пулы потоков, соединения с БД, Kafka-консьюмеры.

```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

### 52. Как работают Spring Events (ApplicationEvent, @EventListener)

Spring Events — механизм внутрипроцессной коммуникации между бинами через события. Позволяет развязать компоненты: отправитель (publisher, публикующий) не знает о получателях (listeners, слушатели), а получатели не знают друг о друге.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[OrderService] -->|"publishEvent(OrderCreatedEvent)"| B[ApplicationContext]
    B -->|"@Order(1)"| C[FirstListener — sync, same thread]
    B -->|"@Order(2)"| D[SecondListener — sync, same thread]
    B -->|"@Order(3) + @Async"| E[AsyncListener — separate thread]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C,D n1
    class E n1
```

Компоненты:
- `ApplicationEvent` — базовый класс для событий. Начиная с **Spring Framework 4.2** можно публиковать **любой** `Object` через `publishEvent(Object)` (не только наследники `ApplicationEvent`).
- `ApplicationEventPublisher` — интерфейс для публикации событий (внедряется через `@Autowired`).
- `@EventListener` — аннотация для слушателей (метод, который вызывается при публикации события).
- `SmartApplicationListener` — интерфейс для продвинутых слушателей (контроль порядка, асинхронность).

Базовый пример:

```java
// 1. Определить событие (в Spring Boot 3+ можно использовать любой класс)
public record OrderCreatedEvent(Long orderId, BigDecimal total) {}

// 2. Публиковать событие
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    public OrderService(ApplicationEventPublisher eventPublisher) {
        this.eventPublisher = eventPublisher;
    }

    @Transactional
    public void createOrder(Order order) {
        orderRepo.save(order);
        // Публикация события — не знает о слушателях
        eventPublisher.publishEvent(new OrderCreatedEvent(order.getId(), order.getTotal()));
    }
}

// 3. Слушать событие
@Component
public class OrderCreatedListener {

    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        // Синхронный вызов в том же потоке, что и publishEvent()
        log.info("Order created: {}", event.orderId());
        sendNotification(event.orderId());
    }
}
```

Асинхронные события (с `@Async`):

```java
@Component
public class AsyncOrderListener {

    @Async("taskExecutor")  // Выполняется в отдельном потоке
    @EventListener
    public void onOrderCreatedAsync(OrderCreatedEvent event) {
        // Не блокирует основной поток
        log.info("Async: processing order {}", event.orderId());
        sendEmail(event.orderId());
    }
}
```

Порядок слушателей (`@Order`):

```java
@Component
@Order(1)  // Выполняется первым
public class FirstListener {
    @EventListener
    public void onEvent(OrderCreatedEvent event) {
        log.info("First listener");
    }
}

@Component
@Order(2)  // Выполняется вторым
public class SecondListener {
    @EventListener
    public void onEvent(OrderCreatedEvent event) {
        log.info("Second listener");
    }
}
```

Когда Spring Events, когда Kafka/Outbox:
- Spring Events: коммуникация внутри одного процесса (один Spring Context). Быстро, просто, нет сети.
- Kafka/Outbox: коммуникация между процессами (распределённые микросервисы). Надёжно, масштабируемо, но сложнее.

### 53. Что такое @TransactionalEventListener и когда его использовать

`@TransactionalEventListener` — слушатель, который вызывается только после успешного commit транзакции (или после rollback, если указано). Решает классическую проблему: если слушатель с `@EventListener` выполнился, а транзакция откатилась — данные несогласованны.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["@Transactional method"] --> B[save order + publishEvent]
    B --> C{TX result}
    C -->|"commit"| D["@TransactionalEventListener fires<br/>(AFTER_COMMIT)"]
    C -->|"rollback"| E["Listener NOT fired<br/>(event discarded)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A,B n0
    class C n2
    class D n1
    class E n3
```

Сценарий:
1. Метод `createOrder()` в транзакции: сохраняет заказ + публикует событие.
2. Если транзакция закоммитится — слушатель `@TransactionalEventListener` выполнится.
3. Если транзакция откатится — слушатель не выполнится (событие «потеряется»).

```java
@Component
public class OrderTransactionalListener {

    // Вызывается только после успешного commit
    @TransactionalEventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        // Транзакция уже закоммичена — данные в БД
        // Можно безопасно отправлять уведомления, вызывать внешние сервисы
        log.info("Order committed: {}", event.orderId());
        paymentService.charge(event.total());
    }

    // Вызывается после rollback (редко используется)
    @TransactionalEventListener(fallbackExecution = true)
    public void onOrderCreatedFallback(OrderCreatedEvent event) {
        // Если транзакция откатилась — можно выполнить «откатные» действия
        log.warn("Order rolled back: {}", event.orderId());
    }
}
```

Параметры `@TransactionalEventListener`:
- `fallbackExecution = false` (по умолчанию): слушатель вызывается только в рамках активной транзакции. Если события опубликованы вне транзакции — слушатель не вызывается.
- `fallbackExecution = true`: если нет активной транзакции — слушатель вызывается немедленно (как обычный `@EventListener`).
- `phase = TransactionPhase.BEFORE_COMMIT`: вызывается перед commit (по умолчанию `AFTER_COMMIT`).

Типовая ошибка:
```java
// ❌ Неправильно: @EventListener без транзакционной синхронизации
@EventListener
public void onOrderCreated(OrderCreatedEvent event) {
    // Выполняется немедленно при publishEvent()
    // Если транзакция откатится — данные несогласованны!
    paymentService.charge(event.total());
}

// ✅ Правильно: @TransactionalEventListener
@TransactionalEventListener
public void onOrderCreated(OrderCreatedEvent event) {
    // Выполняется только после commit
    // Если транзакция откатится — не вызовется
    paymentService.charge(event.total());
}
```

### 54. DispatcherServlet и жизненный цикл HTTP-запроса в Spring MVC

**DispatcherServlet** — реализация паттерна Front Controller в Spring MVC. Все HTTP-запросы проходят через него, и он оркестрирует цепочку компонентов:

1. **`HandlerMapping`** — находит подходящий обработчик (controller method) по URL, HTTP-методу и аннотациям (`@RequestMapping`, `@GetMapping` и т.д.).
2. **`HandlerAdapter`** — определяет, как вызвать найденный обработчик (разбирает параметры, вызывает метод через рефлексию).
3. **`HandlerMethodArgumentResolver`** — конвертирует входящие параметры HTTP-запроса в аргументы метода: `@RequestParam` → query string, `@PathVariable` → URL segment, `@RequestBody` → десериализация через `HttpMessageConverter`.
4. **`HttpMessageConverter`** — сериализует/десериализует тело запроса/ответа (Jackson для JSON, String для text/plain и т.д.).
5. **`HandlerExceptionResolver`** — обрабатывает исключения, выброшенные из контроллера (находит `@ExceptionHandler`).
6. **View resolution** (для `@Controller` без `@ResponseBody`) — рендерит представление (Thymeleaf и т.д.).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TD
    A[HTTP Request] --> B[DispatcherServlet]
    B --> C[HandlerMapping — find handler]
    C --> D[HandlerAdapter — invoke method]
    D --> E[ArgumentResolvers — bind params]
    E --> F[Controller method executes]
    F --> G{Result?}
    G -->|"@ResponseBody"| H[HttpMessageConverter → JSON/XML]
    G -->|"View name"| I[ViewResolver → Template]
    G -->|"Exception"| J[ExceptionResolver → @ExceptionHandler]
    H --> K[HTTP Response]
    I --> K
    J --> K
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A,B n0
    class C,D,E n1
    class F n2
    class G n3
    class H,I n1
    class J n3
    class K n0
```

**Trade-offs:**
- Единая точка входа (DispatcherServlet) — централизованная логика, но длинная цепочка компонентов затрудняет отладку.
- Гибкость через SPI (`HandlerMapping`, `HandlerAdapter` можно заменить) — но нужно понимать внутренности.

**Follow-up (что спросит интервьюер):**
- «Где в цепочке фильтры и интерсепторы?» → Servlet Filter до DispatcherServlet, Interceptor между HandlerMapping и вызовом метода.
- «Как работает content negotiation?» → `Accept` header + `produces` в `@RequestMapping` → выбор `HttpMessageConverter`.
- «Что такое `HandlerMethod`?» → обёртка над `java.lang.reflect.Method` + бин контроллера + аргументные резолверы.

### 55. Filter vs HandlerInterceptor vs Aspect

Три уровня перехвата запросов в Spring, каждый на своём уровне стека:

| | Servlet Filter | HandlerInterceptor | AOP @Around |
|---|---|---|---|
| **Уровень** | Servlet API (ниже Spring) | Spring MVC | Spring AOP (выше Spring MVC) |
| **Контекст** | `ServletRequest/Response` | `HttpServletRequest`, `HttpServletResponse`, handler | `ProceedingJoinPoint` (метод + аргументы) |
| **Доступ к Spring-бинам** | Через `RequestContextHolder` | Да, `SpringHandlerInterceptor` | Да, инъекция |
| **Применяется к** | ВСЕМ запросам (включая static) | Только MVC-запросам | Только к методам бинов |
| **Порядок** | Первый (самый ранний) | После DispatcherServlet | Внутри вызова метода |
| **Можно ли прервать** | `response.sendError()` / `forward()` | `preHandle()` → `false` | `throw` из advice |

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TD
    A[Request] --> B[Filter 1 — auth]
    B --> C[Filter 2 — CORS]
    C --> D[DispatcherServlet]
    D --> E[Interceptor.preHandle]
    E --> F["AOP @Around — logging"]
    F --> G[Controller method]
    G --> F2["AOP @Around — return"]
    F2 --> E2[Interceptor.postHandle]
    E2 --> C2[Filter — response]
    C2 --> A2[Response]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A,A2 n0
    class B,C,C2 n1
    class D n2
    class E,E2 n3
    class F,F2 n3
    class G n1
```

**Trade-offs:**
- **Filter** — самый ранний, видит все запросы (включая static resources), но не знает о Spring-бинах напрямую. Идеален для аутентификации, CORS, gzip.
- **Interceptor** — знает о handler'е (какой метод будет вызван), но только для MVC-запросов. Подходит для логирования, авторизации на уровне метода.
- **Aspect** — самый гибкий (работает на любом бине, не только контроллеры), но не работает при self-invocation.

**Follow-up (что спросит интервьюер):**
- «Можно ли из Filter'а получить Spring-бин?» → Да, через `RequestContextHolder` → `RequestMappingHandlerMapping` → handler.
- «В чём разница `preHandle` / `postHandle` / `afterCompletion`?» → `preHandle` до вызова, `postHandle` после возврата (до view), `afterCompletion` всегда (даже при исключении).
- «Почему для логирования запросов чаще Filter?» → Filter видит запрос до Spring (включает raw headers, body), работает для всех запросов.

### 56. @RestController и HttpMessageConverters

**`@RestController`** = `@Controller` + `@ResponseBody`. Каждый метод контроллера автоматически сериализует результат через `HttpMessageConverter` в тело HTTP-ответа (без view resolution).

**Механизм выбора конвертера:**
1. Spring смотрит `Content-Type` (для запроса) или `Accept` (для ответа).
2. Смотрит тип объекта (для `@RequestBody` — целевой класс, для ответа — тип возвращаемого значения).
3. Идёт по списку зарегистрированных `HttpMessageConverter` и ищет первый, который поддерживает и тип, и media type.
4. Если не найден → `HttpMediaTypeNotSupportedException` (415 для запроса, 406 для ответа).

**Стандартные конвертеры (в порядке приоритета):**
- `MappingJackson2HttpMessageConverter` — JSON (Jackson). Поддерживает `application/json`, `application/*+json`.
- `StringHttpMessageConverter` — `text/plain`, `text/html`.
- `ByteArrayHttpMessageConverter` — `application/octet-stream`.
- `Jaxb2RootElementHttpMessageConverter` (если JAXB в classpath) — XML.
- `ResourceHttpMessageConverter` — `application/octet-stream` (файлы).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["@RequestBody / return value"] --> B{Content-Type / Accept}
    B -->|"application/json"| C[Jackson → JSON]
    B -->|"text/plain"| D[StringConverter → String]
    B -->|"application/octet-stream"| E[ByteArrayConverter]
    B -->|"application/xml"| F[JAXB → XML]
    B -->|"no match"| G[415 / 406]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C,D,E,F n1
    class G n3
```

**Кастомный конвертер:**

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        converters.add(new CustomXmlConverter());
    }
}
```

**Trade-offs:**
- Jackson по умолчанию — быстрый, гибкий, но большой JAR. Gson/Moshi — легче, но меньше фич (polymorphism, custom serializers).
- Настройка через `ObjectMapper`-бин (глобально) vs `@JsonComponent` (на уровне класса).

**Follow-up (что спросит интервьюер):**
- «Как настроить Jackson для `LocalDateTime`?» → `spring.jackson.serialization.write-dates-as-timestamps=false` + `jackson-datatype-jsr310` (auto in Boot).
- «Что если клиент пришлёт `Accept: application/xml`, а JAXB нет?» → 406 Not Acceptable.
- «Как сериализовать `Stream<T>` без загрузки в память?» → `StreamingJackson2HttpMessageConverter` + `SSE` (Server-Sent Events).

### 57. AOT-компиляция в Spring Boot 3+ и GraalVM Native Image

**AOT (Ahead-Of-Time) compilation** — процесс генерации статического кода в момент сборки (build time), который исполняется без рефлексии в рантайме. **GraalVM Native Image** — компиляция Java-приложения в самодостаточный нативный бинарный файл (без JVM).

**Процесс сборки native image:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["mvn package<br/>(Maven build)"] --> B["AOT processing<br/>(Spring generates static code)"]
    B --> C["GraalVM native-image<br/>(compile to binary)"]
    C --> D["Executable file<br/>(no JVM needed)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class C n1
    class D n3
```

**Ключевые концепции:**
- **`RuntimeHints`** — аннотация/программный API для декларирования рефлексии, ресурсов и native access, которые GraalVM не может вычислить статически.
- **Reachability Metadata** — JSON-файлы в JAR'ах библиотек, описывающие, какие классы/методы нужно включать в image.
- **`spring-native`** — Maven/Gradle плагин Spring, который автоматизирует AOT processing + native-image.

**Отличия запуска:**
- JAR: старт ~2-5 сек, RAM ~100-500 MB, нужен JVM.
- Native image: старт ~50-200 мс, RAM ~20-50 MB, самодостаточный ELF/Mach-O.

**Trade-offs:**
- Native: мгновенный старт + малая память — идеален для serverless (Lambda, Cloud Run). Но: долгая сборка (10-30 мин), ограниченная совместимость библиотек (рефлексия, dynamic proxy).
- JAR: проще, полная совместимость, быстрая сборка. Но: долгий старт, больше памяти.

**Follow-up (что спросит интервьюер):**
- «Что делать, если библиотека несовместима с Native Image?» → `RuntimeHints` + Reachability Metadata, или fallback на JVM (mixed deployment).
- «Как профилировать native image?» → `--verbose`, GraalVM diagnostics (`-H:+PrintCompilation`), external profilers (AsyncProfiler).
- «Что такое `spring-native`?» → Maven/Gradle плагин, который запускает AOT processing и `native-image` при `mvn native:build`.

### 58. Virtual Threads в Spring Boot 3.2+

**Virtual Threads (JEP 444, Java 21)** — лёгкие потоки, управляемые JVM (не OS). Отличаются от platform threads:
- Создание/уничтожение: ~100x дешевле (нет OS thread per virtual thread).
- Блокировка I/O: virtual thread **unmounts** с carrier thread и освобождает его для других задач (no pinning).
- Масштабирование: миллионы виртуальных потоков одновременно.

**Интеграция в Spring Boot 3.2+:**
- Флаг: `spring.threads.virtual.enabled=true`
- Эффект: Tomcat создаёт **virtual thread per request** (вместо fixed thread pool).
- `@Async` с `TaskExecutor` → virtual threads.
- `JdbcTemplate` / `JPA` — connection pool не меняется (DB connections — bottleneck, не threads).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    subgraph platform ["Platform threads (traditional)"]
        direction TB
        P1["Thread pool: 200 threads"] --> P2["Each thread = OS thread"]
        P2 --> P3["Blocked on I/O → thread wasted"]
    end
    subgraph virtual ["Virtual threads (Spring Boot 3.2+)"]
        direction TB
        V1["1 carrier thread per CPU core"] --> V2["Millions virtual threads"]
        V2 --> V3["Blocked on I/O → unmount, carrier freed"]
    end
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class P1,V1 n0
    class P2,V2 n1
    class P3 n2
    class V3 n1
```

**Ограничения:**
- **`synchronized`**: пока virtual thread блокирован в `synchronized`-блоке — carrier thread **pinned** (не может переключиться). Решение: `ReentrantLock` вместо `synchronized`.
- **`ThreadLocal`**: работает, но в пулах виртуальных потоков `ThreadLocal` создаётся на каждый поток (миллионы). Решение: `ScopedValue` (Java 25) или явная передача контекста.
- **JNI**: вызывает pinning (carrier не освобождается).

**Trade-offs:**
- Virtual threads: синхронный код с масштабом WebFlux — проще ментальная модель, нет reactor.
- WebFlux: асинхронный код, но сложнее (callback hell / project reactor), лучше для truly non-blocking (WebSocket, SSE).

**Follow-up (что спросит интервьюер):**
- «Почему `synchronized` плохо работает?» → Pinning: carrier thread не может выполнить другую virtual thread пока первая в `synchronized`.
- «Что такое carrier thread pinning?» → Virtual thread «прилипает» к carrier, блокируя его. Избегать через `ReentrantLock`.
- «Как virtual threads работают с `ThreadLocal`?» → Работают, но каждый virtual thread — новый ThreadLocal (миллионы). `ScopedValue` — замена.

### 59. Observability: Micrometer + OpenTelemetry

**Observability** — способность системы диагностировать её внутреннее состояние по внешним метрикам. Три столпа:

| Столп | Что | Инструмент |
|-------|-----|-----------|
| **Metrics** | Числовые замеры (latency, throughput, errors) | Micrometer → Prometheus / Grafana |
| **Tracing** | distributed trace (запрос через 5 сервисов) | OpenTelemetry → Jaeger / Zipkin / Tempo |
| **Logging** | Текстовые записи с контекстом | SLF4J/Logback + MDC (traceId) |

**Spring Boot 3: Sleuth → Micrometer Tracing + OpenTelemetry**

Spring Cloud Sleuth (устаревший) заменён на:
- **Micrometer Tracing** — abstractions (span, propagation) — `Tracer` API.
- **OpenTelemetry SDK** — реализация (collection, export).
- Bridge: `micrometer-tracing-bridge-otel` — Micrometer API → OTel SDK.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[App: Micrometer API] --> B["ObservationRegistry"]
    B --> C["Metrics: MeterRegistry"]
    B --> D["Tracing: Tracer (OTel)"]
    C --> E["Prometheus / Grafana"]
    D --> F["OTLP exporter → Jaeger / Tempo"]
    G["SLF4J + MDC traceId"] --> H["Logs → Loki / ELK"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A,B n0
    class C,D n2
    class E,F n1
    class G n0
    class H n1
```

**`Observation` API (Spring Boot 3):**
```java
// Обёртка операции в observation (metrics + tracing + logging)
Observation obs = Observation.createNotStarted("order.create", observationRegistry);
try (Observation.Scope scope = obs.openScope()) {
    // ... бизнес-логика
    obs.success();
} catch (Exception e) {
    obs.error(e);
    throw e;
}
```

**Trade-offs:**
- Встроенные (Micrometer + OTel): гибко, open-source, но нужно настроить экспорт.
- Коммерческие APM (Datadog, New Relic): zero-config, но vendor lock-in + стоимость.

**Follow-up (что спросит интервьюер):**
- «Как передать `traceId` между сервисами?» → HTTP header `traceparent` (W3C Trace Context), OTel auto-propagation.
- «Что такое custom `MeterBinder`?» → Реализация `MeterBinder` — регистрирует метрики при init (например, Kafka consumer lag).
- «Как связать логи, метрики и трейсы?» → MDC: `traceId` + `spanId` в каждом log line → корреляция в Grafana/Loki.

### 60. Graceful Shutdown (расширение)

**`server.shutdown=graceful`** — Spring Boot при получении SIGTERM (K8s) не убивает процесс мгновенно, а:

1. **Останавливает принимать новые запросы** (Tomcat перестаёт accept new connections).
2. **Ждёт завершения активных запросов** (до `spring.lifecycle.timeout-per-shutdown-phase`, default 30 сек).
3. **Запускает shutdown hooks**: `@PreDestroy` → закрытие пулов, соединений, Kafka-консьюмеров.
4. **Выходит** (exit 0).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A[SIGTERM from K8s] --> B[Stop accepting new requests]
    B --> C["Wait for active requests<br/>(timeout: 30s)"]
    C --> D["@PreDestroy — close pools, connections"]
    D --> E[Exit 0]
    C -->|timeout exceeded| F[Force kill]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class A n0
    class B,C,D n1
    class E n1
    class F n2
```

**Kubernetes interaction:**
- `terminationGracePeriodSeconds` (K8s) должен быть **>** `spring.lifecycle.timeout-per-shutdown-phase` (Spring), иначе K8s убьёт процесс до завершения graceful shutdown.
- **Readiness probe** (K8s): при `READINESS_STATE = DOWN` — K8s убирает pod из Service (новые запросы не приходят).
- **Liveness probe**: при сбое — K8s рестартует контейнер.

**Настройка:**
```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
# K8s: terminationGracePeriodSeconds: 45 (должно быть > 30)
```

**Kafka-консьюмеры:**
- `@KafkaListener` при shutdown: commit offset → остановка polling → закрытие соединения.
- Если не закрыть корректно — дубликаты сообщений (at-least-once).

**Follow-up (что спросит интервьюер):**
- «Что произойдёт, если запрос не уложится в timeout?» → Force kill, запрос прерван, клиент получит 502/connection reset.
- «Как отключить pod из Service Discovery до shutdown?» → `ReadinessState` → DOWN → K8s update Endpoints.
- «Как обработать shutdown в Kafka-консьюмерах?» → `@PreDestroy` → `consumer.wakeup()` → `consumer.close()`.

### 61. Spring Events advanced: фазы, SmartApplicationListener, async

Spring Events — механизм внутрипроцессной коммуникации между бинами (см. вопрос 52). Здесь — продвинутые аспекты: фазы транзакционных слушателей, `SmartApplicationListener`, асинхронная доставка и ограничения.

**Фазы `@TransactionalEventListener`:**

| Phase | Когда вызывается | Типичное использование |
|-------|-----------------|----------------------|
| `BEFORE_COMMIT` | Перед commit, **в рамках** TX | Подтверждение, что данные готовы (например, запись в audit-таблицу до commit) |
| `AFTER_COMMIT` (default) | После успешного commit | Отправка уведомлений, вызов внешних сервисов (данные гарантированно в БД) |
| `AFTER_ROLLBACK` | После rollback | Откатные действия (например, освобождение резерва) |
| `AFTER_COMPLETION` | Всегда (commit **или** rollback) | Очистка ресурсов, которые нужны и при успехе, и при неудаче |

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["@Transactional createOrder()"] --> B["save order + publishEvent(OrderCreatedEvent)"]
    B --> C{TX outcome}
    C -->|"commit"| D["BEFORE_COMMIT fires (in TX)"]
    D --> D2["AFTER_COMMIT fires"]
    D2 --> D3["AFTER_COMPLETION fires"]
    C -->|"rollback"| E["AFTER_ROLLBACK fires"]
    E --> E2["AFTER_COMPLETION fires"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    classDef n3 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A,B n0
    class C n3
    class D,D2,D3 n1
    class E,E2 n2
```

**Ключевая инвариантность:** `BEFORE_COMMIT` выполняется **в рамках** транзакции — если слушатель выбросит исключение, вся TX откатится. `AFTER_COMMIT`/`AFTER_ROLLBACK`/`AFTER_COMPLETION` выполняются **после** завершения TX — исключение из них **не** влияет на TX (она уже завершена).

**`fallbackExecution`:**
- `false` (default): слушатель регистрируется только если событие опубликовано **в рамках** активной TX. Событие вне TX → listener **не вызывается** (событие просто отбрасывается).
- `true`: если нет активной TX → listener вызывается **немедленно** (поведение как у обычного `@EventListener`). Полезно, когда событие может быть опубликовано и с TX, и без TX.

```java
@Component
public class OrderListener {

    // Только если событие в TX; после commit
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onOrderCreated(OrderCreatedEvent event) {
        paymentService.charge(event.total());
    }

    // Работает и с TX (после commit), и без TX (немедленно)
    @TransactionalEventListener(fallbackExecution = true)
    public void onOrderCreatedFallback(OrderCreatedEvent event) {
        analyticsService.track(event.orderId());
    }
}
```

**Асинхронная доставка:**
```java
@Component
public class AsyncOrderListener {

    // @Async + @TransactionalEventListener: listener запускается в отдельном потоке
    // после commit. Не блокирует основной поток.
    @Async("taskExecutor")
    @TransactionalEventListener
    public void onOrderCreatedAsync(OrderCreatedEvent event) {
        emailService.sendConfirmation(event.orderId());
    }
}
```

**`SmartApplicationListener`** — интерфейс для программной реализации слушателя (без аннотаций):
- `supportsEventType(Class<?>)` — фильтр по типу события (возвращает `false` → listener пропускается).
- `supportsSourceType(Object)` — фильтр по объекту-источнику.
- `getOrder()` — порядок выполнения (меньше = раньше, аналог `@Order`).
- `onApplicationEvent(ApplicationEvent)` — сам вызов.
- `onApplicationEvent(ResolvableType, ApplicationEvent)` — обёртка с типом.

Используется, когда аннотационный подход недостаточен: динамическая фильтрация событий, условная активация listener'а.

**Когда Spring Events, когда Kafka/Outbox:**
- **Spring Events**: коммуникация **внутри одного процесса** (один Spring Context). Быстро (нет сети), просто, нет delivery guarantees (при рестарте — события потеряны). Подходит для: уведомления внутри приложения, каскадных действий.
- **Kafka/Outbox**: коммуникация **между процессами** (микросервисы). Надёжно (at-least-once), масштабируемо, но сложнее (идемпотентность, ordering, consumer group management).

**Trade-offs:**
- Spring Events: простота + скорость, но только один JVM, нет durability.
- Kafka/Outbox: надёжность + scale, но сложность + overhead.

**Follow-up (что спросит интервьюер):**
- «Что если `@TransactionalEventListener(AFTER_COMMIT)` выбросит исключение?» → TX уже закоммичена, исключение логируется, но **не** откатывает ничего. Для надёжности — catch + ретрай через Kafka.
- «Как упорядочить listeners на одно событие?» → `@Order` на методе listener'а или реализация `Ordered`. Меньший номер — раньше.
- «Можно ли доставлять Spring Events между процессами?» → Нет. Только внутри одного JVM. Для межузловой доставки — Kafka/RabbitMQ.
- «В чём разница `@EventListener` и `@TransactionalEventListener`?» → `@EventListener` — немедленный вызов при `publishEvent()`. `@TransactionalEventListener` — отложенный, привязанный к фазе TX (commit/rollback).

### 62. @Async advanced: передача контекста между потоками

**Проблема:** `@Async`-метод выполняется в **другом** потоке (из пула `ThreadPoolTaskExecutor`). `ThreadLocal`-значения — `SecurityContext` (Spring Security), `MDC` (traceId, userId для логирования), `RequestAttributes` (данные HTTP-запроса) — **не переносятся** автоматически. В новом потоке они `null`.

**Последствия без передачи контекста:**
- **Логирование**: в логах async-метода нет `traceId` → невозможно correlровать с запросом.
- **Security**: `SecurityContextHolder.getContext()` → `null` → security-проверки падают или пропускаются.
- **Request context**: `RequestContextHolder.getRequestAttributes()` → `null` → невозможно получить headers/params из async-кода.

**Решение: `TaskDecorator`** — интерфейс, который «оборачивает» `Runnable` перед отправкой в executor. На вызывающем потоке перехватывает `ThreadLocal`-значения, на рабочем потоке — восстанавливает их перед выполнением задачи и очищает после.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    subgraph caller ["Caller thread (HTTP request)"]
        A["SecurityContext set<br/>MDC: traceId=abc123"] --> B["TaskDecorator.decorate()"]
    end
    subgraph worker ["Worker thread (from pool)"]
        D["Restore: setContext(sc), setContextMap(mdc)"] --> E["Run task"]
        E --> F["Clear: clearContext(), MDC.clear()"]
    end
    B -->|"captured sc + mdc"| D
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    class A n0
    class B n2
    class D,E n1
    class F n2
```

**Реализация:**
```java
@Component
public class ContextCopyingDecorator implements TaskDecorator {

    @Override
    public Runnable decorate(Runnable runnable) {
        // Захват на ВЫЗЫВАЮЩЕМ потоке (ещё не переключились)
        SecurityContext sc = SecurityContextHolder.getContext();
        Map<String, String> mdc = MDC.getCopyOfContextMap();
        ServletRequestAttributes attrs = 
            (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();

        return () -> {
            try {
                // Восстановление на РАБОЧЕМ потоке
                SecurityContextHolder.setContext(sc);
                if (mdc != null) MDC.setContextMap(mdc);
                if (attrs != null) RequestContextHolder.setRequestAttributes(attrs);

                runnable.run();
            } finally {
                // Обязательная очистка — иначе значения «утекут» в следующую задачу
                SecurityContextHolder.clearContext();
                MDC.clear();
                RequestContextHolder.resetRequestAttributes();
            }
        };
    }
}

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.setTaskDecorator(new ContextCopyingDecorator()); // ← применение
        executor.initialize();
        return executor;
    }
}
```

**`CompletableFuture` + `@Async`:**
```java
@Async("taskExecutor")
public CompletableFuture<OrderDto> createOrderAsync(OrderRequest req) {
    // Контекст уже скопирован TaskDecorator'ом — можно использовать MDC, Security
    return CompletableFuture.supplyAsync(() -> orderService.create(req), taskExecutor);
}

// Вызов из контроллера:
@PostMapping("/orders")
public CompletableFuture<ResponseEntity<OrderDto>> create(@Valid @RequestBody OrderRequest req) {
    return orderService.createOrderAsync(req)
        .thenApply(dto -> ResponseEntity.status(201).body(dto));
}
```

**`AsyncUncaughtExceptionHandler`** — обработка исключений в `void @Async`-методах:
```java
@Bean
public AsyncUncaughtExceptionHandler asyncExceptionHandler() {
    return (ex, method, args) ->
        log.error("Async method {} failed: {}", method.getName(), ex.getMessage(), ex);
}
```
**Важно:** для `CompletableFuture<T>` исключение **не** проходит через `AsyncUncaughtExceptionHandler` — оно попадает в future. Если future не обработан (никто не вызывает `get()` / `exceptionally()`) — исключение **теряется**.

**Почему `ThreadLocal` опасен в пулах потоков:**
- Поток из пула **переиспользуется** для разных задач.
- Если значение `ThreadLocal` не очищено (`finally { clear() }`) — оно «утекает» в следующую задачу на том же потоке.
- Результат: задача B видит `SecurityContext`/`MDC` от задачи A → баги, утечка данных.

**Trade-offs:**
- `TaskDecorator`: удобно, логгер/security работают прозрачно. Но: скрытая зависимость от контекста, сложно тестировать.
- Явная передача (context-free): чище (нет скрытых зависимостей), но нужно менять сигнатуры методов (передавать `userId`, `traceId` как параметры).

**Follow-up (что спросит интервьюер):**
- «Как убедиться, что контекст не утекает?» → `finally { clear() }` в декораторе. Unit test: запустить 2 задачи подряд на одном потоке, проверить, что `MDC.get()` → `null` после первой.
- «Как тестировать `@Async`?» → `@SpringBootTest` + `CountDownLatch` (ждать завершения), или mock executor (synchronous execution в тесте).
- «В чём разница `@Async` и `CompletableFuture`?» → `@Async` — прокси Spring (обёртка над executor). `CompletableFuture` — стандарт Java. При `@Async` с возвращением `CompletableFuture<T>` Spring сам создаёт future и возвращает его вызывающему.
- «Что будет, если очередь executor заполнена?» → `RejectedExecutionHandler` (по умолчанию `AbortPolicy` → `RejectedExecutionException`). Можно настроить `CallerRunsPolicy` (выполнить в вызывающем потоке) или `DiscardPolicy` (отбросить).

### 63. Actuator advanced: кастомные health checks, info и метрики

Actuator (см. вопрос 48) предоставляет готовые эндпоинты для мониторинга. Здесь — как расширять его кастомными компонентами.

**Кастомный `HealthIndicator`:**
Каждый `HealthIndicator` добавляет свой компонент в `/actuator/health` (секция `components`). Если **любой** компонент `DOWN` — общий статус `DOWN` → K8s readiness probe падает → pod выключается из Service.

```java
@Component
public class PaymentGatewayHealthIndicator extends AbstractHealthIndicator {

    private final PaymentClient paymentClient;

    public PaymentGatewayHealthIndicator(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    @Override
    protected void doHealthCheck(Health.Builder builder) {
        try {
            long latencyMs = paymentClient.ping(); // HTTP GET /health с таймаутом 2с
            builder.up()
                .withDetail("latencyMs", latencyMs)
                .withDetail("gateway", "stripe");
        } catch (Exception e) {
            builder.down(e)
                .withDetail("reason", e.getMessage())
                .withDetail("retryable", true);
        }
    }
}
```

**`LivenessState` / `ReadinessState` (K8s probes):**
Spring Boot 2.3+ разделяет health на **liveness** (жив ли процесс) и **readiness** (готов ли принимать трафик). Это позволяет K8s:
- **Liveness probe**: если `DOWN` → рестарт контейнера (процесс «завис»).
- **Readiness probe**: если `DOWN` → выключить pod из Service (трафик не идёт, но процесс жив).

```java
@Component
public class StartupReadinessIndicator {

    private final AtomicBoolean ready = new AtomicBoolean(false);
    private final ReadinessStateService readinessStateService;

    public StartupReadinessIndicator(ReadinessStateService service) {
        this.readinessStateService = service;
    }

    // Вызывается после @PostConstruct: приложение готово принимать трафик
    @PostConstruct
    public void markReady() {
        readinessStateService.setOnline(ReadinessState.up());
    }

    // При graceful shutdown: выключиться из Service до остановки
    @PreDestroy
    public void markNotReady() {
        readinessStateService.setOnline(ReadinessState.down("shutting down"));
    }
}
```

**Кастомные метрики через `MeterBinder`:**
`MeterBinder` — интерфейс для программной регистрации метрик в `MeterRegistry` (Micrometer). Вызывается автоматически при инициализации бина.

```java
@Component
public class KafkaConsumerLagBinder implements MeterBinder {

    private final KafkaConsumer<?, ?> consumer;
    private final String topic;

    public KafkaConsumerLagBinder(KafkaConsumer<?, ?> consumer, String topic) {
        this.consumer = consumer;
        this.topic = topic;
    }

    @Override
    public void bindTo(Registry registry) {
        // Gauge: значение считается на каждый scrape (не кэшируется)
        Gauge.builder("kafka.consumer.lag", () -> {
            Map<TopicPartition, Long> endOffsets = consumer.endOffsets(
                consumer.assignment());
            Map<TopicPartition, OffsetAndMetadata> positions = consumer.position(
                new ArrayList<>(consumer.assignment()));
            return endOffsets.values().stream()
                .mapToLong(v -> v)
                .sum() - positions.values().stream()
                    .mapToLong(OffsetAndMetadata::offset)
                    .sum();
        })
        .tag("topic", topic)
        .description("Consumer group lag for topic")
        .register(registry);
    }
}
```

**`InfoContributor`** — расширение `/actuator/info`:
```java
@Component
public class GitInfoContributor implements InfoContributor {
    @Override
    public void contribute(Map<String, Object> infos) {
        infos.put("git", Map.of(
            "branch", System.getenv("GIT_BRANCH", "unknown"),
            "commit", System.getenv("GIT_COMMIT", "unknown"),
            "buildTime", System.getenv("BUILD_TIME", "unknown")
        ));
    }
}
```

**Защита endpoints:**
```properties
# 1. Отдельный порт (actuator не виден на основном порту приложения)
management.server.port=8081

# 2. Base-path (actuator на другом URL)
management.endpoints.web.base-path=/internal/actuator

# 3. Показывать детали только авторизованным
management.endpoint.health.show-details=when-authorized

# 4. Отдельные endpoints для K8s probes
management.endpoint.health.probes.enabled=true
management.endpoint.health.group.liveness.include=livenessState
management.endpoint.health.group.readiness.include=readinessState,db,paymentGateway
```

**Trade-offs:**
- `show-details=always`: удобно для debugging, но раскрывает внутренности (DB URLs, library versions, bean names).
- `show-details=when-authorized`: безопасно, но нужно настроить Spring Security.
- Отдельный порт: полная изоляция, но больше портов в K8s, сложнее firewall rules.

**Follow-up (что спросит интервьюер):**
- «Как интегрировать с Prometheus?» → `micrometer-registry-prometheus` (auto в Boot), endpoint `/actuator/prometheus` (scrape target).
- «Как настроить K8s probes через actuator?» → `management.endpoint.health.probes.enabled=true` → K8s: liveness `/actuator/health/liveness`, readiness `/actuator/health/readiness`.
- «Что произойдёт, если health check упадёт?» → `ReadinessState` → DOWN → K8s убирает pod из Endpoints → новый трафик не идёт. Liveness → DOWN → K8s рестартует контейнер.
- «Как отключить actuator в production?» → `management.endpoints.web.exposure.include=health` (только health) или `management.endpoint.<name>.enabled=false`.

### 64. Spring Boot internals: как работает SpringApplication.run()

**`SpringApplication.run(args)`** — точка входа Spring Boot. Понимание последовательности помогает диагностировать ошибки при старте (на каком именно шаге падает приложение).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    A["SpringApplication.run(args)"] --> B["1. Determine WebApplicationType<br/>(SERVLET / REACTIVE / NONE)"]
    B --> C["2. Load SpringApplicationRunListeners<br/>(from spring.factories)"]
    C --> D["3. Prepare Environment<br/>(load properties, set profiles)"]
    D --> E["4. Create ApplicationContext<br/>(AnnotationConfigServletWebServerApplicationContext)"]
    E --> F["5. Post-process context:<br/>BeanFactoryPostProcessors<br/>(parse @Configuration, @ComponentScan)"]
    F --> G["6. Invoke BeanFactoryPostProcessors<br/>(@Autowired, @Value, @PropertySource)"]
    G --> H["7. Register singleton beans<br/>(auto-configuration, @Import)"]
    H --> I["8. Refresh context:<br/>instantiate beans, DI, lifecycle,<br/>BeanPostProcessors (AOP proxies)"]
    I --> J["9. Start web server<br/>(Tomcat on port 8080)"]
    J --> K["10. Call ApplicationRunner /<br/>CommandLineRunner"]
    K --> L["11. Fire ApplicationReadyEvent"]
    L --> M[Application ready]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#d9f99d,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n4 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B,C,D n1
    class E,F,G n2
    class H n4
    class I,J,K,L n1
    class M n3
```

**Подробности по шагам:**

**Шаг 1 — Определение типа приложения:**
Spring Boot смотрит classpath: есть `DispatcherServlet` + `ServletContext` → **SERVLET** (Spring MVC, Tomcat). Есть `RouterFunction` + `ReactiveWebServerApplicationContext` → **REACTIVE** (WebFlux, Reactor Netty). Иначе → **NONE** (CLI, batch).

**Шаг 3 — Preparation Environment:**
- Загрузка `application.properties`/`yml` (все источники, см. вопрос 43).
- Установка активных профилей (`spring.profiles.active`).
- Регистрация `PropertySource`'ов (env vars, command-line args).

**Шаг 5 — Post-process context:**
- `ConfigurationClassParser` парсит `@Configuration`-классы.
- `@ComponentScan` — поиск бинов по пакетам.
- `@Import` — импорт дополнительных конфигураций.
- Автоконфигурация (см. вопрос 20): `AutoConfigurationImportSelector` читает `AutoConfiguration.imports`, применяет `@Conditional` фильтры.
- `PropertySourcesPlaceholderConfigurer` (BFP) обрабатывает `@PropertySource` и `@Value`-заглушки (`${...}`).

**Шаг 8 — Refresh context (самый долгий):**
- Создание всех singleton-бинов: instantiation → property population → aware → BPP before init → `@PostConstruct` → BPP after init (AOP proxies).
- **Property population**: `AutowiredAnnotationBeanPostProcessor` внедряет `@Autowired`/`@Value` (это BeanPostProcessor, а **не** BeanFactoryPostProcessor).
- Для каждого бина: full lifecycle (см. вопросы 6–7).

**Шаг 9 — Start web server:**
- Tomcat/Reactor Netty создаёт `WebServer` на заданном порту (`server.port`, default 8080).
- `DispatcherServlet` (SERVLET) или `RouterFunction` (REACTIVE) регистрируется.

**Шаг 10 — Runners:**
- `ApplicationRunner` — получает `ApplicationContext`, вызывается с `args`.
- `CommandLineRunner` — вызывается с `args` (String).
- Оба: `@Order` для управления последовательностью.

**Ключевые компоненты:**

| Компонент | Роль | Когда вызывается |
|-----------|------|-----------------|
| `SpringApplicationRunListeners` | Слушатели на этапах старта | Каждый шаг (starting, environmentPrepared, contextLoaded, started, ready) |
| `ApplicationRunner` | Post-startup задача | После готовности контекста, до возврата из `run()` |
| `CommandLineRunner` | Post-startup задача (CLI-style) | Аналогично |
| `SmartLifecycle` | Контроль start/stop | После `ApplicationReadyEvent` (start), при shutdown (stop) |

**`BeanFactory` vs `ApplicationContext`:**
- **`BeanFactory`**: базовый DI-контейнер. `getBean()`, `isSingleton()`, `registerSingleton()`. Минимальный API.
- **`ApplicationContext`**: расширяет `BeanFactory`. Добавляет: events (`publishEvent`), i18n (`MessageSource`), resource loading (`ResourceLoader`), web context (`ServletContext`), environment (`Environment`).
- В Spring Boot: **один** `ApplicationContext` (root) для большинства приложений.

**Parent/child контексты:**
- **Spring Security**: отдельный `ApplicationContext` для security beans (изолированы от main app).
- **Web (traditional)**: root context (application-level beans) + servlet context (DispatcherServlet, MVC beans). Child видит beans parent, parent **не** видит beans child.
- **Spring Boot**: обычно **один** контекст (root). Разделение на parent/child — редкость.

**Как отловить событие старта:**
```java
@Component
public class StartupListener {

    @EventListener(ApplicationReadyEvent.class)
    public void onReady(ApplicationReadyEvent event) {
        long uptime = event.getApplicationContext()
            .getStartupDate(); // timestamp старта
        log.info("Application ready, startup took {} ms", 
            System.currentTimeMillis() - uptime);
    }
}
```

**Trade-offs:**
- Parent-child контексты: изоляция (security beans не видны из main app), но сложнее (дублирование бинов, scope management).
- Единый контекст: проще, всё в одном namespace. Для большинства приложений достаточно.

**Follow-up (что спросит интервьюер):**
- «На каком шаге падает приложение, если `@Value("${missing.property}")` без дефолта?» → Шаг 8 (refresh context, property population). `IllegalArgumentException`.
- «Как ускорить старт Spring Boot?» → DevTools (cache compiled classes), AOT compilation (native image), lazy init (`spring.main.lazy-initialization=true`), уменьшить число бинов.
- «Что такое `SmartLifecycle`?» → Интерфейс для управления start/stop после готовности контекста. `start()` вызывается после `ApplicationReadyEvent`, `stop()` — при shutdown. `getPhase()` управляет порядком.
- «Можно ли остановить приложение программно?» → `ApplicationContext.close()` или `SpringApplication.exit()`. Вызывает `@PreDestroy` для всех бинов, закрывает web server.

### 65. Spring AOP advanced: @EnableAspectJAutoProxy, Introduction, ограничения

Spring AOP (см. вопросы 15–19) реализован через **прокси**. Здесь — продвинутая конфигурация, Introduction (inter-type declaration) и ограничения механизма.

**`@EnableAspectJAutoProxy`:**
- **`proxyTargetClass = true`** (default в Spring Boot 3): всегда CGLIB proxy (даже если целевой класс реализует интерфейс). Преимущество: можно внедрять по конкретному классу.
- **`proxyTargetClass = false`** (default в Spring Boot 2): JDK dynamic proxy, если есть интерфейс; CGLIB — если нет.
- **`exposeProxy = true`**: позволяет `AopContext.currentProxy()` — доступ к текущему прокси изнутри метода. Решение self-invocation (см. вопрос 19).

```java
// Spring Boot 3: CGLIB by default
@EnableAspectJAutoProxy
public class AopConfig {}

// Если нужно JDK proxy (например, для совместимости):
@EnableAspectJAutoProxy(proxyTargetClass = false)
public class AopConfig {}

// Если нужно AopContext.currentProxy():
@EnableAspectJAutoProxy(exposeProxy = true)
public class AopConfig {}
```

**Introduction (inter-type declaration):**
«Добавление» интерфейса в класс **без изменения кода** — через AOP. Целевой класс начинает реализовывать интерфейс, Spring AOP генерирует прокси, который реализует этот интерфейс.

```java
// Интерфейс, который будет «добавлен»
public interface Logged {
    String getLogEntry();
}

@Aspect
public class LoggingIntroduction {

    @DeclareParents(
        joinPoint = "execution(* com.example.service..*(..))",
        defaultImpl = LoggedImpl.class
    )
    public static void addLogged() {}
}

// Реализация добавляемого интерфейса
public class LoggedImpl implements Logged {
    @Override
    public String getLogEntry() {
        return "Logged at " + LocalDateTime.now();
    }
}

// Теперь все service-классы реализуют Logged:
// OrderService implements Logged (добавлено AOP'ом, без изменения кода)
// PaymentService implements Logged (аналогично)
```

**Ограничение:** Introduction работает только для **методов** (не для полей/конструкторов). Для полей — только AspectJ.

**`Advice` vs `Advisor` vs `Pointcut` vs `Aspect`:**

| Термин | Что это | Пример |
|--------|---------|--------|
| **`Pointcut`** | Выражение «где применять» (какие методы перехватываются) | `execution(* com.example.service..*(..))` |
| **`Advice`** | Действие «что делать» в точке пересечения | `@Before`, `@After`, `@Around` |
| **`Advisor`** | Связка `Pointcut` + `Advice` | `AspectJAroundAdvisor` (pointcut + around advice) |
| **`Aspect`** | Класс с одним или несколькими `Advisor` | `@Aspect public class LoggingAspect { ... }` |

**Почему `@Transactional` не работает на `private` / `final`:**

Spring AOP = **прокси**. Прокси перехватывает вызовы методов **через** интерфейс (JDK) или **через подкласс** (CGLIB).

- **`private` метод**: не виден из подкласса/интерфейса → прокси **не может** его перехватить → `@Transactional` игнорируется.
- **`final` метод**: CGLIB создаёт подкласс, который **override** методы. `final` — не может быть переопределён → прокси **не может** перехватить → `@Transactional` игнорируется.
- **`final` класс**: CGLIB не может создать подкласс → прокси **не создаётся** → `@Transactional` не работает.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart LR
    A["Bean with @Transactional"] --> B{Method visibility}
    B -->|"public + non-final"| C["Proxy intercepts → TX works"]
    B -->|"protected + non-final"| D["Proxy intercepts (CGLIB) → TX works"]
    B -->|"private"| E["Proxy CANNOT intercept → TX ignored"]
    B -->|"final (non-private)"| F["CGLIB cannot override → TX ignored"]
    B -->|"final class"| G["CGLIB cannot subclass → no proxy → TX ignored"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n3
    class C,D n1
    class E,F,G n2
```

**Trade-offs:**
- Spring AOP (proxy): проще, легче, но self-invocation не работает, только методы, `private`/`final` не перехватываются.
- AspectJ (compile-time/load-time weaving): self-invocation работает, pointcut на поля/конструкторы, `private`/`final` перехватываются. Но: нужен AspectJ compiler (`ajc`) или load-time weaving agent, сложнее настройка.

**Follow-up (что спросит интервьюер):**
- «Что такое `Advised` interface?» → Интерфейс, реализованный AOP-прокси: `getAdvisors()`, `setAdvisorOrderSource()`, `removeAdvisor()`. Позволяет инспектировать/модифицировать прокси в рантайме (редко используется).
- «Как отключить проксирование для конкретного бина?» → Убрать AOP-аннотации (`@Transactional`, `@Async`, `@Cacheable`) с методов бина. Или `@EnableAspectJAutoProxy` не покрывает этот бин (но это глобальное отключение).
- «Почему `@Transactional` на `private` не работает?» → Proxy перехватывает только **публичные** (JDK) / **не-final** (CGLIB) методы. `private` не виден из прокси.
- «Можно ли проксировать `final` класс?» → Нет (CGLIB). Решение: убрать `final`, или использовать AspectJ.

### 66. Proxy mechanisms deep dive: JDK Dynamic Proxy vs CGLIB

Spring AOP (см. вопросы 13–14, 65) реализован через **прокси**. Два механизма: **JDK Dynamic Proxy** и **CGLIB**. Понимание различий помогает диагностировать проблемы (почему `@Transactional` не работает, как отладить, что бин — прокси).

**JDK Dynamic Proxy:**
- **Механизм**: создаёт класс, реализующий **интерфейсы** целевого объекта.
- **Ограничение**: только интерфейсы. Если целевой класс **не** реализует ни одного интерфейса — JDK proxy **нельзя** создать.
- **Создание**: `Proxy.newProxyInstance(classLoader, interfaces, invocationHandler)`.
- **Производительность**: минимальный overhead (interface dispatch — один уровень виртуального вызова).
- **Имя прокси**: `com.sun.proxy.$Proxy42` (генерируется JVM).

```java
// Пример создания JDK proxy
interface OrderService {
    void createOrder(Order order);
}

Proxy proxy = Proxy.newProxyInstance(
    OrderService.class.getClassLoader(),
    new Class[]{OrderService.class},
    (proxy, method, args) -> {
        log.info("Interceptor: {} called", method.getName());
        method.invoke(target, args);
        return null;
    }
);
```

**CGLIB (Code Generation Library):**
- **Механизм**: создаёт **подкласс** целевого класса (byte code generation в рантайме).
- **Ограничения**: не может проксировать `final`-классы, `final`-методы, `private`-методы.
- **Objenesis**: создаёт экземпляр подкласса **без вызова конструктора** (обход ограничений CGLIB).
- **Производительность**: чуть выше overhead (subclass virtual dispatch — два уровня).
- **Имя прокси**: `com.example.Service$$SpringCGLIB$$0` (генерируется CGLIB).

```java
// CGLIB создаёт подкласс:
public class OrderService$$SpringCGLIB$$0 extends OrderService {
    // Override всех non-final методов
    // Interceptor вызывается перед делегированием
}
```

**Выбор механизма:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    A["Target bean"] --> B{Implements interface?}
    B -->|"Yes + proxyTargetClass=false"| C["JDK Dynamic Proxy<br/>implements same interfaces"]
    B -->|"Yes + proxyTargetClass=true"| D["CGLIB Proxy<br/>subclass of target"]
    B -->|"No"| D
    C --> E["Client sees: interface reference<br/>(concrete methods not available)"]
    D --> F["Client sees: concrete class reference<br/>(all methods available)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#eaf5fd,stroke:#94bcd8,stroke-width:2px,color:#1f2937
    classDef n3 fill:#f6eefa,stroke:#bb9ed4,stroke-width:2px,color:#1f2937
    class A n0
    class B n3
    class C,E n1
    class D,F n2
```

**`proxyTargetClass` (default в Spring Boot 3 = `true`):**
- Всегда CGLIB, **даже если** целевой класс реализует интерфейс.
- **Преимущество**: можно внедрять по конкретному классу (не только интерфейс). `@Autowired OrderService` (конкретный класс) работает.
- **Ограничение**: `final`-классы не проксируются.

**Как отладить, что бин — прокси:**
```java
import org.springframework.aop.support.AopUtils;
import org.springframework.aop.framework.AopProxyUtils;

// Проверка: является ли бин AOP-прокси?
if (AopUtils.isAopProxy(bean)) {
    log.info("Bean is AOP proxy: {}", bean.getClass().getName());
    // CGLIB: com.example.Service$$SpringCGLIB$$0
    // JDK: com.sun.proxy.$Proxy42

    // Получить целевой объект (под прокси)
    Object target = AopProxyUtils.getSingletonTarget(bean);
    log.info("Target: {}", target.getClass().getName());
}

// Проверка: является ли класс прокси CGLIB?
if (ClassUtils.isCglibProxyClass(bean.getClass())) {
    log.info("Bean is CGLIB proxy");
}
```

**Trade-offs:**
- **JDK proxy**: легче (interface dispatch), но клиент видит **интерфейс** (concrete methods недоступны). Ограничение: только интерфейсы.
- **CGLIB**: гибче (concrete class, все методы доступны), но **не** `final`, **не** `private`. Ограничение: нельзя проксировать `final`-классы/методы.

**Follow-up (что спросит интервьюер):**
- «Почему CGLIB не может проксировать `final`?» → Подкласс не может override `final`-метод → перехват невозможен. Решение: убрать `final`, или использовать AspectJ.
- «Что такое Objenesis?» → Библиотека для создания экземпляров **без вызова конструктора** (через `sun.misc.Unsafe` или `ObjectStreamClass`). CGLIB использует её для создания proxy-подкласса (конструктор целевого класса не вызывается).
- «Как отладить, что бин — прокси?» → `AopUtils.isAopProxy(bean)`, `bean.getClass().getName()` — CGLIB: `$$SpringCGLIB$$0`, JDK: `$Proxy42`.
- «В чём разница производительности?» → JDK proxy: interface dispatch (1 уровень). CGLIB: subclass virtual dispatch (2 уровня). Разница небольшая, на практике незаметна.
- «Можно ли использовать оба механизма одновременно?» → Нет. Spring выбирает **один** механизм для бина: JDK (если есть интерфейс + `proxyTargetClass=false`) или CGLIB (иначе).

---

## Common Pitfalls (частые ошибки)

| # | Ошибка | Симптомы | Решение |
|---|--------|----------|---------|
| 1 | **Self-invocation** в `@Transactional` / `@Async` / `@Cacheable` | Анонтация игнорируется, TX не открывается | Разделить на разные бины, или self-injection через `@Lazy` |
| 2 | **Circular dependency** (Boot 2.6+ запрещены по умолчанию) | `BeanCurrentlyInCreationException` | Рефакторинг (вынести общий сервис), `@Lazy` на одном из полей |
| 3 | **Потеря `SecurityContext` / MDC в `@Async`** | В логгах нет traceId, security-проверки падают | `TaskDecorator` для копирования контекста |
| 4 | **`@Transactional` на `private` / `final`** | Анонтация игнорируется | Сделать метод `public`, убрать `final` |
| 5 | **Checked exception без `rollbackFor`** | TX коммитится вместо rollback | `rollbackFor = MyException.class` |
| 6 | **Забытая настройка `Executor` для `@Async`** | `SimpleAsyncTaskExecutor` (new thread per task) — утечка | Настроить `ThreadPoolTaskExecutor` |
| 7 | **`@PostConstruct` зависит от другого бина** | `NullPointerException` при init | `@DependsOn("otherBean")` или constructor injection |
| 8 | **`@ConditionalOnMissingBean` порядок** | Не тот бин регистрируется | `@AutoConfigureBefore` / `@AutoConfigureAfter` |
| 9 | **Prototype бин в singleton** | Одна ссылка на весь lifecycle (не обновляется) | `ObjectFactory` / `Provider<T>` или `@Scope("prototype")` + `proxyMode` |
| 10 | **`@Value` без дефолта + property отсутствует** | `IllegalArgumentException` при старте | `@Value("${key:default}")` |

---

## Spring Boot 2.x → 3.x Migration

| # | Изменение | 2.x | 3.x |
|---|----------|-----|-----|
| 1 | **Jakarta EE** | `javax.*` | `jakarta.*` (все импорты) |
| 2 | **Auto-config imports** | `META-INF/spring.factories` | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |
| 3 | **Security** | `WebSecurityConfigurerAdapter` | `SecurityFilterChain` bean (lambda DSL) |
| 4 | **Observability** | Spring Cloud Sleuth | Micrometer Tracing + OpenTelemetry |
| 5 | **AOT / Native Image** | Нет | Поддержка (GraalVM, `spring-native` plugin) |
| 6 | **Java minimum** | Java 8 | Java 17 (LTS) |
| 7 | **`proxyTargetClass`** | `false` (default: JDK proxy) | `true` (default: CGLIB) |
| 8 | **`@Configuration`** | CGLIB proxy by default | `proxyBeanMethods=true` by default (explicit) |
| 9 | **Config processing** | Legacy property processing | `spring.config.use-legacy-processing=false` by default |
| 10 | **Actuator health** | `HealthIndicator` only | + `LivenessState` / `ReadinessState` (K8s probes) |
| 11 | **ProblemDetail** | Ручная реализация | `org.springframework.http.ProblemDetail` (RFC 7807) |
| 12 | **WebFlux** | Reactor Netty (default) | Reactor Netty + virtual threads option |





