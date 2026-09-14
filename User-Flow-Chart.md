# KeepGo 유저 플로우 차트

## 1. 문서 목적

KeepGo의 사용자 행동, 화면 이동, 시스템 처리와 예외 분기를 정리한다. 이 문서는 화면 목록을 나열하는 자료가 아니라 다음 단계의 컴포넌트 설계, 상태 설계와 API 계약을 확인하기 위한 기준이다.

## 2. 범위와 사용자

### 주요 사용자

- YouTube Shorts에서 맛집·카페·팝업·전시 정보를 저장하는 사용자
- 저장한 콘텐츠를 다시 찾고 실제 방문 코스로 만들고 싶은 사용자
- 지도와 일정 앱을 오가며 동선을 직접 짜는 과정을 줄이고 싶은 사용자

### 버전별 범위

| 범위 | 포함 기능 |
| --- | --- |
| 핵심 흐름 | Google 로그인, YouTube 권한 동의, 좋아요 동기화, AI 분석, Place 검증, 개인 보관함, AI 코스 추천 |
| 확장 흐름 | 지역 필터, 지난 이벤트, 지도·클러스터, 코스 저장, 공유 보관함 |
| 고도화 흐름 | 코스 순서 편집, 알림, 장소 랭킹, 공유 권한 관리 |

## 3. 전체 서비스 흐름

```mermaid
flowchart TB
    subgraph topFlow [" "]
        direction LR
        serviceEntry(["KeepGo 진입"])
        hasSession{"유효한 로그인 세션?"}
        googleConsent["Google 로그인과 YouTube 권한 동의"]
        syncContent["YouTube 좋아요 동기화"]
        analyzeContent["AI 장소·이벤트 후보 추출"]
        verifyPlace["Place 검증과 사용자 확인"]

        serviceEntry --> hasSession
        hasSession -->|"아니오"| googleConsent
        hasSession -->|"예"| syncContent
        googleConsent -->|"성공"| syncContent
        syncContent --> analyzeContent --> verifyPlace
    end

    authFailure["취소·미동의·인증 오류 안내"]

    subgraph bottomFlow [" "]
        direction RL
        personalStorage["개인 보관함 저장"]
        exploreContent["목록·필터·지도 탐색"]
        enterConditions["지역·날짜·시간·카테고리 입력"]
        streamCourse["SSE 코스 추천"]
        reviewCourse["후보 확인과 방문 순서 편집"]
        saveCourse["코스 보관함 저장"]

        personalStorage --> exploreContent --> enterConditions
        enterConditions --> streamCourse --> reviewCourse --> saveCourse
    end

    executionSupport["공유·알림·랭킹 활용"]

    googleConsent -->|"취소·미동의·실패"| authFailure
    authFailure -->|"다시 시도"| googleConsent
    verifyPlace --> personalStorage
    saveCourse --> executionSupport

    style topFlow fill:transparent,stroke:transparent
    style bottomFlow fill:transparent,stroke:transparent
```

### 성공 기준

사용자가 콘텐츠 동기화에서 멈추지 않고, 검증된 장소·이벤트를 다시 탐색하여 방문 가능한 코스로 저장하면 핵심 여정이 완료된다.

---

## 4. 로그인·YouTube 동기화·AI 분석

### 목적

Google 계정과 YouTube 접근 권한을 확인하고, 좋아요 영상에서 추출한 장소·이벤트를 검증 가능한 보관함 데이터로 전환한다.

### 시작·종료 조건

- 시작: 비로그인 사용자가 서비스에 진입하거나 로그인 사용자가 동기화를 요청한다.
- 종료: 신규 항목의 분석 결과가 보관함에 반영되거나, 신규 콘텐츠가 없음을 확인한다.

