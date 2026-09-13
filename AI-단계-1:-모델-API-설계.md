## 배경
- AI 모델이 서비스에 통합하려면 안정적으로 호출할 수 있는 인터페이스 필요
- 안정적인 호출이란?
  - 서비스 간 구성 요소 간 경계를 명확히 구분
  - 모델을 다른 부분과 분리(decouple)하여 개별 및 배포에 용이
  - 모델 호출 로직이 뒤섞이지 않고 유지보수가 쉬움
  - 다른 서비스나 클라이언트가 모델 기능 활용하기 용이
  - 표준화된 API 형태로 확장성과 협업하기 쉬움.

## 과제
- 서비스 요구사항에 맞는 API 설계 및 구현
- RESTful API로 엔드포인트 정의
- 입출력를 구조적으로 문서화
- 오류 처리 방안
- 인증/권한 관리 고려

---

# 모델 API 설계

## ✅ 설계한 API의 엔드포인트 목록과 각 엔드포인트의 기능 설명

### 엔드포인트 목록

| 엔드포인트 | 기능 |
|---|---|
| `POST /trips/place-selection` | 그룹 멤버들의 취향 데이터를 받아, AI가 장소를 추천하고 최적 동선을 생성해 반환. 핵심 엔드포인트 |
| `POST /trips/course-recommendation` | 취향 우선 코스, 외부요인 우선 코스를 AI로 생성 |
| `POST /trips/precheck` | 출발 전날 외부 요인의 이상 유무 판정 (날씨 API 등 활용) |
| `POST /photomissions/generate` | 확정된 동선과 그룹 취향을 바탕으로 포토미션 목록 생성 |
| `POST /photomissions/{mission_id}/verify` | 제출된 사진을 Vision 기반으로 판정(성공/재시도유도/실패) |

## 공통 사항

아래는 4개 엔드포인트 전부에 적용되는 내용이다. 각 엔드포인트 섹션에서는 이 내용을 반복하지 않고, 특이사항만 짧게 덧붙인다.

### 타입 정의 읽는 규칙 (Pydantic)

문서 전체의 Pydantic 모델에 공통으로 적용되는 규칙이다.

| 코드 | 뜻 |
|---|---|
| `field: str` | 키 필수, 값도 반드시 있어야 함 (예: `nickname: str`) |
| `field: str \| None` | 키 필수, 값은 `null`이어도 됨 (예: `reason: str \| None`) |
| `field: list[str]` | 키 필수, 값은 빈 배열 `[]`이어도 됨 (예: `deal_breakers: list[str]`) |

### 인증 / 오류 처리

- 인증: 서비스 간 호출이므로 사용자 로그인 토큰이 아닌 별도 내부 서비스 토큰(Bearer)을 사용한다.

| 상황 | 코드 | 응답 |
|---|---|---|
| 입력 검증 실패 | 422 | Pydantic 스키마 기준 필드별 에러 메시지 |
| 내부 서비스 토큰 없음·만료 | 401 | - |
| `itinerary_id`/`mission_id` 없음 | 404 | - |
| rate limit 초과 | 429 | `Retry-After` 헤더 |
| LLM 응답 파싱 실패 (재시도 후) | 500 | `retry_count` 포함 |
| LLM 타임아웃 | 504 | - |
| 지도 API 또는 백엔드 Phase 4 조회 실패 | 502 | 어느 하류(dependency)가 실패했는지 명시 |

## ✅ API의 입력과 출력 형식에 대한 명세서 (스키마, 예시 포함)

### 설계 원칙: 정적 데이터 vs 동적 데이터

입력 스키마를 짤 때 필드마다 "이 값이 요청마다 바뀌는 값(동적)인지, 한 번 정해지면 안 바뀌는 값(정적)인지"를 먼저 구분했다. 정적인 값은 이미 그 값을 소유한 쪽(프론트엔드, 설문 정의 등)이 들고 있으면 되고, AI 서버는 계산에 실제로 쓰이는 동적인 값만 받는다.

| 항목 | 정적/동적 | 판단 |
|---|---|---|
| 설문 문항 텍스트, 문항이 몇 개인지 | 정적 (최초 설정 후 고정) | AI에 안 보냄 - 프론트가 소유 |
| 카테고리 이름·순서 | 정적 (고정) | AI에 안 보냄 - 인덱스 순서로 고정, 코드 상수로만 공유 |
| 카테고리·제약조건의 한글 표시 라벨 | 정적 (고정) | AI에 안 보냄 - enum 값만 주고받고 라벨은 프론트가 매핑 |
| 리커트 응답 점수 | 동적 (사용자마다 다름) | AI에 보냄 - `survey_result`가 이 값만 담는 이유 |

