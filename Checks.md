## 테스트와 문제 해결

## 변경 후 확인할 항목

저장소 루트에서 실행합니다. DB 테스트는 추가 설치가 필요 없습니다. STR 테스트에는 독립 모듈의 의존성을 설치합니다.

```bash
python -m unittest discover -s aml_database -p "test_*db.py" -v
python -m pip install -r str_report/requirements.txt
python -m unittest discover -s str_report -p "test_*.py" -v
```

기준 커밋에서 DB 27개와 STR 8개가 통과했습니다. 단위 테스트와 별도로 화면, 외부 API, 보고서 생성 경로를 점검합니다.

| 증상 | 먼저 확인할 것 | 다음 조치 |
|---|---|---|
| 원장을 열 수 없음 | `SAML_DB_PATH`와 실행 폴더 | 절대 경로를 사용하고 파일에 `transactions`가 있는지 확인합니다. |
| 거래 수가 화면 예시와 다름 | 원장 파일, 시작일·종료일 | [원장별 기준값](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/Ledger)과 대조합니다. |
| 원장 집계만 표시됨 | API의 `/health`와 응답 오류 | [목록 예제](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/API)로 기간과 페이지를 확인합니다. 조회 실패를 경보 0건으로 해석하지 않습니다. |
| 관계망이 비거나 일부만 보임 | 설명 상태와 모델 버전 | 스냅샷 ID와 원장을 대조하고 `missing_transaction_ids`를 확인합니다. |
| Export가 비활성화됨 | 선택 거래의 그래프와 키 설정 | 서버 환경 또는 대시보드 폴더의 `str_api_config.py`를 확인하고 재시작합니다. |
| 검증 후 보고서가 없음 | `status`, `errors`, 거래 인용과 통화 | 누락과 불일치를 수정한 뒤 다시 생성합니다. |
| GRAD 준비 중 실패 | ZIP 내부의 전체 예측과 모델 버전 | [입력 요건](https://github.com/wnddnr0914/Anti-Money-Laundering-AML-Transaction-Processing-Project/wiki/XAI)을 확인합니다. |

## 원장만 따로 검증하기

`aml-streamlit-dashboard`에서 아래 코드를 실행하면 API 연결 없이 기본 원장 범위를 확인할 수 있습니다. 환경 변수로 원장을 교체했다면 출력도 달라집니다.

```bash
python -c "import ledger; print(ledger.database_path()); print(ledger.overview())"
```

기본값은 첫 거래일 2023-06-28, 마지막 거래일 2023-08-23, 고유 계좌 5,696개입니다. 이후 화면에서 기간을 바꿔 경보 목록과 선택 거래가 함께 바뀌는지 확인하고, HTML을 받았다면 파일명과 본문의 대상 거래 ID를 대조합니다.
