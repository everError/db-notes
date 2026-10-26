# DuckDB

DuckDB는 분석(OLAP)에 특화된 In-Process 데이터베이스입니다.

SQLite가 임베디드 OLTP 데이터베이스라면, DuckDB는 임베디드 OLAP 데이터베이스에 가깝습니다.

DuckDB 2.0부터는 선택적으로 클라이언트-서버 모드로도 동작합니다.

---

## Why DuckDB?

기존 분석 방식

```text
CSV
 ↓
Import
 ↓
Database
 ↓
Query
```

DuckDB는 파일을 직접 조회할 수 있습니다.

```sql
SELECT *
FROM 'sales.parquet'
```

---

## 특징

### In-Process Database

별도의 서버 프로세스 없이 애플리케이션 내부에서 실행됩니다. 라이브러리로 링크되어 같은 프로세스 안에서 동작합니다.

### OLAP Optimized

집계 및 분석 작업에 최적화되어 있습니다.

```sql
SELECT
    region,
    SUM(amount)
FROM sales
GROUP BY region
```

### Arrow Integration

Arrow 데이터를 직접 처리할 수 있습니다.

### Parquet Native Support

Parquet 파일을 직접 조회할 수 있습니다.

---

## 실행 및 저장 방식

### 단일 파일 데이터베이스

파일 하나에 데이터베이스 전체를 저장합니다.

```python
con = duckdb.connect("mydb.duckdb")
```

SQLite 파일이 행 단위인 것과 달리, DuckDB 파일은 컬럼 단위로 압축 저장됩니다.

### 인메모리

파일 경로를 주지 않으면 프로세스 메모리에만 존재하고, 프로세스가 종료되면 사라집니다.

### 파일 직접 조회

Parquet·CSV를 테이블로 적재하지 않고 SQL로 바로 읽습니다. 적재 단계를 건너뛰는 것이 DuckDB의 핵심 차이입니다.

### 동시 접근

DuckDB 파일은 기본적으로 한 프로세스가 쓰기를 독점합니다. 여러 프로세스가 같은 DB를 공유해야 한다면 서버 모드를 사용합니다.

---

## 서버 모드 (Quack)

DuckDB는 1.5.3에서 자체 네트워크 프로토콜인 **Quack**을 도입했고, 2.0에서 정식 기능이 되었습니다. 어떤 DuckDB 프로세스든 자신의 데이터베이스를 네트워크로 서비스할 수 있습니다.

```sql
-- 서버
CALL quack_serve(token = 'my_token');
```

```sql
-- 클라이언트
ATTACH 'quack:localhost' AS qk (TOKEN 'my_token');
CONNECT qk;
SELECT * FROM events;
```

CLI에서는 `duckdb -serve`, `duckdb -connect` 인자로 서버·클라이언트를 바로 띄울 수 있습니다.

`CONNECT`는 Quack 전용이 아니라 PostgreSQL·MySQL에도 붙을 수 있으며, 이때 remote pushdown 옵티마이저가 쿼리를 원격 서버로 보냅니다.

기본 설정은 localhost만 수신합니다. 다른 머신의 접속을 받으려면 TLS 종료 리버스 프록시 뒤에 두는 것이 권장됩니다.

---

## SQLite와 비교

| 항목         | SQLite       | DuckDB          |
| ------------ | ------------ | --------------- |
| 목적         | OLTP         | OLAP            |
| 저장 방식    | Row-Oriented | Column-Oriented |
| 분석 성능    | 보통         | 우수            |
| Parquet 지원 | 제한적       | 네이티브        |
| Arrow 지원   | 제한적       | 우수            |
| 서버 모드    | 없음         | Quack (2.0)     |
| 동시 쓰기    | 다중 프로세스 | 단일 프로세스   |

---

## 생태계

```text
Parquet
   ↓
 DuckDB
   ↓
 Arrow
   ↓
 Polars
```

---

## 버전과 저장 포맷

최신 릴리스는 2026-10-21에 공개된 **2.0.0 LTS "Cinnamon Teal"** 입니다.

### LTS 정책

1.4.0부터 짝수번째 마이너 버전이 LTS로 지정됩니다.

| 버전       | 날짜       | 지원 종료  |
| ---------- | ---------- | ---------- |
| 2.0.0 LTS  | 2026-10-21 | 2027-10-22 |
| 1.5 계열   | 2026-03-09 | 2027-03    |
| 1.4 LTS    | 2025-09-16 | 2026-11-17 |

### 저장 포맷 호환성

2.0은 기본 저장 포맷을 v2.0.0으로 올렸습니다.

- 2.0 이전 버전은 **2.0이 만든 파일을 읽지 못합니다.**
- 2.0은 기존 파일을 읽고 쓸 수 있고, 그 파일은 여전히 구버전에서도 열립니다.
- 여러 프로세스가 같은 파일을 공유하는 구성이라면 업그레이드 전에 반드시 검증해야 합니다.

포맷 변경으로 넓은 테이블의 컬럼 메타데이터가 지연 로딩되고, `DICT_FSST` 문자열 압축이 기본 활성화되며, 삭제 정보가 압축 저장되고, 읽기 시 손상 검증이 강화되었습니다.

### 2.0의 주요 변경

- **비동기 I/O** — Parquet·CSV·자체 포맷 읽기와 Parquet 쓰기가 비동기로 동작합니다. I/O 계층이 쿼리 처리 계층과 독립적으로 확장되어 `s3://` 같은 객체 스토리지에서 병렬성이 크게 늘었습니다.
- **VARIANT 타입** — 스키마 없는 준정형 데이터를 컬럼 기반으로 저장합니다. 공통 구조를 감지해 shredding하므로 압축과 실행이 빠릅니다.
- **트리거** — `CREATE TRIGGER`, BEFORE/AFTER, FOR EACH ROW/STATEMENT, transition table을 지원합니다.
- **PEG 파서** — PostgreSQL 파생 파서를 대체하는 자체 파서가 기본이 되었습니다. 확장이 문법에 훅을 걸 수 있습니다.
- **ICU 제거** — 타임존·달력·콜레이션을 `icu` 확장이 직접 구현합니다.
- **C API v2** — 확장을 버전마다 재빌드하지 않아도 되는 방향으로 정비되었습니다.
- **에이전트 모드** — CLI가 코딩 에이전트에 의해 실행되는 것을 감지해 Markdown 표 출력, 결과 잘림 명시, 폭주 쿼리 조기 중단, JSON 에러 보고로 전환합니다.

---

## 사용 사례

- 데이터 탐색
- 로그 분석
- BI
- 데이터 과학
- ETL
- 애플리케이션 내장 분석 엔진

---

## 학습 주제

- Query Engine
- Vectorized Execution
- Columnar Execution
- Arrow Integration
- Parquet Query
- Predicate Pushdown
- Row Group Pruning / Zone Map
- Asynchronous I/O
- Storage Format Versioning
- VARIANT / Shredding
- Quack Protocol
