# CLAUDE.md (kt-grade)

KT 그레이드 달성률 보고 앱의 **배포 저장소**예요 (GitHub Pages). 사용자와는 한국어로 대화해요.

- `index.html`은 직접 고치지 말고 `seok1221/company-messenger`의 `grade/page.html` · `grade/calc.js`를 고친 뒤
  `node scripts/build-grade-page.js ../kt-grade/index.html --github seok1221/kt-grade`로 다시 만들어 올려요.
- `data/`는 앱이 GitHub API로 직접 쓰는 기록이에요 (index.json · reports/*.json · state.json). 사람 손으로 고칠 땐 형식을 지켜요.
- 진행 상황은 company-messenger의 `PROGRESS.md`에 적어요.
