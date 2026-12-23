# Synapstock

전업 투자자 한 분이 매일 종목별로 리포트와 공시를 찾아 정리하는 일을 자동화해 달라고 하셔서 만든 주식 대시보드입니다.

- 개발 기간 2026.03 ~ 2026.08
- 개인 외주로 수집 프로그램과 웹 화면을 혼자 개발하고 의뢰인 PC에 설치했습니다.
- Python 3.12, FastAPI, SQLite, WebSocket, Google Drive API

## 주요 기능

- [Miro 보드](src/evenezer/presentation/web/routes/board_routes.py)에 관심 종목을 등록하고 종목별 리포트 첨부
- [히트맵](src/evenezer/presentation/web/routes/heatmap_routes.py)으로 테마별 등락률 조회
- [분기 실적](src/evenezer/presentation/web/routes/financial_routes.py)에서 흑자 전환 종목만 따로 조회
- [텔레그램](src/evenezer/presentation/telegram/bot.py)에서 종목 검색 및 뉴스 추가

> 현재는 의뢰인이 API 키와 구글 드라이브 인증 파일을 보관하고 있어 당시 화면을 시연할 수 없습니다. [단위 테스트](#단위-테스트)는 계정 없이 실행할 수 있습니다.

## 시스템 구성

수급, 공시, 실적 자료는 각각 따로 수집했습니다. 수집 프로그램이 구글 드라이브에 올려 둔 파일을 의뢰인 PC에서 내려받아 한 화면에서 조회하는 쪽이 Synapstock입니다.

```mermaid
flowchart TB
    subgraph sources["자료를 수집하는 프로젝트"]
        K["krx-auto-crawling · 수급<br/>weekly_gainers · 등락률"]
        C["ceiling-tracker · 상한가<br/>new_stock_crawler · IPO"]
        D["dart-fss-extractor<br/>재무제표"]
        X["issue-tracker<br/>stock-split-extractor"]
    end
    K -->|SQLite| G[("Google Drive")]
    C -->|SQLite| G
    D -->|SQLite · Excel| G
    X -->|Excel| G
    subgraph pc["의뢰인 PC · Synapstock"]
        W["FastAPI 웹 서버"]
        L[("로컬 DB · 엑셀")]
        B["텔레그램 봇"]
        U["브라우저"]
        F[("보드 파일")]
        W <-->|갱신 · 조회| L
        W <-->|HTTP · WebSocket| U
        W <-->|보드 편집| F
        B -->|종목 검색| F
    end
    G <--> W
    M["Miro API"] <--> W
    T["Telegram API"] <--> B
    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef store fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    class W,B app
    class L,F,G store
```

| 수집 프로젝트 | 전달하는 파일 | Synapstock에서 읽는 곳 |
| --- | --- | --- |
| [krx-auto-crawling](https://github.com/MetbatGui/krx-auto-crawling/blob/main/src/infra/adapters/storage/drive_sync.py#L74-L101) | `market_data_{year}.db` | [일별 수급](src/evenezer/application/services/ranking_service.py) |
| [weekly_gainers](https://github.com/MetbatGui/weekly_gainers/blob/master/src/infra/storage/sqlite_repository.py#L186-L197) | `db/weekly/{year}.db`, `db/monthly/{year}.db` | [주간·월간 등락률](src/evenezer/infrastructure/persistence/weekly_change_db_sync.py) |
| [ceiling-tracker](https://github.com/MetbatGui/ceiling-tracker/blob/master/src/infrastructure/db_sync.py#L107-L118) | 상한가 폴더의 `db/{year}.db` | [상한가](src/evenezer/application/services/ceiling_analysis_service.py) |
| [new_stock_crawler](https://github.com/MetbatGui/new_stock_crawler/blob/master/src/interface/cli/drive_sync.py#L100-L112) | 신규 상장 폴더의 `db/{year}.db` | [신규 상장](src/evenezer/application/services/new_listing_service.py) |
| [dart-fss-extractor](https://github.com/MetbatGui/dart-fss-extractor/blob/master/src/core/services/config_sync.py#L16-L17) | `financial_statements.db`, `재무제표.xlsx` | [분기 실적과 보드 위젯](src/evenezer/infrastructure/container.py#L115-L133) |
| [issue-tracker](https://github.com/MetbatGui/issue-tracker/blob/master/src/application/bonus_services.py#L57-L122) | `무상증자.xlsx` | [무상증자 공시](src/evenezer/application/services/disclosure_analysis_service.py) |
| [stock-split-extractor](https://github.com/MetbatGui/stock-split-extractor/blob/master/src/application/service.py#L218-L220) | `액면분할(YYYY년).xlsx` | [액면분할 공시](src/evenezer/application/services/stock_split_sync_service.py) |

히트맵은 [krx-heatmap](https://github.com/MetbatGui/krx-heatmap/blob/master/src/presentation/visualizer.py)의 시각화 코드를 [이 저장소로 옮겨](src/evenezer/presentation/web/routes/heatmap/visualizer.py) 사용했습니다. 히트맵을 보려고 별도 프로그램을 실행할 필요는 없습니다.

### 수집한 자료를 의뢰인 PC로 보내는 방법

처음에는 엑셀 파일을 주고받다가 외주 막바지에 SQLite로 옮겼습니다. 의뢰인이 복잡한 구성을 원치 않으셨고, 혼자 쓰는 프로그램에 DB 서버까지 두는 건 저도 부담스러웠습니다. 보드 파일을 주고받던 구글 드라이브에 DB 파일도 통째로 올리기로 했습니다.

[웹 서버를 시작할 때](src/evenezer/presentation/web/server.py) 재무제표 파일이 바뀌었는지 확인하고 새 파일이 있으면 내려받습니다. [일별 수급 자료](src/evenezer/application/services/ranking_service.py)는 매일 갱신되니 지난 몇 년 치까지 매번 받지 않도록 연도별로 나눴습니다.

<details>
<summary>재무제표 DB 동기화</summary>

```mermaid
sequenceDiagram
    participant C as 서버 시작 작업
    participant S as YearlyDbSync
    participant L as 로컬 파일
    participant D as Google Drive
    C->>S: ensure_db(0)
    S->>L: 기존 DB와 마지막 확인 시각 검사
    alt 정상 DB가 있고 확인 후 20분 이내
        S-->>C: 로컬 경로 반환
    else 원격 확인 필요
        S->>D: 파일과 변경 정보 조회
        alt 기존 DB와 동일
            S-->>C: 로컬 경로 반환
        else 새 파일 필요
            S->>D: financial_statements.db 요청
            D-->>S: 다운로드 결과
            opt 파일을 받은 경우
                S->>L: 임시 파일 저장 후 무결성과 필수 테이블 검사
            end
            alt 검사 통과
                S->>L: 기존 DB 교체 후 변경 정보 기록
                S-->>C: 새 DB 경로 반환
            else 빈 응답 또는 검사 실패
                S-->>C: 기존 정상 경로 또는 None 반환
            end
        end
    end
```

재무제표는 연도 구분 없이 `financial_statements.db` 하나를 씁니다. 새 파일은 임시 경로에서 SQLite 무결성과 `companies`, `financials` 테이블 유무를 확인한 뒤 교체합니다. 검사에 실패하면 기존 파일을 그대로 둡니다.

[동기화 코드](src/evenezer/infrastructure/persistence/yearly_db_sync.py) · [테스트](tests/unit/infrastructure/persistence/test_yearly_db_sync.py) · [파일 규격](docs/db_ssot_consumer_sync.md)

</details>

### 보드 편집

수급이나 실적 자료는 받아서 보기만 하면 되지만 보드는 의뢰인이 직접 수정합니다. 종목을 여러 개 등록할 때마다 업로드를 기다리지 않도록 PC에 먼저 저장하고 드라이브에는 백그라운드에서 반영했습니다.

<details>
<summary>종목 추가와 파일 동기화</summary>

```mermaid
flowchart TB
    subgraph request["요청 처리"]
        R["FastAPI · board_routes"] --> C["BoardCommandService"]
        C -->|종목 추가| A["Board 도메인 모델"]
        C -->|보드 저장| F[("로컬 보드 파일")]
        C -->|StockAddedToBoard 발행| E["이벤트 버스"]
    end
    E -->|이벤트 기록| O[("파일 기반 Outbox")]
    subgraph background["백그라운드 작업"]
        W["OutboxWorker"] -->|핸들러 호출| S["BoardFileSyncService"]
        S <-->|처리한 이벤트 ID| H[("로컬 매니페스트")]
    end
    W -->|대기 목록 조회| O
    S <-->|보드 동기화| G["Google Drive"]
    classDef service fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef storage fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    class C,W,S service
    class O,F,H storage
```

[OutboxWorker](src/evenezer/application/events/worker.py)가 5초마다 처리할 이벤트를 읽어 옵니다. 예외가 나면 재시도하고 [이미 처리한 ID](src/evenezer/application/services/board_file_sync_service.py)는 건너뜁니다.

[보드 저장](src/evenezer/application/services/command_service.py)과 [이벤트 기록](src/evenezer/infrastructure/adapters/events/file_outbox.py) 사이에 프로그램이 종료되면 동기화 요청이 빠질 수 있습니다.

</details>

## 트러블슈팅

### 주간·월간 등락률 누락과 중복

의뢰인에게 등락률 자료가 안 보인다는 연락을 받은 적이 있습니다. 이 목록에서 고친 버그 중 두 가지는 날짜로 중복을 구분하다 생긴 문제였습니다.

**월간 자료 누락**

2026년 7월 31일은 31주차와 7월의 마지막 거래일이었습니다. 두 자료가 다 있어야 하는데 화면에는 31주차만 나왔습니다. 당시 드라이브에 있던 월간 자료 8개 중 6개가 이렇게 빠졌습니다.

[로컬과 드라이브의 목록을 합칠 때](src/evenezer/application/services/weekly_change_service.py) 날짜로 중복을 걸렀습니다. 주간 자료를 먼저 읽었으니 7월 31일은 이미 목록에 있던 셈입니다. 키를 `date`에서 `(date, is_monthly)`로 바꿨습니다.

[수정 내역](https://github.com/MetbatGui/synapstock/commit/b915d7e3840d61e929a3fa30f8dcad5d527d85cc) · [7월 31일 테스트](tests/unit/application/services/test_weekly_change_service.py#L294-L308)

**주간 자료 중복**

반대로 8월 26일에 받은 35주차 자료를 27일에 다시 받으면 같은 주가 두 번 나왔습니다. 파일명에 마지막 거래일이 들어가서 수요일에 받은 파일이 목요일에도 남아 있었습니다.

저장할 때는 연도와 주차가 같으면 이전 파일을 지우도록 했습니다. 월간 자료는 연도와 월로 구분합니다.

[수정 내역](https://github.com/MetbatGui/synapstock/commit/9c8e2e2498881320e64d40bbeeee1a77de7b16e7) · [35주차 테스트](tests/unit/infrastructure/adapters/local/test_weekly_change_repository.py#L47-L109)

<details>
<summary>엑셀로 받던 시기의 18·19주차 누락</summary>

당시에는 아래 조건으로 동기화할 주차를 골랐습니다.

```python
completed = [e for e in manifest.values() if e.get("status") == "COMPLETED"]
```

18주차와 19주차는 상태가 `FINAL`이라 엑셀을 읽기도 전에 빠졌습니다. [동기화할 때와 목록을 만들 때](https://github.com/MetbatGui/synapstock/commit/a64c032d6e3f63465c9492fa32adea643c1509ef) 모두 `FINAL`을 포함하도록 고쳤습니다.

</details>

### 히트맵 복구

한번은 히트맵 데이터가 날아가서 예전에 카카오톡으로 주고받은 파일을 찾아 복구했습니다.

## 단위 테스트

저장소 루트에서 uv로 실행합니다.

등락률 조회 및 저장

```bash
uv run --frozen pytest tests/unit/application/services/test_weekly_change_service.py tests/unit/infrastructure/adapters/local/test_weekly_change_repository.py
```

DB 동기화, 실적 계산 및 이벤트 처리

```bash
uv run --frozen pytest tests/unit/infrastructure/persistence tests/unit/application/services/test_financial_service.py
uv run --frozen pytest tests/unit/application/events tests/unit/infrastructure/adapters/events/test_file_outbox.py
```

다운로드 실패 시 기존 파일을 유지하는지 확인하는 테스트

```bash
uv run --frozen pytest tests/unit/infrastructure/persistence/test_yearly_db_sync.py -k download_failure_keeps_valid_local
```

[설치 및 개발 문서](docs/setup-and-development.md)와 소스 코드에 나오는 `evenezer`는 이 프로젝트의 Python 패키지 이름입니다.
