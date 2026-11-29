# Performance Engineering

Разбор производительности Java-систем на уровне middle+: микро-бенчмаркинг, нагрузочное тестирование, профилирование, тюнинг JVM/GC, оптимизация БД, сети, памяти, serializatioN и latency.

---

### 1. JMH: микро-бенчмаркинг, @Benchmark, @State, @Measurement, @Fork

**JMH (Java Microbenchmark Harness)** — стандарт для микро-бенчмаркинга в Java. В отличие от наивного `System.nanoTime()` он корректно учитывает работу JIT-компилятора: выполняет прогрев (warmup), отключает оптимизации, которые дают ложный результат, и агрегирует замеры по нескольким JVM-процессам.

Почему `System.nanoTime()` не подходит:
- **JIT** компилирует горячий код только после повторяющихся вызовов — без warmup замеры отражают интерпретатор (медленнее на 10–100×).
- **Dead code elimination (DCE)**: если результат вычисления не используется, JIT удаляет сам вычисление — замер покажет ~0 нс.
- **Constant folding**: константные выражения вычисляются при компиляции, а не во время исполнения.

Структура JMH-бенчмарка:

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(3)  // 3 независимых JVM-процесса
public class CollectionBenchmark {

    @State(Scope.Benchmark)
    public static class Data {
        List<String> list = new ArrayList<>();
        Map<String, Integer> map = new HashMap<>();

        @Setup
        public void setup() {
            for (int i = 0; i < 100_000; i++) {
                list.add("item" + i);
                map.put("key" + i, i);
            }
        }
    }

    @Benchmark
    public int arrayListSize(Data data) {
        return data.list.size();
    }

    @Benchmark
    public Integer hashMapGet(Data data) {
        return data.map.get("key50000");
    }
}
```

Ключевые аннотации:
- **`@BenchmarkMode`**: `AverageTime` (среднее время на операцию), `Throughput` (операций/сек), `SampleTime` (распределение времени, даёт percentiles), `SingleShotTime` (однократный замер, cold start).
- **`@State(Scope.Benchmark)`**: состояние создаётся один раз на весь бенчмарк и разделяется всеми итерациями и потоками.
- **`@State(Scope.Thread)`**: отдельное состояние на каждый поток (каждый поток получает свой экземпляр).
- **`@State(Scope.Group)`**: состояние разделяется потоками внутри группы.
- **`@Warmup(iterations, time)`**: фаза прогрева — JIT достигает steady state, время не попадает в результат.
- **`@Measurement(iterations, time)`**: фаза замера — результаты агрегируются.
- **`@Fork(n)`**: запускается n отдельных JVM-процессов; итог — медиана по всем форкам. Каждый форк имеет независимый JIT, что устраняет случайность оптимизаций.
- **`@Setup` / `@TearDown`**: инициализация и освобождение состояния перед/после бенчмарка.
- **`@Param`**: параметризация — один класс запускается с разными входными данными (например, размер коллекции 1K / 10K / 100K).

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    subgraph Fork1["JVM fork #1"]
        W1["Warmup 5×1s<br/>(JIT прогрев)"] --> M1["Measurement 10×1s<br/>(замер)"]
    end
    subgraph Fork2["JVM fork #2"]
        W2["Warmup"] --> M2["Measurement"]
    end
    subgraph Fork3["JVM fork #3"]
        W3["Warmup"] --> M3["Measurement"]
    end
    Fork1 --> AGG["Агрегация<br/>(медиана по форкам)"]
    Fork2 --> AGG
    Fork3 --> AGG
    AGG --> R["Итоговый результат<br/>(ns/op, op/s)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class W1,W2,W3 n0
    class M1,M2,M3 n2
    class AGG,R n1
```

Запуск:
```bash
# Сборка JAR с бенчмарками:
mvn clean package -DskipTests
java -jar target/benchmarks.jar

# С параметрами (переопределение аннотаций):
java -jar target/benchmarks.jar -f 3 -wi 5 -i 10 -w 1s -m 1s

# Только один бенчмарк:
java -jar target/benchmarks.jar CollectionBenchmark.arrayListSize
```

Типовые ошибки:
- ❌ **Нет warmup** → JIT не достиг steady state → завышенный результат в разы.
- ❌ **Нет `@State`** → состояние создаётся в каждой итерации → замеряется создание объекта, а не целевая операция.
- ❌ **Результат не используется** (void-метод без sink) → DCE удаляет вычисление → результат ~0 нс.
- ❌ **Один fork** → случайность JIT-оптимизаций не усредняется → воспроизводимость низкая.
- ❌ **Константные аргументы** → constant folding → замеряется не операция, а вычисление на этапе компиляции.

**Follow-up (что спросит интервьюер):**
- «Чем `@Fork(3)` отличается от 3 measurement-итераций в одной JVM?» → Форки — независимые JVM с отдельным JIT и памятью; итог берётся медианой, что устраняет случайность оптимизаций конкретной JVM. Три итерации в одной JVM — это просто сглаживание, не изоляция.
- «Зачем `@Param`, если можно написать три класса?» → `@Param` позволяет параметризовать один класс (размер коллекции, тип структуры) без дублирования кода; JMH сам перебирает комбинации.
- «Что такое `Blackhole` и когда он нужен?» → Утилита JMH, которая «пожирает» результат, предотвращая DCE без изменения сигнатуры метода: `Blackhole.consume(result)`.
- «Как измерить влияние GC на микро-бенчмарк?» → Использовать `@State(Scope.Benchmark)` с минимальным allocation, режим `SampleTime` для распределения, и проверять GC-лог форков.

### 2. Типичные ошибки бенчмаркинга: JIT warmup, DCE, constant folding

Даже при правильном использовании JMH результат может быть искажён, если не учесть оптимизации JIT и особенности окружения. Ниже — основные классы ошибок и их признаки.

**1. JIT Warmup (недостаточный прогрев)**
- **Механизм:** JIT компилирует горячий код после повторяющихся вызовов: сначала интерпретатор, затем C1 (неоптимальная компиляция), затем C2 (оптимальная, после ~10 000–50 000 вызовов).
- **Симптом:** без warmup замер отражает скорость интерпретатора — результат завышен в 10–100 раз.
- **Решение:** `@Warmup(iterations = 5, time = 1)` — 5 итераций по 1 секунде дают достаточно вызовов для перехода в C2.

**2. Dead Code Elimination (DCE)**
- **Механизм:** JIT удаляет вычисления, результат которых не используется (не возвращается, не записывается, не передается наружу).
- **Пример:**
```java
// ❌ ДЦЕ: результат add() не используется → JIT удаляет сам add
@Benchmark
public void badBenchmark(List<String> list) {
    list.add("item");  // JIT: результат не используется → удалить
}
```
- **Решение:** использовать результат — вернуть его, записать в `volatile`-поле, передать в `Blackhole`:
```java
// ✅ Результат возвращается → JIT не может удалить вычисление
private volatile String sink;

@Benchmark
public String goodBenchmark(List<String> list) {
    sink = list.get(0);
    return sink;
}
```

**3. Constant Folding**
- **Механизм:** константные выражения вычисляются на этапе компиляции, а не во время исполнения.
- **Пример:**
```java
// ❌ Constant folding: 2 + 2 вычислено при компиляции → замеряется return 4
@Benchmark
public int badMath() {
    return 2 + 2;  // JIT: 4 (вычислено при компиляции)
}
```
- **Решение:** использовать переменные, значение которых неизвестно на этапе компиляции:
```java
// ✅ Переменные аргументы → JIT не может вычислить заранее
@Benchmark
public int goodMath(int a, int b) {
    return a + b;
}
```

**4. Loop Unrolling**
- **Механизм:** JIT разворачивает циклы с фиксированным числом итераций (например, 4 итерации в 1), что меняет характер нагрузки (больше параллелизм, больше расход кода).
- **Влияние на результат:** обычно быстрее, но больше расход instruction cache.
- **Учёт:** при анализе сравнивать только бенчмарки с одинаковой структурой цикла.

**5. GC Noise**
- **Механизм:** паузы garbage collector искажают замер — если GC сработает в течение measurement-итерации, время операции вырастет скачком.
- **Решение:** `@Fork(3)` + `@Measurement(iterations = 10, time = 1)` (сглаживание по большим выборкам), режим `SampleTime` для выявления выбросов.

**6. Неправильный Scope состояния**
- **`@State(Scope.Benchmark)`**: создаётся один раз на все итерации и потоки — для общего пула данных.
- **`@State(Scope.Thread)`**: создаётся на каждый поток — для изолированных тестов конкурентности.
- **`@State(Scope.Group)`**: создаётся на группу потоков — для тестов shared state.
- **Ошибка:** неверный scope → измеряется не та нагрузка (например, создание объекта в каждой итерации вместо переиспользования).

**7. Warmup per Fork**
- **Механизм:** каждый fork — отдельный JVM-процесс со своим JIT. Warmup выполняется **в каждом** форке независимо.
- **Ошибка:** полагать, что warmup один на всех форков — на деле каждый форк прогоняет свой warmup.

**Лучшая практика (чек-лист):**
- 3+ forks, 5+ warmup-итераций, 10+ measurement-итераций.
- Результат бенчмарка **используется** (возвращается или записывается в sink) — исключает DCE.
- Аргументы — **переменные**, не константы — исключает constant folding.
- Проверить воспроизводимость: запустить бенчмарк на разных JVM (OpenJDK, GraalVM) и разных машинах.
- Использовать `@Param` для масштабирования данных (1K / 10K / 100K) — показывает, как алгоритм масштабируется.

**Follow-up (что спросит интервьюер):**
- «Как проверить, что DCE не влияет на результат?» → Использовать `Blackhole.consume(result)` или возвращать результат. Если результат ~0 нс — DCE. Если > 10 нс — ок.
- «Почему 3+ forks, а не 1?» → Каждый fork — независимый JVM с отдельным JIT. 3+ форка устраняют случайность оптимизаций конкретной JVM. Итог — медиана по форкам.
- «Как измерить влияние GC на микро-бенчмарк?» → Режим `SampleTime` (распределение времени), GC-лог форков. Если p99 >> p50 — GC влияет. Оптимизация: уменьшить allocation, сменить GC (ZGC).
- «Что такое `@Fork(jvmArgs)` и зачем он?» → Передавать JVM-флаги конкретному форку (например, `-XX:+UseZGC`). Полезно для сравнения GC (G1 vs ZGC) в одном бенчмарке.

### 3. Load testing: Gatling, k6, JMeter — когда что

Нагрузочное тестирование проверяет, как система ведёт себя под реальной нагрузкой: пиковый трафик, устойчивая нагрузка, spike-нагрузки. Выбор инструмента определяется языком команды, требованиями к CI/CD и масштабу тестов.

**Gatling** (Scala DSL):
- **Плюсы:** типизированный DSL на Scala, хорошие HTML-отчёты, встроенный распределённый режим (master/agent), assertion-фреймворк (можно провалить build по метрикам).
- **Минусы:** требует знания Scala (хотя DSL простой), медленнее k6 на больших нагрузках.
- **Сценарии:** API load testing (REST, gRPC), CI/CD с assertions.

```scala
// Gatling: сценарий создания заказа с constant throughput
import io.gatling.core.Predef._
import io.gatling.http.Predef._

class OrderSimulation extends Simulation {
    val httpConf = http.baseURI("https://api.example.com")

    val scenario = scn("Create Order")
        .exec(http("POST /orders")
            .post("/orders")
            .header("Authorization", "Bearer ${token}")
            .jsonBody("""{"product": "laptop", "qty": 1}""")
            .check(status.is(201)))
        .pause(1 to 5 seconds)

    setUp(scenario.injectOpen(constantUsersPerSec(100) during (10 minutes)))
        .protocols(httpConf)
}
```

**k6** (JavaScript):
- **Плюсы:** простой синтаксис (JS), высокая производительность, облачный распределённый режим (Grafana Cloud k6), нативная поддержка GraphQL, JSON-отчёты для CI.
- **Минусы:** меньше интеграций, чем у JMeter; GUI отсутствует.
- **Сценарии:** API load testing, CI/CD, быстрые spike-тесты.

```javascript
// k6: 100 виртуальных пользователей, 10 минут
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    vus: 100,
    duration: '10m',
    thresholds: {
        http_req_duration: ['p(99)<500'],  // p99 < 500 мс
    },
};

export default function() {
    const res = http.post('https://api.example.com/orders',
        JSON.stringify({ product: 'laptop', qty: 1 }),
        { headers: { 'Authorization': 'Bearer token' } }
    );
    check(res, { 'status is 201': (r) => r.status === 201 });
    sleep(1 + Math.random() * 4);
}
```

**JMeter** (GUI + Java):
- **Плюсы:** графический интерфейс (не нужно писать код), огромная экосистема плагинов, распределённый режим, зрелый инструмент (20+ лет).
- **Минусы:** GUI медленный для больших тестов, версионирование через XML (хуже, чем код), assertion в GUI менее удобны.
- **Сценарии:** команды без DevOps (GUI), legacy-тесты, огромные нагрузки (10K+ VU).

Сравнение:

| Критерий | Gatling | k6 | JMeter |
|----------|---------|----|--------|
| Язык сценариев | Scala (DSL) | JavaScript | GUI (Java XML) |
| Производительность | Высокая | Высокая | Средняя |
| CI/CD-интеграция | Хорошо (assertions) | Отлично (JSON thresholds) | Плохо (GUI) |
| Распределённый режим | Master/agent | Cloud (Grafana) | Master/slave |
| Отчёты | HTML | HTML + Grafana Cloud | HTML |
| Assertion по метрикам | Да | Да (thresholds) | Да (Listeners) |
| Выбор | Scala-команды, API | JS-команды, CI/CD | Legacy, GUI |

**Когда что:**
- **Gatling:** Scala-команда, API load testing с assertions, распределённый режим.
- **k6:** JS-команда, CI/CD с Grafana Cloud, быстрый старт, spike-тесты.
- **JMeter:** legacy-тесты, GUI (не нужно кодировать), огромные нагрузки (10K+ VU).

