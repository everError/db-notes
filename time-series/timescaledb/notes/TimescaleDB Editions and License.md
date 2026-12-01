# TimescaleDB Editions and License

TimescaleDB는 하나의 저장소 안에 라이선스가 다른 코드가 함께 들어 있고, 어느 판을 사용하느냐에 따라 기능과 사용 조건이 달라집니다. "오픈소스"라는 설명만으로는 사용 조건을 알 수 없으므로 판을 구분하여 확인해야 합니다.

기준은 TimescaleDB 2.32, 라이선스 원문(TIMESCALE LICENSE AGREEMENT)입니다. 이 문서는 원문을 읽고 정리한 것이며 법률 검토를 대신하지 않습니다.

---

## 1. 두 가지 판

| 판 | 라이선스 | 성격 |
| --- | --- | --- |
| Apache 2 Edition | Apache License 2.0 | 일반적인 오픈소스. 서비스로 제공하는 것을 포함하여 제한이 없음 |
| Community Edition | Tiger Data License (TSL) | 소스가 공개되어 있고 무료이지만 사용 방식에 조건이 있음. OSI가 정의하는 오픈소스 라이선스가 아님 |

공식 Docker 이미지와 설치 패키지의 기본값은 Community 판입니다.

```sql
SHOW timescaledb.license;
-- timescale : Community 판
-- apache    : Apache 2 판
```

---

## 2. 판별 기능

| 기능 | Apache 2 | Community |
| --- | --- | --- |
| `create_hypertable`, `show_chunks`, `set_chunk_time_interval` | ✅ | ✅ |
| `drop_chunks` | ✅ | ✅ |
| 크기 조회 함수 | ✅ | ✅ |
| 압축 / Columnstore | ❌ | ✅ |
| Continuous Aggregate | ❌ | ✅ |
| `add_retention_policy` | ❌ | ✅ |
| `add_job`, `run_job` | ❌ | ✅ |
| `time_bucket_gapfill`, `locf`, `interpolate` | ❌ | ✅ |
| `reorder_chunk`, `move_chunk`, SkipScan | ❌ | ✅ |

Apache 2 판은 "파티션이 자동으로 생성되는 PostgreSQL 파티셔닝"에 가깝습니다. TimescaleDB를 선택하는 주된 이유인 압축과 요약 집계는 Community 판에 있습니다.

---

## 3. TSL이 허용하는 것

### 내부 사용 (2.1(a))

자신의 업무를 위해 설치하여 사용하는 것은 무료입니다. 직접 설치하여 운영하는 경우가 여기에 해당합니다.

### 부가 가치 제품에 포함하여 배포 (2.1(b))

자신의 제품이나 서비스의 일부로 TimescaleDB를 포함하여 고객에게 제공할 수 있습니다. 라이선스는 이를 **Value Added Products or Services**라고 부르며, 정의에서 IoT 플랫폼과 특정 산업용 애플리케이션을 예로 듭니다.

부가 가치 제품으로 인정되려면 다음을 모두 충족해야 합니다.

1. 제품의 주된 기능이 데이터베이스의 저장이나 운영이 아닐 것
2. 시계열 저장 기능과는 다른 성격의 실질적인 가치를 더하고, 그 가치가 제품을 제공하고 판매하는 핵심일 것
3. 제품의 사용자가 해당 데이터베이스의 스키마를 정의하거나 변경하는 것이 계약 또는 기술적으로 금지되어 있을 것

배포할 때의 조건은 다음과 같습니다.

* 고객에게 TimescaleDB의 사용에 TSL이 적용된다는 것을 알리고, TSL의 사본이나 주소를 제공한다.
* 실행 파일 형태로만 배포한다.

---

## 4. TSL이 금지하는 것 (2.2)

* TimescaleDB를 **데이터베이스 서비스(DBaaS)** 로 제공하는 것
* 제3자가 시계열 데이터베이스 기능 자체를 사용하도록 제공하는 서비스(부가 가치 제품의 일부인 경우는 제외)
* 허용된 범위를 벗어난 재판매, 임대, 재라이선스

핵심은 **"고객이 TimescaleDB를 범용 데이터베이스처럼 직접 사용하게 하는가"** 입니다. 고객이 DDL(`CREATE`, `ALTER`, `DROP`)로 자신의 테이블을 만들 수 있으면 DB를 제공하는 것으로 봅니다.

---

## 5. 판단 기준 정리

| 상황 | 판단 |
| --- | --- |
| 자기 회사의 서비스 백엔드로 직접 운영 | 허용 (내부 사용) |
| 자사 제품에 포함하여 고객사에 설치, 고객은 제품의 화면만 사용 | 허용 (부가 가치 제품). 고지 필요 |
| 고객사가 관리 권한을 가진 DB에 설치 | 고객이 해당 스키마를 변경하지 않는다는 내용을 계약에 포함해야 함 |
| TimescaleDB를 호스팅하여 고객에게 DB로 제공 | 금지 |
| 클라우드 사업자가 관리형 TimescaleDB 서비스를 제공 | 금지. 그래서 일부 클라우드의 관리형 PostgreSQL은 Apache 2 판만 제공함 |

---

## 6. 이런 라이선스가 생긴 배경

오픈소스 데이터베이스를 클라우드 사업자가 관리형 서비스로 판매하면 개발사는 수익을 얻지 못합니다. 이에 대응하여 여러 데이터베이스가 "서비스로 제공하는 것"만 제한하는 라이선스로 전환했습니다.

| 제품 | 라이선스 | 제한하는 것 |
| --- | --- | --- |
| TimescaleDB (Community) | Tiger Data License | DBaaS 제공 |
| MongoDB | SSPL | 서비스로 제공 시 관련 소스 전체 공개 |
| Elasticsearch | SSPL / ELv2 / AGPL | 관리형 서비스 제공 |
| EMQX (5.9.0 이상) | BSL 1.1 | 상업적 제공 |
| Redis | RSALv2 / SSPL / AGPL | 관리형 서비스 제공 |

이런 라이선스는 **소스 공개(source-available)** 라이선스라고 부르며, OSI가 정의하는 오픈소스와 구분합니다. 제품을 선택할 때는 "소스가 공개되어 있는가"가 아니라 **"내가 사용하려는 방식이 허용되는가"** 를 확인해야 합니다.

---

## 7. 확인할 때 볼 것

1. 필요한 기능이 어느 판에 있는가
2. 설치하려는 환경에서 그 판을 사용할 수 있는가(관리형 서비스는 제한되는 경우가 있음)
3. 제공 형태가 내부 사용, 부가 가치 제품, 서비스 제공 중 어디에 해당하는가
4. 고객에게 제공한다면 고지와 스키마 변경 금지의 조건을 충족할 수 있는가

---

## 참고

- [TimescaleDB editions](https://www.tigerdata.com/docs/about/latest/timescaledb-editions)
- [TIMESCALE LICENSE AGREEMENT (저장소의 원문)](https://github.com/timescale/timescaledb/blob/main/tsl/LICENSE-TIMESCALE)
