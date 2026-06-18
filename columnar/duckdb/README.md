# DuckDB

DuckDB는 분석(OLAP)에 특화된 In-Process 데이터베이스입니다.

SQLite가 임베디드 OLTP 데이터베이스라면, DuckDB는 임베디드 OLAP 데이터베이스에 가깝습니다.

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

별도의 서버 프로세스 없이 애플리케이션 내부에서 실행됩니다.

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

## SQLite와 비교

| 항목         | SQLite       | DuckDB          |
| ------------ | ------------ | --------------- |
| 목적         | OLTP         | OLAP            |
| 저장 방식    | Row-Oriented | Column-Oriented |
| 분석 성능    | 보통         | 우수            |
| Parquet 지원 | 제한적       | 네이티브        |
| Arrow 지원   | 제한적       | 우수            |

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

## 사용 사례

- 데이터 탐색
- 로그 분석
- BI
- 데이터 과학
- ETL

---

## 학습 주제

- Query Engine
- Vectorized Execution
- Arrow Integration
- Parquet Query
- Predicate Pushdown
- Columnar Execution