**Follow-up (что спросит интервьюер):**
- «Как настроить assertion p99 < 500 мс в CI?» → В k6: `thresholds: { http_req_duration: ['p(99)<500'] }` — build падает при нарушении. В Gatling: `assertion(httpCheck.always().percent(99).time.lt(500))`.
- «Чем `constantUsersPerSec` отличается от `rampUp`?» → `constantUsersPerSec` — фиксированный throughput (N пользователей в секунду постоянно). `rampUp` — плавный рост от 0 до N за заданное время.
- «Как распределить нагрузку между несколькими машинами?» → Gatling: master/agent (JVM-агенты). k6: Grafana Cloud (управляется из облака). JMeter: master/slave (JVM-агенты).
- «Как записать реальный traffic и воспроизвести в staging?» → Traffic replay: записать production-запросы (Gore, tcpcopy) → воспроизвести в staging с той же интенсивностью.

### 4. Profiling workflow: identify → measure → optimize → verify

Оптимизация производительности — это итеративный процесс из четырёх фаз. Пропуск любой фазы (особенно «измерить») приводит к оптимизации не того места и потере времени.

**Фаза 1 — Identify (найти проблему):**
- **Метрики:** p95/p99 latency вырос (Grafana, Prometheus) — сигнал, что проблема есть.
- **Алерты:** SLO нарушено (error rate > 5%, p95 > 1 сек) — приоритетный случай.
- **Traces:** медленный span в распределённом трейсе (Jaeger, Tempo) — указывает на конкретный сервис/метод.
- **Логи:** WARN/ERROR (timeout, slow query) — дополнительные указания.

**Фаза 2 — Measure (измерить):**
- **JFR (Java Flight Recorder):** запись CPU, GC, allocation, lock contention за 60 секунд — low overhead (< 1%).
- **async-profiler:** flame graph (режимы: cpu, alloc, lock, wall) — визуализация горячих точек.
- **Thread dump:** поиск deadlock, BLOCKED-потоков (jstack) — для проблем синхронизации.
- **DB:** `EXPLAIN ANALYZE` (план запроса), `pg_stat_statements` (топ медленных запросов) — для проблем БД.
- **Network:** `ss -s`, `netstat` — для проблем соединений (TIME_WAIT, backlog overflow).

**Фаза 3 — Optimize (оптимизировать):**
- **CPU-bound:** оптимизировать алгоритм (O(n²) → O(n log n)), инлайнить мелкие методы, вынести предвычисление.
- **GC-bound:** уменьшить allocation rate (primitive collections, object pooling), сменить GC (G1 → ZGC для low-latency).
- **Lock contention:** уменьшить критическую секцию, перейти на lock-free структуры (ConcurrentHashMap, Atomic).
- **DB:** добавить индексы, объединить запросы (JOIN вместо N+1), кэширование (Caffeine/Redis).
- **Сеть:** batching (один запрос вместо N), compression (gzip), connection reuse (HTTP keep-alive, пул).

**Фаза 4 — Verify (проверить):**
- **Повторить бенчмарк** (JMH для микро, load test для макро) — замерить до/после.
- **Сравнить метрики** (p95, p99, error rate) — убедиться, что улучшение реальное.
- **Проверить SLO** — метрики соответствуют целевым.
- **Deploy в staging** → load test → **deploy в prod (canary)** — убедиться, что улучшение работает в production-условиях.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    I["1. Identify<br/>(метрики, алерты, traces)"] --> M["2. Measure<br/>(JFR, async-profiler, EXPLAIN)"]
    M --> O["3. Optimize<br/>(CPU, GC, Lock, DB, Сеть)"]
    O --> V["4. Verify<br/>(бенчмарк, SLO, canary)"]
    V -->|"Улучшение < 10%|<br/>или новая проблема| I
    V -->|"Цель достигнута| DONE["Закрыть issue"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    classDef n3 fill:#fff9e6,stroke:#d4c493,stroke-width:2px,color:#1f2937
    class I,M n0
    class O n2
    class V n3
    class DONE n1
```

Пример (конкретный кейс):
```
1. Identify: p95 latency /orders вырос с 200 мс до 2 с (алерт SLO)
2. Measure:
   - JFR: 80% CPU в OrderService.getTotal()
   - async-profiler: flame graph — 70% в List.stream().reduce()
   - EXPLAIN ANALYZE: Seq Scan по orders (нет индекса по user_id)
3. Optimize:
   - CREATE INDEX idx_orders_user_id ON orders(user_id);
   - Заменить stream().reduce() на for loop (меньше allocation)
4. Verify: p95 → 250 мс (было 2 с), SLO восстановлено
```

Типовые ошибки:
- ❌ **Оптимизировать без измерения** — угадывать, где узкое место, без flame graph / EXPLAIN.
- ❌ **Микро-оптимизация не того места** — тратить время на оптимизацию метода, который занимает 1% CPU.
- ❌ **Не проверить в prod** — staging-нагрузка ≠ production, улучшение в staging может не проявиться в prod.
- ❌ **Оптимизировать всё сразу** — вносить несколько изменений одновременно → невозможно понять, какое дало эффект.
- ❌ **Пропустить verify** — внедрить оптимизацию без повторного замера → риск регрессии.

**Follow-up (что спросит интервьюер):**
- «Как воспроизвести p99-проблему из production в staging?» → Traffic replay: записать production-запросы (Gore, tcpcopy) → воспроизвести в staging с той же интенсивностью → замерить p99.
- «Как выбрать инструмент измерения для конкретной проблемы?» → CPU-bound → async-profiler (`-e cpu`). GC-bound → JFR (GC, allocation). Lock → async-profiler (`-e lock`) + thread dump. DB → EXPLAIN ANALYZE + pg_stat_statements.
- «Почему нельзя оптимизировать несколько вещей сразу?» → Если p99 улучшился на 30%, невозможно понять, какая оптимизация дала эффект. Нужно вносить изменения по одному, замерять после каждого.
- «Как определить, что оптимизация не дала эффекта?» → Сравнить p95/p99 до/после (load test). Если улучшение < 10% — оптимизация не затронула узкое место, нужно вернуться к фазе Measure.

### 5. JVM tuning: ergonomics, adaptive sizing, выбор GC

Тонкая настройка JVM включает три аспекта: понимание автоматических механизмов (ergonomics), адаптивное управление памятью (adaptive sizing) и выбор сборщика мусора под нагрузку.

**Ergonomics (автоматические настройки JVM):**
- **Java 8+:** JVM автоматически выбирает GC, размер heap, параметры на основе доступной памяти и CPU.
- **`-XX:+UseContainerSupport`** (Java 10+): JVM видит лимиты контейнера (Docker, Kubernetes) — heap не превышает memory limit.
- **`-XX:MaxRAMPercentage=75.0`**: heap = 75% памяти контейнера (оставляем 25% на off-heap, metaspace, native memory).
- **`-XX:+ExitOnOutOfMemoryError`**: при OOM JVM завершается (K8s перезапускает контейнер) — быстрее, чем зависание.

**Adaptive Sizing (адаптивное управление):**
- **G1 GC:** адаптивно меняет размер young/old regions под нагрузку — если young GC часто, увеличивает young; если old заполняется, увеличивает old.
- **ZGC** (Java 15+): адаптивно перемещает объекты между regions, pause < 1 мс независимо от размера heap.
- **Epsilon** (Java 14+): не собирает мусор вообще — для short-lived приложений (serverless, CLI), где heap не успевает заполнить.

**Выбор GC:**

| GC | Pause time | Throughput | Типовой сценарий |
|----|-----------|-----------|-----------------|
| **G1** (default Java 9+) | 10–100 мс | Средний | Большинство server-приложений (heap 4–64 GB) |
| **ZGC** (Java 15+) | < 1 мс | Средний | Low-latency (финансы, real-time), heap 64 GB+ |
| **Shenandoah** (Red Hat, Java 11+) | < 10 мс | Средний | Low-latency (аналог ZGC, без colored pointers) |
| **Parallel** | 100–1000 мс | Высокий | High-throughput (batch, offline processing) |
| **Serial** | 100–1000 мс | Низкий | Один CPU, мало памяти (CLI, embedded) |
| **Epsilon** | 0 | Нет GC | Short-lived (serverless, CLI) |

**Настройка (примеры):**
```bash
# G1 (default для большинства приложений):
java -XX:+UseG1GC -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=200 \
     -Xlog:gc*,gc+heap=debug:file=gc.log:time,uptime,level,tags \
     -jar app.jar

# ZGC (low-latency, Java 15+):
java -XX:+UseZGC -Xms4g -Xmx4g \
     -XX:+ZGenerational \
     -Xlog:gc*:file=gc.log \
     -jar app.jar

# Parallel (high-throughput batch):
java -XX:+UseParallelGC -Xms8g -Xmx8g -jar app.jar

# Container-aware (Docker/K8s):
java -XX:+UseContainerSupport \
     -XX:MaxRAMPercentage=75.0 \
     -XX:+ExitOnOutOfMemoryError \
     -jar app.jar
```

**Типовые проблемы и диагностика:**
- **GC pause > 500 мс:** выбрать ZGC (pause < 1 мс) или увеличить heap (меньше Frequent GC).
- **Много Young GC (каждые секунды):** высокий allocation rate — оптимизировать создание объектов (primitive collections, object pooling).
- **Full GC часто (каждые минуты):** Old Gen заполнен — возможная memory leak → сделать heap dump + анализ в Eclipse MAT.
- **Metaspace растёт:** classloader leak — проверить динамические прокси (CGlib, JDK Proxy), reflection, Groovy/ScriptEngine.
- **Heap не уменьшается после GC:** объекты живут долго (long-lived) → увеличить old gen или оптимизировать lifecycle объектов.

**Follow-up (что спросит интервьюер):**
- «Почему G1 по умолчанию, а не ZGC?» → G1 — баланс между pause time и throughput, работает на всех размерах heap. ZGC — для low-latency (pause < 1 мс критична), но overhead выше (colored pointers, concurrent compaction).
- «Как определить, что heap утекает?» → Heap dump + Eclipse MAT: Dominator Tree (какой объект занимает больше всего), GC Root Paths (почему объект не собран). Если old gen > 80% после full GC — leak.
- «Что такое `-XX:MaxRAMPercentage` и зачем 75%?» → Доля памяти контейнера, которую JVM использует для heap. 75% оставляет 25% на off-heap (NIO buffers, native memory), metaspace (классы), thread stacks.
- «Как настроить GC-лог для анализа?» → `-Xlog:gc*,gc+heap=debug:file=gc.log:time,uptime,level,tags` — детальный лог с timestamp, uptime, уровнем. Анализ в GCEasy.io или JMC.

### 6. Database performance: оптимизация запросов, пул соединений, индексы

Производительность БД — один из главных источников latency в enterprise-приложениях. Оптимизация включает три направления: оптимизация запросов (SQL), настройка пула соединений, стратегия индексирования.

**Оптимизация запросов:**
- **EXPLAIN ANALYZE:** показать план запроса — Seq Scan (полный обход) vs Index Scan (по индексу), время выполнения каждой операции.
- **Индексы:** по колонкам в WHERE, JOIN, ORDER BY, GROUP BY — ускоряют поиск.
- **N+1 problem:** N+1 запросов вместо 1 — типичная ошибка ORM (Hibernate). Решение: JOIN, fetch join, batch fetching.
- **SELECT \*:** запрашивать только нужные колонки — меньше данных передаётся, меньше нагрузка на БД.

```sql
-- ❌ N+1: 1 запрос на orders + N запросов на items (N=100 → 101 запросов)
SELECT * FROM orders WHERE user_id = 1;
-- Для каждого order: SELECT * FROM items WHERE order_id = ?;

-- ✅ JOIN: 1 запрос
SELECT o.id, o.total, i.id AS item_id, i.name
FROM orders o
JOIN items i ON o.id = i.order_id
WHERE o.user_id = 1;
```

**Пул соединений (HikariCP):**
- **HikariCP** (default Spring Boot): самый быстрый JDBC-пул (10K+ соединений/сек), минимальный overhead.
- **Ключевые параметры:** `maximum-pool-size` (10–50), `minimum-idle` (5–10), `connection-timeout` (30 сек), `max-lifetime` (30 мин).
- **Проблема:** мало соединений → очередь (запросы ждут), много соединений → давление на БД (memory, lock contention).

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20       # = CPU cores × 2 + disk spindles (Heckel's formula)
      minimum-idle: 10            # фиксированный пул (minimum = maximum, без resize)
      connection-timeout: 30000   # 30 сек (ждать свободное соединение)
      max-lifetime: 1800000       # 30 мин (пересоздавать соединения)
      idle-timeout: 600000        # 10 мин (закрывать idle соединения)
```

**Стратегии индексирования:**
- **B-Tree** (default): точечный поиск (`=`), диапазон (`<`, `>`, `BETWEEN`), `IN`, `ORDER BY`. Подходит для 90% случаев.
- **GIN (Generalized Inverted Index):** JSONB, full-text search, массивы.
- **GiST (Generalized Search Tree):** геоданные, range-типы (tsrange, int4range).
- **BRIN (Block Range Index):** большие таблицы с последовательными данными (log, time-series) — компактный, но работает только при корреляции с порядком записей.
- **Partial index:** индекс с условием (например, только active записи) — меньше, быстрее, если фильтр частый.

```sql
-- B-Tree (default):
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- GIN для JSONB:
CREATE INDEX idx_metadata ON orders USING GIN(metadata);

-- Partial: только active заказы (меньше, быстрее)
CREATE INDEX idx_active_orders ON orders(user_id) WHERE status = 'ACTIVE';

-- Covering (INCLUDE): запрос удовлетворяется из индекса (index-only scan)
CREATE INDEX idx_orders_user ON orders(user_id) INCLUDE (total, created_at);
```

**Мониторинг:**
- **pg_stat_statements:** топ медленных запросов (по времени, частоте) — найти N+1, Seq Scan.
- **pg_stat_user_tables:** bloat (dead tuples), index usage (какой индекс используется, какой — нет).
- **pg_stat_activity:** активные соединения, длительные запросы.
- **EXPLAIN ANALYZE:** план конкретного запроса — Seq Scan vs Index Scan.

