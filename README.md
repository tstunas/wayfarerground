# 길손마당(Wayfarerground)

![Status](https://img.shields.io/badge/status-planning-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-planned-4169E1.svg)
![Prisma](https://img.shields.io/badge/Prisma-planned-2D3748.svg)

길손마당(Wayfarerground)은 일본 Shift-JIS 문자셋 기반 아스키 아트를 연재하거나 잡담하는 게시판 사이트입니다.

## 문서

[MVP 범위](docs/mvp.md)

## 저장소 소개

첫 버전은 로그인 없는 공개 게시판 경험에 집중합니다. 사용자는 게시판을 선택해 스레드를 만들고, 스레드 상세에서 답글을 작성하며, Shift-JIS 아스키 아트를 읽기 좋은 형태로 볼 수 있어야 합니다.

| 항목        | 내용                                                                       |
| ----------- | -------------------------------------------------------------------------- |
| 서비스 목적 | 일본 Shift-JIS 문자셋 기반 아스키 아트를 가지고 연재하거나 잡담하는 사이트 |
| 주요 사용자 | Shift-JIS 아스키 아트 문화를 좋아하는 독자와 커뮤니티 이용자               |
| 정보 구조   | 게시판, 스레드, 답글 구조                                                  |
| 기본 게시판 | 앵커판, OR판, 테스트판                                                     |
| 랜딩 페이지 | 모든 게시판의 스레드를 시간 역순으로 표시                                  |

## 라이브러리 기술 스택

| 영역               | 선택                                 |
| ------------------ | ------------------------------------ |
| 프레임워크         | Next.js                              |
| 데이터베이스       | PostgreSQL                           |
| ORM                | Prisma 최신 버전                     |
| 유틸 함수          | es-toolkit                           |
| 클라이언트 상태    | Zustand                              |
| 서버 상태/API 캐시 | TanStack Query                       |
| 타입 검증          | Zod                                  |
| 환경변수 관리      | @t3-oss/env-nextjs                   |
| 폼 관리            | React Hook Form                      |
| 날짜 처리          | date-fns                             |
| 알림 토스트        | Sonner                               |
| UI 컴포넌트        | shadcn/ui                            |
| 아이콘             | Lucide React                         |
| 스타일             | SCSS, Tailwind CSS                   |
| 트립코드           | 2ch-trip                             |
| 이미지 업로드      | @google-cloud/storage                |
| 인증               | Auth.js / NextAuth                   |
| 실시간 통신        | Socket.IO                            |
| 유닛 테스트        | Vitest, React Testing Library        |
| E2E 테스트         | Playwright                           |
| 코드 품질          | ESLint, Prettier, Husky, lint-staged |

## 기능 개발 현황

| 완료 | 항목          | 상태    |
| ---- | ------------- | ------- |
| ⬜   | 준비 작업     | 진행 중 |
| ⬜   | 실제 MVP 구현 | 미구현  |

## 개발

```bash
npm install
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 개발 서버를 확인합니다.

## 폴더 구조

앱 코드는 `src` 아래에 배치합니다. Next.js App Router는 `src/app`을 사용하고, 공통 UI는 `src/components`, 공통 유틸리티는 `src/lib`, 도메인 단위 기능은 `src/features`, 서버 전용 코드는 `src/server`, 데이터베이스 접근 코드는 `src/db`에 둡니다. Prisma 스키마와 마이그레이션은 Prisma CLI 기본 흐름을 유지하기 위해 최상단 `prisma` 디렉터리에 둡니다.

## 테스트

```bash
npm run lint
npm run test:unit
npm run build
npm run test:e2e
```

Playwright E2E 테스트는 빌드된 앱을 `npm run start`로 실행해 검증합니다.
