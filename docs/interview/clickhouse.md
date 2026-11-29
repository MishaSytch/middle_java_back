# ClickHouse

Разбор ClickHouse на уровне middle+: позиционирование против RDBMS, колоночное хранение и компрессия, MergeTree-семейство, индексы (PRIMARY / SKIP / SET), агрегация и движки, репликация и шардирование, MV и mutation, выбор под сценарий.

---

### 1. Что такое ClickHouse и когда его применять

**ClickHouse** — колоночная аналитическая СУБД (OLAP), оптимизированная для агрегации по огромным выборкам (миллиарды строк) в секунды. Не заменяет PostgreSQL/MySQL — решает другую задачу.

**Ключевое отличие от RDBMS:**

| Критерий | RDBMS (PostgreSQL) | ClickHouse |
|----------|-------------------|------------|
| Тип нагрузки | OLTP (много мелких UPDATE/SELECT) | OLAP (много тяжёлых SELECT по агрегатам) |
| Хранение | Рядковое (row-oriented) | Колоночное (column-oriented) |
| Компрессия | Низкая (строки гетерогенны) | Высокая (колонка = однородные данные) |
| UPDATE / DELETE | Быстрые | Медленные (mutation — фоновый rewrite) |
| ACID транзакции | Полные | Ограниченные (insert-only) |
| Масштабирование | Вертикальное + шардирование | Горизонтальное (шарды + реплики) |
| Типичный запрос | `SELECT ... WHERE id = 42` (1 строка) | `SELECT ... GROUP BY ... OVER 10亿 строк` |
| Латентность | Миллисекунды (точечный) | Секунды (агрегатный) |

**Когда применять ClickHouse:**
- Логи и события: веб-аналитика, APM, аудит.
- Метрики: Prometheus-like storage, телеметрия, IoT.
- Отчёты: dашборды, BI-отчёты по фактам.
- Рекомендательные системы: feature-хранилище.
- Финтех: транзакционные аналитики (не операционные!).

**Когда НЕ применять:**
- OLTP: заказы, CRUD, короткие транзакции → PostgreSQL.
- Частые UPDATE/DELETE: ClickHouse — insert-only, mutation медленная.
- Сложные JOIN: ClickHouse поддерживает JOIN, но оптимизация слабее RDBMS.
- Малые объёмы (< 10GB): Overhead инфраструктуры не оправдан.

```sql
-- Типичный OLAP-запрос: агрегация по миллионам строк
SELECT
    toDate(request_time) AS day,
    count() AS requests,
    quantile(0.95)(response_ms) AS p95_latency,
    countIf(status >= 500) AS errors
FROM http_logs
WHERE request_time >= now() - INTERVAL 30 DAY
GROUP BY day
ORDER BY day;
-- 10 млрд строк → 2-5 сек (RDBMS: часы)
```

**Follow-up (что спросит интервьюер):**
- «Почему ClickHouse не заменяет PostgreSQL?» → OLTP vs OLAP: RDBMS оптимизирован для точечных UPDATE, ClickHouse — для агрегации. В OLTP ClickHouse будет медленнее.
- «Можно ли делать UPDATE в ClickHouse?» → Да, через mutation (`ALTER TABLE ... UPDATE`), но это фоновый rewrite — не для OLTP.
- «Какой минимальный объём данных для ClickHouse?» → Практически < 10GB — не оправдано. От 100GB+ — эффект компрессии и параллелизма начинает работать.

---

### 2. Колоночное хранение и компрессия

**Колоночное хранение** — данные хранятся колонка за колонкой, а не строка за строкой. Это основа производительности OLAP.

**Как устроено:**

```text
Рядковое (PostgreSQL):
┌────┬──────┬──────┬──────┐
│ id │ name │ age  │ city │
├────┼──────┼──────┼──────┤
│ 1  │ Ира  │ 25   │ SPb  │  ← строка 1
│ 2  │ Пет  │ 30   │ MSK  │  ← строка 2
│ 3  │ Аня  │ 22   │ SPb  │  ← строка 3
└────┴──────┴──────┴──────┘

Колоночное (ClickHouse):
id:   [1, 2, 3]
name: [Ира, Пет, Аня]
age:  [25, 30, 22]
city: [SPb, MSK, SPb]
```

**Почему колоночное быстрее для агрегации:**

1. **Чтение только нужных колонок**: `SELECT count() FROM t` — читает 0 колонок (count хранится в метаданных). `SELECT sum(age)` — читает 1 колонку, не name/city.
2. **Компрессия**: однородные данные (все `age` — числа, все `city` — строки из небольшого набора) сжимаются лучше.
3. **Векторизация**: SIMD-инструкции (AVX) работают на однородных массивах.
4. **Параллелизм**: колонка разбивается на блоки, блоки обрабатываются параллельно (много потоков).

**Алгоритмы компрессии ClickHouse:**

