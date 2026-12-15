# 📚 작가의 산책 (Writer's Walk)

> AI 기반 도서 표지 생성 및 도서 추천 챗봇을 제공하는 도서 관리 웹 서비스  
> KT AIVLE School AI 트랙 미니프로젝트 4차(Frontend) · 5차(Backend)  
> React 기반 프론트엔드 전반적인 구조 설계 및 공통 컴포넌트 구현  
> 기능별 폴더 구조화와 REST API 연동을 통한 유지보수성 및 확장성 개선

<div align="center">

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

## 📷 프로젝트 소개

### 🗂️ 도서 목록

![도서 목록](docs/screenshots/list.webp)

- 등록된 도서를 책장 형태의 카드 UI로 구성하여 직관적인 도서 탐색 환경 구현
- 제목 및 저자 검색, 표지 유무 필터, 최신순 정렬 및 페이지네이션 기능 제공
- 공통 레이아웃과 재사용 가능한 컴포넌트를 활용해 일관된 화면 구조 설계

---

### 📖 도서 상세

![도서 상세](docs/screenshots/detail.webp)

- 도서 표지, 제목, 저자, 등록일 및 책 소개 등 상세 정보 제공
- 로그인 사용자 및 도서 작성자 권한에 따라 수정·삭제 기능 제어
- 좋아요 기능과 AI 표지 생성 기능을 상세 페이지에 연동
- 생성된 표지 이미지를 서버에 저장하고 상세 화면에 즉시 반영

---

### ✍️ 도서 등록 및 수정

![도서 등록](docs/screenshots/create.webp)

- 도서 제목, 저자, 내용 입력을 위한 등록 및 수정 폼 구현
- 기존 도서 데이터를 불러와 수정 화면에 자동으로 반영
- 입력값 검증 및 API 응답에 따른 로딩·에러 상태 처리
- AI 표지 생성 결과를 미리보기로 제공하고 저장 시 서버 데이터와 연동

---

### 🤖 AI 도서 추천 챗봇

- 등록된 도서 데이터를 기반으로 사용자 질문에 적합한 도서 추천 및 정보 제공
- React 기반 채팅 UI와 메시지 상태 관리 구현
- Vercel Serverless Function을 활용한 챗봇 API 요청 연동
- 프론트엔드와 서버 API 간 요청·응답 데이터 처리

---

### 👤 마이페이지

- 로그인한 사용자 정보 및 내가 등록한 도서 조회
- 좋아요한 도서 목록을 별도 탭으로 구성
- 사용자 인증 상태에 따라 접근 가능한 페이지 및 메뉴 제어

---

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 프레임워크 | React 19, Vite |
| 라우팅 | React Router |
| 상태 관리 | React Hooks, Context API |
| 데이터 통신 | Fetch API, REST API |
| 백엔드 | Java 17, Spring Boot, Spring Data JPA |
| 데이터베이스 | H2 |
| AI | OpenAI GPT Image API, AI 도서 추천 챗봇 API |
| 스타일 | CSS3 (컴포넌트·기능별 스타일 분리) |
| 배포 | Vercel (Frontend), Render (Backend) |
| 협업 | GitHub, GitHub Actions |

- **React Router**: 페이지별 라우팅과 공통 레이아웃을 구성하여 화면 관심사 분리
- **컴포넌트 구조화**: 공통 UI와 기능별 컴포넌트를 분리하여 재사용성과 유지보수성 향상
- **React Hooks & Context API**: 컴포넌트별 상태 관리 및 전역 인증 상태 연동
- **Fetch API**: Spring Boot REST API와 연동하여 도서 CRUD, 인증, 좋아요 등 서버 데이터 처리
- **Vercel Serverless Function**: AI 도서 추천 챗봇의 서버 API 요청 처리 및 프론트엔드 연동

---

## 👩🏻‍💻 담당 역할 및 구현

**정유정 | Frontend 개발 및 AI 기능 연동**

