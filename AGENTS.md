# AGENTS.md

## Cursor Cloud specific instructions

책장비움(EmptyBook)은 Next.js 14 (App Router) + MUI 6 + Supabase 기반의 중고 도서 거래 모바일 웹앱입니다. 표준 스크립트/셋업 절차는 `README.md`를 기준으로 하세요. 아래는 클라우드 환경에서 유의할 비자명한 사항만 정리합니다.

### 서비스 실행
- 개발 서버: `npm run dev` (http://localhost:3000). 단일 Next.js 서비스이며 별도 백엔드/DB 컨테이너가 필요 없습니다.
- 환경변수(`.env.local`) 없이도 정상 동작합니다. `lib/repo.ts`가 Supabase 미설정/실패 시 `lib/mockData.ts` 기반 in-memory mock store로 자동 폴백합니다. 로그인 없이도 도서 등록/결제/주문 등 핵심 흐름을 그대로 테스트할 수 있습니다.
- mock store는 `globalThis`에 보관되는 메모리 저장소라, 등록/주문이 즉시 반영되지만 **dev 서버를 재시작하면 초기화**됩니다. (정상 동작)
- `.env.local` 값 변경은 핫리로드되지 않으므로, Supabase 실데이터 모드로 전환하려면 dev 서버를 재시작해야 합니다.

### Lint
- `npm run lint`(`next lint`)는 저장소에 ESLint 설정 파일이 커밋되어 있지 않아, 처음 실행 시 **대화형 프롬프트**(Strict/Base/Cancel 선택)를 띄웁니다. 비대화형(파이프/CI) 환경에서는 아무 검사도 수행하지 않고 종료됩니다. 타입/컴파일 검증이 필요하면 `npm run build`를 사용하세요 (빌드 과정에서 TypeScript 타입 체크 수행).

### 빌드/타입 체크
- `npm run build`가 컴파일 + 타입 체크 + 정적 페이지 생성을 모두 수행하는 가장 신뢰할 수 있는 검증 수단입니다.
