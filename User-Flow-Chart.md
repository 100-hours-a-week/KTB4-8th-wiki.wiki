# KeepGo 유저 플로우 차트

## 1. 문서 목적

KeepGo의 사용자 행동, 화면 이동, 시스템 처리와 예외 분기를 정리한다. 이 문서는 화면 목록을 나열하는 자료가 아니라 다음 단계의 컴포넌트 설계, 상태 설계와 API 계약을 확인하기 위한 기준이다.

## 2. 범위와 사용자

### 주요 사용자

- YouTube Shorts에서 맛집·카페·팝업·전시 정보를 저장하는 사용자
- 저장한 콘텐츠를 다시 찾고 실제 방문 코스로 만들고 싶은 사용자
- 지도와 일정 앱을 오가며 동선을 직접 짜는 과정을 줄이고 싶은 사용자

### 버전별 범위

| 버전 | 포함 기능 |
| --- | --- |
| V1 | Google 로그인, YouTube 권한 동의, 동기화·AI 분석, 장소 검증, AI 코스 추천과 저장, 개인 보관함, 지도 탐색 (챗봇·추천 모두 HTTP·JSON, 원본 영상은 링크 이동) |
| V2 | 코스 편집, 지난 이벤트 관리, 탐색·상세 기능 고도화, 챗봇 대화 SSE 전환, 원본 영상 썸네일 표시 |
| V3 | 공유 보관함, 알림, 장소 랭킹과 권한 관리, 코스 추천 SSE 전환 |

> 이 버전 구분은 백엔드 요구사항 문서의 `현재·MVP·후속` 표기와 함께 통일해야 한다.

AI Server는 모든 버전에서 완성된 JSON을 Backend에 반환한다. V2·V3의 SSE는 Backend→Frontend 구간에 적용하며 AI 토큰 스트리밍은 하지 않는다.

## 3. 전체 서비스 흐름

```mermaid
flowchart LR
    entry["KeepGo 진입"]
    auth["Google 로그인·YouTube 권한 동의"]
    sync["좋아요 동기화"]
    analysis["장소·이벤트 분석"]
    verification["장소 검증"]
    pool["분석된 장소·이벤트"]
    conditions["챗봇 추천 조건 입력"]
    recommendation["AI 코스 추천"]
    review["코스 후보 확인"]
    save["장소·코스 저장"]
    storage["보관함"]
    exploration["목록·필터·지도 탐색"]

    entry --> auth --> sync --> analysis --> verification --> pool
    pool --> conditions --> recommendation --> review --> save
    save --> storage --> exploration
    exploration -.->|"다시 추천 요청"| conditions
```

- 추천의 입력은 **분석된 장소·이벤트**이고, 보관함은 사용자가 추천 결과에서 저장한 결과물이다.
- 저장한 장소는 이후 추천에서 취향 반영(`history_place_ids`)에 사용된다.
- 로그인 단계에서 취소·미동의·인증 오류가 발생하면 안내 후 Google 로그인으로 다시 돌아온다. 상세 분기는 4장에서 다룬다.

```text
V3 확장:
코스 저장 → 공유·알림·랭킹 활용
```

### 성공 기준

사용자가 콘텐츠 동기화에서 멈추지 않고, 분석된 장소·이벤트로 추천받은 코스를 확인해 저장하면 V1 핵심 여정이 완료된다.

---

## 4. 로그인·YouTube 동기화·AI 분석

### 목적

Google 계정과 YouTube 접근 권한을 확인하고, 좋아요 영상에서 추출한 장소·이벤트를 검증 가능한 보관함 데이터로 전환한다.

### 시작·종료 조건

- 시작: 비로그인 사용자가 서비스에 진입하거나 로그인 사용자가 동기화를 요청한다.
- 종료: 신규 항목의 분석 결과가 보관함에 반영되거나, 신규 콘텐츠가 없음을 확인한다.

### 인증 상태 확인

V1 인증은 KeepGo JWT를 Authorization Bearer Header로 전달하는 방식을 기준으로 한다. Token 저장 위치와 Refresh 방식은 API 명세 이후 확정한다.

```mermaid
flowchart TD
    entry["서비스 진입"]
    restoreToken["Access Token 복구"]
    hasToken{"사용 가능한 Token 있음?"}
    requestGoogle["Google OAuth 요청"]
    authResult{"OAuth 성공?"}
    receiveToken["KeepGo JWT 수신"]
    fetchUser["Authorization Header로 사용자 조회"]
    userResult{"사용자 조회 성공?"}
    showService["서비스 화면"]
    authExpired["인증 만료 안내"]
    retryLogin["로그인 다시 시도"]

    entry --> restoreToken --> hasToken
    hasToken -->|"아니오"| requestGoogle
    requestGoogle --> authResult
    authResult -->|"성공"| receiveToken --> fetchUser
    hasToken -->|"예"| fetchUser
    fetchUser --> userResult
    userResult -->|"성공"| showService
    userResult -->|"401"| authExpired --> retryLogin --> requestGoogle
```

### Google 계정 연결 규칙

- V1은 한 KeepGo 회원당 하나의 Google 계정만 연결한다.
- 프론트엔드는 복수 계정 목록과 활성 동기화 계정 선택 화면을 제공하지 않는다.
- 재동의가 필요한 경우 현재 연결 계정을 다시 인증한다.
- 다른 Google 계정으로 교체하는 정책과 endpoint는 백엔드 명세 후 반영한다.

### 로그인 이후 초기 데이터

```mermaid
flowchart TD
    authenticated["인증 완료"]
    loadInitial["TanStack Query로 초기 데이터 요청"]
    loadResult{"초기 데이터 조회 성공?"}
    showInitial["사용자·OAuth 연결·동기화 상태 표시"]
    showLoading["Skeleton 표시"]
    unauthorized["401: 재로그인 안내"]
    loadFailure["조회 실패와 다시 시도"]

    authenticated --> showLoading --> loadInitial --> loadResult
    loadResult -->|"성공"| showInitial
    loadResult -->|"401"| unauthorized
    loadResult -->|"기타 오류"| loadFailure
    loadFailure -->|"재시도"| loadInitial
```

