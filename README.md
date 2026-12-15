# KT 그레이드 달성률 보고

**주소:** https://seok1221.github.io/kt-grade/ (GitHub Pages — 링크를 아는 누구나 로그인 없이 봐요)

## 쓰는 법
1. 전산에서 **유선 가설 · 무선(유심) 가설** 엑셀 2개를 내려받아요. 접수일은 **지난달 1일 ~ 어제**로 받아요.
   (개통일이 이번 달인 건은 실개통, 접수완료 건은 가설로 앱이 알아서 나눠요)
2. 페이지의 [엑셀 넣기]로 한꺼번에 넣으면 보고서가 바로 나와요. (엑셀은 그 PC 브라우저 안에서만 읽고 어디에도 올리지 않아요)
3. [오늘 보고 저장] · [이미지로 저장] · [보고 문구 복사]를 누르면 오늘 날짜로 이 저장소에 기록이 남아요.
4. '날짜별 보고 기록'에서 지난 보고를 누구나 다시 볼 수 있어요.

## 저장 권한 — '모두에게 열기'
- 기록은 비공개 저장소 **`seok1221/kt-grade-data`**에 있어요.
- 주인이 한 번 **[모두에게 열기]**를 해 두면, 링크를 받은 누구나 아무것도 넣지 않고 저장 · 수정 · 지우기 · 엑셀 넣기를 할 수 있어요.
  1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
     - Repository access: **Only select repositories → `kt-grade-data` 하나만**
     - Permissions → Repository permissions → **Contents: Read and write**
  2. 페이지에서 [토큰 바꾸기/관리] → **모두에게 열기** 칸에 붙여 넣기 (이 브라우저에 kt-grade 쓰기 권한 개인 토큰이 들어 있어야 버튼이 보여요)
- 이 열쇠는 `share.json`에 뒤섞여 들어가요. 마음먹은 사람은 꺼낼 수 있지만 **kt-grade-data 하나만** 고칠 수 있어요(앱은 못 고침).
- 잘못 지우거나 고친 기록은 kt-grade-data의 커밋 기록에서 되돌릴 수 있어요. 막고 싶으면 [모두에게 닫기] 후 GitHub에서 그 토큰을 지워요.

## 저장소 안
- `index.html` — 앱 (만드는 곳: `seok1221/company-messenger` 저장소의 `grade/` · `scripts/build-grade-page.js --github seok1221/kt-grade`)
- `data/` — 기록을 kt-grade-data로 옮기기 전 사본 ('모두에게 열기' 전까지 보기용). 지금 기록은 `seok1221/kt-grade-data`
- `share.json` — '모두에게 열기' 열쇠 (뒤섞인 값)
- 이 저장소(앱)는 **공개**, 기록 저장소(kt-grade-data)는 **비공개**예요. 기록은 앱을 통해서만 보여요
