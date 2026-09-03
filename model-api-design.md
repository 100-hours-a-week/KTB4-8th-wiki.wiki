작성일 : 2026년 9월 1일
작성자 : hayes.yu, amy.kim

> [!IMPORTANT]
> 2026/09/01 최초 작성
> 본 문서는 「KeepGo」의 API 설계서 입니다.

### 목차

---

1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)

---

### 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 설명 |
| --- | --- | --- |
| POST | /ai/analyze-video | 유튜브 쇼츠 영상 분석 (장소명·지역·카테고리·행사기간 추출) |
| POST | /ai/verify-place | 장소 존재 여부·영업시간 검증 및 좌표 조회 |
| POST | /ai/extract | 사용자 발화에서 슬롯·정성 조건 추출 |
| POST | /ai/rerank | 정성 조건 기준으로 후보 장소 재순위 |
| POST | /ai/compose-course | 재순위 결과로 코스 조합·제목 생성 |

---

### 2. API 입출력 명세

#### 2-1) 공통 응답 래퍼

모든 엔드포인트는 `message`와 `data` 두 필드로 구성된 동일한 응답 형태를 사용합니다. 실패 시 `data`는 항상 `null`입니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
from typing import Generic, List, Optional, TypeVar

from pydantic import BaseModel, Field

T = TypeVar("T")

---

class APIResponse(BaseModel, Generic[T]):
    """모든 엔드포인트가 공유하는 응답 envelope"""
    message: str = Field(..., description="처리 결과 코드")
    data: Optional[T] = Field(default=None, description="응답 데이터 (실패 시 null)")
</code></pre>

</details>

---

#### 2-2) 영상 분석

유튜브 쇼츠 URL을 받아 장소 정보를 구조화해 반환합니다.

> [!TIP]
> 요청 데이터 : 영상 URL

> [!TIP]
> 응답 데이터 : 장소명·지역·카테고리·행사기간·신뢰도·요약

> [!NOTE]
> 영상에서 확인되지 않은 항목은 임의로 채우지 않고 `null`로 반환합니다. `category`(애매하면 "기타")와 `confidence`는 항상 값이 있습니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
class AnalyzeVideoRequest(BaseModel):
    """영상 분석 요청 모델"""
    video_url: str = Field(..., description="유튜브 쇼츠 영상 URL")


class AnalyzeVideoData(BaseModel):
    """영상 분석 결과 모델. 영상에서 확인되지 않은 항목은 null"""
    place_name: Optional[str] = Field(default=None, description="영상에서 확인된 장소명")
    region: Optional[str] = Field(default=None, description="영상에서 확인된 지역")
    category: str = Field(..., description="카테고리 (카페·팝업·전시·맛집·기타)")
    event_period: Optional[str] = Field(default=None, description="행사 기간")
    confidence: float = Field(..., description="추출 결과에 대한 신뢰도")
    summary: Optional[str] = Field(default=None, description="장소 특징 요약, 자연어 1~2문장")


AnalyzeVideoResponse = APIResponse[AnalyzeVideoData]
</code></pre>

</details>

---

#### 2-3) 장소 검증

분석된 장소명·지역으로 실제 존재 여부와 영업시간, 좌표를 확인합니다.

> [!TIP]
> 요청 데이터 : 장소명(필수), 지역·요약(선택)

> [!TIP]
> 응답 데이터 : 존재 여부, 장소 후보 목록(장소명·주소·영업시간·좌표)

> [!NOTE]
> 동명 장소가 여러 곳 검색될 수 있으므로 결과는 항상 목록(`candidates`)으로 반환합니다. 후보가 1건이면 원소 1개, 검색 결과가 없으면 `exists: false` + 빈 목록입니다. 후보가 2건 이상인 경우 사용자에게 선택을 요청합니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
class VerifyPlaceRequest(BaseModel):
    """장소 검증 요청 모델"""
    place_name: str = Field(..., description="검증할 장소명")
    region: Optional[str] = Field(default=None, description="지역 (검색 정확도 보완용)")
    summary: Optional[str] = Field(default=None, description="장소 특징 요약 (검색 정확도 보완용)")


class PlaceCandidate(BaseModel):
    """검증된 장소 후보"""
    place_name: str = Field(..., description="검색된 장소명")
    address: str = Field(..., description="정규 주소")
    business_hours: str = Field(..., description="영업시간")
    lat: float = Field(..., description="위도")
    lng: float = Field(..., description="경도")


