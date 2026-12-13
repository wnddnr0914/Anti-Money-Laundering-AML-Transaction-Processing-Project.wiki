## 대시보드 시작하기

## 기본 원장으로 화면 열기

Python 3.12를 권장합니다. 다음은 Windows PowerShell에서 새 환경을 만들고 실행하는 방법입니다. 가상환경을 활성화할 필요가 없습니다.

```powershell
git clone https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project.git
cd Anti-Money-Laundering-AML-Transaction-Processing-Project
cd aml-streamlit-dashboard
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

macOS와 Linux에서는 같은 폴더에서 아래 명령을 사용합니다.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py
```

터미널에 표시되는 Local URL을 엽니다. 원장 집계는 로컬 SQLite를 읽고 경보와 설명은 외부 Results API에서 받습니다.

## 첫 경보 검토하기

1. 기간을 **2023-08-01부터 2023-08-23까지**로 맞춥니다. 기본 원장이면 전체 고유 계좌는 **5,696개**, 선택 기간 거래는 **3,763건**입니다. 총 계좌와 기간 내 활성 계좌의 집계 범위가 다릅니다.
2. 일별 거래 추이에서 건수와 비율을 번갈아 봅니다. 경보 중 이상 점수 0.90 이상은 고위험, 나머지는 중위험으로 표시됩니다. 0.90은 화면의 위험 등급 경계입니다.
3. 유형 차트에서 빈도가 낮은 유형은 기타 항목을 펼쳐 확인합니다. 목록에서 경보 한 건을 선택하고 금액은 같은 통화끼리 비교합니다.
4. 관계망의 붉은 점선으로 대상 거래를 찾습니다. 중요도가 높은 주변 거래의 송금자와 수취자, 시간 순서를 원장과 대조합니다.
5. 그래프가 준비되고 서버에 키가 설정되면 **Export**로 `STR_<거래 ID>.html`을 받습니다. 생성 과정에서 외부 모델을 호출하므로 데모에는 합성 데이터를 사용합니다.

## 설정을 바꿀 때

| 환경 변수 | 기본 동작 | 바꾸는 경우 |
|---|---|---|
| `SAML_DB_PATH` | `data/saml_0708.sqlite3` | 다른 원장 또는 전체 DB 경로를 지정합니다. |
| `FRAUDGT_RESULTS_URL` | `https://fraudgt-results-api.onrender.com` | 동일한 응답 구조를 제공하는 서버로 연결합니다. |
| `OPENAI_API_KEY` | 미설정 | 서버 환경에 설정하면 STR 생성에 사용할 수 있습니다. 키는 커밋하지 않습니다. |

앱을 중지하고 같은 터미널에서 환경 변수를 설정한 후 재시작합니다. PowerShell에서는 `$env:SAML_DB_PATH = "data/saml_current_results.sqlite3"`로 변경합니다. 원장을 교체하면 날짜별 모수가 달라집니다.

[화면별 예시](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/README.md) · [문제 해결](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Checks)