| Алгоритм | Когда | Эффективность |
|----------|-------|---------------|
| **LZ4** (default) | Универсальный, быстрый | ~3-5x, низкая CPU |
| **ZSTD** | Большая компрессия | ~5-10x, выше CPU |
| **None** | Уже сжатые данные (gzip-архив) | 1x |
| **Gorilla** (для floats) | Время, температура, метрики | ~10-20x |

**Уровни компрессии:**

```text
Данные → [Компрессия по умолчанию: LZ4]
        → [Опционально: ZSTD для медленных дисков]
        → [Каденция: каждый блок ~64KB компрессируется отдельно]
```

**Как компрессия влияет на производительность:**
- **Чтение**: меньше I/O с диска → быстрее (SSD: ~3x, HDD: ~10x).
- **Память**: данные в uncompressed state в RAM для обработки → меньше RAM.
- **Сеть**: репликация передаёт сжатые данные → меньше трафика.

```sql
-- Проверка компрессии:
SELECT
    table,
    formatReadableSize(data_uncompressed_bytes) AS uncompressed,
    formatReadableSize(data_compressed_bytes) AS compressed,
    round(data_uncompressed_bytes / data_compressed_bytes, 2) AS ratio
FROM system.tables
WHERE database = 'analytics';
-- Результат: ratio 3-5 (LZ4), 5-10 (ZSTD)
```

**Follow-up (что спросит интервьюер):**
- «Почему колоночное лучше для агрегации?» → Чтение только нужных колонок + компрессия + SIMD + параллелизм.
- «Какой алгоритм компрессии по умолчанию?» → LZ4: баланс скорости и эффективности. ZSTD — для больших объёмов и медленных дисков.
- «Как проверить, работает ли компрессия?» → `system.tables`: `data_compressed_bytes / data_uncompressed_bytes`. Если ratio < 1.5 — данные не сжимаются (уже сжатые или случайные).

---

### 3. MergeTree и её варианты

**MergeTree** — базовое семейство движков хранения в ClickHouse. Все основные движки — варианты MergeTree с разными фичами.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    MT["MergeTree (базовый)"] --> ORD["OrdinaryMergeTree<br/>(legacy)"]
    MT --> REP["ReplicatedMergeTree<br/>(репликация)"]
    MT --> REB["ReplacingMergeTree<br/>(dedup по верциям)"]
    MT --> SUM["SummingMergeTree<br/>(агрегация при merge)"]
    MT --> AGG["AggregatingMergeTree<br/>(state-агрегаты)"]
    MT --> COLL["CollapsingMergeTree<br/>(sign-коллэпс)"]
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class MT,ORD n0
    class REP,REB,SUM,AGG,COLL n1
```

**Ключевые движки:**

| Движок | Назначение | Ключевая фича |
|--------|-----------|---------------|
| **MergeTree** | Базовый, insert-only | ORDER BY + первичный индекс |
| **ReplicatedMergeTree** | Репликация между узлами | `replicated path`, zookeeper |
| **ReplacingMergeTree** | Версионирование строк | Dedup по `version` (опционально) |
| **SummingMergeTree** | Агрегация сумм | Суммирует числовые колонки при merge |
| **AggregatingMergeTree** | State-агрегаты | Хранит `AggregatingFunction` state |
| **CollapsingMergeTree** | Удаление через sign | `sign` + `version`: +1 и -1 |

**Пример: ReplacingMergeTree для версионирования:**

```sql
-- Таблица событий с версионированием: последние данные по key
CREATE TABLE events_v2 (
    event_id UInt64,
    event_time DateTime,
    value String,
    version UInt32  -- версия: большие перезаписывают маленькие
)
ENGINE = ReplacingMergeTree(version)
ORDER BY event_id;
-- При merge: по event_id остаётся строка с максимальным version
-- ВАЖНО: dedup происходит при merge, не при SELECT!
-- Для гарантированного dedup: SELECT ... FINAL (медленнее)
```

**Пример: AggregatingMergeTree для пред-агрегации:**

```sql
-- Pre-aggregated table: хранит state-агрегаты
CREATE TABLE metrics_agg (
    metric_name String,
    host String,
    min_val SimpleAggregateFunction(min, Float64),
    max_val SimpleAggregateFunction(max, Float64),
    sum_val SimpleAggregateFunction(sum, Float64),
    count_val SimpleAggregateFunction(sum, UInt64)
)
ENGINE = AggregatingMergeTree()
ORDER BY (metric_name, host);

-- Вставка: state-агрегаты
INSERT INTO metrics_agg
SELECT
    metric_name,
    host,
    minState(value) AS min_val,
    maxState(value) AS max_val,
    sumState(value) AS sum_val,
    count() AS count_val
FROM metrics_raw
GROUP BY metric_name, host;

-- Чтение: merge state
SELECT
    metric_name,
    host,
    minMerge(min_val) AS min_val,
    maxMerge(max_val) AS max_val,
    sumMerge(sum_val) AS sum_val,
    sumMerge(count_val) AS count
