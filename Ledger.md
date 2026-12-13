## 원장과 거래 ID

## 두 원장을 구분하는 방법

[대시보드 데이터 폴더](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/tree/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/data)의 두 파일에서 직접 집계한 값입니다. 고유 계좌는 송신·수신 계좌의 합집합입니다.

| 파일 | 거래일 범위 | 거래 | 고유 계좌 | 2023년 8월 거래 |
|---|---|---:|---:|---:|
| `saml_0708.sqlite3` 기본값 | 2023-06-28 ~ 2023-08-23 | 9,016 | 5,696 | 3,763 |
| `saml_current_results.sqlite3` | 2022-10-07 ~ 2023-08-23 | 12,273 | 3,050 | 833 |

두 번째 파일은 기간이 더 길지만 8월 거래는 더 적습니다. 첫 번째 원장에 과거 거래만 추가한 파일로 취급하면 경보 비율과 누락 건수를 잘못 해석할 수 있습니다. 두 파일 모두 전체 SAML-D 평가 모집단과 구분하세요.

## ID가 유지되어야 하는 이유

`TX_SAML_D_V1_0000000003`은 원본 CSV에서 헤더를 제외한 세 번째 거래입니다. CSV를 정렬하거나 필터링한 뒤 번호를 다시 부여하면 같은 ID가 다른 거래를 가리킬 수 있습니다. 새 DB를 연결할 때는 같은 ID의 시각, 송수신 계좌, 금액, 통화도 함께 대조합니다.

[SAML-D 스키마](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml_database/saml_schema.sql)에서 `saml_datasets`는 데이터셋, `transactions`는 거래 사실, `transaction_labels`는 학습·평가용 정답을 저장합니다. 기본 조회에서는 정답을 제외합니다. 예측 점수와 설명은 Results API가 제공합니다.

## 전체 원장 만들기

저장소 루트에서 별도로 준비한 원본 파일을 지정합니다. DB 모듈은 Python 표준 라이브러리로 실행할 수 있습니다.

```bash
python aml_database/saml_db.py import --source "C:/data/SAML-D.csv.zip"
python aml_database/saml_db.py stats
python aml_database/saml_db.py get --tx-id TX_SAML_D_V1_0000000003
```

기본 출력은 `aml_database/data/saml.sqlite3`입니다. 대시보드에 연결하려면 `SAML_DB_PATH`에 이 파일의 절대 경로를 지정합니다. 대시보드는 원장을 읽기 전용으로 엽니다.

IBM HI-Small에는 [별도 스키마](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml_database/schema.sql)와 아래 명령을 사용합니다. SAML-D API의 거래 ID와 섞지 않습니다.

```bash
python aml_database/aml_db.py import --csv "C:/data/HI-Small_Trans.csv" --dataset-id HI_SMALL_V1
python aml_database/aml_db.py list --dataset-id HI_SMALL_V1 --limit 5
```

[원본과 ID 규칙](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml_database/SAML_README.md) · [IBM 적재 안내](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml_database/README.md)
