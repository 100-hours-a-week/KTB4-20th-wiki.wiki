# 플랜잇(PlanIt) Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](https://github.com/100-hours-a-week/KTB4-20th-FE)

<br />

## 목차

> - [프로젝트 개요](#프로젝트-개요)
> - [기술 스택 및 버전](#기술-스택-및-버전)
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 프로젝트 개요

PlanIt 프론트엔드는 여행방 생성, 참여자 취향 조사, AI 여행 일정 확인, 날씨 및 알림 기능을 사용자에게 제공하는 웹 애플리케이션이다.

React 기반의 단일 페이지 애플리케이션(SPA)으로 구성하며, Spring Boot 백엔드가 제공하는 REST API를 Axios로 호출한다. 요청과 응답 데이터는 JSON을 사용한다.

```text
React Frontend
    ↓ Axios HTTP 요청
Spring Boot REST API
    ↓
MySQL
```
<br />

## 기술 스택 및 버전

### 개발 환경

| 구분 | 기술 | 현재 버전 | 비고 |
| --- | --- | --- | --- |
| 개발·빌드 런타임 | Node.js | 24 LTS | Vite 개발 서버·패키지 설치·빌드에 필요하며 `.nvmrc`로 고정 |
| 패키지 관리자 | npm | 11.13.0 | `package-lock.json` 사용 |
| 언어 | TypeScript | 7.0.2 | strict 모드 사용 |
| UI 문법 | TSX | React TSX | 컴포넌트 파일 확장자 `.tsx` 사용 |
| 스타일 | CSS | CSS Modules | 컴포넌트별 `.module.css` 사용 |

### 주요 라이브러리

| 구분 | 기술 | 현재 설치 버전 | 역할 |
| --- | --- | --- | --- |
| UI 라이브러리 | React | 19.3.0 | 컴포넌트 기반 사용자 화면 구성 |
| DOM 렌더링 | React DOM | 19.3.0 | React 컴포넌트를 브라우저 DOM에 렌더링 |
| 빌드 도구 | Vite | 8.3.0 | 개발 서버, 모듈 변환, 프로덕션 빌드 |
| Vite 플러그인 | `@vitejs/plugin-react` | 6.1.1 | TSX 변환과 React Fast Refresh 지원 |
| 라우팅 | React Router DOM | 7.18.4 | URL 경로와 페이지 컴포넌트 연결 |
| HTTP 통신 | Axios | 1.20.0 | Spring Boot REST API 호출 |
| 정적 코드 검사 | oxlint | 1.83.0 | TypeScript와 React 코드 규칙 검사 |
| 코드 포맷 | Prettier | 3.9.6 | TypeScript, TSX, CSS 코드 스타일 통일 |
| 타입 검사 | TypeScript Compiler | 7.0.2 | `npm run typecheck` 및 빌드 전 타입 검사 |

React 타입 패키지인 `@types/react`와 `@types/react-dom`을 사용해 컴포넌트, Hooks 및 DOM API의 타입을 검사한다.

Node.js는 Vite 개발 서버, npm 패키지 설치, TypeScript 타입 검사와 빌드에 필요하다. 운영 배포물이 정적 파일인 경우 배포 서버에서 Node.js 애플리케이션을 별도로 실행할 필요는 없다.
<br />

## 개발 일정

전체 개발 기간은 2026년 8월 24일부터 2026년 11월 16일까지다.

| 기간 | 주요 작업 | 상태 |
| --- | --- | --- |
| 2026.08.24 ~ 2026.09.16 | 요구사항 분석, 화면 및 ERD 검토 | 진행 완료 |
| 2026.09.17 ~ 2026.11.16 | 개발 환경 구성 및 프론트엔드 개발 | 진행 중 |

일정은 백엔드 API 제공 시점과 진행 상황에 따라 조정한다.

<br />

## 컨벤션 룰

### 코드 컨벤션

#### 네이밍 규칙

| 항목 | 규칙 | 예시 |
| --- | --- | --- |
| React 컴포넌트 | PascalCase | `TripCard` |
| 페이지·컴포넌트 폴더 | PascalCase | `Home/` |
| 컴포넌트 파일 | PascalCase + `.tsx` | `TripCard.tsx` |
| CSS Module 파일 | 컴포넌트명 + `.module.css` | `TripCard.module.css` |
| 변수·함수 | camelCase | `tripList` |
| 커스텀 훅 | `use` + PascalCase | `useWindowSize` |
| API 파일 | 기능명 + `Api.ts` | `tripApi.ts` |
| 서버 응답 데이터 | 백엔드 응답 필드명 유지 | `tripId` |

#### Prettier

| 옵션 | 값 | 설명 |
| --- | --- | --- |
| `trailingComma` | `all` | 가능한 위치에 후행 쉼표 사용 |
| `tabWidth` | `2` | 들여쓰기 2칸 |
| `semi` | `true` | 문장 끝 세미콜론 사용 |
| `singleQuote` | `true` | TypeScript 문자열에 작은따옴표 사용 |
| `printWidth` | `100` | 한 줄 최대 100자 |
| `arrowParens` | `always` | 화살표 함수 인자에 괄호 사용 |

포맷 적용 명령어:

```bash
npm run format
```

#### oxlint

이 프로젝트는 ESLint 대신 TypeScript 구문을 지원하는 oxlint를 사용한다. 타입 오류는 TypeScript Compiler로 별도 검사한다.

| 항목 | 설정 내용 |
| --- | --- |
| 설정 파일 | `.oxlintrc.json` |
| 플러그인 | `react`, `oxc` |
| React Hooks 규칙 | `react/rules-of-hooks`: error |
| Fast Refresh 관련 규칙 | `react/only-export-components`: warn |
| 검사 명령어 | `npm run lint` |

### Git 브랜치 전략

간단한 Git-flow 전략을 사용한다.

#### 기본 브랜치

| 브랜치 | 설명 |
| --- | --- |
| `master` | 배포 가능한 안정 버전 |
| `develop` | 평소 개발의 기준이 되는 브랜치 |

#### 작업 브랜치

| 작업 | 네이밍 패턴 | 예시 |
| --- | --- | --- |
| 기능 추가 | `feature/기능명` | `feature/kakao-login` |
| 버그 수정 | `fix/수정명` | `fix/login-redirect` |
| 리팩토링 | `refactor/대상명` | `refactor/api-client` |
| 배포 준비 | `release/버전` | `release/1.0.0` |
| 긴급 수정 | `hotfix/수정명` | `hotfix/oauth-error` |

기능 개발은 `develop`에서 작업 브랜치를 생성한다.

```bash
git switch develop
git pull origin develop
git switch -c feature/kakao-login
```

개발이 끝나면 작업 브랜치를 원격 저장소에 올리고 `develop`을 대상으로 Pull Request를 생성한다.

```bash
npm run lint
npm run build
git add .
git commit -m "feat: 카카오 로그인 구현"
git push -u origin feature/kakao-login
```

Pull Request는 해당 기능을 개발하지 않은 팀원이 리뷰하고, 승인 후 merge한다. 공유 브랜치인 `master`와 `develop`에는 직접 기능 코드를 push하지 않는다.

### 커밋 메시지

커밋 메시지는 `유형: 변경 내용` 형식으로 작성한다.

| 유형 | 설명 | 예시 |
| --- | --- | --- |
| `feat` | 기능 추가 | `feat: 여행방 생성 화면 구현` |
| `fix` | 버그 수정 | `fix: 로그인 리다이렉트 오류 수정` |
| `docs` | 문서 수정 | `docs: 실행 방법 추가` |
| `style` | 동작 변경 없는 UI·스타일 수정 | `style: 여행방 카드 간격 수정` |
| `refactor` | 기능 변경 없는 코드 구조 개선 | `refactor: API 요청 함수 분리` |
| `test` | 테스트 추가·수정 | `test: 여행방 폼 테스트 추가` |
| `chore` | 환경 설정·패키지 등 기타 작업 | `chore: 프론트엔드 개발 환경 초기 설정` |
| `design` | 디자인 시스템 및 디자인 리소스 변경 | `design: 공통 컬러 토큰 변경` |
| `comment` | 주석 추가·수정 | `comment: 인증 처리 설명 추가` |
| `rename` | 파일·폴더·변수 이름 변경 | `rename: 여행 목록 컴포넌트 이름 변경` |
| `remove` | 코드·파일 제거 | `remove: 사용하지 않는 이미지 제거` |
| `BREAKING CHANGE` | 호환되지 않는 주요 변경 | `BREAKING CHANGE: API 응답 처리 방식 변경` |
| `HOTFIX` | 배포 버전의 긴급 수정 | `HOTFIX: 로그인 불가 오류 수정` |

하나의 커밋에는 하나의 의미 있는 변경을 담는다.

### Pull Request 컨벤션

PR 제목은 `태그 - 작업 내용` 형식으로 작성한다.

```text
Feature - 카카오 로그인 구현
Design - 여행방 생성 화면 UI 구현
Fix - 로그인 후 이동 경로 수정
```

| 태그 | 의미 |
| --- | --- |
| `Feature` | 기능 추가 |
| `Fix` | 버그 수정 |
| `Design` | UI·스타일 수정 |
| `Refactor` | 코드 구조 개선 |
| `Performance` | 성능 개선 |
| `Remove` | 코드·파일 제거 |
| `Hotfix` | 배포 버전 긴급 수정 |
| `Revert` | 변경 사항 되돌리기 |
| `Merge` | 브랜치 병합 |
| `Comment` | 주석 추가·수정 |

PR 본문에는 다음 내용을 작성한다.

- 작업 목적
- 주요 변경 사항
- 확인 방법
- 관련 화면 캡처 또는 영상
- 리뷰어가 확인해야 할 사항

<br />

## 트러블 슈팅

문제가 발생하면 다음 내용을 기록한다.

1. 발생한 문제와 오류 메시지
2. 문제가 발생한 환경과 재현 방법
3. 확인한 원인
4. 적용한 해결 방법
5. 해결 과정에서 얻은 내용

<br />

## 사용 라이브러리

| 라이브러리 | 역할 |
| --- | --- |
| React 19.3.0 | 사용자 인터페이스 구성 |
| React DOM 19.3.0 | React 컴포넌트를 브라우저 DOM에 렌더링 |
| TypeScript 7.0.2 | 정적 타입 검사와 TSX 작성 |
| React Router DOM 7.18.4 | URL 경로와 페이지 컴포넌트 연결 |
| Axios 1.20.0 | Spring Boot REST API 호출 및 공통 요청·응답 처리 |
| Vite 8.3.0 | 개발 서버와 프로덕션 빌드 제공 |
| `@vitejs/plugin-react` 6.1.1 | Vite의 React TSX 및 Fast Refresh 지원 |
| oxlint 1.83.0 | TypeScript와 React 코드 정적 검사 |
| Prettier 3.9.6 | TypeScript, TSX, CSS 코드 포맷 통일 |

새로운 라이브러리를 추가하면 사용 목적과 함께 이 표를 갱신한다.

<br />

## 디자인 시스템

최종 디자인 기준은 `DESIGN.md`를 선정한 후 확정한다. 현재 `src/styles/variables.css`에는 초기 개발을 위한 임시 디자인 토큰이 정의돼 있다.

### 컬러 시스템

| 토큰 | 현재 값 | 용도 |
| --- | --- | --- |
| `--color-primary` | `#2563eb` | 기본 강조 색상 |
| `--color-primary-dark` | `#1d4ed8` | 강조 색상의 진한 상태 |
| `--color-text` | `#1f2024` | 기본 텍스트 |
| `--color-text-muted` | `#6b7280` | 보조 텍스트 |
| `--color-background` | `#ffffff` | 전체 배경 |
| `--color-surface` | `#f5f6f8` | 카드 및 구분 영역 |
| `--color-border` | `#e2e4e8` | 테두리 |
| `--color-danger` | `#dc2626` | 오류 및 위험 상태 |
| `--color-success` | `#16a34a` | 성공 상태 |

위 색상은 최종 PlanIt 컬러 시스템이 확정되면 변경한다.

### 폰트 시스템

기본 글꼴 설정은 다음과 같다.

```css
font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

Pretendard 파일 또는 웹폰트는 아직 연결되지 않았다. 최종 디자인 시스템 확정 시 폰트 제공 방식과 굵기를 함께 정한다.

| 토큰 | 값 |
| --- | --- |
| `--font-size-sm` | `0.875rem` |
| `--font-size-base` | `1rem` |
| `--font-size-lg` | `1.125rem` |
| `--font-size-xl` | `1.5rem` |
| `--font-size-2xl` | `2rem` |

### 간격 및 레이아웃

간격은 4px 단위를 기준으로 4, 8, 12, 16, 24, 32, 48, 64px을 사용한다. 콘텐츠 최대 너비의 초기값은 `1200px`이다.

### 컴포넌트 구조

- 페이지 단위 컴포넌트: `src/pages/`
- 여러 화면에서 재사용하는 컴포넌트: `src/components/`
- 페이지 및 컴포넌트 스타일: 같은 폴더의 `.module.css`
- 전역 스타일: `src/styles/global.css`
- 공통 디자인 토큰: `src/styles/variables.css`

공통 UI 컴포넌트는 디자인 시스템 확정 후 버튼, 입력창, 모달, 카드 순서로 추가할 예정이다.

<br />

## 배포 환경 및 CI/CD 파이프라인

현재 배포 환경과 CI/CD 도구는 정해지지 않았다.

배포 환경이 결정되면 다음 내용을 추가한다.

- 개발·운영 환경별 프론트엔드 URL
- 운영 API 주소와 환경 변수 관리 방식
- 빌드 및 배포 플랫폼
- GitHub Actions 실행 조건
- lint, build 및 테스트 자동 검사
- 배포 실패 시 롤백 방식

현재 프로덕션 빌드 명령어는 다음과 같다.

```bash
npm run build
```

빌드 결과는 `dist/`에 생성되며 Git에는 포함하지 않는다.

<br />

## 코드 품질 관리 도구

| 도구 | 역할 | 명령어 |
| --- | --- | --- |
| TypeScript Compiler | 타입 오류 검사 | `npm run typecheck` |
| oxlint | TypeScript·React 코드 오류 및 규칙 위반 검사 | `npm run lint` |
| Prettier | TypeScript·TSX·CSS 포맷 통일 | `npm run format` |
| Vite build | 타입 검사, 모듈 변환과 프로덕션 빌드 검증 | `npm run build` |
| Pull Request 리뷰 | 기능 동작과 코드 구조 검토 | GitHub PR |

코드 변경을 완료하기 전에 최소한 다음 명령을 실행한다.

```bash
npm run lint
npm run typecheck
npm run build
```
<br />

## 테스트 전략

현재 자동 테스트 도구는 도입하지 않았다. 초기 단계에서는 lint, build 및 수동 화면 확인으로 기본 품질을 검사한다.

| 구분 | 현재 방법 | 향후 계획 |
| --- | --- | --- |
| 타입 검사 | TypeScript Compiler | strict 모드 유지 |
| 정적 검사 | oxlint | 지속 사용 |
| 빌드 검사 | Vite production build | CI에서 자동 실행 예정 |
| 컴포넌트 테스트 | 미설정 | 테스트 도구 선정 후 도입 예정 |
| API 연동 테스트 | 브라우저에서 수동 확인 | 인증·여행방 등 핵심 흐름 자동화 검토 |
| E2E 테스트 | 미설정 | 주요 사용자 흐름을 대상으로 도입 검토 |