이 원칙에 따라 `survey_result`는 문항 텍스트나 카테고리 이름 없이 숫자 값(리커트 점수)만 담은 배열로 확정했다.

같은 기준을 다른 필드에도 적용해보면: `members[].nickname`도 사실 정적 데이터다(유저 프로필 정보라 요청마다 바뀌는 값이 아님). 원칙대로면 AI는 `user_id`만 받고, 결과의 `reason` 문구도 "지영님의 취향이 반영됐어요" 같은 완성된 문장 대신 `selected_for`(유저 ID)와 `matched_preferences`(취향 태그)만 주고, 닉네임을 채워 넣는 건 그 값을 소유한 백엔드가 하는 게 원칙적으로는 더 맞다. 다만 지금 설계는 LLM이 "지영님과 채령님의 취향이 겹쳐서 골랐어요"처럼 상황마다 다르게 서술하는 문장까지 한 번에 생성하는 걸 의도했어서, 이 경우엔 닉네임을 예외적으로 유지했다.

### 입력 (`POST /trips/place-selection`)

```json
{
        "region": "region": {
            "name": E_Region,  // TODO: 필수, E_Region 정의 필요
            "location": { "latitude": float, "longitude": float },
        },
        "date_range": {
            "start_date": str, // 필수, ISO 8601 calendar date("YYYY-MM-DD") 형식
            "end_date": str, // 필수, ISO 8601 calendar date("YYYY-MM-DD") 형식            
        },
        "members": [
            {
                "user": I_Member, // TODO: 필수, 백엔드 "Member" 테이블 객체(Entity) 기준 타입 정의 필요
                "survey_result": int[], // 필수, 15개 문항으로 고정
                "deal_breakers": E_Breaker[], // TODO: 필수, 없을 경우 빈 배열, E_Breaker 타입 정의 필요
                "must_visit": MustVisit[] // TODO: 필수, 없을 경우 빈 배열, I_Must_Visit 타입 정의 필요
            },
            // ...
        ]
    }
```

### 타입 정의(Pydantic)

필수/선택 여부를 읽는 규칙은 "공통 사항" 참고.

```python
enum E_Region(str, Enum):
    SEOUL: '서울',
    INCHEON: '인천',
    // TODO: 프론트엔드 "여행 지역" 리스트 기준 타입 정의 필요

class Location(BaseModel):
    latitude: float
    longitude: float

class Region(BaseModel):
    name: E_Region
    location: Location

class DateRange(BaseModel):
    start: str  # YYYY-MM-DD
    end: str    # YYYY-MM-DD

class User(BaseModel):
    user_id: str
    nickname: str
    // TODO: 백엔드 "Member" 테이블 Entity 기준 타입 정의 필요

enum E_Breaker(BaseModel):
    INSIDE: 'inside',
    OUTSIDE: 'outside',
    SEAFOOD: 'seafood',
    DRINKING_PARTY: 'drinking_party',
    NOISY_PLACE: 'noisy_place',
    // TODO: 프론트엔드 "E_Breaker" 테이블 Entity 기준 타입 정의 필요


class MustVisit(BaseModel):
    place_name: str
    address: str
    // TODO: I_Must_Visit 타입 정의 필요

class Member(BaseModel):
    user: User
    survey_result: int[] = Field(min_length=15, max_length=15)
    deal_breakers: E_Breaker[]   # 필수 필드, 값 자체는 빈 리스트[] 허용
    must_visit: MustVisit[]  # 필수 필드, 값 자체는 빈 리스트[] 허용

class GenerateRequest(BaseModel):
    room_id: str
    region: str
    date_range: DateRange
    members: Member[]
```