**Follow-up (что спросит интервьюер):**
- «Как найти N+1 запросы в Hibernate?» → Включить `spring.jpa.show-sql=true` + `logging.level.org.hibernate.SQL=DEBUG` → посчитать: 100 сущностей + 100 запросов на детей = N+1. Решение: `JOIN FETCH`, `@EntityGraph`, `@BatchSize`.
- «Когда partial index лучше обычного?» → Если запрос всегда фильтрует по условию (например, `WHERE status = 'ACTIVE'`) — partial index меньше, быстрее (меньше строк в индексе). Но если фильтр меняется — нужен обычный индекс.
- «Что такое covering index и когда он помогает?» → Индекс с `INCLUDE (col1, col2)` — запрос `SELECT col1, col2 FROM t WHERE key = ?` удовлетворяется из индекса (index-only scan), без обращения к таблице. Помогает, если выбранные колонки в индексе.
- «Как настроить HikariCP для cloud-БД (RDS)?» → `maximum-pool-size` = 10–20 (DB — bottleneck, не приложение). `max-lifetime` < `idle timeout` RDS (чтобы не получить разрыв соединения).

### 7. Network performance: сжатие, batching, переиспользование соединений

Сетевая производительность определяет latency распределённых систем. Три ключевых направления: сжатие данных (compression), объединение запросов (batching), переиспользование соединений (connection reuse).

**Compression (сжатие):**
- **gzip/deflate:** текстовые данные (JSON, HTML, XML) сжимаются на 70–90%.
- **В Spring Boot:** `server.compression.enabled=true` (Tomcat/Undertow/Jetty).
- **Когда применять:** ответ > 1 КБ (иначе overhead сжатия больше выигрыша). Для бинарных данных (images, video) — не работает.
- **Trade-off:** CPU overhead (сжатие/распаковка) vs bandwidth (меньше данных в сети). Для LAN — bandwidth не критичен, compression может не окупиться.

```yaml
server:
  compression:
    enabled: true
    min-response-size: 1024          # сжимать только ответы > 1 КБ
    mime-types: application/json,text/html,text/plain,text/css,application/xml
```

**Batching (объединение запросов):**
- **Принцип:** один запрос вместо N — меньше round-trips (сетевых обращений), меньше overhead.
- **Пример (JPA):** загрузка 100 пользователей → один запрос `WHERE id IN (1,2,...,100)` вместо 100 запросов `findById`.
- **Kafka:** batch producer (`batch.size=64KB`, `linger.ms=5`) — сообщения группируются в батчи, меньше сетевых вызовов.
- **JDBC:** `rewriteBatchedStatements=true` (MySQL) — драйвер объединяет INSERT в один запрос.

```java
// ❌ N запросов (N round-trips):
for (Long id : ids) {
    repo.findById(id);  // 1 запрос на id → N запросов всего
}

// ✅ 1 запрос (1 round-trip):
List<User> users = repo.findAllById(ids);  // WHERE id IN (?, ?, ...)
```

**Connection Reuse (переиспользование соединений):**
- **HTTP Keep-Alive:** соединение TCP используется повторно для нескольких HTTP-запросов (без нового TCP handshake). Default в HTTP/1.1.
- **HTTP/2:** multiplexing — N запросов на одном соединении (без head-of-line blocking для HTTP-запросов, но есть для TCP-level).
- **Connection Pooling** (HttpClient, WebClient): пул соединений — не создавать новое соединение на каждый запрос, переиспользовать существующие.

```java
// WebClient (Reactor Netty) с connection pooling:
HttpClient httpClient = HttpClient.create()
    .option(ChannelOption.SO_KEEPALIVE, true)
    .responseTimeout(Duration.ofSeconds(5))
    .poolConfig(PoolConfig.elasticConfig()  // эластичный пул
        .maxConnections(50)
        .pendingAcquireMaxCount(100));

WebClient client = WebClient.builder()
    .clientConnector(new ReactorClientHttpConnector(httpClient))
    .build();
```

**TCP Tuning (Linux):**
- **`net.core.somaxconn`:** максимум соединений в backlog (default 128 → увеличить до 1024 для high-load).
- **`net.ipv4.tcp_max_syn_backlog`:** SYN backlog (default 128 → 1024).
- **`net.ipv4.tcp_tw_reuse`:** переиспользование TIME_WAIT соединений (уменьшает исчерпание портов).
- **`net.ipv4.tcp_fin_timeout`:** время удержания FIN_WAIT_2 (default 60 сек → уменьшить для быстрого освобождения).

**Мониторинг:**
- **Netty metrics:** active connections, pending (в очереди), idle.
- **TCP connections:** `ss -s` (сводка), `ss -tnp state established` (детали).
- **Latency:** p95/p99 network round-trip ( замер между отправкой и получением ответа).
- **TIME_WAIT count:** `ss -s | grep TIME-WAIT` — если > 10K → проблемы с переиспользованием.

**Follow-up (что спросит интервьюер):**
- «Когда compression не окупится?» → Для LAN (bandwidth не критичен), для мелких ответов (< 1 КБ), для уже сжатых данных (images, video). CPU overhead сжатия больше выигрыша.
- «Чем HTTP/2 отличается от HTTP Keep-Alive?» → Keep-Alive: переиспользование одного TCP-соединения для последовательных запросов. HTTP/2: multiplexing — N запросов параллельно на одном соединении (stream-level). HTTP/2 эффективнее для high-concurrency.
- «Как настроить connection pool для WebClient?» → `PoolConfig.elasticConfig().maxConnections(50).pendingAcquireMaxCount(100)` — эластичный пул (расширяется под нагрузкой, до maxConnections). `responseTimeout` — таймаут ожидания ответа.
- «Что делать, если TIME_WAIT исчерпан?» → Увеличить `net.ipv4.tcp_tw_reuse`, уменьшить `tcp_fin_timeout`, использовать connection reuse (пул), перейти на HTTP/2 (меньше соединений).

### 8. Memory optimization: object pooling, primitive collections, off-heap

Оптимизация памяти в Java направлена на снижение allocation rate (частоты создания объектов), уменьшение overhead autoboxing и использование памяти вне heap для крупных буферов.

**Object Pooling (переиспользование объектов):**
- **Принцип:** переиспользовать дорогие объекты вместо создания новых — меньше allocation, меньше GC-паузы.
- **Когда применять:** DB connection, Buffer, StringBuilder, Thread (thread pool), любой объект с high allocation rate.
- **Примеры:** HikariCP (connection pool), Apache Commons Pool, `Executors.newFixedThreadPool` (thread pool).

```java
// ✅ Connection pool (HikariCP): соединения переиспользуются
HikariConfig config = new HikariConfig();
config.setMaximumPoolSize(20);
HikariDataSource ds = new HikariDataSource(config);

try (Connection conn = ds.getConnection()) {
    // работа с БД
}  // conn автоматически возвращается в пул (close)
```

**Primitive Collections (примитивные коллекции):**
- **Проблема:** autoboxing — `Map<String, Integer>` хранит `Integer` объекты (16 байт на элемент) вместо `int` (4 байта). Для 1M элементов — 16 MB vs 4 MB + overhead объектов.
- **Решение:** Eclipse Collections (`Int2ObjectOpenHashMap`, `LongArrayList`, `IntIntHashMap`) — хранят примитивы без boxing.
- **Плюсы:** меньше память (4–8×), быстрее (нет allocation на get/put), cache-friendly (компактное хранение).
- **Минусы:** меньше API (не все методы `java.util.Collection`), зависимость от библиотеки.

```java
// ❌ Autoboxing: Integer объекты (16+ байт на элемент)
Map<Integer, String> map = new HashMap<>();
map.put(42, "value");  // Integer(42) → 16 байт

// ✅ Primitive: int (4 байта)
IntObjectOpenHashMap<String> map = IntObjectOpenHashMap.newHashMap();
map.put(42, "value");  // int (4 байта)
```

**Off-Heap Memory (память вне heap):**
- **DirectByteBuffer** (NIO): память выделяется вне JVM heap (через `malloc`), не собирается GC.
- **Когда применять:** крупные буферы (file I/O, network buffers, Kafka producer), low-latency (GC-паузы критичны).
- **Проблема:** утечки — если buffer не освободить вручную, память не вернётся (GC не видит). Нужно использовать `try-finally` + `cleaner().clean()` или `ByteBuffer` с auto-close (Java 9+).

```java
// Off-heap buffer (NIO):
ByteBuffer buffer = ByteBuffer.allocateDirect(1 << 20);  // 1 MB вне heap
try {
    // работа с buffer (file I/O, network)
} finally {
    // Java 9+: buffer.close() освобождает память
    // Java 8: ((Cleanable) buffer).cleaner().clean()
    buffer.clear();
}
```

**Memory Optimization Checklist:**
- [ ] Object pooling для дорогих объектов (connections, buffers, threads).
- [ ] Primitive collections (Eclipse Collections, Koloboke) вместо autoboxing в hot path.
- [ ] Off-heap для крупных буферов (> 100 MB) — NIO, Kafka, Netty.
- [ ] Не использовать `String.intern()` в hot path (metaspace растёт, GC не собирает).
- [ ] `StringBuilder` вместо `+` для конкатенации в циклах (JIT оптимизирует `+` для 1–2 конкатенаций, но не для циклов).
- [ ] Мониторинг heap: JFR (allocation rate), Prometheus (`jvm_memory_used_bytes`), GC-лог.
- [ ] Профилирование allocation: async-profiler (`-e alloc`) → flame graph → найти источники.

**Follow-up (что спросит интервьюер):**
- «Когда primitive collections не помогут?» → Если нужен API `java.util.Collection` (stream, sort), если данные небольшие (< 1K элементов) — overhead autoboxing не критичен. Для 1M+ элементов в hot path — обязательно.
- «Как найти утечку off-heap памяти?» → JFR (Direct ByteBuffer allocation), `NativeMemoryTracking` (NMT): `-XX:NativeMemoryTracking=detail` → `jcmd <pid> VM.native_memory detail`. Если off-heap растёт — поиск источника.
- «Чем DirectByteBuffer отличается от ByteBuffer?» → `ByteBuffer` — в heap (собирается GC), `DirectByteBuffer` — вне heap (не собирается GC, нужно освобождать вручную). Direct быстрее для I/O (нет копирования в user space), но риск утечки.
- «Как выбрать между object pooling и созданием нового объекта?» → Если объект создаётся > 1000 раз/сек и дорог (DB connection, Buffer) — pooling. Если создаётся редко (< 100/сек) — creation overhead не критичен, pooling усложняет код.


### 9. GC tuning: как выбрать и настроить сборщик (G1, ZGC, Shenandoah)

Выбор сборщика мусора определяется нагрузкой: размер heap, допустимый pause time, throughput. Три основных GC для production: G1 (default), ZGC (low-latency), Shenandoah (аналог ZGC).

**G1 (Garbage-First, default Java 9+):**
- **Архитектура:** region-based — heap разделён на регионы (1–32 MB), каждый регион — young, old или humongous.
- **Алгоритм:** mixed GC (собирает young + часть old), целевая pause (`-XX:MaxGCPauseMillis=200`).
- **Когда применять:** heap 4–64 GB, pause до 200 мс допустимы (большинство server-приложений).
- **Особенность:** G1 адаптирует размер young/old под нагрузку (adaptive sizing).

**ZGC (Java 15+, production):**
- **Архитектура:** colored pointers — метки состояния объекта (finalizable, remapped, etc.) хранятся в старших битах указателя.
- **Алгоритм:** почти все фазы (mark, relocate) идут параллельно с приложением, pause < 1 мс независимо от размера heap.
- **Когда применять:** heap 64 GB+, low-latency (trading, real-time), pause < 1 мс критична.
- **Java 21:** генерационный ZGC (`-XX:+ZGenerational`) — быстрее, меньше overhead.

**Shenandoah (Red Hat, Java 11+):**
- **Архитектура:** forwarding pointers — указатели на старые объекты хранятся в header, GC перенаправляет на новые.
- **Алгоритм:** concurrent compaction, pause < 10 мс (аналог ZGC, но без colored pointers).
- **Когда применять:** как ZGC, но если используется Red Hat JVM (OpenJDK без ZGC).

**Флаги (G1):**
```bash
-Xms4g -Xmx4g                    # фиксированный heap (без resize)
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200         # целевая pause (мс)
-XX:G1HeapRegionSize=16m         # размер region (1–32 MB)
-XX:InitiatingHeapOccupancyPercent=45  # когда начинать concurrent mark (% occupancy)
-XX:G1ReservePercent=10          # резерв для to-space (избежать evacuation failure)
-Xlog:gc*,gc+heap=debug:file=gc.log:time,uptime,level,tags
```

**Флаги (ZGC):**
```bash
-Xms4g -Xmx4g
-XX:+UseZGC
-XX:+ZGenerational               # Java 21: генерационный ZGC (быстрее)
-XX:ZAllocationStefLimit=64m     # лимит allocation stef (не использовать)
-Xlog:gc*:file=gc.log
```

**Метрики для оценки GC:**
- **Pause time** (средняя, p99): G1 = 20–200 мс, ZGC < 1 мс, Shenandoah < 10 мс.
- **Throughput** (доля времени без GC): G1 = 95–99%, ZGC = 97–99%.
- **Heap usage** (после GC): если > 80% — нужно увеличить heap или оптимизировать allocation.
- **Allocation rate** (MB/сек): если очень высокий (> 100 MB/сек) — ищите объекты в hot path (async-profiler `-e alloc`).
- **GC frequency:** если Young GC каждые 10 сек — allocation слишком высокий; если Full GC каждые 5 мин — утечка или маленький old gen.

**Когда что:**
- **G1:** heap 4–64 GB, pause до 200 мс допустимы (большинство server-приложений, REST API).
- **ZGC:** heap 64 GB+ или low-latency (trading, real-time), pause < 1 мс критична.
- **Shenandoah:** как ZGC, но если Red Hat JVM (OpenJDK без ZGC).
- **Parallel:** high-throughput batch (pause не критичен, throughput важен).
- **Epsilon:** short-lived приложения (serverless, CLI), где heap не успевает заполнить.

