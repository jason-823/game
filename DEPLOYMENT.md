# GitHub Pages 배포 방법

이 프로젝트는 Vite + React 정적 사이트입니다.
`node_modules`와 `dist`는 GitHub에 올리지 않습니다. GitHub Actions가 `npm ci`와 `npm run build`를 실행해 `dist`를 자동 배포합니다.

## 1. 처음 한 번만 실행

```bash
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/깃허브아이디/game-introduce.git
git push -u origin main
```

## 2. GitHub Pages 설정

GitHub 저장소 → Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 변경합니다.

## 3. 이후 수정 후 배포

```bash
git add .
git commit -m "Update site"
git push
```

## 주의

- 저장소 이름을 `game-introduce`가 아닌 다른 이름으로 만들어도 `vite.config.js`가 자동으로 base 경로를 맞춥니다.
- `username.github.io` 형태의 루트 페이지 저장소라면 base는 `/`로 자동 설정됩니다.
- 이미지 경로는 `import.meta.env.BASE_URL` 기준으로 수정되어 GitHub Pages 하위 경로에서도 깨지지 않습니다.
