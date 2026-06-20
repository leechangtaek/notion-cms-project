# 개인 개발 블로그 (Notion CMS) 개발 로드맵

Notion을 CMS로 활용하여 글 작성 즉시 블로그에 자동 반영되는 개인 기술 블로그를 구축합니다.

## 개요

**개인 개발 블로그**는 기술 블로그를 운영하는 1인 개발자를 위한 **Notion 기반 헤드리스 CMS 블로그**로 다음 기능을 제공합니다:

- **Notion 글 목록 조회 (F001)**: Notion API로 '발행됨' 상태 글만 가져와 발행일 내림차순 목록 렌더링
- **글 상세 페이지 렌더링 (F002)**: Notion 페이지 블록을 HTML로 변환하여 본문 표시 (코드 하이라이팅, 목차 포함)
- **카테고리 필터링 (F003)**: Notion Category 필드 기준으로 카테고리별 글 목록 필터링
- **키워드 검색 (F004)**: 글 제목 기준 클라이언트 사이드 실시간 필터링
- **반응형 레이아웃 (F005)**: 모바일 1열 / 태블릿 2열 / 데스크탑 3열 그리드 대응
- **Notion API 연동 (F010)**: 환경 변수 기반 API 키 및 데이터베이스 ID 관리, SSG/ISR로 API 호출 최소화
- **글 메타데이터 표시 (F011)**: 제목, 발행일, 카테고리, 태그 표시

### 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack), React 19.1.0, TypeScript 5
- **Styling/UI**: TailwindCSS v4, shadcn/ui (new-york), Lucide React
- **CMS**: @notionhq/client 2.x, notion-to-md (선택적)
- **폼/검증**: React Hook Form 7.x, Zod 4.x
- **코드 하이라이팅**: shiki 또는 rehype-highlight
- **배포**: Vercel

## 개발 워크플로우

1. **작업 계획**
   - 기존 코드베이스를 학습하고 현재 상태를 파악
   - 새로운 작업을 포함하도록 `ROADMAP.md` 업데이트
   - 우선순위 작업은 마지막 완료된 작업 다음에 삽입

2. **작업 생성**
   - 기존 코드베이스를 학습하고 현재 상태를 파악
   - `/tasks` 디렉토리에 새 작업 파일 생성
   - 명명 형식: `XXX-description.md` (예: `001-setup.md`)
   - 고수준 명세서, 관련 파일, 수락 기준, 구현 단계 포함
   - **API/비즈니스 로직 작업 시 "## 테스트 체크리스트" 섹션 필수 포함 (Playwright MCP 테스트 시나리오 작성)**
   - 예시를 위해 `/tasks` 디렉토리의 마지막 완료된 작업 참조. 현재 작업이 `008`이라면 `007`과 `006`을 예시로 참조
   - 완료된 작업 파일은 체크된 박스와 변경 사항 요약을 포함. 새 작업은 빈 박스와 변경 사항 요약이 없어야 함. 초기 상태 샘플로 `000-sample.md` 참조

3. **작업 구현**
   - 작업 파일의 명세서를 따름
   - 기능과 기능성 구현
   - **Notion API 연동 및 비즈니스 로직 구현 시 Playwright MCP로 테스트 수행 필수**
   - 각 단계 후 작업 파일 내 단계 진행 상황 업데이트
   - 구현 완료 후 Playwright MCP를 사용한 E2E 테스트 실행
   - 테스트 통과 확인 후 다음 단계로 진행
   - `npm run check-all` 및 `npm run build` 통과 확인
   - 각 단계 완료 후 중단하고 추가 지시를 기다림

4. **로드맵 업데이트**
   - 로드맵에서 완료된 작업을 ✅로 표시

## 개발 단계

### Phase 1: 프로젝트 초기 설정 및 골격 구축 (1-2일)

> **목표**: 전체 라우트 구조, 빈 페이지 골격, Notion 연동 환경, 타입 정의를 우선 완성
> **의존성**: 없음 (시작 지점)