FROM metrics_agg
GROUP BY metric_name, host;
```

**Follow-up (что спросит интервьюер):**
- «Чем ReplacingMergeTree отличается от CollapsingMergeTree?» → Replacing: по key остаётся максимальный version. Collapsing: пары +1/-1 с version (soft delete).
- «Что такое FINAL?» → `SELECT ... FINAL` — гарантированный dedup (медленнее). Без FINAL: dedup при merge (может быть не сразу).
- «Когда использовать AggregatingMergeTree?» → Для тяжёлых агрегатов (quantile, uniq, topK) — state-хранилище ускоряет повторные запросы.

---

### 4. Первичный индекс и индексы-ускорители

**ClickHouse — колоночная СУБД: индексы работают иначе, чем в RDBMS.**

**PRIMARY KEY — не индекс в классическом смысле:**

```sql
CREATE TABLE logs (
    request_id UInt64,
    request_time DateTime,
    status UInt16,
    path String
)
ENGINE = MergeTree()
ORDER BY (toDate(request_time), path);
-- ORDER BY = sort key = primary key
-- Данные физически сортированы по (date, path)
```

**Как работает PRIMARY KEY:**
1. **Сортировка**: данные физически сортированы по ORDER BY.
2. **Блоки**: каждые ~8192 строки — блок с метаданными (min/max значений).
3. **Поиск**: при `WHERE date = '2024-01-01' AND path = '/api'` — ClickHouse читает только релевантные блоки (по min/max метаданным).
4. **Не точечный**: PRIMARY KEY ускоряет агрегацию, но не точечный поиск (для точечного — SKIP index).

**Индексы-ускорители (secondary indexes):**

| Тип | Когда | Пример |
|-----|-------|--------|
| **SET** | Enum, небольшой набор значений | `INDEX idx_status SET (status) TYPE set GRANULARITY 4` |
| **minmax** | Диапазоны (числа, даты) | `INDEX idx_time (request_time) TYPE minmax GRANULARITY 4` |
| **bloom_filter** | Выборочный поиск по строкам | `INDEX idx_user (user_id) TYPE bloom_filter GRANULARITY 4` |
| **tokenbf_v1** | Полнотекстовый поиск | `INDEX idx_text (body) TYPE tokenbf_v1 GRANULARITY 4` |
| **ngrambf_v1** | Подстроки | `INDEX idx_search (query) TYPE ngrambf_v1(4) GRANULARITY 4` |

**GRANULARITY** — размер блока для индекса (по умолчанию 4 строки). Чем меньше — точнее, но больше overhead.

**Пример: комбинация индексов:**

```sql
CREATE TABLE events (
    event_id UInt64,
    event_time DateTime,
    user_id String,
    event_type String,
    payload String
)
ENGINE = MergeTree()
ORDER BY (toDate(event_time), user_id)  -- primary: агрегация по date + user
-- Индексы-ускорители:
INDEX idx_type (event_type) TYPE set GRANULARITY 4
INDEX idx_user (user_id) TYPE bloom_filter GRANULARITY 4
INDEX idx_payload (payload) TYPE tokenbf_v1 GRANULARITY 4;
-- Запрос: WHERE type = 'click' AND user = '123' → bloom_filter + set
-- Запрос: WHERE payload LIKE '%error%' → tokenbf_v1
```

**Важно:**
- PRIMARY KEY — **обязателен** (без него — слабая производительность).
- Индексы-ускорители — **опциональны**, для специфических фильтров.
- **JOIN-индексы** (GrainyIndex) — для полнотекстового поиска по JOIN.

```sql
-- Проверка, какой индекс используется:
EXPLAIN indexes = 1
SELECT * FROM events
WHERE event_type = 'click' AND user_id = '123';
-- Результат: какие индексы применены, сколько блоков прочитано
```

**Follow-up (что спросит интервьюер):**
- «Почему PRIMARY KEY в ClickHouse не точечный?» → Данные сортированы, поиск по блокам (min/max). Для точечного — bloom_filter или SET.
- «Что такое GRANULARITY?» → Размер блока для индекса. Меньше = точнее, но больше overhead. Default: 4.
- «Когда использовать tokenbf_v1?» → Полнотекстовый поиск по строкам (лог, тексты). Для LIKE '%substring%' — ngrambf_v1.

---

### 5. Агрегация и функции

**ClickHouse оптимизирован для агрегации: `GROUP BY`, `quantile`, `uniq`, `topK`.**

**Ключевые агрегаты:**

| Функция | Назначение | Пример |
|---------|-----------|--------|
| `count()` | Количество строк | `count()` |
| `sum()` / `avg()` | Сумма / среднее | `sum(amount)` |
| `min()` / `max()` | Минимум / максимум | `max(response_ms)` |
| `quantile(p)(x)` | Перцентиль | `quantile(0.95)(latency)` → P95 |
| `uniq(col)` | Уникальные значения | `uniq(user_id)` |
| `topK(n)(col)` | Top-N частых | `topK(10)(path)` |
| `groupArray()` | Массив значений | `groupArray(name)` |
| `any(col)` | Любое значение | `any(city)` |

**Quantile — ключевая фича для дашбордов:**

```sql
-- P50, P95, P99 латентности за сутки
SELECT
    toDate(request_time) AS day,
    quantile(0.50)(response_ms) AS p50,
    quantile(0.95)(response_ms) AS p95,
    quantile(0.99)(response_ms) AS p99