V1에서는 초기 데이터를 별도 팝업으로 표시하지 않는다. 동기화 상태와 확인 대기 수는 페이지 내부 상태 카드·배지 또는 동기화 완료 화면으로 제공한다.

**조회 구성은 혼합 방식으로 확정한다.** 첫 진입에 필요한 값은 통합 API 한 번으로 받고, 자주 바뀌는 동기화 상태만 별도 API로 갱신한다.

| 구분 | 포함 값 | 조회 방식 |
| --- | --- | --- |
| 초기 데이터 | 사용자 정보, OAuth 연결 상태, 동기화 상태 초기값, 확인 대기 수 | 첫 진입 1회 조회, 로그인 상태에서는 자동 재조회하지 않음 |
| 동기화 상태 | 진행 단계, 진행률, 마지막 정상 완료 일시 | 진행 중일 때만 주기적으로 재조회하고 완료되면 중단 |

API 명세 초안에는 초기 데이터를 한 번에 주는 endpoint가 없고 사용자 정보·분석 통계·연결 계정이 나뉘어 있다. **여러 요청을 합치는 일은 프론트엔드 훅이 담당하고 화면에는 단일 형태로 노출**한다. 이후 통합 endpoint가 생기면 훅 내부만 바꾼다.

- 동기화가 완료되면 보관함·분석 결과 조회를 무효화해 최신 데이터를 다시 받는다.
- 두 응답의 동기화 필드 이름과 상태값을 동일하게 맞춘다.
- 초기 데이터 응답에 로그인 직후 생성된 동기화 작업 ID를 포함한다.
- 화면은 API 구성이 아니라 전용 훅을 통해 값을 사용해, 이후 API 구성이 바뀌어도 화면을 수정하지 않는다.

### 동기화·분석 전체 흐름

```mermaid
flowchart TD
    authEntry(["로그인 화면 진입"])
    requestGoogle["Google OAuth 요청"]
    consentResult{"로그인과 YouTube 권한 동의 성공?"}
    authError["취소·미동의·인증 오류 안내"]
    createSession["JWT 발급과 사용자 정보 조회"]
    canSync{"YouTube 연동 유효?"}
    reconnect["권한 재동의 안내"]
    syncRunning{"동기화 진행 중?"}
    showExistingJob["기존 작업 진행 상태 표시"]
    startSync["좋아요 영상 동기화 요청"]
    syncResult{"동기화 성공?"}
    syncFailure["실패 원인과 다시 시도 표시"]
    hasNewContent{"신규 콘텐츠 있음?"}
    startAnalysis["항목별 AI 분석 시작"]
    noNewContent["신규 콘텐츠 없음과 동기화 시각 표시"]
    analysisResult{"분석 결과 상태"}
    analysisSuccess["장소·이벤트 후보 표시"]
    analysisPartial["성공 항목과 실패 항목 분리 표시"]
    analysisFailure["분석 실패와 다시 시도 표시"]
    placeMatched{"장소 매칭 신뢰 가능?"}
    confirmResult["결과 확인 후 보관함 반영"]
    editCandidate["후보 수정 또는 직접 검색"]
    storageReady(["보관함 데이터 준비"])

    authEntry --> requestGoogle --> consentResult
    consentResult -->|"아니오"| authError
    authError -->|"다시 시도"| requestGoogle
    consentResult -->|"예"| createSession --> canSync
    canSync -->|"아니오"| reconnect
    reconnect -->|"재동의"| requestGoogle
    canSync -->|"예"| syncRunning
    syncRunning -->|"예"| showExistingJob
    showExistingJob --> analysisResult
    syncRunning -->|"아니오"| startSync --> syncResult
    syncResult -->|"아니오"| syncFailure
    syncFailure -->|"다시 시도"| startSync
    syncResult -->|"예"| hasNewContent
    hasNewContent -->|"예"| startAnalysis --> analysisResult
    hasNewContent -->|"아니오"| noNewContent
    analysisResult -->|"전체 성공"| analysisSuccess
    analysisResult -->|"부분 성공"| analysisPartial
    analysisResult -->|"전체 실패"| analysisFailure
    analysisFailure -->|"다시 분석"| startAnalysis
    analysisSuccess --> placeMatched
    analysisPartial --> placeMatched
    placeMatched -->|"예"| confirmResult
    placeMatched -->|"아니오"| editCandidate
    editCandidate --> placeMatched
    confirmResult --> storageReady
    noNewContent --> storageReady
```

### 프론트엔드가 유지할 상태

- OAuth 진행 여부와 인증 오류 유형
- Access Token 보유 여부와 만료 상태
- YouTube 연동 여부와 재동의 필요 상태
- 동기화 작업 ID, 진행률, 마지막 성공 시각
- 항목별 `대기·분석 중·성공·실패·확인 필요` 상태
- 사용자 수정 전 AI 후보와 장소 검증 결과

### API·팀 협의 지점

| 시점 | 필요한 계약 |
| --- | --- |
| 로그인 | OAuth 콜백, Access Token 전달·저장 방식, 권한 미동의·만료 오류 |
| 동기화 시작 | 중복 실행 방지, 작업 ID, 마지막 동기화 기준 |
| 작업 조회 | 진행률, 부분 성공, 완료와 실패 상태 |
| 분석 결과 | 원본 콘텐츠 ID, 장소 후보, 신뢰도와 누락 필드 |
| 보관함 반영 | 자동 저장 또는 사용자 확인 후 저장 정책 |

---

## 5. 개인 보관함 탐색·상세·삭제

