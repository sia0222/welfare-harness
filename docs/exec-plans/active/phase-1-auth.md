# Phase 1 - 인증 및 권한 기반 구축

## 상태
🔴 미시작

## 목표
시스템의 모든 기능은 인증된 사용자만 접근 가능하며,
역할에 따라 접근 가능한 데이터 범위와 수정 권한이 달라진다.

## 작업 목록
- [ ] 로그인 페이지 (공무원 ID/PW)
- [ ] JWT 발급 및 HttpOnly 쿠키 저장
- [ ] 역할(role) + 부서코드(dept_code) 기반 권한 처리
- [ ] 로그인 후 역할별 대시보드로 분기
- [ ] 계정 관리 (구 관리자 전용)
- [ ] 로그아웃 (쿠키 삭제)

## 참고 문서
- docs/product-specs/user-management.md
- docs/SECURITY.md
- docs/generated/db-schema.md (users 테이블)
