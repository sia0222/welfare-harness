# FRONTEND.md

## 개요
React 기반 SPA. 공무원이 사용하는 관리 시스템으로 안정성과 명확한 정보 전달을 우선한다.

---

## 기술 스택

| 항목 | 기술 |
|------|------|
| 프레임워크 | React |
| 라우팅 | React Router |
| 클라이언트 상태관리 | Zustand |
| 서버 데이터 패칭 | React Query |
| API 통신 | Axios |
| 인증 | JWT (HttpOnly 쿠키) |

---

## 디렉토리 구조 (권장)

```
src/
├── api/          # Axios 인스턴스 및 API 호출 함수
├── components/   # 공통 컴포넌트
├── pages/        # 페이지 컴포넌트
├── stores/       # Zustand 스토어
├── hooks/        # 커스텀 훅 (React Query 포함)
├── types/        # TypeScript 타입 정의
└── utils/        # 유틸리티 함수
```

---

## 상태 관리 원칙

- 서버에서 가져오는 데이터는 React Query로 관리
- 전역 클라이언트 상태(인증 정보, UI 상태 등)는 Zustand로 관리
- 컴포넌트 로컬 상태는 useState 사용

---

## 권한 처리

- 로그인 후 JWT에서 role + dept_code 파싱하여 Zustand에 저장
- 역할에 따라 메뉴 및 버튼 표시/숨김 처리 (UI 목적)
- 실제 권한 제어는 백엔드에서 처리하므로 프론트 권한 체크를 신뢰하지 말 것

---

## API 통신 원칙

- Axios 인스턴스에 인터셉터 적용
  - 요청: 쿠키 자동 포함 (withCredentials: true)
  - 응답: 401 시 로그인 페이지로 리다이렉트
- API 호출 함수는 src/api/ 에 도메인별로 분리

---

## 코딩 컨벤션

- TypeScript 사용 권장
- 컴포넌트는 함수형 컴포넌트만 사용
- 페이지 컴포넌트와 공통 컴포넌트 분리
- 상세 디자인 규칙은 docs/DESIGN.md 참고