- **Task 001: 프로젝트 구조 및 라우팅 골격 설정** - 우선순위
  - 스타터 잔여 코드 정리 (login/signup, hero/features/cta 등 데모 코드 제거)
  - App Router 라우트 구조 생성: `/` (홈), `/posts/[slug]` (글 상세), `/category/[category]` (카테고리)
  - 모든 주요 페이지의 빈 껍데기 파일 생성 (`src/app/page.tsx`, `src/app/posts/[slug]/page.tsx`, `src/app/category/[category]/page.tsx`)
  - 루트 레이아웃(`src/app/layout.tsx`)에 Header/Footer 골격 배치
  - 로딩/에러/낫파운드 경계 파일 골격 생성 (`loading.tsx`, `error.tsx`, `not-found.tsx`)
  - **완료 기준**: 모든 라우트가 빈 페이지로 정상 접근, `npm run build` 성공
  - **예상 소요**: 0.5일

- **Task 002: Notion API 연동 환경 구축 (F010)**
  - `@notionhq/client` 패키지 설치
  - 환경 변수 구성: `NOTION_API_KEY`, `NOTION_DATABASE_ID` (`.env.local`, `.env.example`)
  - `src/lib/env.ts`에 Zod 기반 환경 변수 스키마 검증 추가
  - `src/lib/notion/client.ts`에 Notion 클라이언트 싱글톤 초기화
  - Notion 데이터베이스 연결 검증용 헬스 체크 스크립트 작성
  - **완료 기준**: 환경 변수 누락 시 빌드 타임 에러 발생, Notion 클라이언트로 DB 쿼리 1회 성공
  - **예상 소요**: 0.5일
  - **의존성**: Task 001

- **Task 003: 타입 정의 및 데이터 모델 설계 (F011)**
  - `src/types/notion.ts`에 `NotionPost` 인터페이스 정의 (id, title, category, tags, published, status, slug)
  - `NotionBlock` 인터페이스 정의 (id, type, content, parent_id, children)
  - Notion API 원본 응답 → 도메인 모델 매핑 타입 정의
  - 카테고리/태그 등 select 필드 타입 정의
  - **완료 기준**: 타입 정의 완료, `npm run typecheck` 통과
  - **예상 소요**: 0.5일
  - **의존성**: Task 001

### Phase 2: 공통 모듈 및 UI 개발 (더미 데이터 활용) (2-3일)

> **목표**: Notion API 공통 함수, 공통 컴포넌트, 더미 데이터로 모든 페이지 UI 완성
> **의존성**: Phase 1 완료. UI 작업(Task 005, 006)은 더미 데이터로 백엔드와 병렬 진행 가능

- **Task 004: Notion API 공통 함수 구현 (F010, F001)**
  - `src/lib/notion/posts.ts`에 데이터 조회 함수 구현
  - `getPublishedPosts()`: Status가 '발행됨'인 글 발행일 내림차순 조회
  - `getPostBySlug(slug)`: 단일 글 메타데이터 조회
  - `getPostBlocks(pageId)`: 글 본문 블록(중첩 포함) 조회
  - `getCategories()`: 전체 카테고리 목록 동적 추출
  - Notion API 원본 응답을 `NotionPost` 도메인 모델로 변환하는 매퍼 구현
  - ISR/`revalidate` 캐싱 전략 적용으로 API 호출 최소화
  - **완료 기준**: 각 함수가 실제 Notion DB에서 올바른 데이터 반환
  - **예상 소요**: 1일
  - **의존성**: Task 002, Task 003
  - **테스트**: Playwright MCP로 데이터 페칭 결과 화면 반영 검증

- **Task 005: 공통 컴포넌트 라이브러리 구현 (F011, F005)**
  - 더미 데이터 유틸리티 작성 (`src/lib/dummy-data.ts`) - Notion 연동 전 UI 개발용
  - `Header` 컴포넌트: 로고(→홈), 홈 메뉴, 동적 카테고리 메뉴 (`src/components/layout/header.tsx`)
  - `Footer` 컴포넌트 정비 (`src/components/layout/footer.tsx`)
  - `PostCard` 컴포넌트: 제목, 카테고리 Badge, 태그, 발행일, 본문 미리보기 (shadcn Card/Badge 활용)
  - `PostGrid` 컴포넌트: 모바일 1열 / 태블릿 2열 / 데스크탑 3열 반응형 그리드 (F005)
  - `EmptyState` 컴포넌트: 글 없을 때 빈 상태 메시지
  - **완료 기준**: 더미 데이터로 컴포넌트가 모든 뷰포트에서 정상 렌더링
  - **예상 소요**: 1일
  - **의존성**: Task 003