class VerifyPlaceData(BaseModel):
    """장소 검증 결과 모델"""
    exists: bool = Field(..., description="장소 실존 여부")
    candidates: List[PlaceCandidate] = Field(..., description="검증된 장소 후보 목록")


VerifyPlaceResponse = APIResponse[VerifyPlaceData]
</code></pre>

</details>

---

#### 2-4) 슬롯 추출

사용자 발화에서 대화 슬롯과 정성 조건을 추출합니다.

> [!TIP]
> 요청 데이터 : 발화, 오늘 날짜, 이전 슬롯 상태(필수), 이전 정성 조건(선택)

> [!TIP]
> 응답 데이터 : 갱신된 슬롯, 정성 조건, 봇 메시지, 선호

> [!NOTE]
> 슬롯 내부 요소는 전부 String이며 `null` 값이 될 수 있습니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
class AvailableTime(str, Enum):
    THREE_HOURS = "3시간"
    SIX_HOURS = "6시간"
    NINE_HOURS = "9시간"

class Slots(BaseModel):
    """대화 슬롯 모델. 내부 요소는 전부 String이며 null이 될 수 있음"""
    origin: Optional[str] = Field(default=None, description="출발지")
    region: Optional[str] = Field(default=None, description="지역")
    datetime: Optional[str] = Field(default=None, description="날짜·시간대")
    available_time: Optional[AvailableTime] = Field(default=None, description="외출 가능 시간 (3시간·6시간·9시간)")
    category: Optional[str] = Field(default=None, description="카테고리")


class ExtractRequest(BaseModel):
    """슬롯 추출 요청 모델"""
    chat: str = Field(..., description="사용자 발화")
    date: date = Field(..., description="오늘 날짜 (상대 표현 변환 기준)")
    prev_slots: Slots = Field(..., description="이전 턴까지 채워진 슬롯 상태")
    prev_query: Optional[str] = Field(default=None, description="이전 턴까지의 정성 조건")


class ExtractData(BaseModel):
    """슬롯 추출 결과 모델"""
    slots: Slots = Field(..., description="누적 갱신된 슬롯 값")
    query: str = Field(..., description="정성 조건")
    bot_message: str = Field(..., description="사용자에게 보여줄 응답 문구")
    preference: Optional[str] = Field(default=None, description="사용자 선호")


ExtractResponse = APIResponse[ExtractData]
</code></pre>

</details>

---

#### 2-5) 재순위

정성 조건과 후보 목록을 받아 후보별 적합도 점수와 근거를 반환합니다.

> [!TIP]
> 요청 데이터 : 정성 조건, 후보 목록(장소 요약 포함), 선호

> [!TIP]
> 응답 데이터 : 후보별 점수·근거

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
class Candidate(BaseModel):
    """재순위 후보 장소 모델"""
    place_id: str = Field(..., description="장소 식별자")
    place_name: str = Field(..., description="장소명")
    summary: str = Field(..., description="장소 특징 요약")


class RerankRequest(BaseModel):
    """재순위 요청 모델"""
    query: str = Field(..., description="정성 조건")
    candidates: List[Candidate] = Field(..., description="1차 필터링을 통과한 후보 목록")
    preference: str = Field(..., description="정성 조건")


class RankedItem(BaseModel):
    """재순위 결과 항목 모델"""
    place_id: str = Field(..., description="장소 식별자")
    score: int = Field(..., description="적합도 점수")
    reason: str = Field(..., description="점수 근거")


class RerankData(BaseModel):
    """재순위 결과 모델"""
    ranked: List[RankedItem] = Field(..., description="재순위 결과 목록")


RerankResponse = APIResponse[RerankData]
</code></pre>

</details>

---

#### 2-6) 코스 조합

재순위 결과를 조건에 맞는 코스로 묶고 제목을 생성합니다.

> [!TIP]
> 요청 데이터 : 재순위 결과·정성 조건(필수), 선호·외출 가능 시간·카테고리(선택)

> [!TIP]
> 응답 데이터 : 코스 목록 (제목 + 포함 장소)

> [!NOTE]
> 이 API는 **어떤 장소들을 묶을지(조합 판단)와 코스 제목 생성**만 담당합니다. 방문 순서·도착 예정 시각·총 이동 시간 계산은 좌표 기반으로 지도 API를 호출하는 별도 단계에서 처리하며, 이 API의 책임이 아닙니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

<pre><code class="language-python">
class AvailableTime(str, Enum):
    THREE_HOURS = "3시간"
    SIX_HOURS = "6시간"
    NINE_HOURS = "9시간"
    
