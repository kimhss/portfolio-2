# 김현수 Backend Portfolio

`포트폴리오.pdf`의 흑백 편집 디자인을 웹에 맞게 재구성하고, `docs/portfolio`의 최신 프로젝트 내용을 반영한 GitHub Pages용 정적 사이트입니다.

## 로컬에서 확인

빌드 과정이 없는 HTML/CSS/JavaScript 사이트이므로 `index.html`을 브라우저로 열면 됩니다. 로컬 서버가 필요하면 VS Code의 Live Server 등을 사용할 수 있습니다.

## GitHub Pages에 배포

1. 이 폴더의 파일(`index.html`, `styles.css`, `script.js`, `.nojekyll`)을 포트폴리오용 GitHub 저장소의 루트에 올립니다.
2. 저장소의 **Settings → Pages**에서 배포 소스를 브랜치로 설정합니다.
3. `main` 브랜치와 `/ (root)` 폴더를 선택해 저장합니다.
4. 생성된 `https://사용자명.github.io/저장소명/` 주소를 제출합니다.

사용자 사이트 저장소를 `kimhss.github.io`라는 이름으로 만들면 주소는 `https://kimhss.github.io/`가 됩니다.

## 수정 위치

- 소개·프로젝트·경력 문구: `index.html`
- 색상·레이아웃·반응형 디자인: `styles.css` 상단의 `:root` 및 각 섹션
- 메뉴·스크롤 애니메이션: `script.js`

전화번호는 공개 저장소 노출을 피하기 위해 제외했습니다. 이메일, GitHub, Velog, Notion 링크는 `index.html` 하단 Contact 영역에서 바꿀 수 있습니다.