**Follow-up (что спросит интервьюер):**
- «Чем colored pointers (ZGC) отличаются от forwarding pointers (Shenandoah)?» → Colored pointers: метки состояния хранятся в старших битах указателя (быстро, но ограничивает адресное пространство). Forwarding pointers: указатели на старые объекты в header (медленнее, но не ограничивает адресное пространство).
- «Как определить, что GC — bottleneck?» → GC-лог: если pause time > 100 мс (G1) или > 1 мс (ZGC) — GC влияет на latency. JFR: GC-фаза занимает > 5% времени. Resolution: сменить GC (G1 → ZGC), увеличить heap, оптимизировать allocation.
- «Что такое evacuation failure в G1?» → G1 не смог переместить объекты в to-space (нет свободного места) → Full GC (stop-the-world). Решение: увеличить `-XX:G1ReservePercent`, увеличить heap.
- «Как настроить генерационный ZGC (Java 21)?» → `-XX:+ZGenerational` — ZGC разделяет young/old, собирает young чаще (меньше overhead). Подходит для большинства приложений, быстрее non-generational ZGC.

### 10. Thread pool sizing: как подобрать количество потоков

Размер пула потоков определяет баланс между утилизацией CPU и ожиданием I/O. Слишком мало потоков — CPU простаивает, слишком много — context switching и конкуренция.

**Формула (Brewster's formula):**
```
optimal_threads = N_cpu × U_cpu × (1 + W/C)
```
- **N_cpu** — число ядер (`Runtime.getRuntime().availableProcessors()`).
- **U_cpu** — целевая утилизация CPU (0–1, обычно 0.5–0.8, оставляем запас на другие задачи).
- **W** — время CPU-вычисления (CPU work).
- **C** — время ожидания I/O (I/O wait).
- **W/C** — ratio: если W >> C (CPU-bound), если C >> W (I/O-bound).

**CPU-bound (W >> C):**
- Потоки ≈ N_cpu × U_cpu (например, 8 ядер × 0.8 = 6–7 потоков).
- Больше потоков → context switching без выигрыша (CPU не простаивает, поток блокируется только на I/O редко).

**I/O-bound (C >> W):**
- Потоки = N_cpu × U_cpu × (1 + C/W). Может быть 10–100× N_cpu.
- Пример: C/W = 4 (80% времени в I/O) → потоки = N_cpu × 0.8 × 5 = 4 × N_cpu.

```java
// Пример: I/O-bound (80% времени в ожидании, C/W = 4)
int cpus = Runtime.getRuntime().availableProcessors();
int threads = (int) (cpus * 0.8 * (1 + 4));  // cpus × 4

ThreadPoolExecutor pool = new ThreadPoolExecutor(
    threads, threads, 0, TimeUnit.MILLISECONDS,
    new LinkedBlockingQueue<>(1000),  // bounded queue
    r -> new Thread(r, "worker-" + r.hashCode()),
    new ThreadPoolExecutor.CallerRunsPolicy()  // backpressure
);
```

**Virtual Threads (Java 21):**
- Для I/O-bound — `Executors.newVirtualThreadPerTaskExecutor()`: не нужно подбирать размер.
- JVM управляет: миллионы virtual threads на ограниченном числе carrier threads (N_cpu).
- **Проблема:** `synchronized` на hot path → pinning carrier thread (virtual thread не размонтируется, carrier блокируется).
- **Решение:** заменить `synchronized` на `ReentrantLock` (не pinning) или вынести lock из hot path.

**Мониторинг пула:**
- **Active threads vs pool size:** если всегда 100% (active = max) — увеличить пул или оптимизировать задачи.
- **Queue size:** если растёт — consumer не успевает, увеличить пул или оптимизировать.
- **Context switches:** высокий (`vmstat 1` → `cs` колонка) — слишком много потоков, уменьшить.
- **Rejected tasks:** если есть (`ThreadPoolExecutor.getRejectedTaskCount()`) — пул исчерпан, увеличить или drop policy.
- **Thread state:** `jstack` → если много WAITING/BLOCKED — проблемы с I/O или lock contention.

**Follow-up (что спросит интервьюер):**
- «Как определить, CPU-bound или I/O-bound задача?» → Профилирование: async-profiler (`-e cpu`) — если CPU-фаза занимает > 50% времени → CPU-bound. JFR (I/O operations) — если I/O-фаза > 50% → I/O-bound. Или замерить: время задачи vs время I/O (например, HTTP-запрос).
- «Почему virtual threads не работают для CPU-bound?» → Virtual threads размонтируются на I/O, но не на CPU. Для CPU-bound задача выполняется на carrier thread, и больше virtual threads = больше context switching без выигрыша. Нужен fixed pool = N_cpu.
- «Что такое pinning virtual thread и как избежать?» → `synchronized` на hot path → virtual thread не размонтируется, carrier блокируется. Избежать: заменить `synchronized` на `ReentrantLock`, или вынести lock из hot path.
- «Как настроить backpressure для thread pool?» → Bounded queue (`LinkedBlockingQueue(1000)`) + rejection policy (`CallerRunsPolicy` — producer блокируется, `AbortPolicy` — бросить, `DiscardPolicy` — бросить старое). Или reactive: `onBackpressureBuffer`, `onBackpressureDrop`.

### 11. Оптимизация N+1 запросов: JOIN, fetch join, batch, EntityGraph

**N+1 problem** — типичная ошибка ORM: 1 запрос на родительскую сущность + N запросов на связанные сущности. При N=100 → 101 запросов (вместо 1). Это главный источник latency в JPA-приложениях.

**Решения (Hibernate/JPA):**

**1. Fetch join (JOIN в SQL):**
```java
// ✅ 1 запрос: JOIN в SQL
@Query("SELECT o FROM Order o JOIN FETCH o.items")
List<Order> findOrdersWithItems();
```
Сгенерированный SQL: `SELECT o.*, i.* FROM orders o JOIN items i ON o.id = i.order_id`. Все данные в одном запросе.

**2. EntityGraph (гибкое управление загрузкой):**
```java
// ✅ EntityGraph: можно включить/отключить пути
@EntityGraph(attributePaths = {"items", "customer"})
Order findById(Long id);
```
Гибко: один и тот же метод может иметь разные EntityGraph (в зависимости от использования). Альтернатива: `@NamedEntityGraph` + `@NamedEntityGraphs`.

**3. Batch fetching (Hibernate, `@BatchSize`):**
```java
// ✅ Batch: 1 запрос на 50 родителей
@BatchSize(size = 50)
@OneToMany(fetch = FetchType.LAZY)
private List<Item> items;
```
Hibernate делает 1 запрос на 50 родителей: `SELECT * FROM items WHERE order_id IN (?, ?, ...)` (50 параметров). Вместо 50 отдельных запросов.

**4. DTO projection (без entities):**
```java
// ✅ DTO: только нужные поля, без lazy-загрузок
@Query("SELECT new com.dto.OrderDto(o.id, o.total, COUNT(i.id)) " +
       "FROM Order o LEFT JOIN o.items i GROUP BY o.id")
List<OrderDto> findOrderSummaries();
```
Без загрузки entities, только нужные поля. Подходит для read-only сценариев (отчёты, списки).

**5. Batch (Spring Data JPA, ручная загрузка):**
```java
// ✅ Batch: загрузить все сущности одним запросом
@Query("SELECT o FROM Order o WHERE o.id IN :ids")
List<Order> findByIds(@Param("ids") Collection<Long> ids);
```
Ручная batch-загрузка детей: сначала запросить родителей, затем детей одним запросом (`IN`).

**Проверка N+1:**
```bash
# Включить SQL log:
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.SQL=DEBUG

# Посчитать запросы:
# 100 заказов → 101 SELECT (1 + 100) = N+1
# 100 заказов → 1 SELECT (fetch join) = ок
```

**Когда каждое решение:**
- **Fetch join:** когда нужны все связанные сущности (полная загрузка).
- **EntityGraph:** когда загрузка зависит от контекста (разные сценарии → разные пути).
- **Batch fetching:** когда lazy-загрузка, но много сущностей (меньше запросов, чем N+1).
- **DTO projection:** когда нужны только некоторые поля (read-only, отчёты).
- **Batch (ручная):** когда нужно контролировать загрузку (сложные сценарии).

**Follow-up (что спросит интервьюер):**
- «Как найти N+1 в production?» → SQL log (Hibernate): `logging.level.org.hibernate.SQL=DEBUG` → посчитать запросы. Или pg_stat_statements: топ запросов — если `SELECT ... WHERE order_id = ?` с 1 параметром появляется 100 раз — N+1.
- «Чем fetch join отличается от entity graph?» → Fetch join: фиксированный JOIN в `@Query`. EntityGraph: гибкое управление загрузкой (можно включить/отключить пути, один метод — разные графы). Fetch join проще, EntityGraph гибче.
- «Когда batch fetching лучше, чем fetch join?» → Batch fetching: lazy-загрузка + `@BatchSize` — меньше SQL (1 запрос на 50 родителей), но не все данные сразу. Fetch join: все данные в 1 запросе, но SQL может быть большим (множество JOIN). Для 100+ связанных сущностей — fetch join лучше.
- «Как оптимизировать N+1 без изменения кода?» → `@BatchSize` на annotation (не нужно менять метод), или `hibernate.default_batch_fetching` (глобальный). Но лучше явное решение (fetch join, entity graph) — более предсказуемо.

### 12. Connection pooling (HikariCP): настройки и оптимизация

**HikariCP** (default Spring Boot) — самый быстрый JDBC-пул (минимальный overhead, 10K+ соединений/сек). Правильная настройка пула — ключ к производительности БД.

**Ключевые параметры:**
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10      # = CPU cores × 2 + disk spindles (Heckel's formula)
      minimum-idle: 10           # = maximum (фиксированный пул, без resize)
      connection-timeout: 3000   # 3 сек (ждать свободное соединение, затем timeout)
      idle-timeout: 600000       # 10 мин (закрывать idle соединения)
      max-lifetime: 1800000      # 30 мин (пересоздавать соединения, раньше DB timeout)
      validation-timeout: 5000   # 5 сек (таймаут проверки соединения)
      leak-detection-threshold: 60000  # 60 сек (детектирование утечки соединения)
```

**Heckel's formula (размер пула):**
```
pool_size = (core_count × 2) + effective_spindle_count
```
- 4 cores, 1 SSD → pool = 9.
- 8 cores, 2 SSD → pool = 18.
- Для cloud-БД (RDS): обычно 10–20 (DB — bottleneck, не приложение).

**Почему не увеличивать пул:**
- Много соединений → DB contention (lock, memory, CPU).
- Каждый connection = memory в БД (2–10 MB на соединение).
- 100 connections × 10 MB = 1 GB памяти БД (займёт ресурсы у других клиентов).
- DB не масштабируется линейно с числом соединений (limit: max_connections).

**Мониторинг (HikariCP metrics):**
```java
// JMX: HikariPool-1
// Metrics: active, idle, waiting, timeout
// Prometheus (micrometer):
hikaricp_connections_active        // активные соединения
hikaricp_connections_idle          // idle соединения
hikaricp_connections_waiting       // ожидающие (в очереди)
hikaricp_connections_timeout_total // timeout'ы (пул исчерпан)
```
- **Active ≈ max постоянно** → увеличить пул или оптимизировать запросы (N+1, long transactions).
- **Waiting > 0** → не хватает соединений, пул загружен.
- **Timeout > 0** → пул исчерпан, запросы ждут > connection-timeout.
- **Idle ≈ max постоянно** → пул слишком большой, уменьшить.

**Антипаттерны:**
- ❌ **Общий пул для нескольких сервисов** → contention (одна транзакция блокирует соединения для других).
- ❌ **Держать соединение долго** (не завершать транзакцию) → блокирует пул, другие запросы ждут.
- ❌ **`maximum-pool-size = 100` «на всякий случай»** → DB падает (memory, lock contention).
- ❌ **`minimum-idle < maximum-pool-size`** → пул resize'ится (overhead), лучше фиксированный (minimum = maximum).

**Follow-up (что спросит интервьюер):**
- «Как выбрать размер пула для cloud-БД (RDS)?» → `maximum-pool-size` = 10–20 (DB — bottleneck). `max-lifetime` < `idle timeout` RDS (чтобы не получить разрыв). Проверить: `hikaricp_connections_active` vs `max` — если всегда 100% → увеличить или оптимизировать запросы.
- «Что делать, если `hikaricp_connections_waiting` > 0?» → Пул загружен: увеличить `maximum-pool-size` (если DB выдержит), или оптимизировать запросы (N+1, long transactions), или увеличить `connection-timeout` (дать больше времени ждать).
- «Как детектировать утечку соединения?» → `leak-detection-threshold = 60000` (60 сек) — если соединение используется > 60 сек, HikariCP логирует stack trace. Или JMX: `hikaricp_connections_active` растёт без возвратов → утечка.
- «Чем HikariCP отличается от C3P0 / DBCP?» → HikariCP: минимальный overhead (fast path, no reflection), 10K+ соединений/сек. C3P0/DBCP: медленнее (reflection, synchronization), legacy. HikariCP — default Spring Boot, рекомендую для всех новых проектов.

### 13. Query optimization: EXPLAIN, индексы, covering index, partial index

Оптимизация запросов — главный источник производительности БД. Ключевые инструменты: EXPLAIN (анализ плана), индексы (ускорение поиска), covering/partial index (оптимизация под конкретные запросы).

**EXPLAIN (PostgreSQL):**
```sql
-- Полный анализ: план + время + буферы
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)
SELECT * FROM orders WHERE user_id = 123 AND status = 'ACTIVE';
```
- **Seq Scan** (полный обход таблицы): плохо, если таблица большая (> 100K строк).
- **Index Scan** / **Bitmap Index Scan**: хорошо (по индексу, меньше строк).
- **Nested Loop Join**: если одна сторона маленькая (< 1000 строк) — вложено в цикл.
- **Hash Join**: если обе стороны большие — построение hash-таблицы.
- **Seq Scan on Index**: если индекс не помогает (selectivity низкая, planner выбирает seq scan).

**Типы индексов:**
- **B-tree** (default): для `=`, `<`, `>`, `BETWEEN`, `IN`, `ORDER BY`. Подходит для 90% случаев.
- **Composite index:** `CREATE INDEX idx ON orders(user_id, status);` — порядок колонок важен (leftmost prefix): запрос `WHERE user_id = ?` использует индекс, `WHERE status = ?` — нет.
- **Covering index** (INCLUDE): `CREATE INDEX idx ON orders(user_id) INCLUDE (total, created_at);` — запрос `SELECT total, created_at FROM orders WHERE user_id = ?` удовлетворяется из индекса (index-only scan), без обращения к таблице.
- **Partial index:** `CREATE INDEX idx ON orders(user_id) WHERE status = 'ACTIVE';` — меньше, быстрее, если фильтр частый (только active строки в индексе).
- **GIN/GiST:** для full-text (GIN), геоданных (GiST), JSONB (GIN), массивов (GIN).

**Когда индекс не помогает:**
- **Selectivity** (< 10% или > 90% строк): planner выбирает seq scan (индекс не эффективен).
- **Function on column:** `WHERE UPPER(email) = 'X'` — индекс на `email` не работает (функция меняет значение). Решение: expression index `CREATE INDEX ON orders(UPPER(email));`.
- **OR:** `WHERE a = 1 OR b = 2` — два отдельных индекса (bitmap OR), или переписать запрос (UNION).
- **Type mismatch:** `WHERE varchar_col = 123` (implicit cast) — индекс не используется. Решение: явный cast `WHERE varchar_col = '123'`.

**Оптимизация (пример):**
```sql
-- ❌ Seq Scan (100K строк):
SELECT * FROM orders WHERE user_id = 123;
-- EXPLAIN: Seq Scan on orders (cost=0.00..1234.00 rows=1)

