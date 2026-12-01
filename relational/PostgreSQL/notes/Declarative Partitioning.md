# Declarative Partitioning (선언적 파티셔닝)

큰 테이블 하나를 여러 개의 작은 테이블(파티션)로 나누어 저장하는 PostgreSQL의 기본 기능입니다. 바깥에서는 테이블 하나로 보이고, PostgreSQL이 입력과 조회를 해당 파티션으로 보냅니다.

기준 버전은 PostgreSQL 19입니다.

---

## 1. "선언적"의 의미

PostgreSQL에는 파티셔닝을 구현하는 방식이 두 가지 있습니다.

| 방식 | 내용 |
| --- | --- |
| 상속(Inheritance) 기반 | 테이블 상속과 `CHECK` 제약, 트리거를 직접 조합하여 구현하는 예전 방식 |
| 선언적(Declarative) | 테이블을 만들 때 파티션 기준을 선언하면 PostgreSQL이 라우팅을 처리하는 방식. PostgreSQL 10에서 도입 |

현재는 선언적 방식을 사용합니다. 공식 문서가 두 방식을 구분하기 위해 "Declarative Partitioning"이라는 이름을 씁니다.

---

## 2. 파티션 방식

| 방식 | 기준 | 예 |
| --- | --- | --- |
| Range | 값의 범위 | 날짜별, 월별 |
| List | 값의 목록 | 지역 코드별 |
| Hash | 해시 값의 나머지 | 고르게 분산 |

시간 순으로 쌓이는 데이터에는 Range 파티셔닝을 사용합니다.

---

## 3. 기본 사용법

```sql
-- 부모 테이블: 파티션 기준만 선언하고 데이터는 저장하지 않음
CREATE TABLE measurement (
    time      timestamptz NOT NULL,
    sensor_id integer     NOT NULL,
    value     double precision
) PARTITION BY RANGE (time);

-- 파티션: 범위를 지정하여 생성
CREATE TABLE measurement_20261130 PARTITION OF measurement
    FOR VALUES FROM ('2026-11-30 00:00:00+00') TO ('2026-12-01 00:00:00+00');

CREATE TABLE measurement_20261201 PARTITION OF measurement
    FOR VALUES FROM ('2026-12-01 00:00:00+00') TO ('2026-12-02 00:00:00+00');
```

- 범위는 `FROM` 값을 포함하고 `TO` 값을 포함하지 않습니다.
- 입력은 부모 테이블에 하면 PostgreSQL이 해당 파티션에 저장합니다.
- 조회도 부모 테이블에 하면 조건에 맞는 파티션만 읽습니다.

---

## 4. 파티션은 자동으로 생성되지 않는다

해당하는 파티션이 없는 값을 입력하면 **오류가 발생**합니다. 필요한 파티션은 미리 만들어 두어야 합니다.

```text
ERROR:  no partition of relation "measurement" found for row
```

대응 방법은 세 가지입니다.

| 방법 | 내용 |
| --- | --- |
| 애플리케이션에서 미리 생성 | 주기적으로 며칠 뒤의 파티션까지 만들어 둠 |
| `pg_partman` 확장 | 파티션의 생성과 삭제를 자동화하는 확장 |
| 기본 파티션 | 범위에 해당하지 않는 값을 받는 파티션 |

```sql
-- 기본 파티션: 어느 파티션에도 속하지 않는 값을 저장
CREATE TABLE measurement_default PARTITION OF measurement DEFAULT;
```

기본 파티션에 데이터가 들어 있으면, 그 범위에 해당하는 새 파티션을 만들 때 기본 파티션을 스캔하여 겹치는 행이 없는지 확인합니다. 기본 파티션은 안전망으로만 사용하고 비워 두는 것이 좋습니다.

---

## 5. 파티션 프루닝 (Partition Pruning)

쿼리의 조건으로 읽을 필요가 없는 파티션을 제외하는 최적화입니다. 파티셔닝으로 조회가 빨라지는 이유입니다.

```sql
EXPLAIN SELECT * FROM measurement
WHERE time >= '2026-12-01' AND time < '2026-12-02';
-- measurement_20261201 파티션만 스캔
```

- 조건에 **파티션 키가 포함되어야** 동작합니다. 파티션 키 없이 조회하면 모든 파티션을 읽습니다.
- 계획 시점뿐 아니라 실행 시점에도 동작합니다(매개변수, 서브쿼리의 결과에 따른 제외).

