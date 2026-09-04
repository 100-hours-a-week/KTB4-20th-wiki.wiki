# 단계 3: 서비스 아키텍처 모듈화

## 배경
- 개발 효율 및 시스템 유지보수성 향상
- 아키텍처 모듈화의 장점
  - 모듈화된 구조에서 모델 관련 기능이 독립된 컴포넌트나 마이크로서비스로 분리되어, 다른 기능과 결합도를 낮춤.
  - 모델을 교체하거나 업데이트할 때 서비스 내 필요한 부분만 수정 가능
  - 모델 로직이 프론트엔드나 비즈니스 로직과 뒤섞이지 않고 작은 변경에도 전체 서비스에 영향을 미치고 오류 발생 시 원인 추적이 쉬움
  - 서비스 요구사항을 충족하면서 변화에 유연한 구조를 위해 모델 서빙 부분을 적절히 분리 및 모듈화

## 과제
- 전체 시스템 구조를 검토
- AI 모델 관련 기능을 별도의 모듈이나 서비스로 분리하는 리팩토링/설계 수행
- 모델 간 인터페이스를 정의하여 데이터 입력, 모델 추론, 결과 후처리의 흐름이 명확히 분리되도록 설계
- 팀 서비스 도메인에 맞게 어떤 경계(boundary)로 모듈을 나눌지 결정
- 선정한 모듈화 방식이 서비스 구조에 적합한 이유를 설계 관점에서 명시
- 각 모듈은 독립적으로 개발/배포/스케일링이 가능해야 함. (데이터 교환 방식, 호환성 등 함께 정리 필요)

## 제출 항목
- ✅ 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 (모델 모듈/서비스와 다른 구성 요소를 명확히 표시)
- ✅ 각 모듈의 책임(domain)과 기능에 대한 설명 (담당하는 기능, 모듈로 분리한 이유)
- 🚧 모듈 간 인터페이스 설계 내용 (API 명세, 데이터 포맷, 통신 방식 등)
- 🚧 모듈화로 기대되는 효과와 장점에 대한 정리 (팀 서비스의 개발 및 운영 측면에서의 이점)
- 🚧 모듈화된 설계의 서비스 시나리오에 부합하다는 점을 설명하는 근거 제시

---

### 서비스 아키텍처 다이어그램
```mermaid
flowchart TB
    subgraph Client["클라이언트"]
        FE["프론트엔드"]
    end

    subgraph Backend["Spring 백엔드"]
        Auth["인증/그룹/오픈채팅/정책"]
        Route["최단 경로 계산"]
        OpeningHours["영업시간 배치 조회 API<br/>(/internal/places/opening-hours:batchGet)"]
    end

    subgraph AIServer["AI 서버 (FastAPI)"]
        PlaceSelect["place-selection<br/>(취향계산 + 장소조회 + LLM선정)"]
        PhotoGen["photomissions/generate"]
        PhotoVerify["photomissions/verify"]
    end

    subgraph External["외부 API"]
        Places["Google Places API"]
        Maps["Google Maps API<br/>(Directions/Distance Matrix)"]
        LLM["로컬 LLM/VLM<br/>(Qwen2.5 계열)"]
    end

    FE -->|"일정 생성 요청"| Auth
    Auth -->|"place-selection 호출"| PlaceSelect
    PlaceSelect -->|"장소 후보 조회"| Places
    PlaceSelect -->|"영업시간 확인"| OpeningHours
    PlaceSelect -->|"장소 선정"| LLM
    PlaceSelect -->|"선정 결과 반환"| Auth
    Auth -->|"인접 거리/순서 계산"| Route
    Route -->|"실제 도로 거리 조회"| Maps
    Auth -->|"최종 동선"| FE

    FE -->|"미션 생성 요청"| Auth
    Auth -->|"photomissions/generate 호출"| PhotoGen
    PhotoGen -->|"미션 목록"| Auth

    FE -->|"사진 업로드"| Auth
    Auth -->|"photomissions/verify 호출"| PhotoVerify
    PhotoVerify -->|"판정 결과"| Auth
```