FROM http_logs
WHERE request_time >= now() - INTERVAL 30 DAY
GROUP BY day;
-- 10 млрд строк → 3 сек (RDBMS: часы)
```

**Uniq — приближённый unique count (HyperLogLog):**

```sql
-- Уникальных пользователей (приближённо, ±2%)
SELECT uniq(user_id) AS unique_users
FROM events
WHERE event_time >= now() - INTERVAL 1 DAY;
-- 1 млрд строк → 1 сек (точный count DISTINCT: 10+ мин)
```

**TopK — частые значения:**

```sql
-- Top-10 URL по访问量
SELECT
    path,
    count() AS visits
FROM http_logs
WHERE request_time >= now() - INTERVAL 1 DAY
GROUP BY path
ORDER BY visits DESC
LIMIT 10;
-- Или: topK(10)(path) — быстрее для большого набора
```

**State-агрегаты (для AggregatingMergeTree):**

```sql
-- Вставка: state
INSERT INTO metrics_agg
SELECT metric_name, minState(value), maxState(value), sumState(value), count()
FROM metrics_raw
GROUP BY metric_name;

-- Чтение: merge
SELECT metric_name, minMerge(min_val), maxMerge(max_val), sumMerge(sum_val)
FROM metrics_agg
GROUP BY metric_name;
```

**Follow-up (что спросит интервьюер):**
- «Чем quantile отличается от avg?» → Quantile — перцентиль (P95: 95% значений ≤ X). Avg — среднее. Для дашбордов: P95/P99 важнее avg.
- «Что такое uniq?» → Приближённый unique count (HyperLogLog). Быстрее точного count DISTINCT, но ±2-5%.
- «Когда использовать state-агрегаты?» → Для тяжёлых агрегатов (quantile, uniq, topK) — pre-aggregation ускоряет повторные запросы.

---

### 6. JOIN в ClickHouse

**ClickHouse поддерживает JOIN, но оптимизация слабее RDBMS.**

**Типы JOIN:**

| Тип | Когда |
|-----|-------|
| **INNER JOIN** | Стандартный |
| **LEFT JOIN** | Правая таблица опциональна |
| **ANY JOIN** | Любая строка из правой (быстрее) |
| **ASOF JOIN** | Ближайшее время (time-series) |
| **ARRAY JOIN** | Разворачивание массивов |

**Пример:**

```sql
-- JOIN: пользователи + их события
SELECT
    u.name,
    count() AS events_count,
    min(e.event_time) AS first_event,
    max(e.event_time) AS last_event
FROM users u
INNER JOIN events e ON u.user_id = e.user_id
WHERE e.event_time >= now() - INTERVAL 30 DAY
GROUP BY u.name;
```

**Ограничения:**
- JOIN — **не основной сценарий** (ClickHouse — агрегация, не реляционная модель).
- Для больших JOIN — лучше **пред-агрегация** (материализованные представления).
- `ANY JOIN` быстрее `INNER JOIN` (не проверяет дубликаты).
- `ASOF JOIN` — для time-series (ближайшее время).

**Когда избегать JOIN:**
- Оба операнда большие (> 100M строк) → медленный.
- Частые JOIN → пересмотреть схему (пред-агрегация, денормализация).

```sql
-- ASOF JOIN: time-series (ближайшее событие до query_time)
SELECT
    q.query_id,
    e.event_type,
    e.event_time
FROM queries q
ASOF JOIN events e
    ON e.user_id = q.user_id
    AND e.event_time <= q.query_time
WHERE q.query_time >= now() - INTERVAL 1 DAY;
```

**Follow-up (что спросит интервьюер):**
- «Почему JOIN в ClickHouse медленный?» → Колоночная модель: JOIN требует row-by-row обработки. Оптимизация слабее RDBMS.
- «Что такое ANY JOIN?» → Возвращает любую строку из правой таблицы (не проверяет дубликаты). Быстрее INNER JOIN.
- «Когда использовать ASOF JOIN?» → Time-series: ближайшее событие до query_time. Для мониторинга, аналитики.

---

### 7. Репликация и шардирование

**ClickHouse — распределённая СУБД: горизонтальное масштабирование через реплики и шарды.**

**Архитектура:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    ZK["ZooKeeper / ClickHouse Keeper"]
    subgraph Shard1 ["Шард 1"]
        R1["Реплика 1 (ReplicatedMergeTree)"]
        R2["Реплика 2 (ReplicatedMergeTree)"]
    end
    subgraph Shard2 ["Шард 2"]
        R3["Реплика 1 (ReplicatedMergeTree)"]
        R4["Реплика 2 (ReplicatedMergeTree)"]
    end
    ZK --> Shard1
    ZK --> Shard2
    R1 -.->|репликация| R2
    R3 -.->|репликация| R4
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    classDef n2 fill:#fdeef0,stroke:#d49a9c,stroke-width:2px,color:#1f2937
    class ZK n0
    class R1,R2,R3,R4 n1
```