- `survey_result`: 카테고리 5개×문항 3개 리커트 척도 원본 응답을 고정된 순서의 정수 배열(15개, 항상 이 길이)로 담는다. 문항 텍스트나 카테고리 이름 같은 정적 메타데이터는 프론트엔드가 이미 갖고 있으므로 백엔드·AI 서버는 계산에 필요한 숫자 값만 주고받는다(백엔드 ERD 복잡도를 늘리지 않기 위한 결정). 인덱스 0~2=문화·역사, 3~5=자연·힐링, 6~8=미식, 9~11=액티비티, 12~14=편의·쇼핑 순서로 고정하며, 이 순서 자체가 프론트·백엔드·AI 세 팀이 공유하는 계약이므로 코드에 상수로 박아두고 어느 한쪽에서 임의로 바꾸지 않는다. (백엔드와 세부 필드명은 추후 재확인 예정)

### 출력

```json
{
      "status_code": T_Response_Status_Code, // TODO: 필수, T_Response 정의 필요
      "message": T_Response_Message, // TODO: 필수, T_Response 정의 필요
      "data": {
        "places": [
          {  // v1
            "id": str, // TODO: 필수, Google API와 동일한 키 네이밍 필요, Hash 값
            "displayName": { "text": str, "languageCode": str }, // TODO: 필수, Google API와 동일한 키 네이밍 필요
            "location": { "latitude": float, "longitude": float }, // TODO: 필수, Google API와 동일한 키 네이밍 필요
            "types": E_GooglePlaceType[], // TODO: 필수, Google API와 동일한 키 네이밍 필요, E_GooglePlaceType 정의 필요
            "selected_for": I_Member[], // TODO: 필수, 백엔드 "Member" 테이블 객체(Entity) 기준 타입 정의 필요, 없을 경우 빈 배열
            "matched_preferences": T_Preference[], // TODO: 필수, T_Preference 타입 정의 필요, 없을 경우 빈 배열
          },
        ]
      }
    }
```

```python
class Place(BaseModel):
    id: str, // TODO: 필수, Google API와 동일한 키 네이밍 필요, Hash 값
    displayName: { // TODO: 필수, Google API와 동일한 키 네이밍 필요
        "text": str,
        "languageCode": str,
    },
    location: { // TODO: 필수, Google API와 동일한 키 네이밍 필요
        "latitude": float,
        "longitude": float,
    },
    types: E_GooglePlaceType[] # TODO: 필수, Google API와 동일한 키 네이밍 필요, E_GooglePlaceType 정의 필요
    selected_for: I_Member[] # TODO: 필수, 백엔드 "Member" 테이블 객체(Entity) 기준 타입 정의 필요, 없을 경우 빈 배열
    matched_preferences: T_Preference[] # TODO: 필수, T_Preference 타입 정의 필요, 없을 경우 빈 배열

class E_Response(int, Enum):
    OK = 200,
    INVALID_INPUT = 422
    SERVER_ERROR = 500

class GenerateResponse(BaseModel):
    status_code: E_Response_Status_Code,
    message: T_Response.Message,
    data: {
        request_id: str
        itinerary_id: str
        places: list[Place]
        preference_scores: dict[str, float]  # key=user_id, value=0~1
    }
```

- `success` / `request_id`: 모든 응답 공통 봉투(envelope). `request_id`는 로그 추적과 실패 재현에 쓴다.
- `selected_for` / `matched_preferences` / `reason`: 각 장소가 누구의 어떤 취향으로 선정됐는지를 명시한다. 결과 화면의 추천 근거 카드("지영님의 '전시' 취향이 반영됐어요")가 이 필드를 그대로 렌더링한다.
- (참고) 장소 영업시간 데이터의 `confidence`는 AI 서버 내부에서 하드/소프트 제약 판단에만 쓰고, 이 응답엔 노출하지 않는다.
- `preference_scores`: 멤버별 취향 반영률. 그룹 내 편차를 감지하고, 이후 `/regenerate` 호출이나 동선 투표 동률 발생 시 판단 근거로 재사용된다.
- `meta`: 처리 과정 정보(모델·프롬프트 버전·소요시간·검증 통과 여부·재시도 횟수). 2단계(추론 성능 최적화) 과제에서 프롬프트 버전별 성능을 비교할 때 이 필드를 근거로 쓴다. `ttft_ms`/`decode_ms`/`output_tokens`/`cache_hit_count`는 2단계에서 계획한 TTFT/decode 분해와 ms/token 계산, 캐시 히트율 측정을 실제로 이 응답에서 가져다 쓸 수 있게 하는 필드다  (`generation_time_ms` 하나로는 그 분석이 안 된다.)

### 출력 `POST /trips/course-recommendation`

