# StageBot Modular Landing Page

정적 단일 파일 랜딩페이지입니다. GitHub Pages, Netlify Drop, Vercel 등 정적 호스팅에 바로 배포할 수 있습니다.

## 파일 구성

- `index.html`: 이미지가 data URI로 내장된 단일 HTML 랜딩페이지
- `.nojekyll`: GitHub Pages에서 Jekyll 처리를 우회하고 정적 파일을 그대로 배포하기 위한 표시 파일
- `README_배포방법.txt`: 원본 간단 배포 메모

## 확인된 배포 특성

- 빌드 도구가 필요 없습니다.
- 외부 JS/CSS/이미지 파일 의존성이 없습니다.
- 문의 폼은 `mailto:stagebot.modular@example.com` 데모 동작입니다. 실제 리드 수집이 필요하면 Formspree/Netlify Forms/서버 API 등으로 교체하세요.

## GitHub Pages 배포 요약

GitHub Pages 설정은 `main` 브랜치의 루트(`/`)를 소스로 사용하면 됩니다.

에이전트는 저장소 정책상 `git commit`/`git push`를 실행하지 않습니다. 이 폴더는 `main` 브랜치 Git 저장소로 초기화되어 있으므로, 배포 시 아래 명령은 사용자가 직접 실행하세요.

```bash
cd /home/wonker/realtime_ws/src/StageBot_Modular_LandingPage_Deploy

gh auth login
OWNER=$(gh api user --jq .login)
REPO=stagebot-modular-landingpage

git add index.html .nojekyll README.md README_배포방법.txt
git commit -m "Publish StageBot landing page"

gh repo create "$OWNER/$REPO" --public --source=. --remote=origin
git push -u origin main

gh api -X POST "repos/$OWNER/$REPO/pages" \
  -f 'source[branch]=main' \
  -f 'source[path]=/' \
  || gh api -X PUT "repos/$OWNER/$REPO/pages" \
    -f 'source[branch]=main' \
    -f 'source[path]=/'

gh api "repos/$OWNER/$REPO/pages" --jq .html_url
```

예상 URL 형식:

```text
https://<OWNER>.github.io/stagebot-modular-landingpage/
```

현재 로컬 git 사용자명이 `williewonker777`라면 예상 URL은 다음과 같습니다.

```text
https://williewonker777.github.io/stagebot-modular-landingpage/
```