**Ключевые концепции:**

| Термин | Описание |
|--------|----------|
| **Шард** | Горизонтальное разбиение данных (hash by key) |
| **Реплика** | Вертикальная копия шарда (fault tolerance) |
| **ReplicatedMergeTree** | Движок с репликацией (через ZooKeeper) |
| **Distributed** | Виртуальная таблица: шардирование запросов |

**Создание реплицированной таблицы:**

```sql
-- На каждом узле (шард + реплика):
CREATE TABLE events_local (
    event_id UInt64,
    event_time DateTime,
    user_id String,
    value Float64
)
ENGINE = ReplicatedMergeTree(
    '/clickhouse/tables/{shard}/events',  -- путь в ZooKeeper
    '{replica}'                            -- имя реплики
)
ORDER BY (toDate(event_time), user_id);

-- Distributed-таблица (на каждом узле):
CREATE TABLE events AS events_local
ENGINE = Distributed(
    'cluster_name',       -- имя кластера
    'database',           -- БД
    'events_local',       -- локальная таблица
    rand()                -- функция шардирования
);
```

**Шардирование:**
- **По key**: `rand()`, `cityHash64(user_id)`, `event_id % N`.
- **Равномерность**: hash-функция распределяет данные по шардам.
- **Запросы**: Distributed-таблица рассылает запросы на все шарды, агрегирует результаты.

**Репликация:**
- **Синхронная**: данные пишутся на все реплики (ZooKeeper координирует).
- **Асинхронная**: реплики могут отставать (lag).
- **Failover**: если реплика упала — данные читаются с другой.

```sql
-- Проверка состояния репликации:
SELECT
    replica_name,
    is_readonly,
    queue_size,        -- очередь репликации (lag)
    inserts_in_queue,
    merges_in_queue
FROM system.replicas
WHERE database = 'analytics';
-- queue_size > 0 → реплика отстаёт
```

**Follow-up (что спросит интервьюер):**
- «Чем шард отличается от реплики?» → Шард: горизонтальное разбиение (меньше данных на узел). Реплика: копия шарда (fault tolerance).
- «Зачем Distributed-таблица?» → Виртуальная таблица: рассылает запросы на все шарды, агрегирует результаты. Прозрачное шардирование.
- «Что такое queue_size в репликации?» → Очередь репликации: если > 0 — реплика отстаёт. Высокий queue_size → lag → потеря данных при failover.

---

### 8. Materialized View и mutation

**Materialized View (MV)** — автоматическая пред-агрегация при вставке данных.

**Как работает:**

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#1f2937', 'lineColor': '#6b7280', 'primaryBorderColor': '#d1d5db', 'secondaryColor': '#f3f4f6', 'tertiaryColor': '#e5e7eb' } } }%%
flowchart TB
    RAW["Таблица raw (MergeTree)"]
    MV["Materialized View<br/>(TO table_agg)"]
    AGG["Таблица agg (AggregatingMergeTree)"]
    Q["Запрос: SELECT FROM agg"]
    RAW --> MV
    MV --> AGG
    AGG --> Q
    classDef n0 fill:#eef4ff,stroke:#93a8d4,stroke-width:2px,color:#1f2937
    classDef n1 fill:#f0f9ef,stroke:#9dc49a,stroke-width:2px,color:#1f2937
    class RAW n0
    class MV,AGG n1
    class Q n0
```

**Создание MV:**

```sql
-- MV: пред-агрегация при INSERT
CREATE MATERIALIZED VIEW events_agg_mv
TO events_agg  -- целевая таблица (AggregatingMergeTree)
AS
SELECT
    toDate(event_time) AS day,
    event_type,
    count() AS events_count,
    uniq(user_id) AS unique_users
FROM events_raw  -- исходная таблица
GROUP BY day, event_type;

-- Теперь:
-- INSERT INTO events_raw → автоматически обновляет events_agg
-- SELECT FROM events_agg → быстрая агрегация (не по raw)
```

**Ограничения MV:**
- Только **при INSERT** (не UPDATE/DELETE).
- Не поддерживает подзапросы в `SELECT` (только простые агрегаты).
- Не работает с `FINAL`.

**Mutation (ALTER TABLE ... UPDATE/DELETE):**

```sql
-- UPDATE: медленный (фоновый rewrite)
ALTER TABLE events
UPDATE value = 0
WHERE event_id = 123;
-- Создание mutation → фоновый rewrite части таблицы
-- Проверка:
SELECT * FROM system.mutations
WHERE table = 'events';
-- is_done = 0 → mutation в процессе

