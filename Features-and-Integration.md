# 주요 기능 · 인증 · 연동

## 1. 백엔드 API 연동 (`lib/*`)

브라우저는 동일 출처(`https://customer.posselect.com/api/...`)로 호출하고 게이트웨이가 각 백엔드 서비스로 라우팅합니다.

| 도메인 | 모듈 (`lib/`) | 게이트웨이 경유 대상 |
|---|---|---|
| 인증 · 온보딩 · 세션 | `auth-error.ts`, `navigation.ts`, `SessionKeepAlive.tsx` | `auth-api` (`/api/auth/**`) |
| 휴대폰 SMS 인증 | `app/components/PhoneVerification.tsx`, `lib/phone.ts` | `auth-api` (`/api/auth/phone/*`) |
| 회원 등급 · 알림 | `lib/grade.ts` | `auth-api` (`/api/auth/me/grade`, `/notifications/*`) |
| 1:1 고객 문의 | `lib/inquiry.ts` | `auth-api-inquiries-customer` -> `auth-api` (`/api/inquiries/**`) |
| 주문 · 클레임 | `lib/order.ts`, `lib/claim.ts` | `order-api-customer` -> `order-api` (`/api/orders/**`) |
| 찜 목록 | 마이페이지 찜 섹션 | `product-api-wishlist-customer` -> `product.api` (`/api/wishlists/**`) |
| 내 리뷰 | `lib/review.ts` | `product-api-reviews-customer` -> `product.api` (`/api/reviews/**`) |

- **`ACCESS_TOKEN` 쿠키**: `Domain=.posselect.com` 으로 설정되어 `www.posselect.com`, `product.posselect.com`, `customer.posselect.com` 간 인증 상태가 공유됩니다.

---

## 2. 사용자 설명서 (`docs/user-guide/`)

- [소셜 로그인 및 온보딩 (social-signup-onboarding.md)](https://github.com/lee-dohyun/customer.front/blob/main/docs/user-guide/social-signup-onboarding.md)
- [회원 등급 안내 (membership-grade.md)](https://github.com/lee-dohyun/customer.front/blob/main/docs/user-guide/membership-grade.md)
- [주문 내역 및 클레임 (order-history.md)](https://github.com/lee-dohyun/customer.front/blob/main/docs/user-guide/order-history.md)
- [찜 목록 관리 (wishlist.md)](https://github.com/lee-dohyun/customer.front/blob/main/docs/user-guide/wishlist.md)