```json
{
  "status_data": 200,
  "data": {
    "courses": [
      {
        "course_type": "shortest",
        "places": [
          {
            "id": "ChIJ...",
            "displayName": { "text": "황남 옥수수빵", "languageCode": "ko" },
            "location": { "latitude": 35.8352, "longitude": 129.2103 },
            "types": ["bakery"],
            "selected_for": ["u_daniel"],
            "matched_preferences": ["FOOD"]
          },
          // ...
        ]
      }
      {
        "course_type": "preference",
        "places": [
          {
            "id": "ChIJ...",
            "displayName": { "text": "황남 옥수수빵", "languageCode": "ko" },
            "location": { "latitude": 35.8352, "longitude": 129.2103 },
            "types": ["bakery"],
            "selected_for": ["u_daniel"],
            "matched_preferences": ["FOOD"]
          }
        ]
      },
      {
        "course_type": "external",
        "places": [
          {
            "id": "ChIJ...",
            "displayName": { "text": "첨성대", "languageCode": "ko" },
            "location": { "latitude": 35.8347, "longitude": 129.2192 },
            "types": ["tourist_attraction"],
            "selected_for": [],
            "matched_preferences": []
          }
        ]
      }
    ]
  }
}
```

```python
class E_CourseType(str, Enum):
    PREFERENCE = "preference"
    EXTERNAL = "external"


class Course(BaseModel):
    course_type: E_CourseType
    places: list[Place]


class CourseRecommendationData(BaseModel):
    courses: list[Course]


class CourseRecommendationResponse(BaseModel):
    status_data: ResponseStatus
    data: CourseRecommendationData
```

- `courses`: 취향우선(`preference`)과 외부요인우선(`external`) 두 코스가 배열로 함께 반환된다. 최단거리 코스(1안)는 Spring이 별도로 계산하므로 이 응답에 포함되지 않는다.
- `course_type`: 어느 기준으로 생성된 코스인지 식별하는 값이다. 프론트는 경로 추천 페이지의 카드 중 이 값을 기준으로 취향우선/외부요인 카드를 매핑한다.

### 입력 (`POST /trips/precheck`)

```json
{
  "trip_id": "trip_20260826_001",
  "region": "경주",
  "today": "2026-08-25",
  "place_ids": ["kko_38211", "kko_90142", "kko_60193"]
}
```

```python
class PrecheckInput(BaseModel):
    trip_id: str
    region: str
    today: str  # YYYY-MM-DD, Spring이 관찰한 원본 현재 날짜
    place_ids: list[str]
```

- `today`: Spring이 자체 시계(Asia/Seoul 기준, 표279 정책)로 판단한 오늘 날짜. 가공 없이 그대로 전달. AI 서버는 `today + 1일`을 D-day(출발일)로 간주해 판정 대상 날씨를 계산함.
- `place_ids`: 현재 확정된 동선에 포함된 장소 ID 목록, 날씨 캐시(지역+시간대) 조회 시, 이 장소들이 실외/실내인지 등 판정 대상 범위를 좁히는데 사용

### 출력 (`POST /trips/precheck`)

```json
{
  "status_code": 200,
  "data": {
    "has_issue": true,
    "affected_place_ids": ["kko_38211"],
    "reasons": ["weather_risk", "closure_risk"]
  }
}
```

```python
class PrecheckReason(str, Enum):
    WEATHER_RISK = "weather_risk" # 이상 날씨
    CLOSURE_RISK = "closure_risk" # 정기 휴무/임시휴업 등 운영 중단
    CONGESTION_RISK = "congestion_risk" # TODO: 혼잡도 예측

class PrecheckData(BaseModel):
    has_issue: bool
    affected_place_ids: list[str]
    reasons: list[PrecheckReason]

class PrecheckResponse(BaseModel):
    status_code: E_Response_Status_Code
    data: PrecheckData
```

- `has_issue`: 문제 여부. false면 affected_place_ids, reasons 모두 빈 배열
- `affected_place_ids`: 문제로 판정된 장소만 나열(전체 동선이 아님). 이 단계에서 대체 장소는 계산하지 않음
- `reasons`: 문제로 판정된 원인 전체를 나열(하나의 장소가 여러 사유에 동시 해당될 수 있음). has_issue가 false면 빈 배열


### 입력 (`POST /photomissions/generate`)

**요청 예시**