- **Task 006: 모든 페이지 UI 완성 (더미 데이터) (F005, F011)**
  - 홈 페이지 UI: PostGrid + 검색창 영역 (더미 데이터)
  - 글 상세 페이지 UI: 제목/메타 정보 영역 + 본문 영역 + 목차 자리 + 뒤로가기 (더미 데이터)
  - 카테고리 페이지 UI: 카테고리명/글 개수 헤더 + PostGrid (더미 데이터)
  - 반응형 디자인 및 모바일 최적화 검증 (글 상세 max-width 읽기 레이아웃)
  - 전체 네비게이션 플로우 연결 (홈 ↔ 상세 ↔ 카테고리)
  - **완료 기준**: 더미 데이터로 전체 사용자 플로우 체험 가능, 모바일/태블릿/데스크탑 정상
  - **예상 소요**: 1일
  - **의존성**: Task 005
  - **테스트**: Playwright MCP로 반응형 레이아웃 및 페이지 간 네비게이션 검증

### Phase 3: 핵심 기능 구현 (Notion 연동) (3-4일)

> **목표**: 더미 데이터를 실제 Notion API로 교체, 본문 블록 렌더링 구현
> **의존성**: Phase 2 완료

- **Task 007: 블로그 글 목록 페이지 연동 (F001, F011)** - 우선순위
  - 홈 페이지 더미 데이터를 `getPublishedPosts()` 실제 호출로 교체
  - 발행일 내림차순 정렬 및 메타데이터(제목/카테고리/태그/발행일/미리보기) 바인딩
  - `loading.tsx` 스켈레톤 UI 연결, 데이터 없을 때 EmptyState 처리
  - ISR `revalidate` 설정으로 글 작성 후 자동 반영 확인
  - **완료 기준**: 실제 Notion 글이 홈 페이지에 정렬되어 표시
  - **예상 소요**: 0.5일
  - **의존성**: Task 004, Task 006
  - **테스트**: Playwright MCP로 글 목록 렌더링, 정렬 순서, 빈 상태 시나리오 검증

- **Task 008: Notion 컨텐츠 렌더링 엔진 구현 (F002)**
  - 코드 하이라이팅 라이브러리 설치 (shiki 또는 rehype-highlight)
  - Notion 블록 타입별 렌더러 구현: 제목(H1-H3), 단락, 글머리표/번호 목록, 코드 블록, 이미지, 인용구, 구분선
  - 중첩 블록(children) 재귀 렌더링 처리
  - 코드 블록 언어별 하이라이팅 + 복사 버튼 구현
  - 이미지 최적화 (`next/image`) 및 외부 도메인 허용 설정 (`next.config.ts`)
  - **완료 기준**: 모든 주요 블록 타입이 올바른 HTML로 렌더링, 코드 복사 동작
  - **예상 소요**: 1.5일
  - **의존성**: Task 004
  - **테스트**: Playwright MCP로 각 블록 타입 렌더링 및 코드 복사 버튼 동작 검증

- **Task 009: 블로그 글 상세 페이지 연동 (F002, F011)**
  - `getPostBySlug()` + `getPostBlocks()`로 상세 페이지 데이터 연동
  - 글 메타 정보(제목/발행일/카테고리/태그) 바인딩 (F011)
  - 본문 렌더링 엔진(Task 008) 통합
  - H2/H3 기준 목차(Table of Contents) 자동 생성 및 스크롤 연동
  - `generateStaticParams()`로 발행 글 사전 빌드(SSG)
  - 존재하지 않는 slug 접근 시 `not-found.tsx` 처리
  - **완료 기준**: 실제 글 상세 페이지가 본문/목차/메타와 함께 정상 표시
  - **예상 소요**: 1일
  - **의존성**: Task 008
  - **테스트**: Playwright MCP로 상세 페이지 진입, 목차 클릭 스크롤, 404 처리 검증

- **Task 009-1: 핵심 기능 통합 테스트**
  - Playwright MCP로 전체 사용자 플로우 E2E 테스트 (홈 → 글 카드 클릭 → 상세 → 뒤로가기)
  - Notion API 연동 및 데이터 정합성 검증
  - 에러 핸들링(API 실패, 빈 데이터, 잘못된 slug) 및 엣지 케이스 테스트
  - **완료 기준**: 정의된 모든 E2E 시나리오 통과
  - **예상 소요**: 0.5일
  - **의존성**: Task 007, Task 009

### Phase 4: 추가 기능 개발 (2-3일)

> **목표**: 카테고리 필터링, 검색, SEO 최적화
> **의존성**: Phase 3 완료

