# 단계 2: 모델 추론 성능 최적화

## 로컬 모델로 변경이 필요한 지점 우선순위 선정 및 이유

표 167. 로컬 모델 전환 우선순위
우선순위 | 엔드포인트 | 실시간 제약 | GPU 부하 요인 | 선택
-- | -- | -- | -- | --
1 | `photomissions/verify` | 상 | 상 | ✅
2 | `itineraries/generate`, `itineraries/{itinerary_id}/generate` | 상 | 중 | ✅
3 | `photomissions/generate` | 하 | 중 | (후순위)
4 | `itineraries/revalidate` | 하 | 하 | (후순위)

**선정 이유**

1순위 — `photomissions/verify`
  - 실시간 제약: 사용자가 여행 중 사진을 찍고 결과를 기다려야 함.
  - GPU 부하 요인: 이미지 인코딩이 텍스트 모델보다 연산량이 큼. VLM(Vision-Language Model)은 양자화해도 정확도 유지가 까다로움.

2순위 — `itineraries/generate`, `itineraries/{itinerary_id}/generate` (동일 모델 호출 예정)
  - 실시간 제약: 사용자가 버튼을 누르고 화면에서 대기해야 함.
  - GPU 부하 요인: 입력값이 수치화된 취향 벡터이므로 프롬프트 길이는 짧지만, 매번 실시간으로 돌아야 함.

## 제출 항목
- ✅ 기존 모델의 추론 성능 지표 (동일한 조건에서 latency, throughput 확인)
- ✅ 식별된 성능 병목 요소와 그 원인에 대한 분석 내용
- ✅ 적용할 최적화 기법의 구체적 계획
- ✅ 최적화 후 기대 성능 지표 (동일한 조건에서 latency, throughput 비교)

### 제출 항목 1: 기존 모델의 추론 성능 지표

두 엔드포인트 모두 아직 실측 전이므로, "무엇을 어떤 조건으로 측정할지"의 기준선(baseline)을 정의함.

**photomissions/verify**
- 최적화 전 구성: EXIF 필터 없음, 원본 해상도 그대로 인코딩, 프롬프트 캐싱 없음, 순차 처리(배치 없음)
- 측정 조건: 평시(동시 요청 1건), 성수기(동시 요청 30~50건)
- 측정 지표: 평균 latency, p95 latency, throughput

**itineraries/generate, itineraries/{itinerary_id}/generate**
- 최적화 전 구성: 후보 장소 사전 필터링 없음, 캐싱 없음, 순차 처리(배치 없음), few-shot 예시 없음
- 측정 조건: 평시(동시 요청 1건), 특정 시간대 집중(동시 요청 20~30건)
- 측정 지표: 평균 latency, p95 latency, throughput, 구조화 출력 1차 성공률

두 엔드포인트 모두 실측값은 TBD 상태이며, 프로파일링 코드(제출 항목 2 참고)를 이 기준선 구성에 적용해 실제 수치를 채울 예정임.

---

### 제출 항목 2: 식별된 성능 병목 요소와 그 원인에 대한 분석

**측정 구간 정의**

| 엔드포인트 | 측정 구간 |
|---|---|
| photomissions/verify | EXIF 확인 → 이미지 전처리(인코딩) → 모델 추론(prefill+decode) → 응답 반환 |
| itineraries/generate 계열 | 후보 장소 조회 → 프롬프트 구성 → 모델 추론(prefill+decode) → 구조화 출력 파싱 → 응답 반환 |

측정 방법은 두 엔드포인트 공통으로, 각 구간 전후에 `time.perf_counter()`를 삽입해 로그로 수집함(별도 APM 도구 불필요).

**예상 병목과 원인**

| 엔드포인트 | 예상 병목 | 원인 |
|---|---|---|
| photomissions/verify | 이미지 전처리(인코딩) 또는 모델 추론(decode) | 인코딩: 원본 해상도가 커서 이미지 인코더 통과 시간 증가. decode: 응답 텍스트가 순차 생성되는 구조적 특성 |
| itineraries/generate 계열 | 모델 추론(decode) 또는 구조화 출력 파싱 | decode: 장소 목록+설명 문구까지 생성해 출력 토큰 수가 많음. 파싱: 형식 불일치 시 내부 재시도 발생 가능 |

두 엔드포인트 공통으로, 외부 요인(TourAPI/Google Places 응답 지연, 프롬프트 길이)과 모델 내부 요인(decode 속도)이 병목 후보로 겹치며, 실측 후 어느 쪽이 실제 지배적인 병목인지 확정할 예정임.

---

### 제출 항목 3: 적용할 최적화 기법의 구체적 계획

**공통 적용 기법**

| 기법 | photomissions/verify | itineraries/generate 계열 |
|---|---|---|
| 로컬 모델 | Qwen2.5-VL-7B-Instruct (GGUF Q4_K_M) | Qwen2.5-7B-Instruct (GGUF Q4_K_M) |
| 파인튜닝 | 보류 — 사용자 데이터 부재로 zero-shot 우선, 데이터 축적 후 착수 | 보류 — 동일 사유 |
| 동적 배치 | 대기창 50~200ms, 성수기 저녁 시간대 집중 대응 | 대기창 50~200ms, 특정 요일·시간대(평일 저녁, 주말) 집중 대응 |

**엔드포인트별 고유 기법**

photomissions/verify
- EXIF GPS 우선 필터: GPS 있으면 좌표 비교만으로 장소 인식 완료, VLM 호출 자체를 생략(가장 비용이 큰 경로를 필요한 경우에만 사용)
- 이미지 리사이즈: 인코딩 병목 대응
- 프롬프트 캐싱(System Prompt): prefill 병목 대응
- 출력 형식 강제: decode 병목 대응(생성 토큰 수 최소화)

itineraries/generate, itineraries/{itinerary_id}/generate
- 후보 장소 캐싱(지역+카테고리): 외부 API 응답 지연 대응
- 후보군 사전 필터링(카테고리 상위 N개): 프롬프트 길이 축소
- 구조화 출력: LangChain/LangGraph `with_structured_output` 사용, 필요 시 GBNF로 전환
- Few-shot 예시 추가: 구조화 출력 1차 성공률 개선

---

### 제출 항목 4: 최적화 후 기대 성능 지표

**photomissions/verify**

| 시나리오 | 항목 | 최적화 전 | 최적화 후 | 개선율 |
|---|---|---|---|---|
| 평시 | 평균 latency | TBD | TBD | TBD |
| 평시 | p95 latency | TBD | TBD | TBD |
| 성수기 | throughput | TBD | TBD | TBD |
| 성수기 | 평균 latency | TBD | TBD | TBD |

참고: EXIF 있음/없음 케이스도 별도로 나눠서 측정(1차 필터 효과 검증용)

**itineraries/generate, itineraries/{itinerary_id}/generate**

| 시나리오 | 항목 | 최적화 전 | 최적화 후 | 개선율 |
|---|---|---|---|---|
| 평시 | 평균 latency | TBD | TBD | TBD |
| 평시 | 구조화 출력 1차 성공률 | TBD | TBD | TBD |
| 특정 시간대 집중 | throughput | TBD | TBD | TBD |
| 특정 시간대 집중 | 평균 latency | TBD | TBD | TBD |

모든 TBD 값은 제출 항목 1~2의 기준선 구성과 제출 항목 3의 최적화 기법을 실제 코드로 구현한 뒤, 동일 테스트 데이터(사진·미션 세트, 취향 데이터·장소 세트)로 최적화 전/후를 각각 측정해 채울 예정임.