-- ✅ Index Scan:
CREATE INDEX idx_orders_user ON orders(user_id);
SELECT * FROM orders WHERE user_id = 123;
-- EXPLAIN: Index Scan using idx_orders_user (cost=0.42..8.44 rows=1)
```

**VACUUM / ANALYZE:**
- **VACUUM:** удаляет dead tuples (после UPDATE/DELETE), обновляет statistics, уменьшает bloat.
- **ANALYZE:** обновляет statistics для planner (распределение данных, selectivity).
- **Autovacuum:** автоматически (по умолчанию каждые 15 мин, настраивается через `autovacuum_naptime`).
- **Мониторинг:** `pg_stat_user_tables` (n_dead_tup, last_autovacuum, last_analyze) — если n_dead_tup растёт → bloat, нужно VACUUM.

**Follow-up (что спросит интервьюер):**
- «Как выбрать между B-tree и GIN?» → B-tree: точечный поиск, диапазон (90% случаев). GIN: JSONB, full-text, массивы (если колонка содержит сложные структуры). GIN медленнее на чтение, но быстрее на сложных фильтрах.
- «Когда covering index не поможет?» → Если запрос выбирает колонки, которых нет в `INCLUDE` — нужен index-only scan, но он не сработает. Или если `SELECT *` (все колонки) — covering не поможет.
- «Как определить, что индекс не используется?» → EXPLAIN: если `Seq Scan` вместо `Index Scan` — индекс не используется. Причины: selectivity, function on column, type mismatch. `pg_stat_user_tables`: `idx_scan` = 0 (индекс не сканировался).
- «Что делать с bloat (dead tuples)?» → VACUUM (удалить dead tuples), ANALYZE (обновить statistics). Autovacuum (автоматически). Если bloat критичен — `VACUUM (FULL, VERBOSE)` (перестроить таблицу, но блокирует).

### 14. Serialization overhead: JSON vs Protobuf vs Avro, когда что

Выбор формата сериализации определяет latency и bandwidth распределённых систем. Три основных формата: JSON (человекочитаемый), Protobuf (бинарный, schema-driven), Avro (бинарный, schema evolution).

**Сравнение:**

| Формат | Размер | Время парсинга | Schema | Человекочитаемый | Типовой сценарий |
|--------|--------|----------------|--------|------------------|-----------------|
| **JSON** | 100% (baseline) | 100% | Нет (dynamic) | Да | REST API, config, logging |
| **Protobuf** | 30–40% | 3–10× быстрее | `.proto` (strong) | Нет (binary) | gRPC, high-throughput (1M+ msg/сек) |
| **Avro** | 40–60% | 5–10× быстрее | `.avsc` (strong) | Нет (binary) | Kafka, data pipelines, schema evolution |

**Когда что:**
- **JSON:** REST API (external), config files, logging. Простота и человекочитаемость > скорость. Подходит для low-throughput (< 1K msg/сек).
- **Protobuf:** gRPC (internal microservices), high-throughput (1M+ msg/сек). Binary + schema = компактно + быстро. Подходит для high-load API, real-time.
- **Avro:** Kafka (data pipelines), schema evolution (добавление полей без breaking change). Подходит для event-driven, batch processing.

**Оптимизация JSON (если нужно остаться на JSON):**
- **Compact:** без whitespace, без pretty print (`mapper.writeValueAsString` по умолчанию compact).
- **Field naming:** короткие имена (`id`, `ts` вместо `createdAt`, `description`).
- **Streaming:** Jackson `JsonParser` (не парсить весь JSON в объект, читать по полям).
- **Zero-copy:** `byte[]` вместо `String` (если не нужна обработка текста).
- **Compression:** gzip (10:1 для JSON, но CPU overhead) — для ответов > 1 КБ.

```java
// ✅ Streaming (Jackson): читать только нужные поля
JsonParser parser = mapper.getFactory().createParser(json);
long id = 0;
while (parser.nextToken() != null) {
    if ("id".equals(parser.getCurrentName())) {
        id = parser.getLongValue();  // только нужное поле
    }
}
```

**Protobuf (gRPC):**
```java
// .proto:
message Order {
    int64 id = 1;
    string status = 2;
    int64 total = 3;
}

// Java:
Order order = Order.newBuilder()
    .setId(123)
    .setStatus("ACTIVE")
    .setTotal(1000)
    .build();
byte[] data = order.toByteArray();  // 10× компактнее JSON
```

**Avro (Kafka):**
```java
// .avsc:
{
  "type": "record",
  "name": "Order",
  "fields": [
    {"name": "id", "type": "long"},
    {"name": "status", "type": "string"}
  ]
}
```
**Плюс:** schema evolution (добавление полей без breaking change, backward/forward compatibility).

**Follow-up (что спросит интервьюер):**
- «Когда JSON лучше, чем Protobuf?» → Когда нужна человекочитаемость (debug, logging), dynamic schema (неизвестные поля), low-throughput (< 1K msg/сек). Для high-load API — Protobuf (10× компактнее, 3–10× быстрее).
- «Как реализовать schema evolution в Avro?» → Добавить поле с default значением (backward compatible), или optional поле (forward compatible). Avro-валидатор проверит совместимость. Protobuf: field number нельзя менять, только добавлять (reserved numbers).
- «Как оптимизировать JSON-сериализацию в hot path?» → Streaming (Jackson `JsonParser`), DTO (только нужные поля), object reuse (статический `ObjectMapper`), compact (без pretty print). Bench (JMH): Jackson vs Protobuf — если Protobuf 10× быстрее — перейти на Protobuf.
- «Что такое zero-copy в сериализации?» → Передача данных без копирования (Netty `ByteBuf` — данные не копируются в String). Для high-throughput (1M+ msg/сек) — снижает CPU overhead.

### 15. String и StringBuilder: когда string concatenation становится bottleneck

Конкатенация строк в циклах — типичный источник allocation rate и GC-пауз. `+=` создаёт новый `String` на каждую итерацию (копирование всей строки), что даёт O(n²) времени и O(n²) allocation. Для n=1000: 1000 объектов String, 500 500 символов скопировано. `StringBuilder` решает проблему: 1 буфер, append O(1) (амортизированно), 1 allocation.

**Проблема:**
```java
// ❌ Конкатенация в цикле: O(n²) allocation
String result = "";
for (int i = 0; i < 1000; i++) {
    result += "item" + i;  // каждое += создаёт новый String (copy!)
}
// 1000 String objects, 1000 allocations, O(n²) time
```

**Решение:**
```java
// ✅ StringBuilder: 1 allocation, O(n) time
StringBuilder sb = new StringBuilder(4000);  // предвыделить capacity
for (int i = 0; i < 1000; i++) {
    sb.append("item").append(i);
}
String result = sb.toString();  // 1 allocation
```

**Когда string concatenation (`+=`) допустима:**
- **Мало итераций** (< 10): JIT оптимизирует (внутренне использует `StringBuilder`).
- **Короткая строка** (< 100 chars): overhead allocation мал.
- **Редкий путь выполнения:** не hot code (не вызывается чаще 100 раз/сек).

**Когда `StringBuilder` обязателен:**
- **Hot loop** (1000+ итераций): `+=` даёт O(n²) allocation.
- **Длинные строки** (10K+ chars): копирование на каждую итерацию дорого.
- **High throughput** (1M строк/сек): allocation rate критичен.

**Другие оптимизации:**
- **`String.intern()`:** для повторяющихся строк (deduplication в string pool), но **не использовать в hot path** (metaspace растёт, GC не собирает).
- **`String.valueOf()`** vs `"" + x`: аналогично, `String.valueOf` чище (явно показывает намерение).
- **`String.format()`:** медленно (Locale, regex), **избегать в hot path**.
- **`String.join(",", list)`:** читабельно, внутренне использует `StringBuilder` (без O(n²)).

**Bench (JMH, n=1000):**
```java
@Benchmark
public String concat(Data d) {
    String s = "";
    for (int i = 0; i < d.n; i++) s += "x";
    return s;
}

@Benchmark
public String builder(Data d) {
    StringBuilder sb = new StringBuilder(d.n);
    for (int i = 0; i < d.n; i++) sb.append('x');
    return sb.toString();
}
// Результат: concat = 50 мкс, builder = 5 мкс (10× быстрее)
```

**Практические рекомендации:**
- Для 1–2 конкатенаций — `+` (JIT оптимизирует, создаёт StringBuilder).
- Для цикла — `StringBuilder` (предвыделить capacity: `new StringBuilder(expectedSize)`).
- Для `String.format` в hot path — избегать (Locale, regex), использовать `StringBuilder`.
- Для `String.join` — ок для одного вызова, для цикла — `StringBuilder`.
- Для `String.intern` — только для повторяющихся строк (enum, country codes), не в hot path.

**Follow-up (что спросит интервьюер):**
- «Почему `+=` в цикле O(n²)?» → Каждая итерация создаёт новый `String` (копирование всей текущей строки + новый символ). Для n=1000: 1000 копирований, суммарно 1+2+...+1000 = 500 500 символов скопировано. `StringBuilder` — 1 буфер, append O(1) (амортизированно).
- «Когда `String.intern()` поможет?» → Когда много повторяющихся строк (например, enum values, country codes). `intern()` дедуплицирует в string pool. Но **не использовать в hot path** — metaspace растёт, GC не собирает intern'ed strings.
- «Чем `String.join` отличается от `StringBuilder`?» → `String.join(",", list)` — convenience method, внутренне использует `StringBuilder`. Для одного вызова — ок. Для цикла — явно `StringBuilder` (контроль capacity, append).
- «Как оптимизировать `String.format`?» → Избегать в hot path (Locale, regex). Если нужно — предвычислить формат (Pattern), или использовать `StringBuilder` + `append` (быстрее).

### 16. Object allocation rate: как найти и устранить

Высокий allocation rate (100+ MB/сек) — главный источник GC-пауз и потери throughput. Оптимизация allocation снижает нагрузку на GC и улучшает latency. Типичные источники: autoboxing, stream intermediate, string creation, collection growth. Диагностика: async-profiler (`-e alloc`), JFR (Memory → Allocation).

**Диагностика:**
```bash
# GC log (allocation rate):
-Xlog:gc*,gc+heap=debug:file=gc.log:time,uptime,level,tags

# JFR (Java Flight Recorder):
java -XX:StartFlightRecording=duration=60s,filename=rec.jfr -jar app.jar

# async-profiler (allocation profile):
./profiler.sh -e alloc -d 30 <pid>
# Результат: flame graph — какой класс/метод allocates

# JMC (JDK Mission Control):
# Открыть rec.jfr → Memory → Allocation (какой класс, сколько раз)
```

**Типичные источники allocation:**
1. **Autoboxing:** `Integer x = i;` → allocation `Integer` объекта. Решение: primitive (`int`), `IntStream`, Eclipse Collections (`IntIntMap`).
2. **Lambda capture:** lambda захватывает переменную → allocation `LambdaForm` объекта. Решение: static method, или если capture final — ок (JIT оптимизирует).
3. **Stream intermediate:** `stream().map().filter().collect()` → allocation на каждый элемент (Stream, Spliterator). Решение: for loop (если hot path).
4. **String creation:** `"" + x`, `String.format` → allocation String. Решение: `StringBuilder`, предвычисление.
5. **Collection growth:** `ArrayList.add` → resize (копирование массива). Решение: `new ArrayList<>(expectedSize)` (предвыделить capacity).

**Оптимизация:**
```java
// ❌ Autoboxing: Integer объекты (16+ байт на элемент)
Map<Integer, Integer> map = new HashMap<>();
map.put(1, 2);  // Integer boxing

// ✅ Primitive collections (Eclipse Collections): int (4 байта)
IntIntMap map = IntIntMap.newHashMap();
map.put(1, 2);  // primitive, no boxing
```

```java
// ❌ Stream (allocation per element: Stream, Spliterator, lambda)
List<Result> results = items.stream()
    .map(this::process)  // allocation per call
    .collect(Collectors.toList());