```json
{
  "itinerary_id": "it_20260826_001",
  "places": [
    {
      "id": "ChIJq6q6q6q6q6qRZ0000000000",
      "displayName": { "text": "황리단길", "languageCode": "ko" },
      "selected_for": ["u_jiyoung"],
      "matched_preferences": ["HISTORY_CULTURE"]
    },
    {
      "id": "ChIJw7w7w7w7w7wRZ1111111111",
      "displayName": { "text": "황남 옥수수빵", "languageCode": "ko" },
      "selected_for": ["u_daniel"],
      "matched_preferences": ["FOOD"]
    }
  ]
}
```

**타입 정의**

```python
class DisplayName(BaseModel):
    text: str
    languageCode: str


class MissionPlace(BaseModel):
    id: str                                 # place-selection 응답의 Place.id 그대로
    displayName: DisplayName                # place-selection 응답의 Place.displayName 그대로
    selected_for: list[str]                 # 빈 배열 허용
    matched_preferences: list[T_Preference]  # 빈 배열 허용


class PhotoMissionGenerateRequest(BaseModel):
    itinerary_id: str
    places: list[MissionPlace] = Field(min_length=1)
```

- `places`가 필요한 이유: 엔드포인트 설명("확정된 동선과 **그룹 취향**을 바탕으로 미션 생성")대로면 그룹 취향 정보가 있어야 하는데, `itinerary_id` 하나만으로는 AI 서버가 그걸 알 방법이 없다. 대신 `place-selection` 응답에 이미 나왔던 `selected_for`/`matched_preferences`를 백엔드가 그대로 다시 넣어준다. 설문 원본(`survey_result`)을 다시 보낼 필요 없이, 이미 계산해둔 결과를 재사용하는 것이다.
- 멤버 정보(닉네임 등)는 받지 않는다. 미션 문구가 사람 이름을 담지 않는 담백한 형태이고, `scope` 판정도 `places[].selected_for`의 인원 수만으로 이뤄져 쓸 곳이 없기 때문이다. `individual` 미션의 담당자는 백엔드가 자신이 보낸 `selected_for`로 알 수 있다.
- `id`/`displayName`과 취향 정보만 받고 좌표·`types` 같은 나머지 필드는 안 받는다. 미션 생성엔 "어느 장소에서 누구의 어떤 취향이 반영됐는지"만 필요하기 때문이다.
- 필드명과 구조는 `place-selection` 응답을 그대로 쓴다.

### 출력 (`POST /photomissions/generate`)

**응답 예시 (HTTP 200)**

```json
{
  "missions": [
    {
      "mission_id": "ms_001",
      "place_id": "ChIJq6q6q6q6q6qRZ0000000000",
      "description": "황리단길 한옥 골목 사진 찍기",
      "scope": "individual",
      "primary_category": "HISTORY_CULTURE"
    },
    {
      "mission_id": "ms_002",
      "place_id": "ChIJw7w7w7w7w7wRZ1111111111",
      "description": "다 같이 옥수수빵 들고 사진 찍기",
      "scope": "group",
      "primary_category": "FOOD"
    }
  ]
}
```
- primary_category가 필요한 이유: verify 응답에서 message를 없애면서, 등급별 안내 문구("사진에서 유적지가 확인됐어요" 등)를 프론트엔드가 조립하게 됐다. 그 문구는 미션의 카테고리에 따라 달라진다.
- primary_category를 정하는 방법: places[].matched_preferences[0]에서 코드로 직접 뽑는다(비어 있으면 null). 4단계 미션 생성 프롬프트에도 "여러 개면 첫 번째를 주 소재로 삼는다"는 지시가 있어 모델 출력과 대체로 일치하지만, primary_category는 그 출력과 무관하게 항상 규칙으로 결정한다.

**타입 정의**

```python
class Mission(BaseModel):
    mission_id: str
    place_id: str
    description: str
    scope: Literal["group", "individual"]
    primary_category: T_Preference | None  # 대표 카테고리. matched_preferences가 비어 있으면 null


class PhotoMissionGenerateResponse(BaseModel):
    missions: list[Mission]
```

