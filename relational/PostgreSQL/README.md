# PostgreSQL

PostgreSQL은 오픈소스 객체-관계형 데이터베이스 관리 시스템(ORDBMS)입니다. 특정 기업이 소유하지 않고 PostgreSQL Global Development Group이 개발하며, 표준 SQL 준수와 확장성에 강점이 있습니다.

기준 버전은 PostgreSQL 19(2026-11-19 릴리스)입니다.

---

## 주요 특징

### 확장(Extension)

데이터베이스 엔진을 수정하지 않고 기능을 추가하는 구조입니다. 자료형, 함수, 연산자, 인덱스 방식, 백그라운드 작업까지 확장으로 추가할 수 있습니다.

```sql
-- 서버에 설치되어 있는 확장 목록
SELECT name, default_version, installed_version FROM pg_available_extensions;

-- 데이터베이스에 확장 활성화
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

확장은 **서버에 파일이 설치되어 있어야** `CREATE EXTENSION`으로 활성화할 수 있습니다. 관리형 서비스에서는 사용할 수 있는 확장이 서비스 제공자가 허용한 목록으로 제한됩니다.

| 확장 | 용도 |
| --- | --- |
| TimescaleDB | 시계열 데이터 |
| PostGIS | 공간 데이터 |
| pgvector | 벡터 유사도 검색 |
| pg_partman | 파티션 자동 관리 |
| pg_stat_statements | 쿼리 통계 |

### MVCC

읽기와 쓰기가 서로를 막지 않도록 행의 여러 버전을 유지합니다. 갱신과 삭제는 기존 행을 지우지 않고 새 버전을 추가하므로, 더 이상 필요 없는 버전을 정리하는 `VACUUM`이 필요합니다. 기본 설정에서는 autovacuum이 자동으로 수행합니다.

### WAL (Write-Ahead Log)

변경 내용을 데이터 파일보다 먼저 로그에 기록합니다. 장애 복구, 스트리밍 복제, 시점 복구(PITR)의 기반입니다.

### 풍부한 자료형

`jsonb`, 배열, 범위형(`tstzrange` 등), `uuid`, 사용자 정의 자료형을 지원합니다. `jsonb`는 이진 형식으로 저장되며 GIN 인덱스를 걸 수 있습니다.

### 인덱스 방식

| 방식 | 용도 |
| --- | --- |
| B-tree | 기본. 동등·범위 비교 |
| Hash | 동등 비교 |
| GIN | `jsonb`, 배열, 전문 검색 |
| GiST | 범위, 공간 데이터 |
| BRIN | 물리적 순서와 값이 상관된 큰 테이블(시간 순으로 쌓이는 데이터 등) |

### 테이블 파티셔닝

큰 테이블을 여러 조각으로 나누어 저장하는 **선언적 파티셔닝**을 기본 기능으로 제공합니다.

- [Declarative Partitioning](./notes/Declarative%20Partitioning.md)

---

## 대량 입력: COPY

`COPY`는 PostgreSQL에서 가장 빠른 입력 경로입니다. 행마다 `INSERT`를 실행하는 것보다 왕복 횟수와 구문 분석 비용이 적습니다.

```sql
COPY measurement (time, sensor_id, value) FROM STDIN (FORMAT BINARY);
```

- 텍스트, CSV, 이진 형식을 지원합니다.
- `COPY`는 `ON CONFLICT`를 지원하지 않습니다. 중복을 건너뛰어야 하면 임시 테이블로 `COPY`한 뒤 `INSERT ... SELECT ... ON CONFLICT DO NOTHING`을 사용합니다.

---

## 쓰기 성능에 영향을 주는 설정

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `shared_buffers` | 128MB | 데이터 페이지를 캐싱하는 메모리. 기본값은 매우 작게 잡혀 있습니다. |
| `max_wal_size` | 1GB | 이 크기만큼 WAL이 쌓이면 체크포인트가 발생합니다. |
| `checkpoint_timeout` | 5분 | 이 시간이 지나면 체크포인트가 발생합니다. |
| `checkpoint_completion_target` | 0.9 | 체크포인트의 쓰기를 간격의 이 비율에 걸쳐 분산합니다. |
| `synchronous_commit` | on | 커밋 시 WAL이 디스크에 기록될 때까지 대기합니다. |
| `wal_compression` | off | WAL에 기록하는 전체 페이지 이미지를 압축합니다. |

쓰기가 많은 워크로드에서 `max_wal_size`가 작으면 체크포인트가 자주 발생하고, 체크포인트 직후에는 전체 페이지 이미지가 WAL에 기록되어 쓰기량이 늘어납니다.

---

## 행 크기와 저장 공간

- 모든 행에는 약 23바이트의 헤더가 붙고, 페이지 안에 행마다 4바이트의 포인터가 추가됩니다.
- 열은 자료형의 정렬 단위에 맞추어 배치되므로, 크기가 큰 자료형(8바이트)을 앞에, 작은 자료형을 뒤에 두면 행 안의 빈 공간이 줄어듭니다.
- 인덱스도 행마다 항목을 가집니다. 문자열 여러 개로 구성한 기본 키는 인덱스 크기와 쓰기 비용을 크게 늘립니다.

```sql
-- 테이블과 인덱스의 크기
SELECT pg_size_pretty(pg_table_size('measurement'))   AS table_size,
       pg_size_pretty(pg_indexes_size('measurement')) AS index_size;
```

---

## 라이선스

PostgreSQL License입니다. MIT, BSD와 유사한 허용적 라이선스이며, 저작권 표시와 라이선스 문구를 유지하면 상업적 사용과 재배포에 제한이 없습니다.

---

## 학습 주제

- Declarative Partitioning
- MVCC / VACUUM
- WAL / Checkpoint
- Index Types (B-tree, GIN, GiST, BRIN)
- COPY
- Extension
- Replication (Streaming, Logical)
