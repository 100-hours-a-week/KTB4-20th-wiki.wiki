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

### 설계 배경

AI팀은 여러 명의 취향을 종합해 동선을 만드는 로직을 담당하고, 백엔드팀은 회원·여행방·설문 데이터를 관리한다.

AI 서버는 백엔드와 분리된 내부 서비스로 운영한다. 이 분리가 실제로 유지되려면 백엔드가 AI 서버를 블랙박스로 호출할 수 있는 명확한 API가 필요하다. 스키마가 불명확하면 AI팀의 내부 변경이 백엔드팀에 전파된다. API 응답에 추천 근거 필드가 없으면, UI에서 "왜 이 장소인지"를 보여주는 기능 자체가 불가능해진다.

## ✅ 설계한 API의 엔드포인트 목록과 각 엔드포인트의 기능 설명

### 엔드포인트 목록

| 엔드포인트 | 기능 |
|---|---|
| `POST /itineraries/generate` | 그룹 멤버들의 취향 데이터를 받아, AI가 장소를 추천하고 최적 동선을 생성해 반환. 핵심 엔드포인트 |
| `POST /itineraries/{itinerary_id}/regenerate` | 장소 추가/삭제, 또는 멤버 나감·탈퇴 후 그룹 취향 반영률을 유지한 채 동선을 재조정 |
| `POST /photomissions/generate` | 확정된 동선과 그룹 취향을 바탕으로 포토미션 목록 생성 |
| `POST /photomissions/{mission_id}/verify` | 제출된 사진을 Vision 기반으로 판정(성공/재시도유도/실패) |
| `POST /itineraries/{itinerary_id}/revalidate` | 출발 전날(D-1) 배치로 날씨를 반영해 문제되는 장소를 대체 제안 |

가장 자주 호출되는 `/itineraries/generate`를 기준으로 상세 스펙을 정리한다.

## ✅ API의 입력(JSON 혹은 Proto 메시지 등)과 출력 형식에 대한 명세서 (스키마, 예시 포함)

### 입력 (`POST /itineraries/generate`)

```json
{
  "room_id": "room_20260826_001",
  "region": "경주",
  "date_range": { "start": "2026-08-26", "end": "2026-08-26" },
  "members": [
    {
      "user_id": "u_daniel",
      "nickname": "Daniel",
      "survey_result": {
        "문화_역사": [4, 3, 5],
        "자연_힐링": [2, 2, 3],
        "미식": [5, 4, 5],
        "액티비티": [1, 1, 2],
        "편의_쇼핑": [3, 3, 4]
      },
      "deal_breakers": ["매운_음식", "장거리_도보"],
      "must_visit": [{ "place_query": "황리단길" }]
    },
    {
      "user_id": "u_jiyoung",
      "nickname": "지영",
      "survey_result": {
        "문화_역사": [5, 5, 4],
        "자연_힐링": [3, 2, 3],
        "미식": [2, 2, 1],
        "액티비티": [1, 1, 1],
        "편의_쇼핑": [2, 2, 3]
      },
      "deal_breakers": [],
      "must_visit": []
    }
  ]
}
```

- `survey_result`: 카테고리별로 **설문 문항 3개의 원본 응답값**을 배열 그대로 담는다(5점 리커트 척도). 백엔드가 미리 평균을 내서 넘기지 않고 원본 그대로 전달한다 — 평균처럼 이미 연산된 값만 받으면, 나중에 개별 문항 점수가 필요해졌을 때 백엔드에 다시 요청해야 하고 백엔드도 이미 지워둔 계산 로직을 되살려야 하는 번거로움이 생긴다. 원본을 그대로 받아두면 카테고리 평균이든 문항 단위 세부 근거든 AI 서버 내부에서 필요할 때마다 계산하면 된다.
- `deal_breakers`: 태그 형태의 절대 기피 항목. 후보 장소에서 완전히 제외된다.
- `must_visit`: 자유 검색으로 추가한 필수 방문지. 최소 만족이 보장된다.

### 출력

```json
{
  "success": true,
  "request_id": "a3f9e21c-4b8e-4a2b-9e7a-1d6f8b2c0e91",
  "itinerary_id": "it_20260826_001",
  "places": [
    {
      "order": 1,
      "place_id": "kko_38211",
      "name": "경주역",
      "category": "관광명소",
      "distance_to_next_m": 7700,
      "selected_for": [],
      "matched_preferences": [],
      "reason": null
    },
    {
      "order": 2,
      "place_id": "kko_90142",
      "name": "황리단길",
      "category": "관광명소",
      "distance_to_next_m": 40,
      "selected_for": ["u_jiyoung"],
      "matched_preferences": ["문화_역사"],
      "reason": "지영님과 채령님의 '문화·역사' 취향이 반영됐어요"
    }
  ],
  "preference_scores": {
    "u_daniel": 0.82,
    "u_jiyoung": 0.91
  },
  "meta": {
    "model": "<llm-provider-tbd>",
    "prompt_version": "preference-synthesis-v1",
    "generation_time_ms": 4820,
    "validation": { "schema_passed": true },
    "retry_count": 0
  }
}
```

