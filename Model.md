## 탐지와 17종 유형 분류

## 거래 한 건을 분류하는 두 단계

[전처리](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/source/src/multi_fraudgt/data.py)는 SAML-D를 시간순으로 약 70% 학습, 15% 검증, 15% 테스트로 나눕니다. [샘플러](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/source/src/multi_fraudgt/sampling.py)는 대상보다 **시각이 이른 거래**로 2홉 이웃을 구성합니다. 홉별 fanout은 50입니다.

1. **이진 탐지** — [GNN과 탐지기](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/source/src/multi_fraudgt/model.py)가 거래와 주변 계좌의 연결을 이용해 이상 점수를 냅니다. [기준 설정](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/source/configs/reference.yaml)의 이진 임계값은 0.5입니다.
2. **유형 분류** — 실제 이상거래의 유형 라벨로 17개 유형을 학습합니다. 기본 분류기는 MLP입니다. [Attention 실험](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/frozen_type_attention.py)은 GNN과 탐지기를 동결하고 주변 거래를 모으는 방식만 비교합니다. 검증 세트로 방식을 선택한 뒤 테스트에서 평가합니다.

## 별도 환경에서 실행하기

저장소의 `fraudgt-Detection-and-Typology` 폴더에서 실행합니다. CSV 경로를 교체하세요. 아래 기본 학습 예시는 CUDA를 사용합니다.

```bash
conda create -n fraudgt-type python=3.11 -y
conda activate fraudgt-type
python -m pip install -r requirements.txt
python -m pip install -e source
python -m multi_fraudgt.cli --mode new --run-id samld-v1 --csv "C:/data/SAML-D.csv" --config source/configs/reference.yaml --drive-root model_runs --cache-dir .cache/model --device cuda --workers 4
```

[CLI 진입점](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/source/src/multi_fraudgt/cli.py)은 `multi_fraudgt.cli`입니다. 결과는 `model_runs/runs/samld-v1/`에서 확인합니다. 이진 단계는 에폭당 256배치, 최대 500에폭입니다. 에폭 수만으로 전체 데이터 순회 횟수를 계산할 수 없습니다.

## 제공된 가중치로 Attention 평가하기

```bash
python frozen_type_attention.py check --csv "C:/data/SAML-D.csv"
python frozen_type_attention.py run --csv "C:/data/SAML-D.csv" --run-dir new_type_runs/type-attention-v1
```

이 명령은 **동봉된 `bundle/`**을 읽습니다. 앞 단계에서 새로 학습한 결과로 자동 전환되지 않습니다. 원본 CSV와 전체 테스트 예측 parquet는 별도 자료입니다. 전체 예측이 없으면 보관된 오탐을 추가하는 단계가 생략되므로, 실제 양성 대상 결과와 전체 파이프라인 결과의 분모를 구분하세요.

[가중치와 결과 구성](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/fraudgt-Detection-and-Typology/README.md) · [성능 해석](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Evaluation)
