# ERD 다이어그램

[ERDCloud](https://www.erdcloud.com/d/FEsiqwZMjDPG9FryD)

<details>
  <summary>PNG로 보기</summary>

  ![ERD PNG](https://github.com/user-attachments/assets/6e6da63d-9716-472e-b0d7-a6906e75657e)
</details>

# 테이블 정의서
  - 각 테이블의 상세 정의를 표나 문장 형태로 작성
  - 테이블별로 설명, 컬럼 목록, PK/FK 여부, 기능적 역할 명시
  - 컬럼의 데이터 타입 선택 근거도 필요 시 언급

## 메인 테이블

### User

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| image_id | 설명 |
| nickname | 설명 |
| event_noti_agreed | 설명 |
| analysis_noti_agreed | 설명 |
| context | 설명 |

### Content (Place, Event, Course)

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| name | 설명 |
| description | 설명 |
| type | 설명 |

   - Place 추가 컬럼 목록:
      | 컬럼명 | 설명 |
      | ----- | --- |
      | image_id | --- |
      | category | --- |
      | google_place_id | --- |

   - Event 추가 컬럼 목록:
      | 컬럼명 | 설명 |
      | ----- | --- |
      | image_id | --- |
      | place_id | --- |
      | start_date | --- |
      | end_date | --- |
      | category | --- |

   - Course 추가 컬럼 목록:
      | 컬럼명 | 설명 |
      | ----- | --- |
      | area | --- |
      | schedule_start_date | --- |
      | schedule_end_date | --- |

### Collection

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| name | 설명 |
| type | 설명 |

### Noti

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| user_id | 설명 |
| event_id | 설명 |
| sync_id | 설명 |
| issued_at | 설명 |
| type | 설명 |
| title | 설명 |
| content | 설명 |

### Chat

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| user_id | 설명 |
| content | 설명 |
| by_bot | 설명 |
| created_at | 설명 |

### Video

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| analysis_state | 설명 |
| link | 설명 |

### VideoAnalysis

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 설명 |
| video_id | 설명 |
| content_id | 설명 |
| content_type | 설명 |

## 기타 테이블

| 테이블명 | 설명 |
| ----- | --- |
| Invitation | 설명 |
| Image | 설명 |
| Chat | 설명 |
| Ad | 설명 |
| CourseElement | 설명 |
| Sync | 설명 |
| CollectionMembership |

# 설계 근거 및 향후 확장성
  - 주요 테이블/관계 설계 근거 정리
  - 해당 모델이 향후 요구 변화나 데이터 증가에 어떻게 대비할 수 있는지 언급

- 요구사항에 맞춰 ERD 설계 진행
- ERDCloud 사용 권장
- 설계의 이유 설명 (ex> FK 관계, 복합키 사용의 이유, 인덱스 설정의 이유, ...)
- 새로운 개발자가 봐도 이해하기 수월하도록 작성