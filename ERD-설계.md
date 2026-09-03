# ERD 다이어그램

[ERDCloud](https://www.erdcloud.com/d/FEsiqwZMjDPG9FryD)

<details>
  <summary>PNG로 보기</summary>

  ![ERD PNG](https://github.com/user-attachments/assets/6e6da63d-9716-472e-b0d7-a6906e75657e)
</details>

# 테이블 정의서

## 메인 테이블

### User

- 서비스의 사용자를 모델링한 테이블입니다.
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 사용자의 식별자입니다. |
| image_id | 사용자의 프로필 사진을 나타냅니다. Image 테이블의 FK이며, 사용자의 프로필 사진이 없는 상태를 허용합니다. |
| nickname | 사용자의 닉네임입니다. 최대 10자 제한이 있습니다. |
| event_noti_agreed | 사용자의 이벤트 임박 알림 수신 동의 여부입니다. |
| sync_noti_agreed | 사용자의 좋아요 기반 관심 장소/이벤트 분석 완료 알림 수신 동의 여부입니다. |
| context | 사용자와의 채팅 내역을 기반으로 추출되어 한 문장으로 압축된 사용자의 성향 정보입니다. |

### Content (Place, Event, Course)

- 사용자가 관심을 갖고 저장하거나, 앞으로의 여정에 활용할 수 있는 모든 방문 경험을 의미합니다. 장소와 이벤트뿐 아니라, 이들을 순서대로 연결한 코스까지 포함합니다. 
- 컬럼 목록:

| 컬럼명 | 설명 |
| ----- | --- |
| id | 컨텐츠의 식별자입니다. |
| name | 컨텐츠의 이름입니다. |
| description | AI가 생성한 해당 컨텐츠에 대해 소개하는 문장입니다. |
| type | 컨텐츠의 종류입니다. ("Place"/"Event"/"Course") |

   - Place 추가 컬럼 목록:
      | 컬럼명 | 설명 |
      | ----- | --- |
      | image_id | 장소의 정보를 제공하는 장소의 사진을 나타냅니다. Image 테이블의 FK이며, 장소의 사진이 없는 상태를 허용합니다. |
      | category | --- |
      | google_place_id | --- |

   - Event 추가 컬럼 목록:
      | 컬럼명 | 설명 |
      | ----- | --- |
      | image_id | 이벤트의 정보를 제공하는 이벤트의 사진을 나타냅니다. Image 테이블의 FK이며, 이벤트의 사진이 없는 상태를 허용합니다. |
      | place_id | 이벤트가 개최될 장소를 나타냅니다. Place 테이블의 FK이며, 개최 장소가 정해지지 않은 상태를 허용합니다. ex) 아직 개최되지 않아 개최 장소가 정해지지 않았을 경우 |
      | start_date | 이벤트가 처음으로 개최되었거나 개최될 이벤트의 시작일을 나타냅니다. 이벤트의 시작일이 정해지지 않은 상태를 허용합니다. |
      | end_date | 이미 종료된 이벤트의 종료일, 또는 개최 중인 이벤트의 예정된 종료일을 나타냅니다. 이벤트의 종료일이 정해지지 않은 상태를 허용합니다. |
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
