# 플랜잇(PlanIt) AI Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](https://github.com/100-hours-a-week/KTB4-20th-AI)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
|2026.08.24 ~ 2026.11.16| 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 문자 인코딩
end_of_line | lf | 줄바꿈 문자
indent_style | space | 들여쓰기 방식
insert_final_newline | true | 파일 끝 개행 추가
trim_trailing_whitespace | true | 줄 끝 공백 제거
max_line_length | 88 | 최대 줄 길이

### 2. Ruff 설정
 
항목 | 규칙
-- | --
클래스명 | PascalCase
변수명 및 메서드명 | snake_case
상수명 | UPPER_SNAKE_CASE
모듈명 | snake_case (소문자)
탭 사용 | space 사용 (탭 미사용)
줄 바꿈 | LF
최대 라인 길이 | 88
들여쓰기 | 4칸
연산자 배치 | 연산자 앞뒤 공백 1칸
import 순서 | 표준 → 서드파티 → 로컬 (isort)
주석 스타일 | # 뒤 공백 1칸

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 `type: message` 형식을 따르며, 아래 규칙을 따릅니다. **  

**제목 규칙**

- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.
- scope는 변경이 발생한 모듈명을 적습니다 (예: rag_core, 결과기).
- `(#이슈번호)`는 이슈와 연결될 때만 붙이는 선택사항입니다.


타입 | 설명
-- | --
feat | 기능 구현
fix | 버그 수정
refactor | 동작 변경 없는 구조 개선
docs | 문서 작성
chore | 설정·환경 등 잡무
test | 테스트 코드
build | 패키지·라이브러리 설치 등

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 검색 로직 구현 (#12)

벡터 검색 결과 상위 k개 반환 기능 추가

</code></pre>

### 4. 추가 규칙
 
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식(<code>type: message</code>)을 따르며, 여러 커밋을 대표하는 요약으로 작성합니다.</li>
<li>여러 type이 섞인 경우 PR의 주된 목적에 해당하는 type을 채택합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
<li>커밋 전 Ruff를 실행합니다 (<code>ruff check --fix .</code> 후 <code>ruff format .</code>).</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> ERD 이미지 또는 링크 삽입

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>
