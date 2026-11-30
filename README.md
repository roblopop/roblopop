# 로블팝 — 로블록스 쇼츠 채널 홈페이지

로블팝(@RobloPopKR) 채널 홈페이지입니다. HTML/CSS/JS가 `index.html` 한 파일에 들어 있어 서버나 빌드 도구 없이 그대로 열고, 그대로 올릴 수 있습니다.

- 채널: https://www.youtube.com/@RobloPopKR
- 첫 쇼츠: https://youtube.com/shorts/b0WKWVeFJlw
- **공개 주소: https://roblopop.github.io/roblopop/**

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 페이지 전체 (HTML + CSS + JS 포함) |
| `assets/hero.jpg` / `hero-mobile.jpg` | 웹용 배너 (데스크톱 / 모바일) |
| `assets/featured.jpg` | EP.01 대표 프레임 (영상 포스터) |
| `assets/short1~4.jpg` | EP.01 장면 4컷 (누르면 해당 초부터 재생) |
| `assets/shorts-01.mp4` | 웹 재생용 720x1280 영상 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리를 건너뛰게 하는 빈 파일 |

## 고칠 곳 — `index.html` 맨 아래 `CONFIG`

채널 주소, 쇼츠 주소, 협업 문의 메일을 이 한 곳에서 바꾸면 페이지 전체 링크가 같이 바뀝니다.

## 배포

`main` 브랜치 루트를 그대로 GitHub Pages로 올립니다 (`.nojekyll` 포함, 모든 경로가 상대경로).

Pages 소스는 **Deploy from a branch → `main` / `/ (root)`** 입니다.

## 참고

- 이 페이지는 Roblox Corporation과 공식 제휴 관계가 없는 개인 채널 페이지입니다.
