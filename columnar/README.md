# Columnar Data Processing

컬럼(Column) 단위로 데이터를 저장하고 처리하는 기술을 학습합니다.

전통적인 관계형 데이터베이스는 행(Row) 중심으로 데이터를 저장하는 경우가 많지만, 분석(OLAP) 환경에서는 컬럼 기반 저장 방식이 더 높은 성능을 제공합니다.

컬럼 기반 저장 방식은 필요한 컬럼만 읽을 수 있어 대규모 집계, 통계, 데이터 분석 작업에 효율적입니다.

---

## Topics

### Apache Arrow

컬럼 기반 인메모리 데이터 포맷입니다.

- [Apache Arrow](./arrow/)

### Parquet

컬럼 기반 저장 파일 포맷입니다.

- [Parquet](./parquet/)

### DuckDB

Arrow 및 Parquet를 활용하는 분석용 OLAP 데이터베이스입니다.

- [DuckDB](./duckdb/)

---

## Learning Path

```text
Row-Oriented Storage
        ↓
Column-Oriented Storage
        ↓
Apache Arrow
        ↓
Parquet
        ↓
DuckDB
```

---

## Notes

Arrow는 메모리 포맷, Parquet는 파일 포맷, DuckDB는 이를 활용하는 분석 데이터베이스입니다.

이 디렉터리에서는 컬럼 기반 데이터 처리 기술과 현대 분석 시스템의 구조를 학습합니다.