- **Task 010: 카테고리 필터링 구현 (F003)**
  - 카테고리 페이지에서 URL 파라미터(`[category]`) 수신 후 Notion API 필터 쿼리 적용
  - 현재 카테고리명 및 글 개수 표시
  - Header 동적 카테고리 메뉴를 실제 `getCategories()` 결과로 연결
  - PostCard 카테고리 태그 클릭 → 해당 카테고리 페이지 이동
  - 해당 카테고리 글 없을 때 EmptyState 표시
  - `generateStaticParams()`로 카테고리 페이지 사전 빌드
  - **완료 기준**: 카테고리별 필터링된 목록 정상 표시, 메뉴/태그 라우팅 동작
  - **예상 소요**: 1일
  - **의존성**: Task 007
  - **테스트**: Playwright MCP로 카테고리 진입 경로(메뉴/태그), 필터 결과, 빈 상태 검증

- **Task 011: 키워드 검색 기능 구현 (F004)**
  - 홈 페이지 검색창 컴포넌트 구현 (React Hook Form 기반)
  - 글 제목 기준 클라이언트 사이드 실시간 필터링 (디바운스 적용)
  - 검색 결과 인라인 렌더링 및 결과 없을 때 EmptyState 표시
  - 검색어 입력/초기화 UX 처리
  - **완료 기준**: 제목 키워드 입력 시 실시간으로 목록 필터링
  - **예상 소요**: 0.5일
  - **의존성**: Task 007
  - **테스트**: Playwright MCP로 검색어 입력 시 실시간 필터링, 결과 없음 시나리오 검증

- **Task 012: SEO 및 메타데이터 최적화**
  - `generateMetadata()`로 페이지별 동적 메타 태그 (title, description) 생성
  - Open Graph / Twitter Card 메타 태그 적용
  - `sitemap.ts`, `robots.ts` 생성
  - 시맨틱 HTML 및 구조화 데이터(JSON-LD) 적용
  - **완료 기준**: 글 상세 페이지별 고유 메타 태그 생성, 라이트하우스 SEO 점수 확인
  - **예상 소요**: 1일
  - **의존성**: Task 009

### Phase 5: 최적화 및 배포 (1-2일)

> **목표**: 성능 최적화, 반응형 개선, Vercel 배포
> **의존성**: Phase 4 완료

- **Task 013: 성능 최적화 및 반응형 개선** - 우선순위
  - ISR `revalidate` 주기 튜닝 및 캐싱 전략 점검 (Notion API 호출 최소화)
  - 이미지 최적화, 폰트 최적화, 코드 스플리팅 점검
  - 전 페이지 반응형 디자인 최종 점검 및 접근성(시맨틱/대비/포커스) 개선
  - 라이트하우스 성능/접근성/SEO 측정 및 개선
  - **완료 기준**: 라이트하우스 주요 지표 90점 이상, 모든 뷰포트 정상
  - **예상 소요**: 1일
  - **의존성**: Task 012
  - **테스트**: Playwright MCP로 전 뷰포트(모바일/태블릿/데스크탑) 최종 회귀 테스트

- **Task 014: Vercel 배포 및 운영 환경 구성**
  - Vercel 프로젝트 연결 및 환경 변수(`NOTION_API_KEY`, `NOTION_DATABASE_ID`) 설정
  - 프로덕션 빌드 검증 (`npm run build`, `npm run check-all`)
  - 배포 후 Notion 글 작성 → ISR 자동 반영 플로우 검증
  - 도메인 연결 및 프로덕션 스모크 테스트
  - **완료 기준**: 프로덕션 URL에서 전체 기능 정상 동작, 글 작성 시 자동 반영
  - **예상 소요**: 0.5일
  - **의존성**: Task 013
  - **테스트**: Playwright MCP로 프로덕션 환경 핵심 플로우 스모크 테스트

## 전체 일정 요약

| Phase | 내용 | 예상 소요 | 핵심 기능 |
|-------|------|----------|----------|
| Phase 1 | 프로젝트 초기 설정 및 골격 구축 | 1-2일 | F010 |
| Phase 2 | 공통 모듈 및 UI 개발 (더미 데이터) | 2-3일 | F005, F011 |
| Phase 3 | 핵심 기능 구현 (Notion 연동) | 3-4일 | F001, F002, F011 |
| Phase 4 | 추가 기능 개발 | 2-3일 | F003, F004 + SEO |
| Phase 5 | 최적화 및 배포 | 1-2일 | 성능, 배포 |
| **합계** | | **9-14일** | |
