## STR 초안 생성과 검증

## 어떤 정보가 보고서로 넘어가는가

[입력 변환 코드](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/reporting.py)는 거래망에 대상 거래가 있는지, 실제 조회 범위인 `hops`와 `lookback_days`가 제공되는지 검사합니다.

| 입력 | 검토할 내용 |
|---|---|
| `target_transaction` | ID, 시각, 송신·수신 계좌, 금액과 통화 |
| `fraud_detection` | 탐지 버전, 점수, 경보 여부 |
| `subgraph` | 계좌와 거래, 조회 범위, 누락 여부 |
| `explanation` | 설명 ID, 방법, 대상과 같은 모델 버전, 주변 거래별 중요도 |
| `typology_analysis` | 현재 화면 연동에서는 `None`을 전달합니다. 화면의 예측 유형이 보고서에 자동 반영된다고 가정하지 않습니다. |

원장에 빠진 거래는 중요도 표에서도 제외하고 `is_truncated=True`로 표시합니다. 누락이 확인되지 않으면 이 값은 `None`입니다. 보고서에 보이는 거래만으로 계좌의 전체 이력을 단정할 수 없습니다.

## LangGraph 처리 순서

1. **calculate_facts** — Python이 통화별 합계와 건수를 계산하고 각 집계에 사용한 거래 ID를 남깁니다.
2. **write_opinion** — 모델이 관찰 사실을 바탕으로 검토 의견과 추가 확인 사항을 작성합니다.
3. **verify_report** — 금액·통화, 거래 인용, 송수신 방향과 근거 없는 단정 등을 검사합니다. 대시보드는 최대 2회 재작성을 허용합니다.

대시보드의 출력 조건은 `status == "validated_draft"`, `verification_passed == True`, 비어 있지 않은 Markdown과 HTML입니다. 검토자는 다중 통화 합계별로 근거 ID를 다시 확인하고, 거래 시각이 가깝다는 이유만으로 동일 자금이 이동했다고 해석하지 않도록 주의합니다.

## 예제 JSON으로 단독 실행하기

[독립 모듈](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/str_report/str_report.py)과 [화면용 모듈](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/str_report.py)은 각각 별도 파일입니다. 아래 명령은 저장소 루트에서 [합성 입력 예시](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/str_report/input_example.json)를 사용합니다. 서버 환경에 `OPENAI_API_KEY`를 설정한 뒤 실행하며 외부 호출 비용이 발생할 수 있습니다.

```bash
python -m pip install -r str_report/requirements.txt
python str_report/str_report.py --input str_report/input_example.json --output str_report/outputs --max-rewrites 0
```

독립 CLI의 기본 재작성 횟수는 0회입니다. 실행별 하위 폴더에서 `result.json`의 상태와 오류를 확인합니다. 최종 HTML이 있을 때만 `str_report.html`이 저장됩니다.

[보고서 평가 절차](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/str_report/evaluation/README.md) · [출력 예시](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/str_report/str_report_example.png)