### 목적

저장한 장소·이벤트·지난 이벤트·코스를 탭과 지역 필터로 다시 찾고 상세 정보와 원본 콘텐츠를 확인한다.

```mermaid
flowchart TD
    storageEntry(["보관함 진입"])
    selectDefault["장소 탭과 기본 필터 선택"]
    fetchList["보관함 목록 조회"]
    listState{"조회 상태"}
    loadingList["스켈레톤 표시"]
    requestFailed["오류 안내와 다시 시도"]
    emptyStorage["저장한 항목 없음"]
    showList["카드 목록 표시"]
    changeTabFilter["탭 또는 지역 필터 변경"]
    hasFilteredItems{"조건에 맞는 항목 있음?"}
    emptyFilter["선택 조건 결과 없음"]
    resetFilter["필터 초기화"]
    selectCard["카드 선택"]
    showDetail["장소·이벤트·코스 상세"]
    detailAction{"사용자 행동"}
    openOriginal["원본 영상(YouTube) 또는 외부 지도 열기"]
    addShared["공유 보관함에 추가 (V3)"]
    requestDelete["보관함에서 삭제 선택"]
    confirmDelete{"삭제 확인?"}
    deleteRelation["사용자의 저장 관계 삭제"]
    deleteResult{"삭제 성공?"}
    keepDetail["상세 유지와 다시 시도"]
    restoreList["기존 탭·필터·스크롤 복원"]

    storageEntry --> selectDefault --> fetchList --> listState
    listState -->|"로딩"| loadingList
    loadingList --> listState
    listState -->|"실패"| requestFailed
    requestFailed -->|"다시 시도"| fetchList
    listState -->|"빈 보관함"| emptyStorage
    listState -->|"성공"| showList
    showList --> changeTabFilter --> hasFilteredItems
    hasFilteredItems -->|"아니오"| emptyFilter --> resetFilter --> fetchList
    hasFilteredItems -->|"예"| showList
    showList --> selectCard --> showDetail --> detailAction
    detailAction -->|"원본 확인"| openOriginal
    detailAction -->|"공유에 추가"| addShared
    detailAction -->|"삭제"| requestDelete --> confirmDelete
    confirmDelete -->|"아니오"| showDetail
    confirmDelete -->|"예"| deleteRelation --> deleteResult
    deleteResult -->|"실패"| keepDetail
    keepDetail -->|"다시 시도"| deleteRelation
    deleteResult -->|"성공"| restoreList --> fetchList
```

### 주요 규칙

- 지역 필터는 검증된 장소 주소의 시·도 기준으로 적용한다.
- 개인 보관함 상세의 `공유 보관함에 추가`는 V3 확장 기능이므로 V1 화면에서는 노출하지 않는다.

### 원본 영상 표시 방식

원본 영상의 재생은 어느 버전에서도 KeepGo가 직접 하지 않고 YouTube에 맡긴다. 화면에 썸네일 단계를 두는지가 버전 차이다.

| 버전 | 방식 | 동작 |
| --- | --- | --- |
| V1 | 링크 이동 | `원본 영상 보기` 버튼 → 새 탭 또는 YouTube 앱으로 이동 |
| V2 | 썸네일 후 이동 | 버튼을 누르면 팝업·토글로 썸네일을 먼저 표시하고, 썸네일을 탭하면 YouTube로 이동 |

```text
[V1]                              [V2]
 성수 A카페                        성수 A카페
 서울 성동구 성수동2가              서울 성동구 성수동2가
 ┌──────────────────────┐         ┌──────────────────────┐
 │ ▶ 원본 영상 보기   ↗ │         │ ▶ 원본 영상 보기   ▾ │
 └──────────────────────┘         └──────────────────────┘
   → YouTube로 이동                ┌──────────────────────┐
                                  │  [썸네일]      ▶     │
                                  └──────────────────────┘
                                    → 탭하면 YouTube로 이동
```

- V2 썸네일은 영상 ID로 구성할 수 있으므로 백엔드에 별도 필드를 요구하지 않는다. 영상 링크만 있으면 된다.
- 원본이 삭제·비공개로 바뀌어도 저장된 장소·이벤트는 유지된다(BR-SOURCE-002). 이 경우 버튼을 비활성화하고 "원본 영상을 더 이상 볼 수 없어요"를 표시한다.
- 앱 내 임베드 재생은 두 버전 모두 범위에 포함하지 않는다.
- 필터 결과가 0건인 상태와 보관함 자체가 빈 상태를 구분한다.
- 이벤트는 `시작 예정·진행 중·종료·일정 미정` 상태를 표시한다.
- 종료 이벤트 삭제는 이벤트 자체가 아니라 사용자의 저장 관계를 삭제한다.
- 상세에서 목록으로 돌아오면 탭, 필터와 스크롤 위치를 복원한다.

---

## 6. 지도 탐색

### 목적

현재 위치나 보관함에서 전달된 장소를 중심으로 저장한 장소·이벤트를 지도에서 탐색한다.

