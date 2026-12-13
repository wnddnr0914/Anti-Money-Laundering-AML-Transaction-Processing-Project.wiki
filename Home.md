## GNN 기반 자금세탁 의심거래 탐지와 STR 작성 지원

이 프로젝트는 계좌 사이의 송금 기록에서 검토할 거래를 찾고, 모델이 어떤 주변 거래에 민감하게 반응했는지 보여 줍니다. 담당자는 거래망과 원장 기록을 대조한 뒤 의심거래보고서(STR) 초안을 HTML로 내려받을 수 있습니다.

**처음 실행한다면 [대시보드 시작하기](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Quickstart)**에서 기본 원장으로 2023년 8월을 조회해 보세요. 경보 확인까지는 모델 재학습이나 OpenAI 키가 필요 없습니다.

![경보 목록과 선택 거래 관계망](https://raw.githubusercontent.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/docs/images/dashboard_overview.png)

## 무엇을 확인하고 싶으신가요?

- [대시보드 시작하기](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Quickstart)
- [시스템 구조와 데이터 흐름](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Architecture)
- [원장과 거래 ID](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Ledger)
- [탐지와 17종 유형 분류](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Model)
- [Results API 연동](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/API)
- [GRAD 설명과 거래망](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/XAI)
- [STR 초안 생성과 검증](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/STR)
- [실험 결과와 해석](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Evaluation)
- [테스트와 문제 해결](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Checks)

## 경보 한 건에서 읽는 세 가지 값

| 질문 | 값 | 해석 |
|---|---|---|
| 이 거래를 먼저 검토해야 할까? | `fraud_score` | 탐지 모델의 이상 점수입니다. 경보 판정은 `is_alert`에 저장됩니다. |
| 어떤 유형에 가까울까? | `typology_confidence` | 예측한 유형에 대한 신뢰도입니다. 이상 점수가 높아도 유형은 불확실할 수 있습니다. |
| 어떤 주변 거래부터 살펴볼까? | `edge_importance` | 선택한 설명 안에서 주변 거래의 상대적 중요도를 비교합니다. |

모델의 경보와 예측 유형은 검토 단서입니다. STR 초안의 금액, 통화, 거래 방향과 누락된 기록을 사람이 확인해야 합니다. 이 프로젝트의 출력은 초안 다운로드까지입니다.

[저장소](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project) · [팀과 프로젝트 배경](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/README.md) · [문서 기준 커밋 a67c47e](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/commit/a67c47e0134ef06eb9c2b5036eceedbc58265cab)
