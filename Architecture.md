## 시스템 구조와 데이터 흐름

## 어디에서 계산하고 어디에서 조회하는가

```mermaid
flowchart TD
  A[SAML-D 원본] --> B[SQLite 원장]
  A --> C[Multi-FraudGT 학습과 평가]
  C --> D[이상 점수와 유형 예측]
  C --> E[GRAD 주변 거래 설명]
  D --> F[별도 Results API에 적재]
  E --> F
  F --> G[Streamlit 경보 선택]
  G --> H[스냅샷 거래 ID 대조]
  B --> H
  B --> J[기간별 집계]
  H --> K[거래 관계망]
  K --> L[STR 사실 계산과 의견 검증]
  L --> M[HTML 초안]
```

학습과 설명 계산은 화면을 열기 전에 수행합니다. Results API는 저장된 결과를 제공합니다. 원장 파일을 바꾸더라도 API의 경보가 다시 계산되지는 않습니다. 데이터셋 버전과 거래 ID가 일치하는지 먼저 확인하세요.

## 코드에서 경보 한 건 따라가기

| 순서 | 진입점 | 처리 내용 |
|---|---|---|
| 1 | [app.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/app.py), [ledger.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/ledger.py) | 원장 범위와 기간 통계를 계산하고 경보 선택 상태를 관리합니다. |
| 2 | [api.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/api.py)의 `get_alerts`와 `get_graph` | 기간별 목록을 모은 뒤 선택 거래의 상세 정보와 동일 버전의 설명을 가져옵니다. |
| 3 | [subgraph.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/subgraph.py) | 스냅샷의 거래 ID를 송수신 계좌, 금액, 통화, 시각에 연결합니다. 누락된 ID는 따로 기록합니다. |
| 4 | [reporting.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/reporting.py)의 `make_payload` | 대상 거래, 탐지 결과, 조회 범위, 거래망과 중요도를 보고서 입력으로 변환합니다. |
| 5 | [대시보드용 str_report.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/str_report.py) | 사실 계산과 의견 검증을 거쳐 내보낼 초안을 만듭니다. |

경보 표의 표시와 상호작용은 [alert_table](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/alert_table/index.html), 화면 스타일은 [dashboard.css](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/dashboard.css)에서 수정합니다.

## 연구 코드의 경계

[탐지와 유형 분류](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/tree/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology)는 가중치와 평가 결과를 포함합니다. [GRAD](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/tree/a67c47e0134ef06eb9c2b5036eceedbc58265cab/FraudGT-XAI-GRAD)는 해당 실행과 호환되는 예측 파일을 추가로 요구합니다. [실험 모음](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/tree/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments)은 별도의 데이터셋과 피처 조합을 비교하는 경로입니다. [Results API 서버](https://github.com/wnddnr0914/fraudgt-results-api)는 별도 저장소에서 관리합니다.