-- DELETE: то же самое (rewrite без строк)
ALTER TABLE events
DELETE WHERE event_time < now() - INTERVAL 90 DAY;
```

**Важно:**
- Mutation — **не для OLTP**: медленная (rewrite).
- Для «удаления» — использовать `TTL` (см. ниже) или CollapsingMergeTree.
- Mutation не атомарная: может быть прервана.

**TTL (Time-To-Live) — автоматическое удаление:**

```sql
CREATE TABLE logs (
    request_time DateTime,
    status UInt16,
    path String
)
ENGINE = MergeTree()
ORDER BY toDate(request_time)
TTL request_time + INTERVAL 90 DAY;
-- Стрки старше 90 дней автоматически удаляются (при merge)
```

**Follow-up (что спросит интервьюер):**
- «Когда использовать MV?» → Для тяжёлых агрегатов, которые запрашиваются часто. MV ускоряет SELECT (не по raw).
- «Чем mutation отличается от TTL?» → Mutation: явный UPDATE/DELETE (медленный). TTL: автоматическое удаление по времени (при merge).
- «Можно ли отменить mutation?» → Нет, только ждать завершения или DROP TABLE.

---

### 9. Настройка производительности

**Ключевые параметры для производительности ClickHouse.**

**Конфигурация (config.xml / users.xml):**

```xml
<!-- max_threads: потоки на запрос -->
<max_threads>16</max_threads>
<!-- По умолчанию: количество CPU cores. Для OLAP: больше = быстрее -->

<!-- max_memory_usage: память на запрос -->
<max_memory_usage>10000000000</max_memory_usage>  <!-- 10GB -->
<!-- Если запрос превышает → OOM error -->

<!-- max_memory_usage_for_all_queries: общая память -->
<max_memory_usage_for_all_queries>50000000000</max_memory_usage_for_all_queries>  <!-- 50GB -->

<!-- max_concurrent_queries: параллельные запросы -->
<max_concurrent_queries>100</max_concurrent_queries>
```

**Параметры таблицы:**

```sql
CREATE TABLE logs (
    request_time DateTime,
    status UInt16,
    path String,
    body String
)
ENGINE = MergeTree()
ORDER BY (toDate(request_time), path)
-- Параметры:
SETTINGS
    index_granularity = 8192,        -- размер гранулы (по умолчанию 8192)
    min_bytes_for_wide_part = 1048576, -- min размер для wide-формата
    merge_tree_compress_block_size = 65536; -- размер блока для компрессии
```

**Оптимизация запросов:**

| Проблема | Решение |
|----------|---------|
| Медленный `SELECT *` | Только нужные колонки (колоночная модель) |
| Медленный `GROUP BY` | Пред-агрегация (MV, AggregatingMergeTree) |
| Медленный `WHERE` | PRIMARY KEY + индексы-ускорители |
| OOM | Увеличить `max_memory_usage`, оптимизировать запрос |
| Медленный JOIN | Избегать JOIN (пред-агрегация, денормализация) |

**Профилирование:**

```sql
-- Профилирование запроса:
SET send_logs_level = 'debug';
SELECT count() FROM logs WHERE request_time >= now() - INTERVAL 1 DAY;
-- system.query_log: время, память, диски, CPU

-- system.metrics: текущие метрики
SELECT * FROM system.metrics
WHERE metric IN ('Query', 'QueryTimeMicroseconds', 'MemoryTracking');

-- system.processes: активные запросы
SELECT
    query_id,
    query,
    elapsed,
    read_rows,
    read_bytes,
    memory_usage