- `scope`가 `group`이면 멤버 1명만 완료해도 전체 완료 처리, `individual`이면 각자 완료해야 한다.
- `description`엔 의도적으로 인원수를 넣지 않는다. 등록 인원과 실제 참여 인원이 다를 수 있기 때문이다(예: 일정 겹침으로 일부만 참여).
- `description`은 수행할 행동만 담은 담백한 문구다. "지영님이 좋아하는 문화·역사 감성 살려 인증샷 찍기"처럼 선정 근거를 문장에 녹이지 않는다. "그룹 취향 '역사·유적'에서 만들어졌어요" 같은 근거 표시는 화면에서 별도 요소로 붙이며, 그 문구는 해당 장소의 `matched_preferences`를 프론트엔드가 한글 라벨로 변환해 조립한다.
- `matched_preferences`는 문구에 직접 등장하지 않고 **미션의 소재를 정하는 데** 쓰인다(`FOOD`면 음식 사진, `HISTORY_CULTURE`면 건축물·유적 사진 등).

### 입력 (`POST /photomissions/{mission_id}/verify`)

**요청 예시**

```json
{
  "image_url": "https://planit-photos.s3.ap-northeast-2.amazonaws.com/uploads/xyz.jpg?X-Amz-Signature=...",
  "place_id": "ChIJt3t3t3t3t3tRZ3333333333",
  "place_name": "첨성대",
  "place_coordinates": { "latitude": 35.8347, "longitude": 129.2192 },
  "mission_description": "첨성대 배경으로 단체 사진 찍기"
}
```

**타입 정의**

```python
class Coordinates(BaseModel):
    latitude: float
    longitude: float


class VerifyRequest(BaseModel):
    image_url: str
    place_id: str
    place_name: str
    place_coordinates: Coordinates
    mission_description: str
```

- `place_id`/`place_name`/`place_coordinates`가 필요한 이유: 응답에 `landmark: {name, fact}`가 나가려면 "이 미션이 어느 장소를 겨냥한 것인지"를 AI가 알아야 하기 때문이다. `place_coordinates`는 사진의 EXIF GPS와 비교해 명백한 오답을 VLM 호출 전에 걸러내는 데도 쓰인다.
- `mission_description`이 필요한 이유: 판정 기준이 "그 장소에 갔는가"가 아니라 "미션대로 찍었는가"이기 때문이다. AI 서버는 DB를 갖지 않아 경로의 `mission_id`만으로는 미션 내용을 조회할 수 없으므로, 백엔드가 요청에 실어 보낸다.
- `image_url`의 형태: 사진은 S3에 저장되고 백엔드 DB에는 object 키만 남으므로, 백엔드가 요청 시점에 그 키로 presigned URL을 만들어 전달한다.
- `image_url` 검증(SSRF 방지): 허용 목록에 등록한 S3 버킷 호스트(`planit-photos.s3.ap-northeast-2.amazonaws.com`)에서 온 URL만 받고, 그 외는 422로 거부한다 (임의 URL을 그대로 fetch하면 내부망을 스캔당할 수 있는 SSRF 위험이 있기 때문이다.)
- presigned URL은 그 자체가 접근 권한이므로, 만료를 짧게(수 분) 두고 요청 로그에 URL 전체를 남기지 않는다. AI 서버는 요청을 받는 즉시 이미지를 가져오므로 짧은 만료로 충분하다.

### 출력 (`POST /photomissions/{mission_id}/verify`)

**응답 예시 — 성공 (HTTP 200)**

```json
{
  "result": "success",
  "match_score": 0.92,
  "detected_labels": [
    { "name": "유적", "matched": true },
    { "name": "고분", "matched": true },
    { "name": "잔디", "matched": false },
    { "name": "하늘", "matched": false }
  ],
  "landmark_confidence": 0.96,
  "retry_hint": null
}
```

**응답 예시 — 재시도 (HTTP 200)**

```json
{
  "result": "retry",
  "match_score": 0.58,
  "detected_labels": [
    { "name": "잔디", "matched": true },
    { "name": "사람", "matched": false },
    { "name": "하늘", "matched": false },
    { "name": "나무", "matched": false }
  ],
  "landmark_confidence": 0.71,
  "retry_hint": "건물이나 유적이 사진의 절반 이상 차지하도록 한 발 물러나서 다시 찍어보세요."
}
```

**응답 예시 — 실패, GPS 조기 반려 (HTTP 200)**

```json
{
  "result": "fail",
  "reason": "location_mismatch",
  "match_score": 0.0,
  "detected_labels": [],
  "landmark_confidence": null,
  "retry_hint": null
}
```

**응답 예시 — 실패, VLM 판정 (HTTP 200)**

