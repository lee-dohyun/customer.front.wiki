# customer.front 위키

`customer.front`는 PosSelect 쇼핑몰의 **고객 인증·온보딩·마이페이지**를 제공하는 Next.js(`16.4.1`) App Router 프론트엔드입니다(`customer.posselect.com`).

## 핵심 역할

- **로그인 · 가입 · 계정 복구**: 이메일 로그인, 소셜 로그인 및 신규 회원 온보딩(`/onboarding`), 회원가입(`/signup`), 이메일 인증(`/verify`), 아이디/비밀번호 찾기·재설정, 인증 오류 안내(`/auth/error`)
- **마이페이지 (`(shop)` 그룹)**: 회원 프로필/등급 확인, 배송지 관리, 주문 내역·상세 및 취소/반품/교환 클레임 신청, 찜 목록, 내가 작성한 리뷰, 1:1 고객 문의

## 페이지

- [아키텍처 · 라우팅](Architecture-and-Routing) — `protected-hosts` 인증 경계, 비인증 공개 페이지 vs `(shop)` 레이아웃 분리, BFF `/api/agreements`, SSR `PreserveHostHeader` 의존
- [주요 기능 · 인증 · 연동](Features-and-Integration) — 소셜 온보딩, 휴대폰 인증, `auth.api`/`order.api`/`product.api` 연동, 사용자 설명서 4종
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vitest/TypeScript/ESLint, `verify.sh`, 게이트웨이 화이트리스트·worktree 주의사항

## 관련 링크

- 도메인 표준 용어: [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
- 이메일 인증 설계 메모: [2026-08-01-email-verification.md](https://github.com/lee-dohyun/customer.front/blob/main/docs/2026-08-01-email-verification.md)
