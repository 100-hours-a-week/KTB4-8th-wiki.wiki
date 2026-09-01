작성일 : 2026년 9월 1일
작성자 : amy.kim, hayes.yu

### 목차
---
1. [API 엔드포인트 목록]
2. [API 입출력 명세서]
3. [API 역할 및 연동 관계]
4. [API 요청 및 응답 예시]
---
### 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 설명 |
| --- | --- | --- |
| POST | /ai/analyze-video | 유튜브 영상 분석 및 요약 |
| POST | /ai/verify-place | 장소 검색 및 장소 특이사항 추출 |
| POST | /ai/extract | 대화 내용 요약 추출 |
| POST | /ai/rerank | 지역 좁혀서 추출한 장소에 점수 매기는 API |
| POST | /ai/compose-course | 조건에 맞는 장소 조합해서 여러개 추천해주는 API |

### 2. API 입출력 명세서
---
[api 입출력 명세서 스프레드 시트](https://docs.google.com/spreadsheets/d/1ui37GlGUVHzM5lS3ZZE8TauRGyU035JWdjBCJ16TUOk/edit?gid=1878554884#gid=1878554884)

#### 2-1. 스키마
- 공통 스키마

<details>
<summary>Pydantic 모델</summary>

```python
class APIResponse(BaseModel, Generic[T]):
    message: str
    data: T
```

<summary>Pydantic 모델</summary>


</details>

#### 2-2. 입출력 예시
