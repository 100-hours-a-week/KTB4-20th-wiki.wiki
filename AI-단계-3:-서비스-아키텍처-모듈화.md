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
- 🚧 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램 (모델 모듈/서비스와 다른 구성 요소를 명확히 표시)
- 🚧 각 모듈의 책임(domain)과 기능에 대한 설명 (담당하는 기능, 모듈로 분리한 이유)
- 🚧 모듈 간 인터페이스 설계 내용 (API 명세, 데이터 포맷, 통신 방식 등)
- 🚧 모듈화로 기대되는 효과와 장점에 대한 정리 (팀 서비스의 개발 및 운영 측면에서의 이점)
- 🚧 모듈화된 설계의 서비스 시나리오에 부합하다는 점을 설명하는 근거 제시

---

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

**다이어그램 구성 설명**

- AI 서버가 영업시간을 확인하려고 Spring의 내부 API(`opening-hours:batchGet`)를 역으로 호출하는 지점이 있음 — AI→Spring 방향의 유일한 예외
- 최단 경로 계산은 Spring이 담당하며, 이때만 Google Maps API를 직접 호출함(AI 서버는 Google Maps를 호출하지 않음)
- AI 서버 엔드포인트는 총 3개: `place-selection`(취향 계산부터 장소 선정까지 통합), `photomissions/generate`, `photomissions/verify`