FROM system.processes;
```

**Follow-up (что спросит интервьюер):**
- «Как оптимизировать медленный запрос?» → 1. Только нужные колонки. 2. MV / AggregatingMergeTree. 3. PRIMARY KEY + индексы. 4. Увеличить max_threads / max_memory_usage.
- «Что такое index_granularity?» → Размер гранулы (по умолчанию 8192 строки). Меньше = точнее, но больше overhead.
- «Как диагностировать OOM?» → `system.query_log`: `memory_usage > max_memory_usage`. Решение: увеличить max_memory_usage или оптимизировать запрос.

---

### 10. Интеграция с Java / Spring Boot

**ClickHouse — не заменяет RDBMS: интеграция через JDBC / HTTP / Kafka.**

**Варианты интеграции:**

| Вариант | Когда |
|---------|-------|
| **JDBC** (clickhouse-jdbc) | Простые SELECT/INSERT из Spring |
| **HTTP** (ClickHouse HTTP interface) | Batch-вставки, streaming |
| **Kafka → ClickHouse** | Real-time ingestion (Kafka Connect / ClickHouse Kafka engine) |
| **ClickHouse + PostgreSQL** | RDBMS для OLTP, ClickHouse для OLAP (ETL) |

**JDBC в Spring Boot:**

```java
// application.yml:
// spring:
//   clickhouse:
//     url: jdbc:clickhouse://clickhouse:8123/analytics
//     user: default
//     password: secret
//
// @Configuration
// public class ClickHouseConfig {
//     @Bean
//     public DataSource clickhouseDataSource() {
//         return new ClickHouseDataSource(
//             new ClickHouseUrlBuilder()
//                 .withHost("clickhouse")
//                 .withPort(8123)
//                 .withDatabase("analytics")
//                 .build()
//         );
//     }
// }
//
// @Repository
// public class MetricsRepository {
//     private final JdbcTemplate clickhouseJdbc;
//
//     public List<MetricsRow> getMetrics(LocalDate from, LocalDate to) {
//         String sql = """
//             SELECT
//                 toDate(request_time) AS day,
//                 count() AS requests,
//                 quantile(0.95)(response_ms) AS p95
//             FROM http_logs
//             WHERE request_time >= :from AND request_time < :to
//             GROUP BY day
//             ORDER BY day
//             """;
//         return clickhouseJdbc.query(sql,
//             new MapSqlParameterSource()
//                 .addValue("from", from)
//                 .addValue("to", to),
//             (rs, i) -> new MetricsRow(
//                 rs.getDate("day").toLocalDate(),
//                 rs.getLong("requests"),
//                 rs.getDouble("p95")
//             ));
//     }
// }
```

**HTTP-интерфейс (batch-вставки):**

```java
// ClickHouse HTTP: POST /?database=analytics&query=INSERT INTO events
// Формат: Tab-Separated Values (TSV)
// Пример:
// curl -X POST "http://clickhouse:8123/?database=analytics" \
//      -d "INSERT INTO events FORMAT TSV" \
//      --data-binary $'1\t2024-01-01 10:00:00\tuser1\t1.5'
```

**Kafka → ClickHouse (real-time ingestion):**

```sql
-- ClickHouse Kafka engine: потребление из Kafka
CREATE TABLE events_kafka (
    event_id String,
    event_time DateTime,
    user_id String,
    value Float64
)
ENGINE = Kafka()
SETTINGS
    kafka_broker_list = 'kafka:9092',
    kafka_topic_list = 'events',
    kafka_group_name = 'clickhouse',
    kafka_format = 'JSONEachRow';

-- MV: Kafka → MergeTree
CREATE MATERIALIZED VIEW events_mv
TO events  -- целевая таблица (MergeTree)
AS SELECT * FROM events_kafka;
```

**ETL: PostgreSQL → ClickHouse:**

```text
PostgreSQL (OLTP: заказы, CRUD)
    → ETL (Airflow / DataX / Custom)
    → ClickHouse (OLAP: аналитика, отчёты)
    → BI-дашборды (Grafana / Metabase / Superset)
```

**Follow-up (что спросит интервьюер):**
- «Как интегрировать ClickHouse с Spring Boot?» → JDBC (clickhouse-jdbc) для SELECT/INSERT. HTTP для batch. Kafka для real-time.
- «Зачем Kafka → ClickHouse?» → Real-time ingestion: Kafka — буфер, ClickHouse — аналитика. MV автоматически агрегирует.
- «Можно ли использовать ClickHouse вместо PostgreSQL?» → Нет: OLTP vs OLAP. ClickHouse — insert-only, медленные UPDATE. Для OLTP — PostgreSQL.

---

### 11. Сравнение с другими OLAP

**ClickHouse vs другие аналитические СУБД.**

| Критерий | ClickHouse | Apache Druid | Apache Pinot | TimescaleDB |
|----------|-----------|--------------|--------------|-------------|
| **Тип** | OLAP СУБД | OLAP сервер | OLAP сервер | RDBMS + time-series |
| **Хранение** | Колоночное | Колоночное | Колоночное | Рядковое (PostgreSQL) |
| **Запросы** | SQL | SQL / Druid API | SQL / Pinot API | SQL (PostgreSQL) |
| **Масштабирование** | Горизонтальное | Горизонтальное | Горизонтальное | Вертикальное + шардирование |
| **JOIN** | Поддерживает (слабый) | Нет | Нет | Полные (PostgreSQL) |
| **UPDATE** | Медленный (mutation) | Нет | Нет | Полный (PostgreSQL) |
| **Time-series** | Хороший | Хороший | Хороший | Отличный (native) |
| **Сложность** | Средняя | Высокая | Высокая | Низкая (PostgreSQL) |
| **Экосистема** | Широкая | Узкая | Узкая | Широкая (PostgreSQL) |
| **Типичный сценарий** | Логи, метрики, BI | Real-time дашборды | Real-time дашборды | IoT, мониторинг |

**Когда выбрать:**

| Сценарий | Рекомендация | Почему |
|----------|-------------|--------|
| Логи + метрики + BI | **ClickHouse** | SQL, масштабирование, экосистема |
| Real-time дашборды (10+ сек) | **Druid / Pinot** | Оптимизированы для real-time |
| Time-series (IoT, мониторинг) | **TimescaleDB** | Native time-series, PostgreSQL |
| Small-scale analytics (< 100GB) | **PostgreSQL** | Простота, не нужно ClickHouse |
| Hybrid (OLTP + OLAP) | **PostgreSQL + ClickHouse** | RDBMS для OLTP, ClickHouse для OLAP |

**ClickHouse vs PostgreSQL для аналитики:**

```sql
-- PostgreSQL: GROUP BY по 1 млрд строк → 10-30 мин
-- ClickHouse: GROUP BY по 1 млрд строк → 2-5 сек
-- Разница: колоночное хранение + SIMD + параллелизм + компрессия
```

**Follow-up (что спросит интервьюер):**
- «Чем ClickHouse отличается от Druid?» → ClickHouse: SQL, JOIN, mutation. Druid: real-time дашборды, нет JOIN.
- «Когда выбрать TimescaleDB?» → Time-series (IoT, мониторинг) + need PostgreSQL (JOIN, UPDATE). ClickHouse — для чистой OLAP.
- «Можно ли использовать PostgreSQL для аналитики?» → Да, но медленнее (1 млрд строк: 10-30 мин vs 2-5 сек). Для < 100GB — достаточно.

---

### 12. Практические сценарии и troubleshooting

**Сценарий 1: Медленный запрос на агрегацию**

```text
Симптом: SELECT ... GROUP BY по 10 млрд строк → 30 сек
Причина: Нет MV / AggregatingMergeTree, нет PRIMARY KEY
Диагностика:
  - EXPLAIN: сколько блоков прочитано
  - system.query_log: время, память, диски