- `success` / `request_id`: 모든 응답 공통 봉투(envelope). `request_id`는 로그 추적과 실패 재현에 쓴다.
- `selected_for` / `matched_preferences` / `reason`: 각 장소가 누구의 어떤 취향으로 선정됐는지를 명시한다. 결과 화면의 추천 근거 카드("지영님의 '전시' 취향이 반영됐어요")가 이 필드를 그대로 렌더링한다.
- (참고) 장소 영업시간 데이터의 `confidence`는 AI 서버 **내부**에서 하드/소프트 제약 판단에만 쓰고, 이 응답엔 노출하지 않는다.
- `preference_scores`: 멤버별 취향 반영률. 그룹 내 편차를 감지하고, 이후 `/regenerate` 호출이나 동선 투표 동률 발생 시 판단 근거로 재사용된다.
- `meta`: 처리 과정 정보(모델·프롬프트 버전·소요시간·검증 통과 여부·재시도 횟수). 2단계(추론 성능 최적화) 과제에서 프롬프트 버전별 성능을 비교할 때 이 필드를 근거로 쓴다.

### 그 외 엔드포인트 요약 명세

핵심 엔드포인트만큼 상세하진 않지만, 나머지 4개도 요청/응답 필드는 아래처럼 정의한다.

**`POST /itineraries/{itinerary_id}/regenerate`**
```json
// 요청
{
  "trigger": "member_left",
  "member_id": "u_jiyoung"
}
```
```json
// 응답 — generate와 완전히 동일한 shape
{
  "itinerary_id": "it_20260826_001",
  "places": [ "..." ],
  "preference_scores": { "...": "..." }
}
```
- `trigger`: `place_added` | `place_removed` | `member_left` | `member_removed` 중 하나. 왜 재조정이 필요해졌는지를 명시해 로그·디버깅에 쓴다.
- 응답이 `generate`와 완전히 같은 이유: 재조정도 결국 바뀐 조건으로 동선을 다시 만드는 것이라 새 스키마를 따로 만들 이유가 없다.

**`POST /photomissions/generate`**
```json
// 요청
{ "itinerary_id": "it_20260826_001" }
```
```json
// 응답
{
  "missions": [
    {
      "mission_id": "ms_001",
      "place_id": "kko_90142",
      "description": "함께 그룹 사진 찍기",
      "scope": "group"
    },
    {
      "mission_id": "ms_002",
      "place_id": "kko_38211",
      "description": "지역 대표 음식 촬영하기",
      "scope": "individual"
    }
  ]
}
```
- `scope`가 `group`이면 멤버 1명만 완료해도 전체 완료 처리, `individual`이면 각자 완료해야 한다.
- `description`엔 의도적으로 인원수를 넣지 않는다. 등록 인원과 실제 참여 인원이 다를 수 있어서(예: 일정 겹침으로 일부만 참여), 인원수를 박아넣으면 문구 자체가 틀린 말이 될 수 있다.

**`POST /photomissions/{mission_id}/verify`**
```json
// 요청
{ "image_url": "https://cdn.planit.internal/uploads/xyz.jpg" }
```
```json
// 응답
{
  "result": "success",
  "match_score": 0.92,
  "landmark": { "name": "첨성대", "fact": "신라시대 천문관측대로 알려진..." },
  "message": "사진에서 유적지가 확인됐어요"
}
```
- `result`: `success` | `retry` | `fail` 3단계. 이분법(성공/실패)이 아니라 애매한 신뢰도 구간을 `retry`로 따로 둔다.
- `landmark`: 랜드마크 인식에 성공했을 때만 채워지는 nullable 필드.

**`POST /itineraries/{itinerary_id}/revalidate`**
```json
// 요청
{ "check_date": "2026-08-25" }
```
```json
// 응답
{
  "has_changes": true,
  "changes": [
    {
      "original_place_id": "kko_38211",
      "reason": "폭우 예보로 실외 장소 방문이 어려움",
      "replacement_place_id": "kko_55201"
    }
  ]
}
```
- 출발 전날(D-1) 배치가 이 엔드포인트를 호출해 날씨 문제로 대체가 필요한 장소만 뽑아 돌려준다. `has_changes`가 `false`면 원래 동선 그대로 진행한다.