```mermaid
flowchart TD
    mapEntry(["지도 진입"])
    entrySource{"진입 경로"}
    requestLocation["위치 권한 요청"]
    locationAllowed{"위치 사용 가능?"}
    useCurrentLocation["현재 위치 중심 지도"]
    useFallback["기본 지역 또는 직접 선택"]
    useTransferredPlace["전달받은 장소 중심 지도"]
    loadMapSdk["지도 SDK 로딩"]
    sdkReady{"SDK 로딩 성공?"}
    mapFallback["목록 유지와 지도 다시 불러오기"]
    queryBounds["현재 뷰포트 항목 조회"]
    queryResult{"조회 결과"}
    noMapItems["현재 영역에 저장 장소 없음"]
    partialMap["정상 마커와 누락 수 표시"]
    showMarkers["마커와 클러스터 표시"]
    mapAction{"지도 행동"}
    moveMap["이동·확대·축소"]
    cancelPrevious["이전 영역 요청 취소"]
    selectCluster["클러스터 선택"]
    fitCluster["포함 항목이 보이도록 확대"]
    selectMarker["개별 마커 선택"]
    summaryCard["장소·이벤트 요약 카드"]
    openDetail["상세 화면 이동"]
    returnMap["이전 뷰포트·선택 복원"]

    mapEntry --> entrySource
    entrySource -->|"지도 탭"| requestLocation --> locationAllowed
    locationAllowed -->|"예"| useCurrentLocation
    locationAllowed -->|"아니오"| useFallback
    entrySource -->|"보관함·챗봇"| useTransferredPlace
    useCurrentLocation --> loadMapSdk
    useFallback --> loadMapSdk
    useTransferredPlace --> loadMapSdk
    loadMapSdk --> sdkReady
    sdkReady -->|"아니오"| mapFallback
    mapFallback -->|"다시 시도"| loadMapSdk
    sdkReady -->|"예"| queryBounds --> queryResult
    queryResult -->|"0건"| noMapItems
    queryResult -->|"부분 성공"| partialMap
    queryResult -->|"성공"| showMarkers
    partialMap --> showMarkers
    showMarkers --> mapAction
    mapAction -->|"지도 이동"| moveMap --> cancelPrevious --> queryBounds
    mapAction -->|"클러스터 선택"| selectCluster --> fitCluster --> showMarkers
    mapAction -->|"마커 선택"| selectMarker --> summaryCard --> openDetail
    openDetail -->|"뒤로가기"| returnMap --> showMarkers
```

### 주요 규칙

- 유효한 좌표와 활성 저장 관계가 있는 장소·이벤트만 마커로 표시한다.
- 지도 조작 중 연속 요청하지 않고 `idle` 이후 마지막 bounds로 조회한다.
- 이전 뷰포트의 늦은 응답은 현재 지도에 반영하지 않는다.
- 재조회 실패 시 마지막 성공 마커를 유지하고 다시 시도를 제공한다.
- 클러스터 선택 시 포함 좌표로 `fitBounds`를 실행한다. 최대 확대에서도 겹치면 클러스터 또는 목록을 유지한다.

---

## 7. AI 챗봇 대화·코스 추천·코스 저장

### 목적

사용자의 조건과 **좋아요 영상에서 분석된 장소·이벤트**를 바탕으로 최대 3개의 코스를 추천하고, 사용자가 결과를 확인해 장소·코스 보관함에 저장한다.

> 보관함은 추천의 입력이 아니라 **추천 결과를 사용자가 저장한 결과물**이다. 추천 후보 풀은 좋아요 동기화·분석으로 만들어진 장소·이벤트다. 백엔드 요구사항(BR-RECOMMEND-002)과 AI 문서는 후보를 "저장한 장소"에서 뽑는다고 적고 있어 용어가 어긋나므로, 13장 미확정 정책 1번으로 확정해야 한다. 저장한 장소는 이후 추천에서 취향 벡터(`history_place_ids`)로 사용된다.

### 버전별 통신 방식

| 버전 | 챗봇 대화 | 코스 추천 | 프론트엔드 처리 |
| --- | --- | --- | --- |
| V1 | 일반 HTTP·JSON | 작업 생성·상태 및 결과 조회(HTTP·JSON) | 채팅은 완성 응답, 추천은 폴링 후 결과 표시 |
| V2 | Backend→Frontend SSE | V1 방식 유지 | 채팅 요청의 접수·처리·완료 상태 추가 |
| V3 | Backend→Frontend SSE | Backend→Frontend SSE | 채팅·추천 스트림을 각각 관리 |

AI Server는 `/extract`와 `/recommend-courses`의 완성된 JSON을 Backend에 반환한다. SSE는 Backend가 요청 상태와 최종 결과를 Frontend에 전달하는 방식이며, 봇 메시지를 토큰 단위로 생성하는 스트리밍은 아니다.

V1의 두 경로는 형태가 다르다. API 명세 초안 기준으로 정리하면 다음과 같다.

| 경로 | V1 형태 | 화면 처리 |
| --- | --- | --- |
| 챗봇 대화 | 요청 한 번에 사용자 메시지와 봇 메시지를 함께 응답 | 요청 중 대기 표시 → 응답 후 대화 목록 갱신 |
| 코스 추천 | 요청 시 작업 식별자·상태·만료 시각을 받고, 결과는 별도 조회 | 작업 식별자 보관 → 완료까지 상태 주기 조회 → 결과 표시 |
| 추천 중단 | 중단 요청 후 `CANCELLING` 상태 | 조건 유지, 결과 조회 중단 |

- 결과가 준비되지 않은 조회는 미완료 응답과 함께 **재시도 간격**을 내려준다. 주기는 이 값을 따른다.
- 추천 결과에는 **만료 시각**이 있어, 만료 후 다시 열었을 때의 화면이 필요하다.
- 아래 플로우는 세 방식(V1 폴링, V2·V3 스트리밍)에서 동일하게 적용된다. 통신 방식은 `요청 성공?`과 `처리 상태 표시` 단계의 내부 구현만 바꾼다.

```text
요청 전송
→ 요청 성공?
→ 처리 상태 표시   ← V1: 로딩·폴링 상태 / SSE: Backend 상태 이벤트
→ 결과 수신        ← V1: 완성된 JSON / SSE: 완료 이벤트
→ 후보 수 확인
→ 후보 선택
→ 저장
```

- V1에서도 요청 중단, 타임아웃 안내, 수동 재시도는 동일하게 제공한다.
- SSE 전환 후에는 연결 실패와 스트림 도중 오류를 구분하고, 완료 이벤트 이전의 부분 결과를 확정 결과로 저장하지 않는다.
- 이벤트 이름과 payload는 전환 전 API 명세에서 확정한다.