Решение:
  1. ORDER BY по частым фильтрам (date, user)
  2. MV / AggregatingMergeTree для тяжёлых агрегатов
  3. Индексы-ускорители для специфических фильтров
  4. Увеличить max_threads (CPU-bound)
```

**Сценарий 2: OOM при большом запросе**

```text
Симптом: Code: 241. Memory exceeds limit
Причина: max_memory_usage < требуется запросом
Диагностика:
  - system.query_log: memory_usage
  - system.metrics: MemoryTracking
Решение:
  1. Увеличить max_memory_usage (config.xml)
  2. Оптимизировать запрос (только нужные колонки, LIMIT)
  3. Уменьшить max_memory_usage_for_all_queries (ограничить общий)
  4. Разбить запрос на части (по date)
```

**Сценарий 3: Lag репликации**

```text
Симптом: system.replicas: queue_size > 100
Причина: Реплика не успевает (сеть, disk, CPU)
Диагностика:
  - system.replicas: queue_size, inserts_in_queue
  - system.metrics: ReplicatedFetches, ReplicatedMerges
Решение:
  1. Проверить сеть между репликами (latency, bandwidth)
  2. Проверить disk I/O (iostat)
  3. Увеличить max_replicated_merges
  4. Если lag критичный → добавить реплику (shard)
```

**Сценарий 4: Mutation не завершается**

```text
Симптом: system.mutations: is_done = 0, elapsed > 1 hour
Причина: Большой rewrite (UPDATE/DELETE по всей таблице)
Диагностика:
  - system.mutations: elapsed, is_done
  - system.processes: активные mutation
Решение:
  1. Ждать (mutation — фоновая)
  2. Если критично → DROP TABLE + CREATE + INSERT (быстрее)
  3. Избегать mutation для OLTP (использовать TTL / CollapsingMergeTree)
```

**Сценарий 5: Медленная вставка**

```text
Симптом: INSERT 1M строк → 30 сек (ожидалось 5 сек)
Причина: Частые мелкие INSERT (ClickHouse оптимизирован для batch)
Диагностика:
  - system.insertions: rows_inserted, bytes_inserted
  - system.metrics: InsertedRows, InsertedBytes
Решение:
  1. Batch-вставка (10K-1M строк за раз)
  2. Kafka → ClickHouse (буферизация)
  3. Увеличить merge_tree_compress_block_size
  4. Проверить disk I/O (SSD vs HDD)
```

```sql
-- Monitoring: ключевые метрики для ClickHouse
-- system.metrics:
--   - Query, QueryTimeMicroseconds (запросы)
--   - MemoryTracking, CpuCoreUtilization (ресурсы)
--   - ReplicatedFetches, ReplicatedMerges (репликация)
--   - InsertedRows, InsertedBytes (вставки)
--
-- system.query_log:
--   - query_duration_ms, memory_usage, read_rows
--   - type (QueryStart, QueryFinish, ExceptionWhileProcessing)
--
-- Grafana dashboard:
--   - Query latency P50/P95/P99
--   - Memory usage
--   - Replication lag
--   - Insert rate
--   - Disk I/O
--
-- Alerting:
--   - Query P95 > 5s → WARNING
--   - Memory usage > 80% → CRITICAL
--   - Replication lag > 100 → WARNING
--   - OOM errors → CRITICAL
```

**Follow-up (что спросит интервьюер):**
- «Как диагностировать медленный запрос?» → `EXPLAIN` + `system.query_log`: время, память, диски. Оптимизация: MV, PRIMARY KEY, индексы.
- «Почему частые мелкие INSERT медленные?» → ClickHouse оптимизирован для batch. Мелкие INSERT → много мелких parts → merge overhead. Решение: batch / Kafka.
- «Как настроить monitoring для ClickHouse?» → `system.metrics` + `system.query_log`. Grafana: latency, memory, replication lag. Alerting: P95 > 5s, OOM, lag > 100.