| 담당 영역 | 주요 구현 내용 |
|---|---|
| 프론트엔드 구조 설계 | React 기반 페이지 구성 및 전체 프론트엔드 구조 설계 |
| 공통 컴포넌트 | 헤더, 푸터, 공통 UI 및 재사용 컴포넌트 구성 |
| 폴더 구조화 | `features`, `shared` 중심으로 기능별 컴포넌트·훅·스타일 분리 |
| 페이지 및 라우팅 | React Router 기반 페이지 이동 및 공통 레이아웃 구성 |
| AI 챗봇 | 도서 추천 챗봇 UI 구현 및 서버 API 연동 |
| 백엔드 API 연동 | Fetch API를 활용한 Spring Boot REST API 요청 및 응답 데이터 처리 |
| 프론트엔드 통합 | 로그인 상태, API 응답 및 사용자 인터랙션을 화면과 연결 |

---

## 🔧 트러블슈팅

### 1. 프론트엔드 기능이 늘어나면서 컴포넌트 관리가 복잡해지는 문제

- **문제**: 페이지, 공통 UI, API 호출 로직 및 스타일 코드가 한곳에 모이면 코드의 재사용성과 유지보수성이 떨어질 수 있었습니다.
- **해결**: 기능별로 `features` 폴더를 구성하고, 공통 레이아웃 및 재사용 컴포넌트는 `shared` 폴더로 분리했습니다. API, hooks, components, pages, styles를 역할에 따라 구분하여 기능별 독립성과 코드 가독성을 개선했습니다.

### 2. 프론트엔드와 백엔드 API 연동 과정에서 발생하는 데이터 및 인증 처리 문제

- **문제**: 프론트엔드와 백엔드가 분리된 환경에서 API 요청, 응답 데이터 및 세션 인증을 일관되게 처리해야 했습니다.
- **해결**: Fetch API를 활용해 REST API 호출 로직을 구성하고, 로그인 상태에 따른 요청 및 응답 처리를 연동했습니다. 배포 환경에서는 Vercel 프록시를 통해 백엔드 요청 경로와 세션 쿠키 전달을 처리했습니다.

### 3. AI 챗봇과 프론트엔드 간 API 통신 구조 구성

- **문제**: React 클라이언트에서 AI 기능을 연결하고 배포 환경에서도 안정적으로 API를 호출할 수 있는 구조가 필요했습니다.
- **해결**: 채팅 UI와 API 요청 로직을 분리하고, Vercel Serverless Function을 통해 챗봇 API를 호출하도록 구성하여 프론트엔드와 서버 측 기능을 분리했습니다.

---

## 🚀 설치 및 실행 방법

```bash
# 1. 저장소 클론 및 의존성 설치
git clone <YOUR_FORK_REPOSITORY_URL>
cd kt-aivle-mp4-team6
npm install

# 2. 환경 변수 설정
# 프로젝트 루트에 .env 파일 생성
VITE_API_BASE=http://localhost:8080

# 3. 개발 서버 실행
npm run dev
```

- 프론트엔드: `http://localhost:5173`
- 백엔드: `http://localhost:8080`
- 백엔드 서버 실행 및 API 연동 설정이 필요합니다.
- 배포 환경의 API 주소와 AI 관련 환경변수는 각 서비스의 환경변수 설정을 확인해야 합니다.

| 명령어 | 설명 |
|---|---|
| `npm install` | 프로젝트 의존성 설치 |
| `npm run dev` | Vite 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 |
| `npm run lint` | ESLint 검사 |

---

### 💡 배운 점

- **프론트엔드 아키텍처 설계**: 기능별 폴더 구조와 공통 컴포넌트 설계를 통해 확장성과 유지보수성을 고려한 React 프로젝트 구성 경험
- **컴포넌트 재사용성**: 공통 UI와 개별 기능을 분리하여 중복 코드를 줄이고 일관된 사용자 경험을 제공하는 방법 습득
- **REST API 연동**: Spring Boot 기반 백엔드와 통신하며 HTTP 요청·응답, 인증 및 서버 데이터 처리 흐름 이해
- **AI 서비스 연동**: AI 챗봇을 프론트엔드에 적용하고 서버리스 API를 활용해 클라이언트와 서버 간 역할을 분리하는 경험
- **협업 및 통합 경험**: 프론트엔드와 백엔드 간 API 명세를 바탕으로 기능을 연결하고 하나의 서비스로 통합하는 과정 경험
