# TimescaleDB

TimescaleDB는 PostgreSQL을 시계열 데이터베이스로 확장하는 **PostgreSQL 확장(Extension)** 입니다. 별도의 데이터베이스 엔진이 아니라 PostgreSQL 안에서 동작하므로, SQL·드라이버·백업·복제를 PostgreSQL 그대로 사용합니다.

기준 버전은 TimescaleDB 2.32.1(2026-11-19 릴리스)입니다. 개발사의 이름은 Timescale에서 **Tiger Data**로 변경되었습니다.

---

## Why TimescaleDB?

PostgreSQL의 [선언적 파티셔닝](../../relational/PostgreSQL/notes/Declarative%20Partitioning.md)만으로도 시계열 테이블을 기간별로 나눌 수 있습니다. 그러나 다음은 직접 구현해야 합니다.

```text
파티션 미리 생성   →  직접
오래된 파티션 삭제 →  직접
압축               →  없음
요약 집계 갱신     →  직접
```

TimescaleDB는 이 부분을 대신 처리합니다.

```text
파티션 미리 생성   →  자동 (Hypertable)
오래된 파티션 삭제 →  정책 (Retention Policy)
압축               →  정책 (Columnstore)
요약 집계 갱신     →  정책 (Continuous Aggregate)
```

입력 속도를 높이는 것이 아니라 **시계열 데이터의 운영을 자동화하고 저장 공간을 줄이는 것**이 핵심입니다.

---

## 기본 개념

| 용어 | 설명 |
| --- | --- |
| Hypertable | 시간 기준으로 자동 파티셔닝되는 테이블. 일반 테이블처럼 사용 |
| Chunk | Hypertable을 구성하는 조각. 내부적으로는 PostgreSQL 테이블 |
| Chunk Interval | Chunk 하나가 담는 시간 범위(예: 1일) |
| Columnstore (Hypercore) | Chunk를 컬럼 단위로 변환하여 압축 저장하는 기능 |
| Continuous Aggregate | 원본이 바뀌면 점진적으로 갱신되는 요약 집계 뷰 |
| Retention Policy | 기간이 지난 Chunk를 자동으로 삭제하는 정책 |

---

## 특징

### Hypertable

테이블을 Hypertable로 바꾸면 데이터가 들어오는 시각에 맞추어 Chunk가 자동으로 생성됩니다. 파티션을 미리 만들 필요가 없습니다.

```sql
CREATE TABLE measurement (
    time      timestamptz NOT NULL,
    sensor_id integer     NOT NULL,
    value     double precision
);

SELECT create_hypertable('measurement', by_range('time', INTERVAL '1 day'));
```

### 압축 (Columnstore)

오래된 Chunk를 행 단위 저장에서 컬럼 단위 저장으로 변환합니다. 같은 컬럼의 값이 연속으로 놓이므로 자료형에 맞는 압축 알고리즘(Delta, Gorilla, Dictionary 등)이 적용됩니다.

- `segmentby`: 묶는 기준이 되는 컬럼(예: 센서 ID). 이 컬럼으로 필터링하는 조회가 빨라집니다.
- `orderby`: 묶음 안의 정렬 순서(보통 시간).
- 제조사가 밝힌 IoT 워크로드의 압축률은 87 ~ 97%입니다. 실제 압축률은 데이터의 특성과 `segmentby` 설정에 따라 달라집니다.

### Continuous Aggregate

`time_bucket`으로 묶은 집계 결과를 미리 계산해 두고, 원본이 바뀐 구간만 다시 계산합니다. 원본을 삭제한 뒤에도 요약은 남길 수 있어 다운샘플링에 사용합니다.

### Retention Policy

지정한 기간이 지난 Chunk를 통째로 삭제합니다. 행 단위 `DELETE`가 아니므로 빠르고 공간이 즉시 회수됩니다.

---

## 두 가지 판(Edition)

TimescaleDB는 라이선스가 다른 두 가지 판으로 제공됩니다. **압축, Continuous Aggregate, Retention Policy는 Community 판에만 있습니다.**

| 기능 | Apache 2 판 | Community 판 |
| --- | --- | --- |
| Hypertable, Chunk 자동 생성 | ✅ | ✅ |
| `drop_chunks` (수동 삭제) | ✅ | ✅ |
| 압축 (Columnstore) | ❌ | ✅ |
| Continuous Aggregate | ❌ | ✅ |
| Retention Policy (자동 삭제) | ❌ | ✅ |
| 작업 예약(`add_job`) | ❌ | ✅ |
| `time_bucket_gapfill`, `locf`, `interpolate` | ❌ | ✅ |

```sql
-- 사용 중인 판 확인: timescale(Community) 또는 apache
SHOW timescaledb.license;
```

라이선스의 조건은 별도 노트에 정리합니다.

- [TimescaleDB Editions and License](./notes/TimescaleDB%20Editions%20and%20License.md)

---

## 설치 조건

- PostgreSQL 서버에 확장 파일을 설치하고 `shared_preload_libraries`에 `timescaledb`를 추가한 뒤 서버를 다시 시작해야 합니다. `CREATE EXTENSION`만으로는 설치되지 않습니다.
- Linux, macOS, Windows를 지원합니다. Windows는 Windows 10·11, Windows Server 2019·2022·2025가 공식 지원 대상입니다.
- 관리형 PostgreSQL 서비스에서는 제공자가 TimescaleDB를 허용하는 경우에만 사용할 수 있고, Community 판의 기능이 제공되지 않는 경우가 있습니다.
- 공식 Docker 이미지(`timescale/timescaledb`)는 PostgreSQL과 확장이 함께 설치되어 있으며, 초기화할 때 `timescaledb-tune`이 메모리에 맞추어 PostgreSQL 설정을 조정합니다.

---

## InfluxDB와 비교

| 항목 | TimescaleDB | InfluxDB 3 Core |
| --- | --- | --- |
| 형태 | PostgreSQL 확장 | 독립된 시계열 DB |
| 쿼리 언어 | SQL (PostgreSQL) | SQL, InfluxQL |
| 관계형 데이터와 조인 | 같은 DB에서 가능 | 불가 |
| 데이터 모델 | 테이블과 컬럼 | Measurement, Tag, Field |
| 트랜잭션 | PostgreSQL의 ACID | 제한적 |
| 과거 데이터 조회 | 제한 없음 | 조회 범위가 약 72시간으로 제한(Enterprise에서 해제) |
| 라이선스 | Apache 2.0 / Tiger Data License | MIT 또는 Apache 2.0 |

시계열 데이터와 관계형 데이터(자산 정보, 설정 등)를 함께 다루어야 하면 TimescaleDB가, 시계열 지표만 독립적으로 수집하면 InfluxDB가 맞습니다.

---

## 현황

- DB-Engines 시계열 DBMS 순위 4위(2026년 11월). 1위 InfluxDB, 2위 Prometheus, 3위 Kdb.
- GitHub 저장소 `timescale/timescaledb`의 Star는 약 2.4만 개입니다.

---

## 학습 주제

- Hypertable / Chunk
- Chunk Interval 설정
- Columnstore (Hypercore) / segmentby, orderby
- Continuous Aggregate / Real-time Aggregate
- Retention Policy
- time_bucket / gapfill
- Editions and License

## 노트

- [TimescaleDB Basics](./notes/TimescaleDB%20Basics.md)
- [TimescaleDB Editions and License](./notes/TimescaleDB%20Editions%20and%20License.md)
