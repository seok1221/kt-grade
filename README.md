# KT 그레이드 달성률 보고

**주소:** https://seok1221.github.io/kt-grade/ (GitHub Pages — 링크를 아는 누구나 로그인 없이 봐요)

## 쓰는 법
1. 전산에서 고객목록 엑셀 4개(유선 개통 · 유선 가설 · 유심 개통 · 유심 가설)를 내려받아요.
2. 페이지의 [엑셀 넣기]로 한꺼번에 넣으면 보고서가 바로 나와요. (엑셀은 그 PC 브라우저 안에서만 읽고 어디에도 올리지 않아요)
3. [오늘 보고 저장] · [이미지로 저장] · [보고 문구 복사]를 누르면 오늘 날짜로 이 저장소에 기록이 남아요.
4. '날짜별 보고 기록'에서 지난 보고를 누구나 다시 볼 수 있어요.

## 저장 권한 (토큰)
- 보기는 누구나, **저장 · 수정 · 지우기는 저장 토큰을 넣은 브라우저만** 돼요.
- 토큰 만들기: GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
  - Repository access: **Only select repositories → `seok1221/kt-grade`**
  - Permissions → Repository permissions → **Contents: Read and write**
- 페이지의 [저장 토큰 넣기]에 붙여 넣으면 그 브라우저에만 보관돼요. PC가 초기화되면 다시 넣어요.
- 토큰을 같이 일하는 분께 나눠 주면 그분도 저장할 수 있어요. 토큰이 새면 GitHub에서 바로 지우고 새로 만들어요.

## 저장소 안
- `index.html` — 앱 (만드는 곳: `seok1221/company-messenger` 저장소의 `grade/` · `scripts/build-grade-page.js --github seok1221/kt-grade`)
- `data/index.json` — 기록 목록, `data/reports/<보고일>.json` — 그날 보고서(건수만, 고객 정보 없음), `data/state.json` — 설정 · 직전대비
- 이 저장소는 **공개**라서 기록의 건수 · 금액은 인터넷의 누구나 볼 수 있어요 (고객 정보는 들어 있지 않음)