```mermaid
flowchart TD
    authEntry(["로그인 화면 진입"])
    requestGoogle["Google OAuth 요청"]
    consentResult{"로그인과 YouTube 권한 동의 성공?"}
    authError["취소·미동의·인증 오류 안내"]
    createSession["세션 확인과 사용자 보관함 연결"]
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
    placeMatched{"Place 매칭 신뢰 가능?"}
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
- YouTube 연동 여부와 재동의 필요 상태
- 동기화 작업 ID, 진행률, 마지막 성공 시각
- 항목별 `대기·분석 중·성공·실패·확인 필요` 상태
- 사용자 수정 전 AI 후보와 Place 검증 결과

### API·팀 협의 지점

| 시점 | 필요한 계약 |
| --- | --- |
| 로그인 | OAuth 콜백, 세션 저장 방식, 권한 미동의·만료 오류 |
| 동기화 시작 | 중복 실행 방지, 작업 ID, 마지막 동기화 기준 |
| 작업 조회 | 진행률, 부분 성공, 완료와 실패 상태 |
| 분석 결과 | 원본 콘텐츠 ID, Place 후보, 신뢰도와 누락 필드 |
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
    openOriginal["원본 콘텐츠 또는 외부 지도 열기"]
    addShared["공유 보관함에 추가"]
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

- 지역 필터는 실제 Place 주소의 시·도 기준으로 적용한다.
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

## 7. AI 코스 추천·SSE·코스 저장

### 목적

사용자의 조건과 개인 보관함을 바탕으로 최대 3개의 코스를 추천하고, 사용자가 결과를 확인·수정해 코스 보관함에 저장한다.

```mermaid
flowchart TD
    recommendEntry(["코스 추천 진입"])
    enterPrompt["빠른 시작 또는 메시지 입력"]
    extractIntent["의도와 추천 조건 추출"]
    showConditionCard["지역·날짜·시간·카테고리 확인"]
    conditionsValid{"필수 조건 충족?"}
    askCondition["누락 조건 추가 질문"]
    submitRecommend["추천 요청 전송"]
    streamConnected{"스트림 연결 성공?"}
    streamFailure["연결 오류와 수동 재시도"]
    showProgress["분석·선별·경로 계산 진행 표시"]
    userCancels{"사용자가 중단?"}
    abortStream["스트림 중단과 조건 유지"]
    streamCompleted{"완료 이벤트 수신?"}
    incompleteStream["비정상 종료와 다시 시도"]
    candidateCount{"유효한 후보 수"}
    noCandidate["추천 가능한 코스 없음"]
    oneCandidate["가능한 코스 1개와 사유 표시"]
    multipleCandidates["코스 후보 2~3개 표시"]
    chooseCandidate["코스 후보 선택"]
    courseDetail["경로·장소·시간 상세 확인"]
    editChoice{"코스 수정?"}
    editCourse["순서 변경·장소 추가·삭제"]
    recalculate["경로와 시간 재계산"]
    recalculationResult{"재계산 성공?"}
    keepDraft["편집 초안 유지와 이전 시간 표시"]
    saveRequest["코스 저장 요청"]
    saveResult{"저장 성공?"}
    saveFailure["초안 유지와 다시 시도"]
    courseStorage(["코스 보관함"])

    recommendEntry --> enterPrompt --> extractIntent --> showConditionCard --> conditionsValid
    conditionsValid -->|"아니오"| askCondition --> enterPrompt
    conditionsValid -->|"예"| submitRecommend --> streamConnected
    streamConnected -->|"아니오"| streamFailure
    streamFailure -->|"다시 시도"| submitRecommend
    streamConnected -->|"예"| showProgress --> userCancels
    userCancels -->|"예"| abortStream --> showConditionCard
    userCancels -->|"아니오"| streamCompleted
    streamCompleted -->|"아니오"| incompleteStream
    incompleteStream -->|"다시 시도"| submitRecommend
    streamCompleted -->|"예"| candidateCount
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

### SSE 상태 전이