class RankedCandidate(BaseModel):
    """코스 조합 입력용 후보 모델"""
    place_id: str = Field(..., description="장소 식별자")
    place_name: str = Field(..., description="장소명")
    score: int = Field(..., description="적합도 점수")


class ComposeCourseRequest(BaseModel):
    """코스 조합 요청 모델"""
    ranked_candidates: List[RankedCandidate] = Field(..., description="재순위를 통과한 후보 목록")
    query: str = Field(..., description="정성 조건")
    preference: Optional[str] = Field(default=None, description="사용자 선호")
    available_time: Optional[AvailableTime] = Field(default=None, description="외출 가능 시간 (3시간·6시간·9시간)")
    category: Optional[str] = Field(default=None, description="카테고리")


class Course(BaseModel):
    """코스 모델"""
    title: str = Field(..., description="코스 제목 (LLM 생성)")
    places: List[str] = Field(..., description="코스에 포함된 장소 식별자 목록")


class ComposeCourseData(BaseModel):
    """코스 조합 결과 모델"""
    courses: List[Course] = Field(..., description="조건을 만족하는 코스 목록")


ComposeCourseResponse = APIResponse[ComposeCourseData]
</code></pre>

</details>

---

### 3. API 역할 및 연동 관계

#### 3-1) 시스템 아키텍처

```
USER
  ↕
Frontend
  ↕
Backend
  ├─(콘텐츠 수집)→ AI Server
  │   ├─→ POST /ai/analyze-video   (영상 분석)
  │   └─→ POST /ai/verify-place    (장소 검증, 분석 결과를 이어서 전달)
  │
  ├─(챗봇 추천)→ AI Server
  │   ├─→ POST /ai/extract         (슬롯 추출)
  │   ├─→ POST /ai/rerank          (재순위, 1차 필터링 결과를 전달)
  │   └─→ POST /ai/compose-course  (코스 조합)
  │
  ├─→ 보관함 DB   (분석·검증 결과 저장, 반경 기준 1차 필터링 조회)
  └─→ 지역 DB     (지역명 ↔ 좌표 변환, 지도 API 프록시)
```

---

#### 3-2) 컴포넌트 역할 분리

**AI Server**
- 담당: LLM 판단이 필요한 5개 엔드포인트만 처리 (영상 분석, 장소 검증, 슬롯 추출, 재순위, 코스 조합)
- 특징: 요청/응답이 이 문서에 정의된 스키마로 고정됨
- 상태 관리: LangGraph 그래프 내부 상태는 **요청 1건을 처리하는 동안에만** 유지되며 응답 후 소멸함. 요청 간 대화 이력은 서버가 보관하지 않고, 백엔드가 `prev_slots`·`prev_query`로 매 요청마다 전달함 (요청 단위 Stateless)
- LangGraph `checkpointer` 미사용: 챗봇 화면의 의도 카드는 사용자가 바텀시트로 직접 수정할 수 있어 슬롯 값의 소유권이 백엔드에 있어야 함. checkpointer로 AI 서버가 이력을 보관하면 수동 수정 내역을 서버 상태에 반영하는 별도 경로가 필요해지고, 상태 저장소(Redis 등) 인프라도 추가로 요구됨

**Backend**
- 담당: AI Server 호출 오케스트레이션, DB 저장·조회, 1차 필터링(좌표 반경), 코스 방문 순서·도착 시각 계산(지도 API 호출), SSE 스트리밍
- 특징: AI Server가 반환한 결과를 바탕으로 실제 비즈니스 로직(필터링·정렬·저장)을 수행

**보관함 DB**
- 저장 데이터: 영상에서 분석·검증된 장소 정보(좌표 포함), 원본값과 사용자 수정값 구분 보관
- 사용처: `analyze-video`·`verify-place` 결과 저장, `rerank` 호출 전 1차 필터링 조회

**지역 DB**
- 저장 데이터: 법정동코드 기준 시도·시군구·읍면동·좌표
- 사용처: 챗봇에서 지역명 슬롯을 좌표로 변환할 때 (지도 API 대신 자체 DB 우선 조회)

---

### 4. API 요청 및 응답 예시

- 엔드포인트 : POST /ai/analyze-video
기능 : 유튜브 쇼츠 URL을 분석해 장소 정보를 구조화 반환

요청 예시
```json
{
  "video_url": "https://youtube.com/shorts/xxxx"
}
```

응답 예시
```json
{
  "message": "analyze_success",
  "data": {
    "place_name": "농민뜨끈이",
    "region": null,
    "category": "맛집",
    "event_period": null,
    "confidence": 0.95,
    "summary": "..."
  }
}
```