---

## 6. 오래된 데이터의 삭제

파티셔닝의 가장 큰 운영상 이점입니다.

```sql
-- 파티션을 통째로 삭제
DROP TABLE measurement_20261130;

-- 테이블은 남기고 부모에서만 분리
ALTER TABLE measurement DETACH PARTITION measurement_20261130;

-- 다른 세션을 막지 않고 분리 (PostgreSQL 14 이상)
ALTER TABLE measurement DETACH PARTITION measurement_20261130 CONCURRENTLY;
```

| 방법 | 동작 |
| --- | --- |
| `DELETE ... WHERE time < ...` | 행마다 삭제 표시를 남기고 `VACUUM`이 정리. 느리고 공간이 바로 회수되지 않음 |
| `DROP TABLE 파티션` | 파일을 삭제. 빠르고 공간이 즉시 회수됨 |

---

## 7. 인덱스와 제약

- 부모 테이블에 인덱스를 만들면 모든 파티션에 같은 인덱스가 생성되고, 이후 추가하는 파티션에도 자동으로 생성됩니다.
- **기본 키와 유니크 제약에는 파티션 키의 모든 열이 포함되어야 합니다.** 파티션마다 인덱스가 따로 있어 파티션을 넘는 유일성을 보장할 수 없기 때문입니다.
- 파티션된 테이블을 참조하는 외래 키, 파티션된 테이블에서 다른 테이블을 참조하는 외래 키 모두 지원합니다.

```sql
-- 모든 파티션에 인덱스 생성
CREATE INDEX ON measurement (sensor_id, time DESC);
```

---

## 8. 기존 테이블을 파티션으로 연결

```sql
-- 미리 CHECK 제약을 걸어 두면 ATTACH 시 전체 스캔을 생략
ALTER TABLE measurement_20261202
    ADD CONSTRAINT chk CHECK (time >= '2026-12-02' AND time < '2026-12-03');

ALTER TABLE measurement ATTACH PARTITION measurement_20261202
    FOR VALUES FROM ('2026-12-02') TO ('2026-12-03');
```

`ATTACH PARTITION`은 연결하려는 테이블의 모든 행이 범위 안에 있는지 확인합니다. 같은 범위의 `CHECK` 제약이 이미 있으면 이 확인을 건너뜁니다.

---

## 9. 제공하지 않는 것

선언적 파티셔닝은 테이블을 나누는 기능만 제공합니다. 시계열 데이터를 운영하는 데 필요한 다음 기능은 포함되어 있지 않습니다.

| 항목 | 상태 |
| --- | --- |
| 파티션 자동 생성 | 없음 |
| 압축 | 없음 |
| 보존 기간 정책(자동 삭제) | 없음 |
| 다운샘플링(요약 집계의 자동 갱신) | 없음 |

이 기능들이 필요하면 `pg_partman`으로 생성과 삭제를 자동화하거나, [TimescaleDB](../../../time-series/timescaledb/) 같은 확장을 사용합니다.

---

## 10. 주의사항

- **파티션 수**: 파티션이 수천 개를 넘으면 계획 시간과 메모리 사용량이 늘어납니다. 파티션 크기를 너무 작게 잡지 않습니다.
- **파티션 키의 갱신**: 파티션 키를 `UPDATE`하면 행이 다른 파티션으로 이동합니다(PostgreSQL 11 이상). 내부적으로는 삭제 후 입력입니다.
- **파티션 키 없는 조회**: 프루닝이 동작하지 않아 모든 파티션을 읽습니다.
- **서브 파티셔닝**: 파티션을 다시 파티셔닝할 수 있지만 관리가 복잡해집니다.

---

## 11. 버전별 변화

| 버전 | 추가된 것 |
| --- | --- |
| 10 | 선언적 파티셔닝 도입(Range, List) |
| 11 | Hash 파티셔닝, 기본 파티션, 부모 테이블의 인덱스와 기본 키, 파티션 키 갱신 시 행 이동 |
| 12 | 파티션이 많을 때의 성능 개선, 파티션된 테이블을 참조하는 외래 키 |
| 13 | 파티션 단위 조인의 적용 범위 확대, 논리 복제 지원 |
| 14 | `DETACH PARTITION CONCURRENTLY` |

---

## 참고

- [PostgreSQL Documentation — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
