# 성분스캔 링크 모음

성분스캔(@seongbun_scan) 영상에서 소개한 제품 링크를 최신순으로 모아 둔 정적 페이지입니다.

- 공개 주소: <https://seongbun-scan.vercel.app/>
- **채널별 경로(2026-12-25 추가)**: 같은 템플릿으로 채널 subId가 붙도록 나눈 6개 페이지 — `index.html`(루트·`youtubescan` 폴백) · `yt/index.html`(youtubescan) · `ig/index.html`(instagram) · `tt/index.html`(tiktokscan) · `fb/index.html`(facebook) · `th/index.html`(threadsscan)
  - 생성기: `scratch/seongbun-links-build/generate.py` + `episodes_data.py` + `channel_codes.py` (채널별 단축 링크 코드) · 검증 `verify.py`, `verify_channels.py`
  - 각 채널 HTML에는 그 채널 subId 링크만 들어갑니다(다른 채널·공백 subId 0건).
- 배포: Vercel 프로젝트 `seongbun-scan`이 GitHub `jeongilhwan12-jpg/seongbun_scan` 저장소의 `main` 브랜치와 연결되어 있어 `main`에 push하면 자동으로 다시 배포됩니다. (빌드 과정 없음 — `index.html` 정적 파일 그대로 서빙)
- 스타일: 성분스캔 대시보드 `V7.5 에디토리얼 60-30-10` (Warm Ivory · Deep Teal · Coral Orange) · 다크모드 지원

## 편 추가·수정 방법 (index.html 직접 수정)

1. **새 편은 `#list` 맨 위에**, 섹션 블록(`<section class="ep" id="ep-24" …>` … `</section>`)을 통째로 복사해 붙이고
   - `id="ep-24"`, `<span class="ep-no">24편</span>`, `<h2>편 이름</h2>` (예: `선크림`)
   - `data-name`, `data-search` (편 이름 + 상품명 + 비교 포인트를 한 줄로)
   - 카드의 `href`(쿠팡 파트너스 단축 링크), `.name`(상품명·용량), `.point`(비교 포인트 1줄)만 바꿉니다.
2. 칩 줄(`<nav class="chips">`)의 `전체` 바로 뒤에 `<button class="chip" type="button" data-chip="ep-24">선크림</button>` 한 줄 추가.
3. 배지
   - `최신`: `<span class="badge badge-new">최신</span>` — 맨 위 한 편에만.
   - `RENEWAL`: `<span class="badge badge-renewal">RENEWAL</span>` — 리뉴얼 편에.
4. 카드 종류
   - `② 합리적 대안`(추천): `<a class="card card-key" …>` + `<span class="rec">추천</span>` (딥틸 강조 카드 · 섹션 맨 위)
   - `① 판매 1위` · `③ 성분 1위`: `<a class="card" …>`
   - 파트너스 링크가 없는 상품: `<div class="card is-off">` 안에 `<span class="off-tag">파트너스 링크 미제공</span>` (가짜 링크 금지 · `href` 없음)
5. 링크 규칙
   - 실제 발급·`302` 확인된 `https://link.coupang.com/a/…` 만 사용
   - 모든 링크에 `target="_blank" rel="noopener noreferrer sponsored"` 유지
6. 하단 공정위 문구(`이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`)는 지우지 않습니다.

수정 후 `main`에 commit·push하면 1~2분 안에 자동 배포됩니다.

## 빠른 점검

```bash
# 링크 상태 확인 (302 · lptag=AF3827825)
for u in $(grep -o 'https://link.coupang.com/a/[A-Za-z0-9]*' index.html | sort -u); do
  printf '%s  ' "$u"; curl -sI "$u" | tr -d '\r' | awk 'NR==1{printf "%s ",$2} tolower($1)=="location:"{print ($0 ~ /lptag=AF3827825/ ? "AF3827825 OK" : "lptag MISSING"); exit}'
done
```
