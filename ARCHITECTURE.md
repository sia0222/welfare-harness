# ARCHITECTURE.md

## 시스템 구조

```
[React SPA]
    ↕ REST API (JSON) / HTTPS 필수
[Spring Boot API 서버]
    ↕
[PostgreSQL DB]
```

---

## 프론트엔드 (React)

- SPA 구조, React Router로 페이지 전환
- 상태관리: Zustand (클라이언트 상태)
- 서버 데이터 패칭: React Query
- API 통신: Axios
- 인증: JWT → HttpOnly + Secure + SameSite=Strict 쿠키로 저장 (XSS 방어)
- 프론트엔드 권한 체크는 UI 표시 목적으로만 사용 (실제 권한 제어는 백엔드)

---

## 백엔드 (Spring Boot)

- REST API 서버
- Spring Security로 인증/인가 처리
- 권한 계층: 구 관리자 > 동 관리자 > 복지담당자
- 데이터 접근 범위는 JWT 내 role + 부서코드(dept_code)로 제어
- CSRF 방어 활성화 (쿠키 기반 인증이므로 필수)
- 모든 권한 체크는 백엔드에서만 처리

---

## DB (PostgreSQL)

핵심 테이블 목록 (상세는 docs/generated/db-schema.md 참고)

| 테이블 | 설명 |
|--------|------|
| users | 공무원 계정 |
| citizens | 복지대상자 기본 정보 |
| citizen_guardians | 보호자 정보 |
| consultation_histories | 상담 이력 |
| service_types | 서비스 유형 |
| services | 서비스 목록 |
| duplicate_risk_groups | 중복위험 그룹 |
| duplicate_risk_group_services | 중복위험 그룹-서비스 매핑 |
| citizen_services | 대상자-서비스 연결 |
| institutions | 기관 |
| institution_services | 기관-서비스 매핑 |
| board_posts | 게시글 |
| board_attachments | 게시글 첨부파일 |
| facility_types | 시설 유형 |
| facilities | 시설 |
| statistics_files | 통계 데이터 파일 |
| statistics_rows | 통계 데이터 행 |
| crisis_reports | 위기가구 신고 |
| crisis_report_comments | 위기가구 신고 댓글 |

---

## 보안 원칙

- JWT는 HttpOnly + Secure + SameSite=Strict 쿠키로만 저장
- 모든 API HTTPS 필수
- 역할별 API 접근 제어는 백엔드(Spring Security)에서만 처리
- 프론트엔드 권한 체크는 UI 표시 목적으로만 사용
- 개인정보(생년월일, 주소, 연락처 등) 암호화 저장
- CSRF 방어 활성화
- 상세 보안 정책은 docs/SECURITY.md 참고

---

## 외부 연동 (추후)

| 연동 대상 | 설명 |
|-----------|------|
| IoT 센서 | 대상자 환경 데이터 수신 및 시각화 |
| AI 스피커 | 대상자 상담 이력 자동 수집 |
| 케어로 | 대상자 돌봄 데이터 수신 및 시각화 |
| 헬스케어 기기 | 기기별 PDF 및 LLM 분석 결과 수신 |
| LLM | 기기 및 헬스케어 데이터 기반 위험 분석 |
| 대민사이트 | 위기가구 신고 접수 |