```mermaid
flowchart TD
    recommendEntry(["코스 추천 진입"])
    enterPrompt["빠른 시작 또는 메시지 입력"]
    chatStream["봇 응답 대기 표시 (V2부터 접수·처리 상태 표시)"]
    extractIntent["의도와 추천 조건 추출"]
    showConditionCard["지역·날짜·시간·카테고리 확인"]
    conditionsValid{"필수 조건 충족?"}
    askCondition["누락 조건 추가 질문"]
    submitRecommend["추천 요청 전송"]
    streamConnected{"요청 접수 성공? (V3: 스트림 연결 성공?)"}
    requestFailure["요청·연결 오류와 수동 재시도"]
    showProgress["진행 표시 (V1: 상태 주기 조회 / V3: 진행 이벤트)"]
    userCancels{"사용자가 중단?"}
    abortRequest["요청 중단과 조건 유지"]
    responseCompleted{"완료 응답 수신? (V3: 완료 이벤트)"}
    incompleteResponse["비정상 종료와 다시 시도"]
    candidateCount{"유효한 후보 수"}
    noCandidate["추천 가능한 코스 없음"]
    oneCandidate["가능한 코스 1개와 사유 표시"]
    multipleCandidates["코스 후보 2~3개 표시"]
    chooseCandidate["코스 후보 선택"]
    courseDetail["경로·장소·시간 상세 확인"]
    editChoice{"코스 수정? (V2)"}
    editCourse["순서 변경·장소 추가·삭제"]
    recalculate["경로와 시간 재계산"]
    recalculationResult{"재계산 성공?"}
    keepDraft["편집 초안 유지와 이전 시간 표시"]
    saveRequest["코스 저장 요청"]
    saveResult{"저장 성공?"}
    saveFailure["초안 유지와 다시 시도"]
    courseStorage(["코스 보관함"])

    recommendEntry --> enterPrompt --> chatStream --> extractIntent --> showConditionCard --> conditionsValid
    conditionsValid -->|"아니오"| askCondition --> enterPrompt
    conditionsValid -->|"예"| submitRecommend --> streamConnected
    streamConnected -->|"아니오"| requestFailure
    requestFailure -->|"다시 시도"| submitRecommend
    streamConnected -->|"예"| showProgress --> userCancels
    userCancels -->|"예"| abortRequest --> showConditionCard
    userCancels -->|"아니오"| responseCompleted
    responseCompleted -->|"아니오"| incompleteResponse
    incompleteResponse -->|"다시 시도"| submitRecommend
    responseCompleted -->|"예"| candidateCount
    candidateCount -->|"0개"| noCandidate
    noCandidate -->|"조건 수정"| showConditionCard
    candidateCount -->|"1개"| oneCandidate --> chooseCandidate
    candidateCount -->|"2~3개"| multipleCandidates --> chooseCandidate
    chooseCandidate --> courseDetail --> editChoice
    editChoice -->|"예"| editCourse --> recalculate --> recalculationResult
    recalculationResult -->|"실패"| keepDraft
    keepDraft -->|"다시 계산"| recalculate
    recalculationResult -->|"성공"| saveRequest
    editChoice -->|"아니오"| saveRequest
    saveRequest --> saveResult
    saveResult -->|"실패"| saveFailure
    saveFailure -->|"다시 시도"| saveRequest
    saveResult -->|"성공"| courseStorage
```

### 추천 결과가 비었을 때

후보가 0개인 상황은 원인이 여러 가지이고 사용자가 할 수 있는 행동도 각각 다르다. 하나의 빈 화면으로 묶지 않고 원인별로 나눠 안내한다. 프론트엔드가 원인을 추측할 수 없으므로 **추천 응답에 사유 코드를 포함**해 줄 것을 백엔드와 합의한다.

| 원인 | 판단 근거 | 화면 문구와 행동 |
| --- | --- | --- |
| 좋아요한 영상이 없음 | 동기화 결과 0건 | "유튜브에서 가고 싶은 곳 영상에 좋아요를 눌러보세요" · 유튜브 열기 / 다시 동기화 |
| 좋아요는 있으나 장소 영상이 없음 | 분석 결과 0건 | "좋아요한 영상에서 장소를 찾지 못했어요" · 맛집·카페·팝업 영상 예시 안내 / 다시 동기화 |
| 아직 분석 중 | 동기화·분석 진행 중 | "영상을 분석하고 있어요 (n/N)" · 완료 시 알림 |
| 조건에 맞는 장소가 없음 | 후보 0개 | "OO에 조건에 맞는 곳이 없어요" · **제안 섹션** / 조건 바꾸기 |
| 조건이 좁아 코스를 못 만듦 | 후보 0~1개 | "3시간 안에 묶을 코스를 만들지 못했어요" · 시간 늘리기 / 카테고리 넓히기 |
| 검증 실패로 후보에서 빠짐 | 부분 실패 | "확인이 필요한 장소 N개가 추천에서 빠졌어요" · 확인하러 가기 |

**제안 섹션("여긴 어때요?")의 데이터 출처**

- V1: 분석된 내 장소 안에서 조건을 한 단계 완화한 결과를 제안한다. 예를 들어 지역을 인접 지역까지 넓히거나, 외출 가능 시간을 한 단계 올렸을 때 가능한 코스를 보여준다. 외부 데이터가 필요 없고 "내 관심사 안에서 추천한다"는 원칙도 유지된다.
- V3 검토: 외부 인기 장소·랭킹으로 보완하는 방식. 출처 표시, 장소 검증, 저장 시 장소 생성이 함께 필요하므로 랭킹 기능과 같은 시점에 검토한다.
- 좋아요가 없거나 장소 영상이 없는 경우는 제안할 재료 자체가 없으므로 동기화를 유도하는 화면으로 처리한다.