```mermaid
flowchart TD
    streamStart(("시작"))
    idle["idle"]
    connecting["connecting"]
    streaming["streaming"]
    receiveEvent["progress 또는 candidate 수신"]
    failed["failed"]
    cancelled["cancelled"]
    completed["completed"]
    streamFinish(("종료"))

    streamStart --> idle
    idle -->|"추천 요청"| connecting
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
- 추천 요청 ID와 스트림 연결 상태
- 누적 진행 메시지와 후보 코스
- 선택한 후보와 저장 전 편집 초안
- 경로 재계산 버전과 마지막 성공 결과

### API·팀 협의 지점

- SSE 이벤트 이름, payload, 구분자, heartbeat와 완료 조건
- 중단 시 서버 작업 취소 여부와 재시도 멱등성
- 후보가 0개 또는 1개일 때의 응답 사유
- 추천에 외부 인기 장소를 보완재로 사용할 수 있는지 여부
- 코스 순서·장소 추가·제외 payload와 저장 충돌 정책

---

## 8. 공유 보관함과 권한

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

## 9. 알림과 랭킹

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

랭킹은 사용자가 무엇을 선택할지 모를 때 탐색 기준을 제공한다. 순위만 표시하지 않고 집계 기간, 지역·카테고리와 산정 근거를 함께 표시해야 한다. 개인 보관함 기반 추천 원칙을 대체하지 않으며, 보관함 데이터가 부족할 때 참고하거나 새 장소를 발견하는 흐름으로 사용한다.

---

## 10. 화면과 데이터 도출

| 플로우 | 필요한 화면·컴포넌트 | 주요 데이터 |
| --- | --- | --- |
| 로그인·동기화 | 로그인, 권한 안내, 진행 상태, 항목별 분석 결과 | 세션, scope, 작업 ID, 분석 상태, 원본 콘텐츠 |
| 보관함 | 탭, 지역 드롭다운, 카드, 빈 상태, 상세, 삭제 확인 | Place, Event, Course, 저장 관계, 필터 |
| 지도 | 지도, 마커, 클러스터, 요약 카드, 오류 패널 | 좌표, bounds, zoom, 선택 ID, 누락 수 |
| 코스 추천 | 채팅 입력, 조건 카드, 진행 메시지, 후보 목록, 코스 상세 | 조건, request ID, SSE 이벤트, 후보와 경로 |
| 코스 편집 | 정렬 목록, 장소 검색·추가, 삭제, 재계산 상태 | 편집 초안, sequence, 거리와 예상 시간 |
| 공유 | 공유 목록·상세, 초대, 멤버·권한 관리 메뉴 | sharedStorage ID, role, member, 연결 항목 |
| 알림·랭킹 | 알림 목록, 랭킹 필터·목록, 장소 상세 | 알림 유형·대상, 순위, 점수 근거, 기간 |

## 11. 공통 예외·복구 원칙

| 상황 | 사용자에게 보여줄 상태 | 복구 방식 |
| --- | --- | --- |
| 세션 만료 | 로그인이 필요하다는 안내 | 로그인 후 가능한 경우 원래 경로 복귀 |
| 권한 부족 | 수행할 수 없는 이유 | 최신 권한 재조회 후 UI 갱신 |
| 빈 결과 | 저장 항목 없음과 필터 결과 없음을 구분 | 동기화, 필터 초기화 또는 조건 수정 |
| 네트워크 실패 | 마지막 성공 데이터를 가능한 범위에서 유지 | 수동 재시도 |
| 오래된 응답 | 사용자에게 노출하지 않음 | 요청 취소 또는 request ID 비교 |
| 부분 성공 | 성공 결과와 누락 수·사유 표시 | 실패 항목만 다시 시도 |
| SSE 중단 | 중단·실패를 구분하고 조건 유지 | 멱등성 확인 후 수동 재시도 |
| 지도 SDK 실패 | 목록은 유지하고 지도 오류 표시 | SDK 다시 로딩 |
| 저장 실패 | 편집 초안 유지 | 같은 초안으로 다시 저장 |

## 12. 요구사항 연결

| 플로우 | 기능 요구사항 | 비기능 요구사항 |
| --- | --- | --- |
| 로그인·동기화 | Google 로그인, YouTube 동기화, AI 분석 | 토큰 보호, 중복 작업 방지, 부분 실패 복구 |
| 보관함 | 목록·필터·상세·삭제 | 로딩·빈 상태 구분, 화면 상태 복원 |
| 지도 | bounds 조회, 마커·클러스터, 상세 이동 | 요청 경합 방지, 외부 SDK 장애 격리 |
| 추천·코스 | 조건 입력, SSE 추천, 편집·저장 | 중단·재시도, 중복 생성 방지, 초안 보존 |
| 공유 | 생성, 초대, 항목 연결, 역할별 관리 | 서버 권한 검증, 개인 원본과 공유 관계 분리 |
| 알림·랭킹 | 알림 이동, 랭킹 탐색과 저장 | 삭제 대상 처리, 순위 기준 설명 가능성 |

## 13. 미확정 정책

다음 항목은 플로우의 분기 자체를 바꿀 수 있으므로 기획·백엔드·AI 팀과 확정해야 한다.

1. AI 분석 결과를 자동 저장할지 사용자 확인 뒤 저장할지
2. Instagram은 원본 링크만 표시할지 수집·분석까지 지원할지
3. 코스 후보가 0개 또는 1개일 때 외부 인기 장소로 보완할지
4. 사용자가 스트림을 중단하면 서버 AI 작업도 취소할지
5. 참여자가 공유 보관함에 항목을 추가할 수 있는지
6. 지난 이벤트 자동 삭제 시점과 복구 정책
7. 랭킹 점수의 데이터 출처, 갱신 주기와 동률 처리
8. 알림 채널을 인앱으로 한정할지 푸시까지 포함할지

## 14. 셀프 리뷰

| 항목 | 확인 내용 |
| --- | --- |
| 요구사항 연결 | 각 플로우가 로그인·동기화·탐색·추천·실행 지원 요구사항과 연결되어 있다. |
| 설계 근거 | 화면 이동뿐 아니라 사용자가 왜 다음 단계로 이동하는지와 프론트엔드가 유지할 상태를 적었다. |
| 대안과 트레이드오프 | 자동 저장, 외부 추천 보완, 스트림 취소와 공유 권한처럼 선택에 따라 흐름이 달라지는 지점을 남겼다. |
| 정상·예외 시나리오 | 로딩, 빈 결과, 부분 성공, 실패, 중단, 재시도와 접근 불가를 포함했다. |
| 문서 간 일관성 | `Place`, `Event`, `Course`, 저장 관계, 이벤트 상태와 역할 명칭을 요구사항·API·ERD에서 동일하게 사용해야 한다. |
| 구현 가능성 | 핵심 흐름과 확장·고도화 흐름을 구분하고, 확정되지 않은 API URL이나 상태값을 임의로 만들지 않았다. |

## 15. 2단계 완료 기준

- 판단 지점과 사용자 액션에 따른 분기가 표시되어 있다.
- 로딩·빈 결과·부분 성공·실패·중단·재시도 흐름이 포함되어 있다.
- API 호출 시점과 프론트엔드가 유지할 상태를 찾을 수 있다.
- 화면과 컴포넌트, 필요한 데이터 구조를 도출할 수 있다.
- 백엔드·AI·기획과 추가로 합의할 항목이 분리되어 있다.
