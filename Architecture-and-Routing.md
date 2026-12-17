# 아키텍처 · 라우팅

## 1. 유일한 `protected-hosts` 경계

`customer.posselect.com` 은 게이트웨이 `JwtAuthenticationFilter` 의 기본 `protected-hosts` 입니다. `ACCESS_TOKEN` 쿠키가 없는 요청은 `401` 대신 `/login?redirect_uri=...` 로 `302` 리다이렉트되므로, **로그인 전 접근 페이지와 해당 API는 게이트웨이 화이트리스트에 반드시 등록**되어 있어야 합니다.

- 게이트웨이 `PUBLIC_PATH_PREFIXES` 등록 경로: `/login`, `/signup`, `/find-id`, `/find-password`, `/reset-password`, `/terms`, `/privacy`, `/_next/`, `/favicon.ico`, `/icon.svg`
- 게이트웨이 `PUBLIC_EXACT_PATHS` 등록 경로: `/verify`, `/api/agreements`, `/auth/error`, `/api/auth/*` 공개 엔드포인트

---

## 2. 라우트 및 레이아웃 구조 (`app/`)

`app/layout.tsx` 는 메타데이터와 `globals.css` 만 감싸고, 공통 셸(`<posselect-header>`, `<posselect-footer>`)과 `SessionKeepAlive` 는 `(shop)` 라우트 그룹 레이아웃(`app/(shop)/layout.tsx`)에만 적용됩니다(로그인/가입 화면은 독립 카드 레이아웃 유지).

### 비인증 · 인증 전후 플로우 페이지
| 경로 | 설명 |
|---|---|
| `/login` | 이메일 및 소셜 로그인 |
| `/signup` | 회원가입 (`Agreements`, `PhoneVerification`) |
| `/onboarding` | 소셜 로그인 최초 가입자의 약관 동의·휴대폰 인증 마무리 |
| `/find-id`, `/find-password`, `/reset-password` | 아이디 찾기 · 비밀번호 찾기/재설정 |
| `/auth/error` | OAuth 콜백 및 인증 오류 안내 (`lib/auth-error.ts`) |
| `/terms`, `/privacy` | 약관·개인정보처리방침 (SSR 에서 `/api/agreements` self-fetch) |

### 마이페이지 · 쇼핑 그룹 (`app/(shop)/`)
| 경로 | 설명 |
|---|---|
| `/` | 고객 포털/마이페이지 진입 (`(shop)/page.tsx`) |
| `/verify` | 이메일 인증 링크 랜딩 |
| `/mypage` | 마이페이지 대시보드 (등급, 찜, 최근 주문 요약) |
| `/mypage/orders/[id]` | 주문 상세 및 클레임 신청 (`ClaimSection.tsx`) |
| `/mypage/addresses` | 배송지 목록·추가·기본 배송지 설정 |
| `/profile` | 내 정보 수정 및 회원 탈퇴 |
| `/reviews` | 내가 작성한 상품 리뷰 목록/삭제 |
| `/inquiries` | 1:1 고객 문의 작성 및 답변 조회 |

### BFF Route Handler 및 에러 바운더리
- `GET /api/agreements` (`app/api/agreements/route.ts`): 클러스터 내부 `auth-api` 의 `/api/auth/agreements` 를 중계합니다(GET 전용).
- `app/error.tsx`, `app/global-error.tsx`, `app/not-found.tsx`

---

## 3. 게이트웨이 및 네트워크 제약

1. **쓰기 차단 (`customer-front-block-write`)**: 게이트웨이가 비-API 쓰기 요청을 `403` 으로 차단하므로 Server Action 또는 `POST` Route Handler 를 추가하지 않습니다.
2. **`PreserveHostHeader` 의존**: `/terms`, `/privacy` SSR 이 `headers().get("host")` 로 `https://<host>/api/agreements` 를 재호출하므로 게이트웨이 `customer-front` 라우트의 `PreserveHostHeader` 필터가 필수입니다.
3. **K8s NetworkPolicy**: `app/api/agreements/route.ts` 서버사이드 호출을 위해 `allow-auth-api` 에 `app: customer-front` 가 허용되어 있습니다.
