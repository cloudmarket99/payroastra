# payromax1024

페이로(payromax.payro.net) 정적 배포본입니다. Astro로 생성한 결과물을 `public/`에 그대로 담았습니다.

## 구성

- `public/` — 실제 배포되는 정적 파일 (846개, 48MB)
  - 119개 HTML 페이지 (홈·회사소개·결제솔루션 5종·X990 4종·비용·계약·FAQ·지원·상담·법적 고지 2종·블로그 목록 8·블로그 92·404)
  - `sitemap.xml`(111 URL) · `rss.xml`(92 items) · `robots.txt` · `llms.txt`
  - WebP 이미지 448장, Pretendard·DM Mono 폰트
- `wrangler.jsonc` — Cloudflare Workers 정적 자산 배포 설정

canonical·og·twitter·JSON-LD는 모두 `https://payromax.payro.net` 기준으로 생성되어 있습니다.

## Cloudflare Workers 배포

저장소 루트에서 `npx wrangler deploy`를 실행합니다. `wrangler.jsonc`가 자산 디렉터리를 `./public`으로 지정하므로 `.git`이나 설정 파일은 업로드되지 않습니다.

- 자산 디렉터리: `./public`
- 404 처리: `404.html` (404 상태로 응답)
- URL 처리: `auto-trailing-slash` — `/blog/page/2/` 요청이 `public/blog/page/2/index.html`로 연결됩니다

> 이전 배포가 `Asset too large`로 실패한 원인은 자산 디렉터리가 저장소 루트(`.`)로 잡혀 `.git` 팩(42MB)까지 업로드 대상에 포함됐기 때문입니다. 자산을 `public/`으로 분리해 해결했습니다.

## 다른 호스팅

정적 호스팅 루트에 `public/` 내용을 올리면 됩니다. Netlify·Cloudflare Pages 모두 publish directory를 `public`으로 지정합니다.
