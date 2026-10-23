# payromax1024

페이로(payromax.payro.net) 정적 배포본입니다. Astro로 생성한 결과물을 그대로 담았습니다.

- 119개 HTML 페이지 (홈·회사소개·결제솔루션 5종·X990 4종·비용·계약·FAQ·지원·상담·법적 고지 2종·블로그 목록 8·블로그 92·404)
- `sitemap.xml`(111 URL) · `rss.xml`(92 items) · `robots.txt` · `llms.txt`
- canonical·og·twitter·구조화 데이터가 `https://payromax.payro.net` 기준으로 생성되어 있습니다.

## 배포 방법

정적 호스팅의 루트에 이 저장소 내용을 그대로 올리면 됩니다.

- Netlify: build command 없음, publish directory `/`
- Cloudflare Pages: framework 없음, build output `/`
- Nginx/Apache: `index.html` 우선, `404.html`을 오류 문서로 지정

`/blog/page/2/` 같은 디렉터리 경로를 쓰므로, 서버가 `index.html`을 자동으로 찾도록 설정해야 합니다.