### 모듈 책임(domain)과 기능 설명

모듈 | 담당 기능 | 이 모듈로 분리한 이유
-- | -- | --
place-selection | 그룹 취향 계산(결정론적 수식) + 장소 후보 조회(Google Places API) + LLM 기반 장소 선정 | 세 단계 모두 "그룹 취향에 맞는 장소를 고른다"는 하나의 목적을 위한 파이프라인이라 하나의 모듈로 응집시킴. 취향 계산·장소 조회·선정 로직이 서로 강하게 의존해 함께 변경되는 경우가 많아, 나눠두면 오히려 유지보수 시 여러 파일을 오가야 함
photomissions/generate | 확정된 동선을 바탕으로 포토미션 문구 생성 | LLM을 사용하는 생성 작업이라는 공통점이 있으나, 실시간 제약이 낮고 호출 시점이 달라 place-selection과는 별도 엔드포인트로 분리
photomissions/verify | 사진 판정(Vision 모델) | 이미지라는 별도 모달리티를 다루고, VLM이라는 다른 종류의 모델이 필요해 텍스트 전용 모듈과 분리

**모듈 간 인터페이스 설계**

**통신 방식**

Spring과 AI 서버는 HTTP REST API로 통신하며, 내부 서비스 간 호출이므로 사용자 로그인 토큰이 아닌 별도의 내부 서비스 토큰(Bearer)으로 인증한다.

**엔드포인트별 인터페이스**

**1. `POST /place-selection`**

요청

```json
{
  "region": "경주",
  "date_range": { "start": "2026-08-26", "end": "2026-08-26" },
  "members": [
    {
      "user_id": "u_daniel",
      "survey_result": [4, 3, 5, 2, 2, 3, 5, 4, 5, 1, 1, 2, 3, 3, 4],
      "deal_breakers": ["시끄러운_곳", "실내_활동"],
      "must_visit": [{ "place_query": "황리단길" }]
    }
  ]
}
```

응답

```json
{
  "status_code": "...",
  "message": "...",
  "data": {
    "places": [
      {
        "id": "ChIJ...",
        "displayName": { "text": "경주역", "languageCode": "ko" },
        "location": { "latitude": 35.8382, "longitude": 129.2039 },
        "types": ["tourist_attraction", "point_of_interest"],
        "selected_for": [],
        "matched_preferences": []
      }
    ]
  }
}
```

**2. `POST /photomissions/generate`**

요청: `{ "trip_id": "..." }`
응답: `{ "missions": [{ "mission_id": "...", "place_id": "...", "description": "...", "scope": "group" | "individual" }] }`

**3. `POST /photomissions/{mission_id}/verify`**

요청: `{ "image_url": "..." }`
응답: `{ "result": "success" | "retry" | "fail", "match_score": 0.92, "landmark": { "name": "...", "fact": "..." }, "message": "..." }`

**역방향 인터페이스: AI 서버 → Spring**

`GET /internal/places/opening-hours:batchGet` — AI 서버가 place-selection 처리 중 후보 장소들의 영업시간을 일괄 조회하기 위해 Spring에 역으로 요청하는 지점.

**설계 원칙**

- 모든 요청/응답 필드는 가공 없이 원본 데이터를 그대로 전달한다(그룹 취향 벡터 대신 설문 원본 점수, Google Places 원본 필드명 유지 등).
- 각 계층은 자신이 실제로 소비하는 값만 주고받는다(불필요한 개인정보·인증정보는 인터페이스에 포함하지 않음).
- 트리거 종류(최초 생성/재조정)는 Spring 내부에서만 구분하고, AI 서버에는 항상 동일한 형태의 요청만 전달한다.

다음은 4번 항목(모듈화 기대 효과)으로 넘어가면 됨.