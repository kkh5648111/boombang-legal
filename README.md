# boombang-legal

붐뱅(BOOMBANG) 앱의 **개인정보처리방침·서비스 이용약관** 공개 호스팅 (GitHub Pages).

- 공개 URL: https://kkh5648111.github.io/boombang-legal/
  - 개인정보처리방침: `/privacy.html`
  - 서비스 이용약관: `/terms.html`

## 구조
- `src/*.md` — **원문(소스). 여기만 고친다.**
- `build.py` — `src/*.md` → `*.html` 정적 생성 (python + `markdown`).
- `*.html`, `style.css` — 생성물(자동). **직접 편집 금지.**

## 수정 방법
1. `src/privacy.md` 또는 `src/terms.md` 수정 (필요 시 시행일자 갱신)
2. `python build.py`
3. `git commit -am "update" && git push` → GitHub Pages 자동 반영 (수십 초)

> ⚠️ 앱의 개인정보 수집·이용 방식을 바꾸는 기능은 **그 릴리스에서 이 문서도 같이 갱신**하고,
> 변경사항을 시행 **7일 전(중대한/불리한 변경은 30일 전)** 앱 공지 또는 본 페이지로 고지할 것.

> 원문 마스터는 이 repo(`src/`). 붐뱅 메인 repo `docs/legal/*.md`는 작업용 사본.