```json
{
  "result": "fail",
  "match_score": 0.31,
  "detected_labels": [
    { "name": "실내", "matched": false },
    { "name": "테이블", "matched": false },
    { "name": "사람", "matched": false }
  ],
  "landmark_confidence": null,
  "retry_hint": null
}
```

**타입 정의**

```python
class DetectedLabel(BaseModel):
    name: str      # 사진에서 알아본 것 (일반명사)
    matched: bool  # 미션 조건과 관계있는지 — 화면 강조 표시에 쓰임


class VerifyResponse(BaseModel):
    result: Literal["success", "retry", "fail"]
    reason: Literal["location_mismatch"] | None = None
    match_score: float
    detected_labels: list[DetectedLabel]  # 빈 배열 허용 (GPS 조기 반려 시 빈 배열)
    landmark_confidence: float | None     # 인식 신뢰도가 임계값 미만이면 null
    retry_hint: str | None                # retry가 아니면 null
```

- `reason`: 등급과 별개로 "왜"를 구분한다. `location_mismatch`는 GPS로 명백한 불일치가 확인돼 VLM 호출 없이 조기 반려된 경우에만 채워진다. 일반적인 VLM 판정 결과에는 없다(`null`).
- `message`는 **없앴다.** 기존엔 `"사진에서 유적지가 확인됐어요"`처럼 대상이 고정된 문장을 AI가 반환했는데, AI는 이 미션이 어떤 카테고리(유적/음식/활동 등)인지 모른다 — `verify` 요청에 `matched_preferences`가 없기 때문이다. 반면 프론트엔드는 미션 카드를 만들 때 이미 그 값을 갖고 있다(`photomissions/generate` 응답의 `Mission.primary_category`, 아래 교체 6 참고). 문장 조립에 필요한 재료가 이미 프론트에 있으므로, AI가 문장을 만들어 보냈다가 다시 받는 왕복을 없앴다.
- `detected_labels`/`landmark_confidence`/`retry_hint`: 4단계 파이프라인의 6번 단계(VLM 판정)가 한 번의 호출로 함께 산출하는 값이다. 각 필드의 의미는 4단계 "프롬프트" 절 참고

## ✅ 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

### 서비스 구조에서의 역할

```mermaid
graph LR
    FE[프론트엔드] -->|API 요청| BE[백엔드 서버]
    BE -->|"내부 API 호출<br/>(POST /trips/place-selection 등)"| AI[AI 서버]
    AI -.->|"② Phase 4 조회 - 방향 역전<br/>/internal/places/opening-hours:batchGet"| BE
    AI -->|① 후보 검색| MAP[지도·장소 API]
    AI -->|LLM 호출| LLM[LLM Provider]
```

백엔드는 여행방·설문 데이터를 모아 위 입력 스키마로 변환해 AI 서버를 호출하고, 응답을 그대로 저장했다가 프론트엔드에 전달한다. AI 서버는 사용자에게 직접 노출되지 않는 내부 서비스이며, 백엔드-AI 서버 간 통신은 Bearer 토큰으로 인증한다.

**호출 방향이 한 곳에서 뒤집힌다.** `/trips/place-selection` 처리 중 AI 서버는 (1) 지도 API로 후보 장소를 실시간 검색한 뒤, (2) 후보들의 영업시간을 확인하려고 백엔드가 제공하는 Phase 4 조회 API(`/internal/places/opening-hours:batchGet`, 장소 영업시간 데이터 파이프라인 문서 참고)를 호출한다. 이 지점만 AI→백엔드 방향이라, 백엔드가 API를 설계할 때 "우리도 AI 서버로부터 호출을 받는 엔드포인트가 하나 있다"는 걸 알고 있어야 한다.

## ✅ API 호출 예시와 예시 응답 (테스트를 통해 확인한 결과)

아래는 실제 호출 결과가 아니라 스키마 검증용 예시다 - AI 서버가 아직 구현 전이라 실행된 적이 없다(`meta.model`이 `<llm-provider-tbd>`인 것도 같은 이유). 구현 후 동일 요청으로 실제 응답을 받아 이 예시를 교체한다.

### 호출 예시

```bash
curl -X POST https://ai.planit.internal/itineraries/generate \
  -H "Authorization: Bearer <internal-service-token>" \
  -H "Content-Type: application/json" \
  -d '{ "room_id": "room_20260826_001", "region": "경주", ... }'
```

