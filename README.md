# (주)시케인엔지니어링 웹사이트

회사 소개 웹사이트입니다. 정적 페이지 하나(`index.html`)와 `img/` 폴더로 이루어져 있습니다.

## 수정과 배포

`main` 브랜치에 푸시하면 GitHub Actions(`.github/workflows/pages.yml`)가 GitHub Pages로 자동 배포합니다.
별도의 빌드 과정은 없습니다. `index.html`을 브라우저로 열면 그대로 미리 볼 수 있습니다.

## 도메인 연결

저장소 Settings → Pages → Custom domain 에 도메인을 입력하고, DNS에 GitHub Pages 레코드를 추가합니다.