- 엔드포인트 : POST /ai/verify-place
기능 : 장소 존재 여부·영업시간 검증, 좌표 조회

요청 예시
```json
{
  "place_name": "농민뜨끈이",
  "region": null,
  "summary": "매콤달달한 소스와 불향이 특징인 뼈구이 맛집. 골목 안쪽에 위치."
}
```

응답 예시 (후보 1건)
```json
{
  "message": "verify_success",
  "data": {
    "exists": true,
    "candidates": [
      {
        "place_name": "농민뜨끈이",
        "address": "대전광역시 중구 은행동 1-1",
        "business_hours": "매일 11:00-22:00",
        "lat": 36.3504,
        "lng": 127.3845
      }
    ]
  }
}
```

응답 예시 (후보 다수 — 사용자 선택 필요)
```json
{
  "message": "verify_success",
  "data": {
    "exists": true,
    "candidates": [
      {
        "place_name": "메가커피 성수점",
        "address": "서울특별시 성동구 성수동2가 1-1",
        "business_hours": "매일 08:00-22:00",
        "lat": 37.5441,
        "lng": 127.0560
      },
      {
        "place_name": "메가커피 건대점",
        "address": "서울특별시 광진구 화양동 2-2",
        "business_hours": "매일 09:00-23:00",
        "lat": 37.5401,
        "lng": 127.0694
      }
    ]
  }
}
```

응답 예시 (검색 결과 없음)
```json
{
  "message": "verify_success",
  "data": {
    "exists": false,
    "candidates": []
  }
}
```

- 엔드포인트 : POST /ai/extract
기능 : 사용자 발화에서 슬롯·정성 조건 추출

요청 예시
```json
{
  "chat": "조용한 카페 위주로 두세 시간 정도 볼 거야",
  "date": "2026-09-01",
  "prev_slots": {
    "origin": null,
    "region": "성수",
    "datetime": "2026-09-06",
    "available_time": null,
    "category": null
  },
  "prev_query": null
}
```

응답 예시
```json
{
  "message": "extract_success",
  "data": {
    "slots": {
      "origin": null,
      "region": "성수",
      "datetime": "2026-09-06",
      "available_time": "3시간",
      "category": "카페"
    },
    "query": "조용한",
    "bot_message": "성수에서 토요일에 조용한 카페 위주로 2~3시간 코스 찾아볼게요.",
    "preference": "조용한 분위기 선호"
  }
}
```

- 엔드포인트 : POST /ai/rerank
기능 : 정성 조건 기준 후보 재순위

요청 예시
```json
{
  "query": "조용한",
  "candidates": [
    { "place_id": "p001", "place_name": "성수 A카페", "summary": "통유리에 좌석 간격 넓고 대화 소음 적음" },
    { "place_id": "p002", "place_name": "성수 B카페", "summary": "디저트 유명, 주말 웨이팅 길고 붐빔" }
  ]
}
```

응답 예시
```json
{
  "message": "rerank_success",
  "data": {
    "ranked": [
      { "place_id": "p001", "score": 92, "reason": "좌석 간격이 넓고 소음이 적어 조용한 조건에 부합" },
      { "place_id": "p002", "score": 60, "reason": "붐비고 웨이팅이 길어 조용한 조건과 거리" }
    ]
  }
}
```

- 엔드포인트 : POST /ai/compose-course
기능 : 재순위 결과로 코스 조합·제목 생성

요청 예시
```json
{
  "ranked": [
    { "place_id": "p001", "place_name": "성수 A카페", "score": 92,  "reason": "좌석 간격이 넓고 소음이 적어 조용한 조건에 부합" },
    { "place_id": "p003", "place_name": "성수 books", "score": 85,  "reason": "붐비고 웨이팅이 길어 조용한 조건과 거리"  }
  ],
  "query": "조용한",
  "preference": "조용한 분위기 선호",
  "available_time": "3시간",
  "category": "카페"
}
```

응답 예시
```json
{
  "message": "compose_success",
  "data": {
    "courses": [
      {
        "title": "성수 조용한 카페 산책",
        "places": ["p001", "p003"]
      }
    ]
  }
}
```

---

### Status Code

| Status Code | Message | Description |
| --- | --- | --- |
| 200 | analyze_success / verify_success / extract_success / rerank_success / compose_success | 요청 성공 |
| 400 | invalid_request | 잘못된 요청 형식 |
| 500 | internal_server_error | 서버 처리 중 오류 발생 |