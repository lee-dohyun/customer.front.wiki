# 로컬 개발 · 배포 가이드

## 1. 스택 및 명령어 (`package.json`)

- **스택**: Next.js `16.4.1`, React `^19.0.0`, Tailwind CSS `^4`, TypeScript `^5`, Vitest `^4.1.11`, `@posselect/ui`
- **빌드 출력**: `next.config.ts` 의 `output: "standalone"`, `transpilePackages: ["@posselect/ui"]`

```bash
npm run dev           # 로컬 개발 서버 (:3000)
npm run typecheck     # tsc --noEmit
npm run lint          # eslint .
npm run test          # vitest run
npm run build         # standalone 프로덕션 빌드
```

푸시 전 `scripts/verify.sh` 가 타입체크·린트·테스트를 검증합니다.

---

## 2. 개발 및 배포 체크리스트

1. **Pre-login 페이지 추가 시**: `gateway` 의 `JwtAuthenticationFilter` (`PUBLIC_EXACT_PATHS` 또는 `PUBLIC_PATH_PREFIXES`) 및 `gateway-route-guard` 점검이 필수입니다.
2. **새 API 경로 연동 시**: `gateway` `application.yml` 의 `customer-front-block-write` 앞에 라우트를 추가하지 않으면 `POST/DELETE` 요청이 `403` 으로 차단됩니다.
3. **CI/CD**: `main` push -> Docker Buildx -> Trivy CRITICAL 취약점 게이트 -> self-hosted runner(`k3s-home`)가 `deployment/customer-front -n customer` 배포.
4. **worktree 주의**: 공용 클론에서 `.claude/worktrees/` 가 커밋되지 않도록 worktree 격리 및 `git status` 확인 후 커밋합니다.
