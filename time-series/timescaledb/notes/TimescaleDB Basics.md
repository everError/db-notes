# TimescaleDB 기초 정리

TimescaleDB의 기본 사용법을 Hypertable 생성부터 압축, 보존 정책, 요약 집계 순서로 정리합니다.

기준 버전은 TimescaleDB 2.32.1, PostgreSQL 18입니다.

---

## 1. 확장 활성화

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- 설치된 버전
SELECT extversion FROM pg_extension WHERE extname = 'timescaledb';

-- 사용 중인 판
SHOW timescaledb.license;
```

서버에 확장이 설치되어 있지 않으면 `CREATE EXTENSION`이 실패합니다. 설치 여부는 다음으로 확인합니다.

```sql
SELECT name, default_version FROM pg_available_extensions WHERE name = 'timescaledb';
```

---

## 2. Hypertable 생성

```sql
CREATE TABLE measurement (
    time      timestamptz      NOT NULL,
    sensor_id integer          NOT NULL,
    value     double precision
);

SELECT create_hypertable(
    'measurement',
    by_range('time', INTERVAL '1 day'),
    if_not_exists => TRUE);
```

* `by_range('time', INTERVAL '1 day')`: 시간 컬럼과 Chunk Interval
* 기본적으로 시간 컬럼에 인덱스가 자동으로 생성됩니다. 직접 만들려면 `create_default_indexes => FALSE`를 지정합니다.

```sql
CREATE INDEX ON measurement (sensor_id, time DESC);
```

### Chunk Interval 정하기

* 최근 Chunk와 그 인덱스가 메모리에 들어갈 수 있는 크기로 정합니다.
* 너무 작으면 Chunk 수가 늘어 계획 시간이 길어지고, 너무 크면 압축과 삭제의 단위가 커집니다.

---

## 3. 입력과 조회

일반 테이블과 같습니다.

```sql
INSERT INTO measurement VALUES (now(), 1, 23.5);

SELECT * FROM measurement
WHERE sensor_id = 1 AND time >= now() - INTERVAL '1 hour';
```

* 조건에 시간 범위가 있으면 해당 Chunk만 읽습니다.
* 대량 입력은 PostgreSQL의 `COPY`를 사용합니다.

---

## 4. Chunk 확인

```sql
-- Chunk 목록
SELECT show_chunks('measurement');

-- 특정 시점보다 오래된 Chunk
SELECT show_chunks('measurement', older_than => INTERVAL '7 days');

-- 전체 크기(바이트)
SELECT pg_size_pretty(hypertable_size('measurement'));

-- 테이블, 인덱스, TOAST로 나눈 크기
SELECT * FROM hypertable_detailed_size('measurement');
```

---

## 5. 압축

### 설정

```sql
ALTER TABLE measurement SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'sensor_id',
    timescaledb.compress_orderby   = 'time DESC'
);
```

* `segmentby`: 이 컬럼의 값이 같은 행끼리 묶어 압축합니다. 조회 조건에 자주 쓰는 컬럼을 지정합니다.
* `orderby`: 묶음 안의 정렬 순서입니다.
* `segmentby`에 값의 종류가 너무 많은 컬럼을 지정하면 묶음이 작아져 압축률이 낮아집니다.

### 정책으로 자동 압축

```sql
-- 1일이 지난 Chunk를 자동으로 압축
SELECT add_compression_policy('measurement', INTERVAL '1 day');
```

### 수동 압축

```sql
SELECT compress_chunk(c) FROM show_chunks('measurement') c;
```

### 압축 결과 확인

```sql
SELECT pg_size_pretty(before_compression_total_bytes) AS before,
       pg_size_pretty(after_compression_total_bytes)  AS after
FROM hypertable_compression_stats('measurement');
```

### 이름에 대하여

최근 버전에서는 압축 기능을 **Columnstore(Hypercore)** 라고 부르며 `add_columnstore_policy`, `convert_to_columnstore` 같은 새 이름의 함수가 추가되었습니다. 기존의 `compress_chunk`, `add_compression_policy`도 2.32에서 동작합니다.

---

## 6. 보존 정책

```sql
-- 90일이 지난 Chunk를 자동으로 삭제
SELECT add_retention_policy('measurement', INTERVAL '90 days');

-- 수동 삭제
SELECT drop_chunks('measurement', older_than => INTERVAL '90 days');
```

* 삭제는 Chunk 단위입니다. Chunk 안의 모든 데이터가 기준보다 오래되어야 삭제됩니다.
* `drop_chunks`는 두 판 모두에서 사용할 수 있고, `add_retention_policy`는 Community 판에만 있습니다.

---

## 7. time_bucket

시간을 일정한 간격으로 묶는 함수입니다. PostgreSQL의 `date_trunc`보다 임의의 간격을 지정할 수 있습니다.

```sql
SELECT time_bucket('10 minutes', time) AS bucket,
       sensor_id,
       avg(value), min(value), max(value)
FROM measurement
WHERE time >= now() - INTERVAL '1 day'
GROUP BY bucket, sensor_id
ORDER BY bucket;
```

---

## 8. Continuous Aggregate

```sql
CREATE MATERIALIZED VIEW measurement_1h
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 hour', time) AS bucket,
       sensor_id,
       avg(value) AS avg_value,
       min(value) AS min_value,
       max(value) AS max_value
FROM measurement
GROUP BY bucket, sensor_id;

-- 갱신 정책: 1시간마다, 3시간 전부터 1시간 전까지의 구간을 갱신
SELECT add_continuous_aggregate_policy('measurement_1h',
    start_offset      => INTERVAL '3 hours',
    end_offset        => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

* 일반 Materialized View와 달리 전체를 다시 계산하지 않고 변경된 구간만 갱신합니다.
* 원본에 보존 정책을 짧게, 요약에 보존 정책을 길게 설정하면 다운샘플링이 됩니다.

---

## 9. 정책과 작업 확인

```sql
-- 등록된 정책과 작업
SELECT job_id, proc_name, schedule_interval, hypertable_name
FROM timescaledb_information.jobs;

-- 실행 결과
SELECT job_id, last_run_status, last_successful_finish
FROM timescaledb_information.job_stats;
```

정책은 TimescaleDB의 백그라운드 워커가 실행합니다. PostgreSQL의 `max_worker_processes`가 부족하면 정책이 실행되지 않습니다.

---

## 10. 주의사항

* **유니크 제약**: Hypertable의 기본 키와 유니크 인덱스에는 시간 컬럼이 포함되어야 합니다. PostgreSQL 파티셔닝의 제약과 같습니다.
* **압축된 Chunk의 수정**: 압축된 Chunk에 대한 `UPDATE`와 `DELETE`는 압축되지 않은 Chunk보다 느립니다. 수정이 끝난 뒤에 압축되도록 정책의 기간을 정합니다.
* **늦게 도착한 데이터**: 이미 압축된 기간의 데이터가 들어오면 압축되지 않은 상태로 저장되고 이후에 다시 압축됩니다.
* **스키마 이름**: 함수에 테이블을 지정할 때 스키마가 다르면 `'schema.table'` 형식으로 지정합니다.