후보가 1개일 때도 "왜 1개인지" 사유를 함께 표시해 사용자가 조건을 조정할 수 있게 한다.

### SSE 상태 전이 (V2 챗봇 · V3 추천)

> 아래 상태 전이는 SSE로 전환한 경로에 적용한다. V2에서 챗봇 대화, V3에서 코스 추천이 이 전이를 따르며, V1은 `idle → pending → success/error/cancelled`만 사용한다. AI Server는 완성된 JSON을 반환하므로 채팅 토큰 증분은 없다. 이벤트 이름과 종료 조건은 전환 전 API 명세에서 확정한다.

```mermaid
flowchart TD
    streamStart(("시작"))
    idle["idle"]
    connecting["connecting"]
    streaming["streaming"]
    receiveEvent["상태 또는 결과 이벤트 수신"]
    failed["failed"]
    cancelled["cancelled"]
    completed["completed"]
    streamFinish(("종료"))

    streamStart --> idle
    idle -->|"요청 시작"| connecting
    connecting -->|"연결 성공"| streaming
    connecting -->|"연결 실패"| failed

    streaming --> receiveEvent
    receiveEvent -->|"다음 이벤트 대기"| streaming

    streaming -->|"error 또는 비정상 종료"| failed
    streaming -->|"사용자 중단"| cancelled
    streaming -->|"completed 수신"| completed

    failed -->|"수동 재시도"| connecting
    cancelled -->|"조건 유지"| idle
    completed --> streamFinish

    failed ~~~ cancelled
    cancelled ~~~ completed
```

### 프론트엔드가 유지할 상태

- 확정 전 추천 조건과 검증 오류
- 챗봇 요청 상태와 완료된 봇 메시지 (V2부터 스트림 연결·처리 상태 포함)
- 추천 작업 식별자와 진행 상태, 결과 만료 시각 (V3부터 스트림 연결 상태 포함)
- 누적 처리 상태와 V3 후보 코스
- 선택한 후보와 저장 전 편집 초안 (V2)
- 경로 재계산 버전과 마지막 성공 결과 (V2)

### API·팀 협의 지점

- V1 챗봇·추천 API의 endpoint, Method와 응답 DTO
- V2·V3 SSE 전환 시점과 스트림별 endpoint, `Content-Type`
- 스트림별 이벤트 이름, payload와 종료 조건
- HTTP 오류와 스트림 중 오류 구분
- heartbeat와 timeout
- 사용자 중단 시 브라우저·Spring·AI 작업의 취소 범위
- 재시도 시 중복 요청을 막을 request ID 또는 멱등성 기준
- 후보가 0개 또는 1개일 때의 응답 사유
- 추천에 외부 인기 장소를 보완재로 사용할 수 있는지 여부
- 코스 순서·장소 추가·제외 payload와 저장 충돌 정책

---

## 8. V3 확장 — 공유 보관함과 권한

> 공유 보관함은 V1 핵심 구현 범위에 포함하지 않는다. 현재 플로우는 향후 컴포넌트·API 설계를 위한 확장 흐름이며 V1 구현을 선행하지 않는다.

### 목적

개인 보관함의 항목을 별도 공유 공간에 연결하고 소유자와 참여자의 권한을 구분한다.

```mermaid
flowchart TD
    sharedEntry(["공유 보관함 진입"])
    sharedAction{"사용자 행동"}
    createShared["공유 보관함 이름 입력"]
    createResult{"생성 성공?"}
    addItems["개인 보관함 항목 연결"]
    inviteMember["멤버 초대"]
    inviteValid{"초대 유효?"}
    inviteError["만료·중복·권한 오류 안내"]
    joinShared["공유 보관함 참여"]
    openShared["공유 보관함 상세"]
    checkRole{"현재 역할"}
    ownerMenu["이름 수정·멤버 관리·삭제"]
    participantMenu["항목 조회·추가·나가기"]
    confirmDestructive{"삭제 또는 나가기 확인?"}
    updateShared["권한에 맞는 변경 요청"]
    updateResult{"변경 성공?"}
    updateFailure["기존 화면 유지와 다시 시도"]
    sharedList(["공유 보관함 목록"])

    sharedEntry --> sharedAction
    sharedAction -->|"새로 만들기"| createShared --> createResult
    createResult -->|"실패"| createShared
    createResult -->|"성공"| addItems --> inviteMember --> inviteValid
    inviteValid -->|"아니오"| inviteError
    inviteValid -->|"예"| joinShared --> openShared
    sharedAction -->|"기존 항목 선택"| openShared
    openShared --> checkRole
    checkRole -->|"소유자"| ownerMenu
    checkRole -->|"참여자"| participantMenu
    ownerMenu --> confirmDestructive
    participantMenu --> confirmDestructive
    confirmDestructive -->|"아니오"| openShared
    confirmDestructive -->|"예"| updateShared --> updateResult
    updateResult -->|"실패"| updateFailure
    updateFailure -->|"다시 시도"| updateShared
    updateResult -->|"성공"| sharedList
```

### 권한 규칙

| 기능 | 소유자 | 참여자 |
| --- | --- | --- |
| 공유 보관함 조회 | 가능 | 가능 |
| 개인 항목 연결 | 가능 | 기획 정책에 따라 확정 |
| 이름 수정 | 가능 | 불가 |
| 멤버·권한 관리 | 가능 | 불가 |
| 공유 보관함 삭제 | 가능 | 불가 |
| 공유 보관함 나가기 | 해당 없음 | 가능 |

프론트엔드의 메뉴 노출과 관계없이 서버가 최종 권한을 검증해야 한다. 403 응답을 받으면 최신 권한을 다시 조회하고 사용할 수 없는 동작을 안내한다.

---

## 9. V3 확장 — 알림과 랭킹

