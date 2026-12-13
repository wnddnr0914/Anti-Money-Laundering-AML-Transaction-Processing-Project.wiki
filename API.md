## Results API 연동

## 8월 경보 한 건 조회하기

[Results API 명세](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/RESULTS_API.md)의 기본 주소를 사용합니다. 대시보드에서 8월 23일까지 선택하면 API에는 다음 날 0시를 종료 경계로 전달합니다. 시작은 포함하고 종료는 제외합니다.

```python
import requests

base = "https://fraudgt-results-api.onrender.com"
def get(path, **params):
    response = requests.get(base + path, params=params, timeout=60)
    response.raise_for_status()
    return response.json()

page = get("/api/alerts", start="2023-08-01T00:00:00Z",
           end="2023-08-24T00:00:00Z", page=1, page_size=100)
print(page["total"])
alert = next((a for a in page["alerts"] if a["is_alert"]), None)
if alert:
    path = "/api/alerts/" + alert["transaction_id"]
    print(get(path + "/analysis")["typology"])
    print(get(path + "/explanation", model_version=alert["model_version"])["status"])
```

예제는 첫 페이지만 읽습니다. 전체를 집계할 때는 `total`과 페이지 크기를 확인하고 모든 페이지에서 `is_alert=true`를 선별합니다. `min_score`는 이진 점수의 하한입니다. [클라이언트](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/aml-streamlit-dashboard/api.py)는 페이지당 100건, 최대 100페이지까지 읽습니다.

## 설명을 가져오는 순서

아래 경로의 `{id}`에는 목록에서 받은 `transaction_id`를 넣습니다.

| 요청 | 확인할 내용 |
|---|---|
| `GET /api/alerts/{id}` | 대상 거래와 `model_version`, 경보 여부 |
| `GET /api/alerts/{id}/analysis` | 예측 유형과 신뢰도, 검증 상태 |
| `GET /api/alerts/{id}/explanation` | 설명 요청 상태와 완료된 스냅샷 |
| `POST /api/alerts/{id}/explanation` | 미요청 상태일 때 본문에 `model_version`을 넣어 요청. 응답은 202 |
| `GET /health` | 서버의 결과 DB 조회 가능 여부 |

첫 GET이 `not_requested`일 때 POST 후 다시 GET합니다. 같은 거래와 모델 버전의 요청은 같은 설명 ID를 사용합니다. 대시보드는 대기 상태가 이어지면 1초, 2초, 3초 간격으로 재조회합니다. `completed`이면 거래 ID와 버전을 대조한 뒤 `graph_snapshot.edge_transaction_ids`로 거래 상세를 찾습니다.

**409**이면 상세의 모델 버전과 요청 버전을 비교하세요. **400**이면 시작과 종료 순서를 확인합니다. **200과 빈 배열**이면 날짜와 페이지 번호를 먼저 점검합니다. 형식과 배포 DB의 상세 구조는 [서버 명세](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/blob/a67c47e0134ef06eb9c2b5036eceedbc58265cab/RESULTS_API.md)에서 확인할 수 있습니다.
