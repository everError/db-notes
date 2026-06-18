# Apache Arrow

Apache Arrow는 컬럼 기반(Columnar) 인메모리 데이터 포맷입니다.

서로 다른 데이터 처리 엔진 간의 데이터를 효율적으로 교환하기 위해 설계되었으며, Zero-Copy 데이터 공유를 지원합니다.

---

## Why Arrow?

기존 데이터 처리 방식

```text
Application
    ↓
Copy
    ↓
Database
```

데이터를 여러 시스템 간에 전달할 때 반복적인 복사가 발생합니다.

Arrow는 공통 메모리 포맷을 제공하여 복사 비용을 줄입니다.

```text
Arrow Memory
    ↑
 DuckDB
    ↑
 Polars
    ↑
 Pandas
```

---

## 특징

### Columnar Format

컬럼 단위로 데이터를 저장합니다.

```text
Id   = [1,2,3]
Name = [Kim,Lee,Park]
Age  = [20,30,40]
```

### Zero-Copy

데이터 복사 없이 여러 시스템이 동일한 메모리를 공유할 수 있습니다.

### Language Agnostic

다양한 언어에서 동일한 데이터 포맷을 사용할 수 있습니다.

- C#
- Python
- Java
- Rust
- Go

---

## 사용 사례

- DuckDB
- Polars
- DataFusion
- Pandas
- Spark

---

## 학습 주제

- Arrow Array
- Arrow Table
- Memory Layout
- Validity Bitmap
- Zero-Copy
- Arrow IPC