// ✅ For loop (no allocation):
List<Result> results = new ArrayList<>(items.size());  // предвыделить
for (Item item : items) {
    results.add(process(item));
}
```

**Метрики:**
- **Allocation rate** (MB/сек): JFR (Memory → Allocation), GC log.
- **Object count** (after GC): если растёт — memory leak (объекты не собираются).
- **GC frequency:** если Young GC каждые 10 сек — allocation слишком высокий, оптимизировать.
- **Top allocating classes:** async-profiler (`-e alloc`) → flame graph → топ-5 классов по allocation.

**Практический чек-лист:**
1. Замерить allocation rate (JFR, GC log) — baseline.
2. async-profiler (`-e alloc`) → flame graph → топ-5 аллокаторов.
3. Для каждого: можно ли заменить на primitive, for loop, предвыделение?
4. Bench (JMH) до/после — замерить эффект.
5. Load test — проверить в production-условиях.

**Follow-up (что спросит интервьюер):**
- «Как найти топ-5 источников allocation?» → async-profiler (`-e alloc -d 30 <pid>`) → flame graph → широкие блоки наверху = топ аллокаторы. Или JFR (Memory → Allocation) → сортировка по классу.
- «Почему stream allocates больше, чем for loop?» → Stream создаёт объекты: `Stream`, `Spliterator`, lambda (для `map`, `filter`). For loop — нет промежуточных объектов. Для hot path (1M+ элементов) — for loop быстрее.
- «Когда autoboxing не критичен?» → Если allocation rate низкий (< 10 MB/сек), если данные небольшие (< 1K элементов). Для 1M+ элементов в hot path — обязательно primitive collections.
- «Как проверить, что оптимизация allocation дала эффект?» → Сравнить GC-лог до/после: allocation rate (MB/сек), GC frequency, pause time. Если allocation rate снизился на 50%+ и GC реже — оптимизация работает.

### 17. CPU profiling: async-profiler, JFR, hot spots

CPU профилирование — первый шаг в диагностике CPU-bound проблем. Два основных инструмента: async-profiler (flame graph, low overhead) и JFR (built-in, continuous recording).

**Инструменты:**
- **async-profiler** (рекомендуется): low overhead (< 1%), sampling (1000 Hz), HTML flame graph. Режимы: cpu, alloc, lock, wall.
- **JFR (Java Flight Recorder):** built-in (Java 8+), low overhead, continuous recording. Данные: CPU, GC, allocation, lock, I/O.
- **VisualVM:** simple (attach/detach), но high overhead. Для quick checks.
- **Arthas** (Alibaba): online debugging, `profiler start/stop` (по сути обёртка над async-profiler).

**async-profiler (примеры):**
```bash
# CPU profile (30 сек) → HTML flame graph:
./profiler.sh -e cpu -d 30 <pid>

# Allocation profile (какой класс allocates):
./profiler.sh -e alloc -d 30 <pid>

# Lock contention (где блокировки):
./profiler.sh -e lock -d 30 <pid>

# Wall clock (включая I/O, sleep):
./profiler.sh -e wall -d 30 <pid>
```

**JFR (запись и анализ):**
```bash
# Записать 60 сек при запуске:
java -XX:StartFlightRecording=duration=60s,filename=rec.jfr -jar app.jar

# Или online (jcmd):
jcmd <pid> JFR.start duration=60s filename=rec.jfr
jcmd <pid> JFR.dump filename=rec.jfr
```
Открыть: **JDK Mission Control (JMC)** → Timeline (CPU, GC, Memory), Allocation, Locks.

**Как читать flame graph:**
- **Широта** блока = доля CPU (чем шире, тем больше времени).
- **Высота** = глубина stack (чем выше, тем глубже вызов).
- **Hot spot** = широкий блок наверху (частый метод, занимает много CPU).
- **Red blocks** (async-profiler) = native code (JNI, C++).
- **Сравнение:** два flame graph (до/после оптимизации) — увидеть, что изменилось.

**Типичные hot spots:**
- **Serialization** (Jackson, Gson): 20–40% CPU в JSON-heavy приложениях. Оптимизация: Protobuf, streaming, DTO.
- **Regex** (Pattern, Matcher): если complex pattern в hot loop. Оптимизация: предкомпиляция Pattern, simplification.
- **String operations:** `split`, `replaceAll` (regex-based), `concat` (allocation). Оптимизация: `StringBuilder`, `indexOf`.
- **Lock contention** (synchronized, ReentrantLock): профиль `-e lock` → где блокировки. Оптимизация: уменьшить critical section, lock-free.

**Оптимизация после профилирования:**
1. Найти топ-5 горячих методов (flame graph → широкие блоки).
2. Для каждого: можно ли избежать (cache, batch, async, оптимизация алгоритма)?
3. Bench (JMH) до/после — замерить эффект.
4. Load test — проверить в production-условиях.

**Follow-up (что спросит интервьюер):**
- «Чем async-profiler отличается от JFR?» → async-profiler: sampling (1000 Hz), flame graph, low overhead (< 1%). JFR: continuous recording (не sampling), детальные данные (GC, allocation, lock), built-in. Для quick check — async-profiler, для deep dive — JFR.
- «Как найти lock contention?» → async-profiler (`-e lock`) → flame graph → блокировки (сynchronized, ReentrantLock). JFR (Locks) → какие мониторы, сколько времени. Thread dump (`jstack`) → BLOCKED потоки.
- «Что делать, если flame graph показывает 50% в одном методе?» → Оптимизировать этот метод: можно ли избежать (cache, batch), оптимизировать алгоритм (O(n²) → O(n log n)), вынести предвычисление. Bench (JMH) до/после.
- «Как профилировать production без остановки?» → async-profiler (attach к процессу, low overhead), JFR (continuous recording, low overhead). Не использовать VisualVM (high overhead, attach/detach).

### 18. Memory profiling: heap dump, leak detection

Memory leak (heap растёт, GC не собирает) → OOM (OutOfMemoryError). Диагностика: heap dump + анализ в Eclipse MAT. Типичные утечки: ThreadLocal, unbounded collections, listeners, inner classes, static caches. Monitoring: heap usage, GC frequency, old gen usage.

**Диагностика:**
```bash
# Heap dump (live objects — только живые):
jmap -dump:live,format=b,file=heap.hprof <pid>

# Или автоматически при OOM:
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/dumps/

# Анализ: Eclipse MAT (Memory Analyzer Tool)
# - Leak Suspects Report (автоматический анализ)
# - Dominator Tree (какой объект занимает больше всего)
# - GC Root Paths (почему объект не собран — ссылка от GC root)
```

**Типичные утечки:**
1. **ThreadLocal не очищен:** в thread pool значение живёт до смерти потока (а поток живёт долго).
   ```java
   // ✅ Fix: remove в finally
   try {
       context.set(value);
       // работа
   } finally {
       context.remove();  // обязательно
   }
   ```
2. **Collection растёт без bound:** `static List cache = new ArrayList<>();` → добавить limit (Caffeine, LRU, size cap).
3. **Listener не deregistered:** `eventBus.addListener(l);` без `removeListener(l)` → listener живёт, держит reference.
4. **Inner class → outer:** анонимный класс держит reference на outer → если inner живёт долго (в коллекции) → outer тоже не собирается.
5. **Cached result (static Map):** `static Map<Key, Result> cache` → TTL, size limit, или Caffeine (auto-eviction).

**Мониторинг:**
- **Heap usage** (Prometheus): `jvm_memory_used_bytes{area="heap"}` — если растёт без GC → leak.
- **GC frequency:** если Young GC чаще 1/мин — allocation высокий; если Full GC чаще 1/5 мин — утечка.
- **Old gen usage:** если old gen > 80% после full GC — leak (объекты не собираются).
- **Allocation rate** (JFR): если > 100 MB/сек — high allocation, проверить источники.

**Профилактика:**
- **Unit tests (memory):** создать N объектов, проверить heap (JOL — Object Layout, Instrumentation).
- **Интеграционные тесты:** load test (1 час), проверить heap trend (растёт ли без GC).
- **CI:** heap dump в CI (если OOM на load test) — автоматический анализ.
- **Code review:** проверять ThreadLocal (remove в finally), unbounded collections, listeners.
- **Мониторинг в production:** алерт на old gen > 80%, Full GC > 1/5 мин.

**Follow-up (что спросит интервьюер):**
- «Как отличить утечку от нормального роста heap?» → Нормальный рост: heap растёт до 70–80%, затем GC собирает (возвращается к 30–40%). Утечка: heap растёт до 100%, GC не помогает (old gen > 80% после full GC). Heap dump + MAT: если один объект занимает > 50% heap — утечка.
- «Как найти GC root для утечки?» → Eclipse MAT: GC Root Paths → показать, откуда идёт ссылка (thread, static field, cache). Если static field → утечка в static коллекции. Если thread → ThreadLocal не очищен.
- «Что делать, если heap dump > 10 GB?» → `jmap -dump:live` (только живые объекты, меньше). Или `-XX:+HeapDumpOnOutOfMemoryError` (автоматически при OOM). Анализ в MAT (дольное, 10+ GB — медленно).
- «Как настроить мониторинг heap в production?» → Prometheus: `jvm_memory_used_bytes{area="heap"}` + `jvm_gc_pause_seconds`. Алерт: если heap > 80% или Full GC > 1/5 мин. JFR (continuous recording) — allocation, GC.

### 19. I/O optimization: NIO, async I/O, virtual threads

Оптимизация I/O направлена на уменьшение блокировок потоков. Три подхода: NIO (non-blocking, Selector), AIO (async, CompletableFuture), Virtual Threads (Java 21, размонтирование на I/O). Выбор зависит от версии Java и типа нагрузки: CPU-bound → platform threads, I/O-bound → Virtual Threads (Java 21+) или NIO (Java 8–17).

**Blocking I/O (традиционно):**
```java
// ❌ Каждый поток блокируется на read
Socket socket = new Socket(host, port);
InputStream in = socket.getInputStream();
byte[] buf = new byte[8192];
int n = in.read(buf);  // поток заблокирован до завершения read
```
**Проблема:** 1000 соединений = 1000 потоков (каждый ~1 MB stack) = 1 GB памяти. Не масштабируется.

**NIO (Non-Blocking I/O, Java 1.4+):**
```java
// ✅ Selector: 1 поток на 1000 каналов
Selector selector = Selector.open();
SocketChannel channel = SocketChannel.open();
channel.configureBlocking(false);
channel.register(selector, SelectionKey.OP_READ);

while (true) {
    selector.select();  // блокируется, пока есть события
    for (SelectionKey key : selector.selectedKeys()) {
        if (key.isReadable()) {
            read(key.channel());  // non-blocking read
        }
    }
    selector.selectedKeys().clear();
}
```
**Плюс:** 1 поток на 1000 каналов (event-driven). **Минус:** complex code, "callback hell", нужно управлять Selector вручную.

**AIO (Asynchronous I/O, Java 7+):**
```java
// ✅ CompletableFuture: callback, меньше кода
AsynchronousFileChannel channel = AsynchronousFileChannel.open(path);
Future<ByteBuffer> future = channel.read(buf, 0);
ByteBuffer result = future.get();  // блокируется только при получении результата
```
**Плюс:** callback/Future, меньше кода (не нужно управлять Selector). **Минус:** limited API (file, socket), overhead (completion thread).

**Virtual Threads (Java 21):**
```java
// ✅ Blocking code, но JVM размонтирует на I/O
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            byte[] data = httpClient.send(request);  // blocking, но VT размонтируется
            process(data);
        });
    }
}
```
**Плюс:** простой blocking code (не нужно переписывать на NIO/AIO), миллионы потоков (каждый ~几 KB). **Минус:** не для CPU-bound (нет выигрыша), `synchronized` pinning (carrier thread блокируется).

**Когда что:**
- **CPU-bound:** platform threads (fixed pool = N_cpu) — virtual threads не помогут.
- **I/O-bound:** Virtual Threads (Java 21+) — просто, масштабируется (миллионы потоков).
- **Legacy (Java 8–17):** NIO (Netty, Vert.x) или reactive (WebFlux) — virtual threads недоступны.

**Оптимизация:**
- **Batch I/O:** 1000 запросов → 1 batch (JDBC: `addBatch`, `executeBatch`), меньше round-trips.
- **Async I/O:** не блокировать request thread (CompletableFuture, reactive), параллельные запросы.
- **Compression:** gzip (10:1, но CPU overhead) — для ответов > 1 КБ.
- **Connection reuse:** HTTP keep-alive, JDBC connection pool (HikariCP) — меньше TCP handshake.
- **Buffer size:** optimal buffer size (8–64 KB) — слишком маленький → много read, слишком большой → overhead.

**Follow-up (что спросит интервьюер):**
- «Чем Virtual Threads отличаются от NIO?» → Virtual Threads: blocking code, JVM размонтирует на I/O (просто). NIO: non-blocking code (Selector, callback), сложно. Virtual Threads — для I/O-bound, NIO — для legacy (Java 8–17).
- «Когда Virtual Threads не помогут?» → CPU-bound задачи (нет выигрыша, context switching). `synchronized` на hot path (pinning carrier thread). Для CPU-bound — fixed pool = N_cpu.
- «Как настроить Virtual Threads в Spring Boot?» → `spring.threads.virtual.enabled=true` (Spring Boot 3.2+). Или `Executors.newVirtualThreadPerTaskExecutor()` (ручной). Для HTTP-клиента: `HttpClient.newBuilder().executor(vtExecutor)`.
- «Что такое pinning и как избежать?» → `synchronized` на hot path → virtual thread не размонтируется, carrier блокируется. Избежать: заменить `synchronized` на `ReentrantLock`, или вынести lock из hot path.

### 20. Latency optimization: p99, tail latency, как снизить

Tail latency (p99, p99.9) — метрика, которая определяет UX для большинства пользователей. p99 > p50 из-за редких, но долгих событий (GC, lock, cache miss).

**Метрики:**
- **p50** (медиана): 50% запросов быстрее — типовой случай.
- **p95:** 95% запросов быстрее — важно для SLA.
- **p99:** 99% запросов быстрее — критично для UX (1% запросов медленнее).
- **p99.9:** 99.9% запросов быстрее — для high-availability (1 на 1000 запросов).

**Почему p99 > p50 (источники tail latency):**
- **GC pause** (200 мс раз в минуту) → 1.67% запросов медленнее (пауза влияет на все запросы в этот момент).
- **Lock contention** (редко, но долго) → один поток блокируется на lock, другие ждут.
- **Cold cache** (первый запрос — DB, не cache) → первый запрос медленнее (cache miss).
- **Context switching** (если много потоков) → OS переключает контекст, добавляет latency.
- **Network jitter** (packet loss, retransmit) → сетевые задержки (TCP retransmit = 200 мс+).

**Как снизить p99:**
1. **GC:** ZGC (pause < 1 мс) вместо G1 (200 мс) — уменьшает GC-induced tail.
2. **Lock contention:** async-profiler (`-e lock`) → найти hot lock → уменьшить critical section, или lock-free (Atomic, ConcurrentHashMap).
3. **Cold cache:** прогрев (preload hot keys в Caffeine при старте), **TTL jitter** (чтобы кэш не истекал все ключи одновременно — thundering herd).
4. **Batch:** 100 запросов → 1 batch (JDBC `executeBatch`, HTTP batching) — меньше round-trips.
5. **Connection pool:** HikariCP (fast), проверить `hikaricp_connections_waiting` (если > 0 — увеличить пул или оптимизировать запросы).
6. **Async:** не блокировать request thread (CompletableFuture, reactive) — параллельные запросы, меньше waiting.

**Мониторинг (Micrometer + Prometheus):**
```java
// Micrometer: Timer с percentiles
Timer timer = Timer.builder("http.request")
    .publishPercentileHistogram()  // p50, p95, p99, p99.9
    .register(meterRegistry);