## ✅ 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

### 서비스 구조에서의 역할

```
[프론트엔드] → [백엔드 서버]  --(내부 API, 위 엔드포인트)-->  [AI 서버]
                    ▲                                    │
                    │ (2) 영업시간 배치 조회                 │
                    │  Phase 4: /internal/places/     ▼
                    │  opening-hours:batchGet         [LLM Provider]
                    └──────────────────────────────   [지도/장소 API] (1) 후보 검색
```

백엔드는 여행방·설문 데이터를 모아 위 입력 스키마로 변환해 AI 서버를 호출하고, 응답을 그대로 저장했다가 프론트엔드에 전달한다. AI 서버는 사용자에게 직접 노출되지 않는 내부 서비스이며, 백엔드-AI 서버 간 통신은 Bearer 토큰으로 인증한다.

**호출 방향이 한 곳에서 뒤집힌다.** `/itineraries/generate` 처리 중 AI 서버는 (1) 지도 API로 후보 장소를 실시간 검색한 뒤, (2) 후보들의 영업시간을 확인하려고 백엔드가 제공하는 Phase 4 조회 API(`/internal/places/opening-hours:batchGet`, 장소 영업시간 데이터 파이프라인 문서 참고)를 호출한다. 이 지점만 AI→백엔드 방향이라, 백엔드가 API를 설계할 때 "우리도 AI 서버로부터 호출을 받는 엔드포인트가 하나 있다"는 걸 알고 있어야 한다.

## ✅ API 호출 예시와 예시 응답 (테스트를 통해 확인한 결과)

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
  "success": true,
  "request_id": "a3f9e21c-4b8e-4a2b-9e7a-1d6f8b2c0e91",
  "itinerary_id": "it_20260826_001",
  "places": [
    {
      "order": 1,
      "place_id": "kko_38211",
      "name": "경주역",
      "category": "관광명소",
      "distance_to_next_m": 7700,
      "selected_for": [],
      "matched_preferences": [],
      "reason": null
    },
    {
      "order": 2,
      "place_id": "kko_90142",
      "name": "황리단길",
      "category": "관광명소",
      "distance_to_next_m": 40,
      "selected_for": ["u_jiyoung"],
      "matched_preferences": ["문화_역사"],
      "reason": "지영님의 '문화·역사' 취향이 반영됐어요"
    },
    {
      "order": 3,
      "place_id": "kko_71029",
      "name": "황남 옥수수빵",
      "category": "카페·디저트",
      "distance_to_next_m": 578,
      "selected_for": ["u_daniel"],
      "matched_preferences": ["미식"],
      "reason": "Daniel님의 '미식' 취향이 반영됐어요"
    },
    {
      "order": 4,
      "place_id": "kko_44810",
      "name": "대릉원",
      "category": "관광명소",
      "distance_to_next_m": 356,
      "selected_for": ["u_daniel", "u_jiyoung"],
      "matched_preferences": ["문화_역사"],
      "reason": "Daniel님과 지영님의 '문화·역사' 취향이 겹쳐서 골랐어요"
    },
    {
      "order": 5,
      "place_id": "kko_60193",
      "name": "첨성대",
      "category": "관광명소",
      "distance_to_next_m": 0,
      "selected_for": [],
      "matched_preferences": [],
      "reason": "그룹 전체가 공통으로 관심있어 한 곳이에요"
    }
  ],
  "preference_scores": {
    "u_daniel": 0.82,
    "u_jiyoung": 0.91
  },
  "meta": {
    "model": "<llm-provider-tbd>",
    "prompt_version": "preference-synthesis-v1",
    "generation_time_ms": 4820,
    "validation": { "schema_passed": true },
    "retry_count": 0
  }
}
```

`meta`는 응답 데이터가 아닌 처리 과정 정보다. 어떤 모델·프롬프트 버전으로 생성됐는지, 얼마나 걸렸는지, 스키마 검증을 통과했는지, 재시도가 있었는지를 담아 프롬프트 버전별 성능 비교(2단계 최적화 과제와 연결됨)에 쓴다.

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

### 오류 처리 / 인증

- 인증: 서비스 간 호출이므로 사용자 로그인 토큰이 아닌 별도 내부 서비스 토큰(Bearer)을 사용한다.
- 입력 검증: Pydantic 스키마로 검증, 실패 시 422 + 필드별 에러 메시지
- LLM 응답 파싱 실패: 내부적으로 재시도(최대 N회) 후에도 실패하면 500 + 재시도 안내