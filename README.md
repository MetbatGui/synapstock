# Synapstock

전업 투자자 한 분이 매일 종목별 뉴스와 공시, 리포트를 찾아 정리하는 데 드는 시간을 줄이고 싶어 하셨습니다. 이 작업을 자동화하고, 모아 둔 자료를 의뢰인 PC에서 바로 조회할 수 있도록 [FastAPI로 대시보드](src/evenezer/presentation/web/server.py)를 만들었습니다.

2025년 10월부터 2026년 8월까지 진행한 개인 외주로, 의뢰인과 필요한 기능을 정하는 일부터 개발, 설치, 운영까지 혼자 맡았습니다.

대시보드에서는 테마별 등락을 히트맵으로 훑어보고 개별 종목의 뉴스와 분기 실적을 확인할 수 있습니다. Miro 보드도 연동해 관심 종목의 배치와 상태를 갱신할 수 있게 했습니다.

## 수집한 데이터를 의뢰인 PC로 옮기는 방식

의뢰인은 관리할 게 많아지는 걸 원치 않았습니다. 수집 프로그램이 데이터를 쓰고 의뢰인 PC에서는 읽기만 하면 됐기 때문에, 별도 DB 서버를 두지 않고 SQLite 파일을 통째로 전달하기로 했습니다.

수집 프로그램이 연도별 DB 파일을 Google Drive에 올리면 대시보드가 필요한 연도만 내려받습니다. 매번 Drive에 접속하면 같은 자료를 다시 볼 때도 기다려야 해서, 한 번 확인한 파일은 20분 동안 다시 확인하지 않습니다. 그 사이에 올라온 자료는 수동으로 새로고침해야 바로 볼 수 있습니다.

파일을 통째로 교체하다 보니 새 파일에 문제가 있으면 어제까지 보던 자료도 못 쓰게 됩니다. 그래서 먼저 임시 파일로 받아 SQLite 무결성과 필수 테이블을 확인합니다. 검사를 통과해야 기존 파일을 교체하고, 다운로드나 검사가 실패하면 마지막으로 검증한 파일을 계속 씁니다.

[동기화 코드](src/evenezer/infrastructure/persistence/yearly_db_sync.py) · [실패 상황별 테스트](tests/unit/infrastructure/persistence/test_yearly_db_sync.py) · [DB 동기화 규약](docs/db_ssot_consumer_sync.md)

## 분기 실적 비교

영업이익이 적자에서 흑자로 돌아선 종목은 성장률만으로 다른 종목과 비교하기 어렵습니다. 그래서 [실적 조회 API](src/evenezer/presentation/web/routes/financial_routes.py)에서는 기존 흑자 종목과 흑자 전환 종목을 나눠서 보여줍니다. 이전 이익이 0이었다가 양수가 된 종목도 흑자 전환에 넣었습니다.

직전 분기 실적이 비어 있으면 최대 다섯 분기 전까지 거슬러 올라가 가장 가까운 값을 씁니다. 그래서 종목마다 비교 기준이 되는 분기가 다를 수 있습니다. [실적 비교 코드](src/evenezer/application/services/financial_service.py)

## 실행과 테스트

코드와 실행 명령에 나오는 `evenezer`는 이 프로젝트의 Python 패키지 이름입니다. 전체 서비스를 띄우려면 [설치 및 개발 문서](docs/setup-and-development.md)를 참고하세요.

실적 비교와 DB 동기화 테스트는 외부 서비스 계정 없이 실행할 수 있습니다.

```bash
uv run --frozen pytest tests/unit/application/services/test_financial_service.py tests/unit/infrastructure/persistence/test_yearly_db_sync.py
```