timer.record(() -> handleRequest());
```
```promql
# Grafana: p99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# p95
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

**Follow-up (что спросит интервьюер):**
- «Как воспроизвести p99-проблему из production?» → Load test (Gatling/k6: 1000 users, 10 мин) → замерить p99. Если p99 > SLA → профилирование (JFR, async-profiler) → найти источник (GC, lock, cache).
- «Что такое hedged requests и когда применять?» → Послать 2 запроса (на разные реплики), взять первый ответ. Применяется, если p99.9 критичен (trading, real-time). Overhead: 2× запросы, но p99.9 лучше.
- «Как снизить GC-induced tail latency?» → ZGC (pause < 1 мс), или G1 с `-XX:MaxGCPauseMillis=50` (целевая pause). Monitoring: GC-лог (pause time p99). Если pause > 100 мс → сменить GC.
- «Почему p99 важнее, чем p50?» → p50 — типовой случай (50% пользователей). p99 — 1% пользователей, но для них UX плохой (10% запросов медленнее). SLA обычно на p95/p99, не на p50.

### 21. Как оптимизировать медленный endpoint (case study: 10 сек → 100 мс)

Конкретный кейс: endpoint `/api/orders/{id}` — p50 = 10 сек, p99 = 15 сек. Цель: снизить до p50 < 200 мс, p99 < 500 мс.

**Шаг 1: Диагностика (5 мин):**
- **Metrics:** latency p50/p99, error rate (Grafana) — подтвердить проблему.
- **Tracing:** OpenTelemetry (Jaeger/Tempo) — какой span долгий (app, DB, network?).
- **Logs:** stack trace, slow query log (PostgreSQL `log_min_duration_statement=100ms`).

**Шаг 2: Профилирование (10 мин):**
- **async-profiler** (`-e cpu -d 30 <pid>`): flame graph → hot spots (какой метод занимает CPU).
- **JFR** (60 сек): allocation, GC, lock contention — найти GC-induced latency.
- **EXPLAIN ANALYZE:** медленные запросы (DB) — Seq Scan vs Index Scan.

**Шаг 3: Оптимизация (20 мин):**
- **N+1** → fetch join (1 запрос вместо 1000).
- **Missing index** → `CREATE INDEX` (по колонкам в WHERE, JOIN).
- **Unnecessary serialization** → DTO (только нужные поля, без лишних).
- **Synchronous I/O** → async (CompletableFuture) или Virtual Threads (Java 21).
- **No cache** → Caffeine (local, LRU) + Redis (distributed, если нужно).

**Шаг 4: Верификация (5 мин):**
- **Bench** (JMH для микро, Gatling для макро): latency до/после.
- **Load test** (1000 users, 10 мин): p99, error rate — убедиться, что улучшение реальное.

**Пример (конкретный код):**
```java
// ❌ До: 10 сек (N+1 + no index)
public OrderDto getOrder(Long id) {
    Order order = orderRepo.findById(id).get();  // 1 запрос
    List<Item> items = itemRepo.findByOrderId(id);  // N запросов (N+1, N=100 → 101 запросов)
    return new OrderDto(order, items);
}

// ✅ После: 100 мс (fetch join + index)
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Order findByIdWithItems(@Param("id") Long id);

// Индекс:
CREATE INDEX idx_items_order ON items(order_id);
```

**Результат:**
- **Before:** p50 = 10 сек, p99 = 15 сек (N+1: 1000 запросов × 10 мс = 10 сек).
- **After:** p50 = 80 мс, p99 = 150 мс (1 запрос + index + cache).
- **Улучшение:** 100× (p50), 100× (p99).

**Follow-up (что спросит интервьюер):**
- «Как определить, что проблема в N+1, а не в отсутствии индекса?» → EXPLAIN ANALYZE: если `Seq Scan` на items (нет индекса по order_id) — missing index. Если 100 отдельных `SELECT ... WHERE order_id = ?` — N+1. Оба могут быть одновременно.
- «Почему не просто увеличить timeout?» → Timeout — симптом, не решение. Если p99 = 15 сек, пользователи уйдут. Нужно оптимизировать (N+1, index, cache).
- «Как проверить, что cache работает?» → Monitoring: cache hit ratio (Caffeine/Redis metrics). Если hit ratio < 50% — cache неэффективен (не те ключи, или TTL слишком короткий).
- «Что делать, если после оптимизации p99 всё ещё > 500 мс?» → Вернуться к шагу 2 (профилирование): JFR (GC, allocation), async-profiler (lock, CPU), EXPLAIN (DB). Возможно, есть другая проблема (lock contention, GC pause).

### 22. Throughput optimization: batching, parallelism, backpressure

Throughput (операций/сек) и latency (мс на операцию) — trade-off: увеличить throughput → latency растёт (больше задач в очереди). Оптимизация: batching (меньше round-trips), parallelism (параллельные задачи), backpressure (защита от OOM). Выбор стратегии зависит от типа нагрузки: I/O-bound → parallelism, CPU-bound → batching, high-load → backpressure.

**Batching (объединение операций):**
```java
// ❌ До: 1 запрос на операцию (1000 операций = 1000 запросов)
for (Order o : orders) {
    orderRepo.save(o);  // 1 SQL per save
}

// ✅ После: batch (1000 операций = 10 запросов по 100)
orderRepo.saveAll(orders);  // JDBC batch (auto)
// или явно:
for (int i = 0; i < orders.size(); i += 100) {
    orderRepo.saveAll(orders.subList(i, Math.min(i + 100, orders.size())));
}
```
**JDBC batch:** `rewriteBatchedStatements=true` (MySQL), `batch_size` (PostgreSQL) — драйвер объединяет INSERT в один запрос.

**Parallelism (параллельные задачи):**
```java
// ❌ До: sequential (1000 × 10 мс = 10 сек)
for (User u : users) {
    enrich(u);  // 10 ms each
}

// ✅ После: parallel (100 threads × 10 мс = 100 мс)
try (var executor = Executors.newFixedThreadPool(100)) {
    List<CompletableFuture<Void>> futures = users.stream()
        .map(u -> CompletableFuture.runAsync(() -> enrich(u), executor))
        .toList();
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
}
```
**Внимание:** I/O-bound → 100 threads ок (ожидание I/O). CPU-bound → N_cpu threads (больше = context switching без выигрыша).

**Когда batching не поможет:**
- Если операция атомарная (нельзя объединить) — например, UPDATE с уникальным условием.
- Если latency критичен (real-time) — ожидание batch заполнится добавит latency.
- Если данные некоррелированы (batch по времени, не по ключу) — нет выигрыша.

**Backpressure:**
- **Проблема**: producer быстрее consumer → queue растёт → OOM.
- **Решения**:
  - **Bounded queue** (LinkedBlockingQueue(1000)) → producer блокируется, если queue full.
  - **Drop policy** (DiscardPolicy) → бросить старые (если некритично).
  - **Throttling** (rate limit producer): 1000 msg/sec, не 10K.
  - **Reactive** (WebFlux): `onBackpressureBuffer`, `onBackpressureDrop`.

**Метрики:**
- **Queue size** (растёт — consumer не успевает).
- **Throughput** (ops/sec — должен быть стабильным).
- **Rejection count** (если есть — увеличить consumer или drop).

**Follow-up (что спросит интервьюер):**
- «Как выбрать размер batch?» → Зависит от нагрузки: 100–1000 операций в batch. Слишком маленький → много round-trips. Слишком большой → latency (ожидание, пока batch заполнится). Оптимально: замерить (JMH/load test) для конкретного сценария.
- «Почему parallelism не всегда помогает?» → CPU-bound: больше threads = context switching (нет выигрыша). I/O-bound: параллельные запросы (выигрыш). Для CPU-bound — N_cpu threads, для I/O-bound — 10–100× N_cpu.
- «Как настроить backpressure для Kafka consumer?» → `max.poll.records=1000` (ограничить batch), `auto.commit.interval.ms=5000` (регулярный commit). Если consumer не успевает → увеличить `max.poll.records` или добавить partition (параллелизм).
- «Что делать, если queue растёт и throughput падает?» → Consumer не успевает: оптимизировать (batch, async), увеличить consumer (partition, threads), или drop policy (если некритично). Monitoring: queue size, throughput, rejection count.

### 23. APM tools: Datadog, New Relic, Dynatrace — что дают

**APM (Application Performance Monitoring)** — end-to-end мониторинг производительности: distributed tracing, metrics, logging, continuous profiling.

**Компоненты APM:**
- **Tracing (distributed):** `trace_id` передаётся через все сервисы (HTTP headers, gRPC metadata, Kafka headers). Инструмент: OpenTelemetry → Jaeger / Grafana Tempo / Datadog / New Relic.
- **Metrics (Prometheus):** latency (p50/p95/p99), error rate, throughput. Dashboard: Grafana.
- **Logging (structured):** JSON-логи с `trace_id` в MDC → Loki / Datadog / CloudWatch.
- **Profiling (continuous):** async-profiler, JFR — hot spots в production (low overhead).

**Коммерческие APM (Datadog / New Relic / Dynatrace):**
- **Auto-instrumentation:** Java agent автоматически трекает HTTP, JDBC, messaging (Kafka, RabbitMQ), Redis.
- **Real User Monitoring (RUM):** browser/mobile → latency, errors, user experience.
- **Synthetic monitoring:** synthetic requests (каждые 1 мин) → uptime, latency (до реального трафика).
- **Service map:** визуализация зависимостей между сервисами (кто кого вызывает).
- **Стоимость:** дорого (за хост, за GB данных). Для малой команды — Grafana Stack (open-source).

**Открытые альтернативы (Grafana Stack):**
- **Prometheus:** metrics (pull-based, time-series database).
- **Loki:** logs (structured, label-based).
- **Grafana:** dashboards, alerting.
- **Jaeger / Tempo:** distributed tracing (Tempo — дешевле, integrated с Grafana).
- **OpenTelemetry:** vendor-neutral instrumentation (agent, SDK).

**Что смотреть в APM:**
- **Service map** — зависимости между сервисами (кто кого вызывает, latency на каждом hop).
- **Error rate** — 5xx, exceptions (per service).
- **Latency p99** — per endpoint (SLA compliance).
- **Database queries** — slow queries, N+1 (top по времени).
- **Dependency health** — external APIs (payment, email, third-party).

```java
// OpenTelemetry: instrumentation (Java agent — auto, или manual)
// Auto: java -javaagent:opentelemetry-javaagent.jar -jar app.jar
// Manual (для конкретного метода):
Tracer tracer = GlobalOpenTelemetry.getTracer("order-service");
Span span = tracer.spanBuilder("processOrder").startSpan();
try (Scope scope = span.makeCurrent()) {
    orderService.process(order);
    span.setAttribute("order.id", order.getId());
    span.setAttribute("order.total", order.getTotal());
} catch (Exception e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR, e.getMessage());
    throw e;
} finally {
    span.end();
}
```

**Follow-up (что спросит интервьюер):**
- «Как выбрать между Datadog и Grafana Stack?» → Datadog: all-in-one (tracing, metrics, logs, profiling, RUM), дорого. Grafana Stack: open-source (Prometheus + Loki + Grafana + Jaeger/Tempo), дешевле, но нужно настраивать. Для стартапа — Grafana Stack, для enterprise — Datadog.
- «Что такое continuous profiling и зачем он в APM?» → Профилирование в production без остановки: async-profiler (sampling, low overhead) или JFR (continuous recording). Показывает hot spots (какой метод занимает CPU) в реальном времени, не нужно запускать profiler вручную.
- «Как связать logs с traces?» → `trace_id` в MDC (logs) → каждый лог содержит `trace_id` → в APM: search logs by `trace_id` (Grafana Loki: filter by `trace_id`). OpenTelemetry: `trace_id` в MDC автоматически.

### 24. Performance regression testing: как не сломать производительность

**Проблема:** новый код → медленнее (регрессия), но только заметили в production. Регрессия производительности — частая проблема: оптимизация одного метода может ухудшить другой, изменение алгоритма может увеличить allocation.

**Решение:**
1. **Load test в CI**:
   - **Gatling** / **k6**: 1000 users, 5 мин.
   - **Assert**: p99 < 500 ms, error rate < 1%.
   - **Fail build** при регрессии.
2. **Baseline**:
   - Сохранить metrics (p50, p99, throughput) для main branch.
   - Сравнить PR с baseline (если p99 > 10% хуже — alert).
3. **JMH в CI**:
   - Critical methods (serialization, parsing): JMH bench в CI.
   - **Assert**: throughput > baseline × 0.9 (10% tolerance).

