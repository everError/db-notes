# Parquet

Parquet는 컬럼 기반(Columnar) 데이터 저장 파일 포맷입니다.

대규모 데이터 분석 환경에서 널리 사용되며 높은 압축률과 빠른 조회 성능을 제공합니다.

---

## Why Parquet?

CSV 예시

```csv
id,name,age
1,Kim,20
2,Lee,30
3,Park,40
```

CSV는 사람이 읽기 쉽지만 분석에는 비효율적입니다.

Parquet는 컬럼별로 데이터를 저장합니다.

```text
id
[1,2,3]

name
[Kim,Lee,Park]

age
[20,30,40]
```

---

## 특징

### Columnar Storage

필요한 컬럼만 읽을 수 있습니다.

```sql
SELECT AVG(age)
FROM users
```

위 쿼리는 age 컬럼만 읽습니다.

### Compression

동일한 타입의 데이터가 연속적으로 저장되어 압축 효율이 높습니다.

### Schema Support

데이터 타입 정보를 함께 저장합니다.

### Analytics Optimized

OLAP 환경에 최적화되어 있습니다.

---

## Arrow와의 관계

```text
Apache Arrow
      ↓
   Parquet
      ↓
   DuckDB
```

Arrow 데이터를 디스크에 저장할 때 Parquet를 사용하는 경우가 많습니다.

---

## 사용 사례

- Data Lake
- Data Warehouse
- ETL
- Analytics

---

## 학습 주제

- Row Group
- Column Chunk
- Compression
- Metadata
- Predicate Pushdown
