## GRAD 설명과 거래망

## 그래프에서 근거 읽기

![대상 거래와 주변 거래](https://raw.githubusercontent.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/docs/images/network_graph.png)

붉은 점선은 검토 대상 거래입니다. 연결선의 중요도는 주변 거래를 어떤 순서로 검토할지 정하는 데 사용합니다. 예를 들어 한 설명에서 두 거래의 원시 중요도가 0.04와 0.05이고 최댓값이 0.05라면 화면 점수는 각각 **0.8과 1.0**입니다. 0.8을 자금세탁 확률 80%로 읽으면 안 됩니다.

[메시지 마스크 어댑터](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/FraudGT-XAI-GRAD/vendor/explain_message.py)는 같은 거래에 대해 양방향 관계와 여러 층에서 마스크를 공유합니다. [strict_grad.py](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/FraudGT-XAI-GRAD/strict_grad.py)는 마스크를 모두 1로 둔 상태에서 예측 클래스 손실을 각 마스크로 미분하고 절댓값을 취합니다.

- 대상 거래 자체는 중요도 순위에서 제외합니다.
- 같은 설명 안의 최대 원시 중요도로 나눕니다. 모두 0이면 결과도 0입니다.
- 점수 0은 현재 입력에서 기울기가 0이라는 뜻입니다. 거래를 제거했을 때의 변화까지 보장하지 않습니다.
- 설명마다 분모가 다르므로 다른 경보의 0.8과 직접 비교할 수 없습니다.

## 설명 다시 계산하기

`FraudGT-XAI-GRAD` 폴더에서 실행합니다. **strict 모델 ZIP**에는 가중치, 메타데이터와 전체 테스트 예측이 필요합니다. 탐지 폴더의 단일 가중치만으로는 입력이 부족합니다.

```bash
conda create -n fraudgt-grad python=3.11 -y
conda activate fraudgt-grad
python -m pip install -r requirements.txt
python prepare_bundle.py --zip "C:/data/strict.zip"
python strict_grad.py run --csv "C:/data/SAML-D.csv" --output-name explanations-my-run --device cpu
```

기본 장치는 CUDA입니다. 예시는 CPU를 명시했습니다. 저장된 예측과 일치하는지 확인한 후 `individual_json/`에서 거래별 설명, `diagnostics/`에서 원시 중요도, `explanations.csv`에서 전체 결과, `complete.json`에서 완료 기록을 확인합니다.

[API 형식 변환](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/FraudGT-XAI-GRAD/export_api_compat.py) · [설명 요청 절차](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/API) · [GRAD 실행 안내](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/FraudGT-XAI-GRAD/README.md)