**Пример (Gatling + CI):**
```scala
// Gatling (Scala):
class ApiPerfTest extends Simulation {
    val scn = scenario("API")
        .exec(http("Get orders")
            .get("/api/orders")
            .check(status.is(200)))
        .repeat(100) { exec(http("Get order").get("/api/orders/${orderId}")) }

    setUp(scn.inject(users(100).during(5.minutes)))
        .assertion(httpCheck.always().percent(99).time.eloquent.lt(500))
        .protocols(httpc)
}
```
```yaml
# GitHub Actions:
- name: Load test
  run: |
    gatling -r target/gatling/results
    python check_perf.py  # assert p99 < 500 ms
```

**Метрики для assertion:**
- **p99 latency** < 500 ms (SLA).
- **Error rate** < 1%.
- **Throughput** > 1000 req/sec.
- **GC pause p99** < 100 ms.
- **CPU usage** < 80% (не overload).

**Follow-up (что спросит интервьюер):**
- «Как нагрузить production (без риска)?» → **canary** (10% traffic) + **monitoring** (auto-rollback при 5xx > 1%).
- «Как воспроизвести production load в staging?» → **traffic replay** (Gore, tcpcopy) — записать production traffic, воспроизвести в staging.
- «Как выбрать baseline для регрессии?» → Сохранить metrics (p50, p99, throughput) для main branch. Сравнить PR с baseline: если p99 > 10% хуже — alert. Baseline обновляется после каждого merge в main.
- «Что делать, если JMH в CI занимает > 10 мин?» → Запускать только critical methods (serialization, parsing), не все бенчмарки. Или использовать `@Fork(1)` (меньше форков), `@Measurement(iterations = 3)` (меньше итераций).

### 25. Как оптимизировать startup time (JVM + Spring Boot)

**Проблема:** Spring Boot app: 30 сек startup. Для Kubernetes (health check) и scale — критично.

**Диагностика:**
```bash
# Spring Boot:
java -jar app.jar --logging.level.org.springframework=DEBUG
# или:
-Dspring.boot.diagnostics.enabled=true
```
**Что занимает время при старте:**
- **Bean creation** (DI): 1000 beans × 10 ms = 10 сек.
- **Class loading**: 5000 классов × 1 ms = 5 сек.
- **DB connection**: 5 сек (сеть).
- **Caching**: прогрев кэша (Redis, Elasticsearch).

**Оптимизация:**
1. **GraalVM Native Image** (AOT):
   - **Startup**: 100 ms (vs 30 сек JVM).
   - **Memory**: 50 MB (vs 500 MB JVM).
   - **Downside**: build time (10 мин), not all libraries supported.
   - **Spring Boot 3**: `@BuildProperty("spring.aot.processed", "true")`.
2. **CDS (Class Data Sharing)**:
   - Pre-load classes (shared archive).
   - `java -XX:ArchiveClassesAtExit=app.jsa -jar app.jar` (1-й запуск).
   - `java -XX:SharedArchiveFile=app.jsa -jar app.jar` (2-й запуск, быстрее).
3. **Lazy initialization**:
   - `spring.main.lazy-initialization=true` — все beans лениво (first use).
   - **Downside**: first request медленнее.
4. **Reduced beans**:
   - Удалить неиспользуемые beans (`@ConditionalOnProperty`, `@Profile`).
   - **AOT processing** (Spring Boot 3): анализ графа зависимостей, unused beans не создаются.
5. **DB connection pool**:
   - `HikariCP`: `initializationFailTimeout=1` (не ждать DB при startup).
   - **Lazy**: `spring.datasource.hikari.initialization-fail-timeout=1`.

**Метрики:**
- **Startup time** (Prometheus: `jvm_start_time_seconds`).
- **Bean creation time** (Spring Boot diagnostics).
- **First request latency** (если lazy init — first request медленнее).

**Follow-up (что спросит интервьюер):**
- «Как GraalVM Native Image с Spring Boot 3?» → `@NativeImage` + `native-maven-plugin` + `build-native` profile. Build time: 10 мин, но startup: 100 мс (vs 30 сек JVM).
- «Как CDS в Kubernetes?» → InitContainer (создать archive: `java -XX:ArchiveClassesAtExit=app.jsa -jar app.jar`) → main container (use archive: `java -XX:SharedArchiveFile=app.jsa -jar app.jar`).
- «Когда lazy initialization не поможет?» → Если все beans используются при первом запросе (first request медленнее). Lazy init — для beans, которые используются редко (admin, reporting).
- «Как оптимизировать class loading?» → CDS (Class Data Sharing) — pre-load classes в shared archive. Или GraalVM Native Image (AOT — классы не загружаются во время runtime).

### 26. Zero-copy и off-heap memory: когда и как

**Zero-copy** — передача данных без копирования (kernel → user space → kernel). Применяется для file I/O (FileChannel.transferTo), network (Netty FileRegion), Kafka (sendfile). **Off-heap memory** — данные вне JVM heap (не собираются GC), применяется для крупных буферов (> 100 MB) и low-latency (trading, real-time).

**Примеры:**
- **File I/O** (Java NIO): `FileChannel.transferTo()` — данные не копируются в user space.
  ```java
  FileChannel in = FileChannel.open(Path.of("input.dat"));
  SocketChannel out = SocketChannel.open(address);
  in.transferTo(0, in.size(), out);  // zero-copy
  ```
- **Kafka**: `sendfile` (Linux) — данные из page cache напрямую в socket (без user space).
- **Netty**: `FileRegion` — zero-copy file transfer.

**Off-heap memory**: данные вне JVM heap (не собираются GC).

**Когда off-heap:**
- **Большой буфер** (> 100 MB): GC pause (copy, mark) → off-heap (нет GC).
- **Low-latency**: GC pause критичен (trading, real-time).
- **Examples**: Netty `PooledByteBufAllocator` (off-heap), Chronicle Queue, AGPL.

**Пример (Netty off-heap):**
```java
ByteBufAllocator alloc = PooledByteBufAllocator.DEFAULT;
ByteBuf buf = alloc.directBuffer(10 * 1024 * 1024);  // 10 MB off-heap
buf.writeBytes(data);
// Нет GC pressure (вне heap)
// Освобождение: buf.release() (reference counting)
```

**Компромиссы:**
- **Zero-copy**: быстрее (нет копирования), но complex (NIO, kernel features).
- **Off-heap**: нет GC, но **memory leak** (нет GC для cleanup), complex (manual memory management).
- **Выбор:** для большинства приложений — JVM heap + G1/ZGC достаточно. Off-heap/zero-copy — для high-load, low-latency.

**Когда не использовать:**
- **Небольшие данные** (< 10 MB): overhead zero-copy/off-heap > выигрыш.
- **CPU-bound**: zero-copy не помогает (CPU bottleneck).
- **Простое приложение**: JVM heap + G1/ZGC достаточно.

**Follow-up (что спросит интервьюер):**
- «Что такое zero-copy и когда он помогает?» → Передача данных без копирования (kernel → user space → kernel). Помогает для file I/O (FileChannel.transferTo), network (Netty FileRegion), Kafka (sendfile). Для CPU-bound не помогает.
- «Как найти утечку off-heap памяти?» → JFR (Direct ByteBuffer allocation), `NativeMemoryTracking` (NMT): `-XX:NativeMemoryTracking=detail` → `jcmd <pid> VM.native_memory detail`. Если off-heap растёт — поиск источника (buffer не освобождён).
- «Чем DirectByteBuffer отличается от ByteBuffer?» → `ByteBuffer` — в heap (собирается GC), `DirectByteBuffer` — вне heap (не собирается GC, нужно освобождать вручную). Direct быстрее для I/O (нет копирования в user space), но риск утечки.
- «Когда off-heap лучше, чем heap?» → Когда GC pause критичен (trading, real-time), или буфер > 100 MB (GC copy/mark дорог). Для большинства приложений — heap + G1/ZGC достаточно.

### 27. Как профилировать распределённое приложение (distributed tracing)

**Проблема**: 10 микросервисов, request = A → B → C → D. Latency 500 ms, но где bottleneck?

**Решение: distributed tracing** (OpenTelemetry):
- **Trace**: один request (A → B → C → D) = один `trace_id`.
- **Span**: одна операция в сервисе (A: `handleRequest`, B: `process`, ...).
- **Context propagation**: `trace_id` + `span_id` передаются через headers (HTTP, gRPC, Kafka).

**Instrumentation (OpenTelemetry):**
```java
// Auto-instrumentation (Java agent):
java -javaagent:opentelemetry-javaagent.jar -jar app.jar

// Manual (если agent не подходит):
Tracer tracer = GlobalOpenTelemetry.getTracer("my-service");
Span span = tracer.spanBuilder("processOrder").startSpan();
try (Scope scope = span.makeCurrent()) {
    orderService.process(order);
    span.setAttribute("order.id", order.getId());
} catch (Exception e) {
    span.recordException(e);
    throw e;
} finally {
    span.end();
}
```

**Storage / Visualization:**
- **Jaeger**: open-source, distributed tracing.
- **Grafana Tempo**: integrated with Grafana, дешевле.
- **Datadog / New Relic**: commercial, APM + tracing.

**Как читать trace:**
- **Waterfall**: каждый span = строка, ширина = время.
- **Bottleneck**: самый широкий span (долгий метод).
- **Parallel spans**: если spans параллельны (fan-out) — суммировать время.
- **Error**: span с exception (красный).

**Метрики:**
- **Trace duration** (p50, p99): total time.
- **Span duration** (per service): где bottleneck.
- **Error rate** (per service): какой сервис падает.
- **Throughput** (traces/sec): load.

**Follow-up (что спросит интервьюер):**
- «Как sampling?» → **head-based** (10% traces — решение на клиенте) или **tail-based** (all errors + 1% random — решение на коллекторе). Tail-based лучше: не теряем errors.
- «Как correlation с logs?» → `trace_id` в MDC (logs) → каждый лог содержит `trace_id` → search logs by `trace_id` (Grafana Loki, Datadog).
- «Что такое head-based vs tail-based sampling?» → Head-based: решение на клиенте (10% traces). Tail-based: решение на коллекторе (all errors + 1% random). Tail-based лучше: не теряем errors, но overhead выше (все traces передаются).
- «Как оптимизировать overhead tracing?» → Sampling (10% traces), не все атрибуты (только нужные), async (не блокировать request thread). OpenTelemetry: `Sampler.parentBasedAlwaysSample()` (если parent sampled — sample).

### 28. Как оптимизировать serialization (Jackson, Gson, Protobuf)

**Проблема**: JSON serialization = 20–40% CPU в API-heavy приложениях. Сериализация — один из главных источников CPU overhead в REST API. Оптимизация: streaming (Jackson), DTO (только нужные поля), Protobuf (бинарный формат, 10× компактнее), object reuse (статический ObjectMapper).

**Оптимизация Jackson:**
```java
// 1. Streaming (не парсить весь JSON):
JsonParser parser = mapper.getFactory().createParser(json);
long id = 0;
while (parser.nextToken() != null) {
    if (parser.getCurrentName().equals("id")) {
        id = parser.getLongValue();  // только нужное поле
    }
}

// 2. DTO (только нужные поля):
public record OrderDto(Long id, String status, long total) {}
// Вместо Order entity (50 полей)

// 3. Object reuse (mapper, generator):
private static final ObjectMapper MAPPER = new ObjectMapper();
// Не создавать new ObjectMapper() per request

// 4. Compact: без pretty print:
mapper.writeValueAsString(obj);  // compact (по умолчанию)
// mapper.writerWithDefaultPrettyPrinter().writeValueAsString(obj);  // pretty (медленно)
```

**Gson vs Jackson:**
- **Gson**: проще (reflection), но медленнее (no streaming, no DTO projection).
- **Jackson**: быстрее (streaming, DTO), но complex (configuration).
- **Выбор:** для hot path — Jackson (streaming, DTO), для простого кода — Gson.

**Оптимизация Jackson (чек-лист):**
1. **Object reuse:** статический `ObjectMapper` (не `new ObjectMapper()` per request).
2. **DTO:** только нужные поля (без лишних, без entity).
3. **Streaming:** `JsonParser` (не парсить весь JSON в объект).
4. **Compact:** без pretty print (default).
5. **Field naming:** короткие имена (`id`, `ts` вместо `createdAt`).

**Оптимизация Protobuf:**
- **`toByteString()`** (lazy evaluation) вместо `toByteArray()` (копирует).
- **gRPC:** auto (framework оптимизирует serialization).
- **Schema:** field number нельзя менять, только добавлять (reserved numbers).

**Protobuf (gRPC):**
```java
// .proto:
message Order {
    int64 id = 1;
    string status = 2;
    int64 total = 3;
}

// Java:
Order order = Order.newBuilder()
    .setId(123)
    .setStatus("ACTIVE")
    .setTotal(1000)
    .build();
byte[] data = order.toByteArray();  // 10× компактнее JSON
```
**Плюс**: binary (компактно), schema (типизация), 3-10× быстрее parsing.

**Avro (Kafka):**
```java
// .avsc:
{"type": "record", "name": "Order", "fields": [
    {"name": "id", "type": "long"},
    {"name": "status", "type": "string"}
]}
```
**Плюс**: schema evolution (добавление полей без breaking change).

**Bench (JMH):**
```java
@Benchmark
public int jacksonSerialize(Data d) {
    return mapper.writeValueAsBytes(d.order).length;
}

@Benchmark
public int protobufSerialize(Data d) {
    return d.orderPb.toByteArray().length;
}
// JSON: 500 bytes, 10 мкс
// Protobuf: 50 bytes, 1 мкс (10× быстрее)
```

**Follow-up (что спросит интервьюер):**
- «Как compression?» → gzip (10:1 для JSON, но CPU overhead). Для 1 KB+ — ок, для 100 bytes — нет. Для бинарных данных (images, video) — не работает.
- «Как zero-copy?» → Netty `ByteBuf` (не копировать в String). Для high-throughput (1M+ msg/сек) — снижает CPU overhead.
- «Когда Gson лучше, чем Jackson?» → Когда нужен простой API (reflection, без configuration). Jackson быстрее (streaming, DTO projection), но complex (configuration). Для hot path — Jackson, для простого кода — Gson.
- «Как оптимизировать Protobuf?» → Использовать `toByteString()` (lazy evaluation), не `toByteArray()` (копирует). Для gRPC — auto (framework оптимизирует).
