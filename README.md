# Synapstock

개인 투자자가 매일 찾아보던 종목 리포트와 공시를 자동으로 모으고, 테마별 등락과 분기 실적을 확인할 수 있게 만든 웹 대시보드입니다.

- 2025.10 ~ 2026.08 · 개인 외주, 1인 개발
- 의뢰인과 필요한 기능을 정하고 수집 프로그램부터 웹 화면, 의뢰인 PC 설치와 운영까지 맡았습니다.
- Python, FastAPI, SQLite, Google Drive API, WebSocket

## 주요 기능

- [테마별 히트맵](src/evenezer/presentation/web/routes/heatmap_routes.py)으로 여러 종목의 등락을 한눈에 볼 수 있습니다.
- [분기 실적 조회](src/evenezer/presentation/web/routes/financial_routes.py)에서 기존 흑자 기업과 흑자로 돌아선 기업을 따로 볼 수 있습니다.
- [Miro 보드](src/evenezer/presentation/web/routes/board_routes.py)에 관심 종목을 배치하고 종목별 리포트를 첨부할 수 있습니다.

## 왜 DB 파일을 통째로 내려받게 했나

외주 후반에 수집 결과를 DB로 옮기면서, 의뢰인 PC에 새 데이터를 어떻게 전달할지 정해야 했습니다. 의뢰인은 설치하고 관리할 게 많아지는 걸 꺼렸습니다. 데이터를 쓰는 쪽은 수집 프로그램뿐이고 대시보드에서는 읽기만 하면 됐습니다.

그래서 수집 프로그램이 연도별 SQLite 파일을 Google Drive에 올리면 대시보드가 필요한 연도만 내려받도록 했습니다. 덕분에 따로 DB 서버를 운영할 일이 없어졌습니다. 대신 종목 하나의 값만 바뀌어도 해당 연도의 파일을 다시 받아야 합니다.

이 방식에서 가장 신경 쓴 건 새 파일에 문제가 생겨도 어제까지 보던 자료는 열려야 한다는 점이었습니다. 다운로드한 파일을 바로 덮어쓰지 않고 임시 파일로 열어 SQLite 무결성과 필수 테이블을 확인합니다. 검사를 통과해야 기존 파일을 교체합니다.

[동기화 구현](src/evenezer/infrastructure/persistence/yearly_db_sync.py) · [다운로드 실패와 파일 손상 테스트](tests/unit/infrastructure/persistence/test_yearly_db_sync.py) · [동기화 규약](docs/db_ssot_consumer_sync.md)

## 분기 실적을 비교할 때 주의할 점

직전 분기 실적이 비어 있는 종목은 어떻게 비교할지도 정해야 했습니다. 지금은 [이전 다섯 분기 중 가장 가까운 실적](src/evenezer/application/services/financial_service.py)을 가져옵니다. 예를 들어 3분기 실적을 조회할 때 2분기 자료가 없고 1분기 자료가 있다면 1분기 값과 비교합니다. 그래서 같은 순위표 안에서도 종목마다 비교 기간이 다를 수 있습니다.

## 실행과 테스트

코드와 실행 명령에 나오는 `evenezer`는 이 프로젝트의 Python 패키지 이름입니다. 전체 서비스를 띄우려면 [설치 및 개발 문서](docs/setup-and-development.md)를 참고하세요.

실적 비교와 DB 동기화 테스트는 외부 서비스 계정 없이 실행할 수 있습니다.

```bash
uv run --frozen pytest tests/unit/application/services/test_financial_service.py tests/unit/infrastructure/persistence/test_yearly_db_sync.py
```
