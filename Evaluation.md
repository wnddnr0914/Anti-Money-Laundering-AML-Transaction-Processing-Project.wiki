## 실험 결과와 해석

## SAML-D에서 탐지와 유형 분류 구분하기

아래는 저장소에 기록된 실험 결과입니다. 평가 대상과 모델 버전을 함께 확인해야 합니다.

| 평가 | 대상 | 결과 |
|---|---|---|
| strict 이진 탐지 | 테스트 1,425,728건 | 실제 양성 1,697건 모두 탐지, 오탐 1건. F1 99.97% |
| strict 기본 유형 분류 | 실제 양성 1,697건 | 1,169건 정답, 정확도 68.89%, Macro-F1 54.01% |
| strict 전체 파이프라인 | 탐지 판정까지 반영 | Macro-F1 53.99% |
| 동결 후 Attention 유형 분류 | 실제 양성 1,697건 | 1,243건 정답, 정확도 73.25%, Macro-F1 60.02% |

[기본 평가 JSON](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments/saml-d/results/samld-multi-fraudgt-strict-001/evaluation/test_metrics.json)과 [Attention 평가 JSON](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/type_attention_runs/type-attention-v1/test_metrics.json)을 비교하면 실제 양성에서 유형 정답이 74건 늘었습니다. Attention의 60.02%를 전체 파이프라인 수치로 대체하면 평가 범위가 달라집니다.

## IBM HI-Small에서 피처 효과 비교하기

테스트 761,639건 중 양성은 1,561건이며 임계값은 0.5입니다. F1은 이 임계값에서 정밀도와 재현율을 종합하고 AP는 여러 임계값에서 순위 성능을 요약합니다.

| 모델 | 변경 내용 | F1 | AP | 오탐 / 미탐 |
|---|---|---:|---:|---:|
| B5 | 기준 | 75.15% | 74.08% | 318 / 430 |
| M | 모티프 23열 | 75.53% | 73.87% | 288 / 439 |
| V | 계좌 통계 56열 | 71.55% | 71.51% | 358 / 492 |
| T | 상대 시간 | 75.45% | 73.76% | 263 / 456 |
| MVT | 세 피처 결합 | 70.59% | 71.72% | 463 / 457 |
| 5개 모델 평균 | 예측 확률 평균 | 78.36% | 75.47% | 221 / 413 |

M은 B5보다 오탐이 30건 줄고 미탐이 9건 늘었습니다. 다섯 모델 평균은 B5보다 오탐이 97건, 미탐이 17건 줄었습니다. 같은 테스트 세트에서 26개 조합을 사후 비교했으므로 새 데이터에서의 개선 폭은 별도로 검증해야 합니다.

![단일 모델과 앙상블 비교](https://raw.githubusercontent.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/a67c47e0134ef06eb9c2b5036eceedbc58265cab/docs/images/smallhi_ensemble_comparison.png)

[Part 1](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments/small-hi/part1/README.md)은 B5·M·V, [Part 2](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments/small-hi/part2/README.md)는 T·MVT를 다룹니다. 본 실험은 `results/full`에서 확인하세요. [SAML-D 변형 실행서](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments/saml-d-variants/RUNBOOK.md)는 같은 피처를 SAML-D에 적용하고 선택적으로 B5를 동결해 유형 헤드를 학습하는 경로입니다.

## 설명과 보고서 품질

- **XAI** — IBM HI-Small의 동일 시도에 속한 거래를 정답으로 삼았을 때 대상별 평균 ROC-AUC는 GNNExplainer 0.6122, GRAD 0.8003입니다. SAML-D에는 같은 패턴 정답이 없어 이 수치를 그대로 적용할 수 없습니다.
- **STR** — 50건에서 통화별 집계와 거래 ID 연결은 단일 호출 137/169건, 프로젝트 방식 169/169건입니다. 필수 사실은 양쪽 모두 419/419건이 일치했습니다. 정해진 8종 오류를 주입한 376건은 모두 반려됐습니다. 규칙 개선에도 사용한 표본이므로 새 오류의 탐지율은 별도 평가가 필요합니다.

[실험별 원본 지표](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-experiments/README.md) · [앙상블과 XAI 비교](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/README.md) · [STR 평가표](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/str_report/evaluation/README.md)