> V1에서는 알림 목록·읽음 상태와 장소 랭킹을 구현하지 않는다. V3에서 알림 생성·확인 정책과 랭킹의 집계 기준·갱신 주기·동률 처리를 합의한 뒤 구현한다. 백엔드 요구사항 문서에서 알림·랭킹이 `현재`로 표기돼 있으므로 문서 간 범위를 함께 맞춰야 한다.

### 9.1 알림 흐름

```mermaid
flowchart TD
    eventOccurs["이벤트 임박·분석 완료·추천 완료"]
    createNotification["알림 생성"]
    openNotificationList["사용자가 알림 목록 확인"]
    selectNotification["알림 선택"]
    targetAvailable{"연결된 대상 유효?"}
    openTarget["이벤트·분석·코스 상세 이동"]
    unavailableTarget["삭제되었거나 접근 불가 안내"]

    eventOccurs -.-> createNotification
    createNotification --> openNotificationList --> selectNotification --> targetAvailable
    targetAvailable -->|"예"| openTarget
    targetAvailable -->|"아니오"| unavailableTarget
```

### 9.2 장소 랭킹 흐름

```mermaid
flowchart TD
    rankingEntry(["랭킹 진입"])
    selectRankingCondition["지역·카테고리·기간 선택"]
    fetchRanking["랭킹 목록 조회"]
    rankingState{"조회 결과"}
    rankingError["오류 안내와 다시 시도"]
    rankingEmpty["조건에 맞는 랭킹 없음"]
    showRanking["순위·근거·변동 표시"]
    loadMore{"다음 목록 필요?"}
    fetchNext["다음 페이지 조회"]
    selectRankedPlace["장소 선택"]
    placeAvailable{"장소 접근 가능?"}
    showRankedDetail["장소 상세와 보관함 저장"]
    unavailablePlace["장소 정보 없음 안내"]

    rankingEntry --> selectRankingCondition --> fetchRanking --> rankingState
    rankingState -->|"실패"| rankingError
    rankingError -->|"다시 시도"| fetchRanking
    rankingState -->|"0건"| rankingEmpty
    rankingState -->|"성공"| showRanking --> loadMore
    loadMore -->|"예"| fetchNext --> showRanking
    loadMore -->|"아니오"| selectRankedPlace --> placeAvailable
    placeAvailable -->|"예"| showRankedDetail
    placeAvailable -->|"아니오"| unavailablePlace
```

랭킹은 사용자가 무엇을 선택할지 모를 때 탐색 기준을 제공한다. 순위만 표시하지 않고 집계 기간, 지역·카테고리와 산정 근거를 함께 표시해야 한다. 좋아요 분석 결과 기반 추천 원칙을 대체하지 않으며, 분석된 장소가 부족할 때 참고하거나 새 장소를 발견하는 흐름으로 사용한다. 7장의 제안 섹션을 외부 인기 장소로 보완하는 방식도 이 기능과 함께 검토한다.

---

## 10. 화면과 데이터 도출

| 플로우 | 필요한 화면·컴포넌트 | 주요 데이터 |
| --- | --- | --- |
| 로그인·동기화 | 로그인, 권한 안내, 진행 상태, 항목별 분석 결과 | 인증 상태, Google scope, 동기화 작업 ID, 분석 상태, 원본 콘텐츠 |
| 보관함 | 탭, 지역 드롭다운, 카드, 빈 상태, 상세, 삭제 확인 | 장소, 이벤트, 코스, 저장 관계, 필터 |
| 지도 | 지도, 마커, 클러스터, 요약 카드, 오류 패널 | 좌표, bounds, zoom, 선택 ID, 누락 수 |
| 코스 추천 | 채팅 입력, 조건 카드, 진행 메시지, 후보 목록, 코스 상세 | 조건, request ID, 추천 응답(V2·V3에서 SSE 이벤트), 후보와 경로 |
| 코스 편집 (V2) | 정렬 목록, 장소 검색·추가, 삭제, 재계산 상태 | 편집 초안, sequence, 거리와 예상 시간 |
| 공유 (V3) | 공유 목록·상세, 초대, 멤버·권한 관리 메뉴 | sharedStorage ID, role, member, 연결 항목 |
| 알림·랭킹 (V3) | 알림 목록, 랭킹 필터·목록, 장소 상세 | 알림 유형·대상, 순위, 점수 근거, 기간 |

> `세션`이라는 단어는 현재 Authorization Header 기반 JWT 인증을 쓰기 때문에 사용하지 않는다. 다만 백엔드가 JWT 인증을 "로그인 세션"이라는 논리적 용어로 사용할 수 있으므로 API 명세 용어가 나온 뒤 최종 통일한다.

## 11. 공통 예외·복구 원칙

| 상황 | 사용자에게 보여줄 상태 | 복구 방식 |
| --- | --- | --- |
| KeepGo Access Token 만료 | 로그인 만료 안내 | Token 갱신 또는 재로그인, 가능한 경우 원래 경로 복귀 |
| Google OAuth 재동의 필요 | YouTube 권한 재연결 안내 | Google OAuth 재진행 |
| YouTube 권한 미동의 | 필요한 권한 설명 | 권한 동의 다시 시도 |
| 동기화 중복 요청 | 기존 진행 작업 표시 | 새 작업을 만들지 않음 |
| 권한 부족 | 수행할 수 없는 이유 | 최신 권한 재조회 후 UI 갱신 |
| 빈 결과 | 저장 항목 없음과 필터 결과 없음을 구분 | 동기화, 필터 초기화 또는 조건 수정 |
| 네트워크 실패 | 마지막 성공 데이터를 가능한 범위에서 유지 | 수동 재시도 |
| 오래된 응답 | 사용자에게 노출하지 않음 | 요청 취소 또는 request ID 비교 |
| 부분 성공 | 성공 결과와 누락 수·사유 표시 | 실패 항목만 다시 시도 |
| 요청 실패·스트림 연결 실패 | 조건 유지와 오류 안내 | 자동 재요청 없이 수동 재시도 |
| 응답 지연·타임아웃 | 진행 중임을 알리고 중단 수단 제공 | 중단 후 조건을 유지한 재요청 |
| 추천 결과 미완료 | 진행 중 상태 유지 | 응답이 알려준 재시도 간격만큼 기다렸다가 다시 조회 |
| 추천 결과 만료 | 결과를 다시 받아야 함을 안내 | 같은 조건으로 재요청 |
| 요청 한도 초과 | 한도 안내와 가능한 시점 표시 | 응답이 알려준 시간 뒤 재시도 |
| 중단·비정상 종료 | 사용자 중단과 실패를 구분하고 조건 유지, 부분 결과를 확정 결과로 저장하지 않음 | 멱등성 확인 후 수동 재시도 |
| 지도 SDK 실패 | 목록은 유지하고 지도 오류 표시 | SDK 다시 로딩 |
| 저장 실패 | 편집 초안 유지 | 같은 초안으로 다시 저장 |