**예시 응답 (HTTP 200)**

```json
{
  "status_data": 200,
  "data": {
    "places": [
      {
        "id": "kko_38211",
        "displayName": { "text": "경주역", "languageCode": "ko" },
        "location": { "latitude": 35.8382, "longitude": 129.2039 },
        "types": ["tourist_attraction", "point_of_interest"],
        "selected_for": [],
        "matched_preferences": []
      },
      {
        "id": "kko_90142",
        "displayName": { "text": "황리단길", "languageCode": "ko" },
        "location": { "latitude": 35.8352, "longitude": 129.2258 },
        "types": ["tourist_attraction"],
        "selected_for": ["u_jiyoung"],
        "matched_preferences": ["HISTORY_CULTURE"]
      },
      {
        "id": "kko_71029",
        "displayName": { "text": "황남 옥수수빵", "languageCode": "ko" },
        "location": { "latitude": 35.8352, "longitude": 129.2103 },
        "types": ["bakery", "cafe"],
        "selected_for": ["u_daniel"],
        "matched_preferences": ["FOOD"]
      },
      {
        "id": "kko_44810",
        "displayName": { "text": "대릉원", "languageCode": "ko" },
        "location": { "latitude": 35.8347, "longitude": 129.2258 },
        "types": ["tourist_attraction", "park"],
        "selected_for": ["u_daniel", "u_jiyoung"],
        "matched_preferences": ["HISTORY_CULTURE"]
      },
      {
        "id": "kko_60193",
        "displayName": { "text": "첨성대", "languageCode": "ko" },
        "location": { "latitude": 35.8347, "longitude": 129.2192 },
        "types": ["tourist_attraction"],
        "selected_for": [],
        "matched_preferences": []
      }
    ]
  }
}
```

**에러 응답 (HTTP 422)**

```json
{
  "success": false,
  "request_id": "b71c4e02-9a3d-4f11-8e5c-7a2d9f0b3c44",
  "error": {
    "code": "INVALID_INPUT",
    "message": "members must not be empty"
  }
}
```

### 호출 예시 (`POST /photomissions/generate`)

```bash
curl -X POST https://ai.planit.internal/photomissions/generate \
  -H "Authorization: Bearer <internal-service-token>" \
  -H "Content-Type: application/json" \
  -d '{ "itinerary_id": "it_20260826_001", "places": [...] }'
```

**예시 응답 (HTTP 200)**

```json
{
  "missions": [
    {
      "mission_id": "ms_001",
      "place_id": "ChIJq6q6q6q6q6qRZ0000000000",
      "description": "황리단길 한옥 골목 사진 찍기",
      "scope": "individual"
    },
    {
      "mission_id": "ms_002",
      "place_id": "ChIJw7w7w7w7w7wRZ1111111111",
      "description": "다 같이 옥수수빵 들고 사진 찍기",
      "scope": "group"
    }
  ]
}
```

### 호출 예시 (`POST /photomissions/{mission_id}/verify`)

```bash
curl -X POST https://ai.planit.internal/photomissions/ms_001/verify \
  -H "Authorization: Bearer <internal-service-token>" \
  -H "Content-Type: application/json" \
  -d '{ "image_url": "https://storage.planit.internal/uploads/xyz.jpg", "place_id": "ChIJt3t3t3t3t3tRZ3333333333", "place_name": "첨성대", "place_coordinates": { "lat": 35.8347, "lng": 129.2192 }, "mission_description": "첨성대 배경으로 단체 사진 찍기" }'
```

**예시 응답 (HTTP 200)**

```json
{
  "result": "success",
  "match_score": 0.92,
  "landmark": { "name": "첨성대", "fact": "신라시대 천문관측대로 알려진..." },
  "message": "사진에서 유적지가 확인됐어요"
}
```

**예시 응답 - 판정 애매(HTTP 200, `retry`)**

```json
{
  "result": "retry",
  "match_score": 0.61,
  "landmark": null,
  "message": "사진에서 장소를 정확히 확인하지 못했어요. 다시 시도해주세요"
}
```

**에러 응답 (HTTP 422 - `image_url`이 허용 도메인 밖)**

```json
{
  "success": false,
  "request_id": "c82d5f13-0a4e-5g22-9f6d-8b3e0g1c4d55",
  "error": {
    "code": "INVALID_INPUT",
    "message": "image_url must be from an allowed storage domain"
  }
}
```