## 12. 요구사항 연결

| 플로우 | 기능 요구사항 | 비기능 요구사항 |
| --- | --- | --- |
| 로그인·동기화 | Google 로그인, YouTube 동기화, AI 분석 | 토큰 보호, 중복 작업 방지, 부분 실패 복구 |
| 보관함 | 목록·필터·상세·삭제 | 로딩·빈 상태 구분, 화면 상태 복원 |
| 지도 | bounds 조회, 마커·클러스터, 상세 이동 | 요청 경합 방지, 외부 SDK 장애 격리 |
| 추천·코스 | 조건 입력, AI 코스 추천, 저장(편집은 V2) | 중단·재시도, 중복 생성 방지, 초안 보존 |
| 공유 | 생성, 초대, 항목 연결, 역할별 관리 | 서버 권한 검증, 개인 원본과 공유 관계 분리 |
| 알림·랭킹 | 알림 이동, 랭킹 탐색과 저장 | 삭제 대상 처리, 순위 기준 설명 가능성 |

## 13. 미확정 정책

다음 항목은 플로우의 분기 자체를 바꿀 수 있으므로 기획·백엔드·AI 팀과 확정해야 한다. 우선순위 순서다.

1. **추천 후보 풀의 정의** — 분석된 장소 전체인지, 사용자가 보관함에 저장한 장소인지. 백엔드 BR-RECOMMEND-002와 AI 문서는 "저장한 장소"로 적고 있어 현재 플로우와 어긋난다. 용어와 함께 확정한다.
2. Access Token의 브라우저 저장 방식과 재발급 트리거 (Bearer 토큰·만료 시간·재발급 endpoint는 API 명세 초안에서 확인됨)
3. OAuth callback, 성공·실패·재동의 redirect 경로
4. 회원당 Google 계정 하나를 보장하는 DB·API 정책
5. 지도 조회의 반경 또는 영역 규격 (초안은 좌표 기준)
6. V2 챗봇 SSE·V3 추천 SSE의 endpoint와 이벤트, 완료·실패·취소 계약
7. 사용자 중단 시 Spring·AI 작업의 취소 범위와 재요청 멱등성 기준
8. 추천 결과가 0개·1개일 때 내려줄 사유 코드
9. 코스 편집 및 경로 재계산 API
10. V1·V2·V3의 알림·랭킹·공유 범위
11. AI 분석 결과를 자동 저장할지 사용자 확인 뒤 저장할지
12. 사용자가 YouTube 링크를 직접 입력해 분석하는 기능의 지원 여부와 버전
13. 지난 이벤트 자동 삭제 시점과 복구 정책

다음 항목은 결정되어 미확정 목록에서 제외한다.

- 지도 공급자 (네이버 지도)
- Next.js Node 컨테이너 사용
- 챗봇 대화·코스 추천의 통신 방식 (V1 HTTP·JSON → V2 챗봇 SSE → V3 추천 SSE)
- 초기 사용자 데이터의 조회 구성 (프론트엔드 훅에서 묶어 단일 형태로 노출)
- V1 코스 추천의 응답 방식 (작업 생성 후 결과 조회, 중단 요청 별도)
- 공통 응답·오류 형식 (data 래퍼, 커서 페이지네이션, Problem Details + `code`)
- 원본 영상 표시 방식 (V1 링크 이동, V2 썸네일 후 이동, 앱 내 임베드 제외)
- 추천 결과가 비었을 때의 보완 방식 (V1은 조건 완화 제안, 외부 인기 장소는 V3 검토)
- 복수 Google 계정 지원 여부 (V1은 1계정)
- V1 초기 스냅샷 팝업 여부 (제외)

## 14. 셀프 리뷰

| 항목 | 확인 내용 |
| --- | --- |
| 요구사항 연결 | 각 플로우가 로그인·동기화·탐색·추천·실행 지원 요구사항과 연결되어 있다. |
| 설계 근거 | 화면 이동뿐 아니라 사용자가 왜 다음 단계로 이동하는지와 프론트엔드가 유지할 상태를 적었다. |
| 대안과 트레이드오프 | 자동 저장, 외부 추천 보완, 추천 요청 취소와 공유 권한처럼 선택에 따라 흐름이 달라지는 지점을 남겼다. |
| 정상·예외 시나리오 | 로딩, 빈 결과, 부분 성공, 실패, 중단, 재시도와 접근 불가를 포함했다. |
| 문서 간 일관성 | 장소, 이벤트, 코스, 저장 관계, 이벤트 상태와 역할 명칭을 요구사항·API·ERD에서 동일하게 사용해야 한다. |
| 구현 가능성 | V1·V2·V3 흐름을 구분하고, 확정되지 않은 API URL이나 상태값을 임의로 만들지 않았다. |
