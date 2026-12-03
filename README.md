# lsoyeno 포트폴리오

AI·SW 전공 2학년의 개인 포트폴리오 웹사이트입니다.
HTML · CSS · JavaScript만으로 만들었고, GitHub Pages로 배포합니다.

## 주요 기능

- 반응형 레이아웃 (PC · 태블릿 · 모바일)
- 다크 모드 전환 (선택한 테마를 기억)
- 프로젝트 분류 필터 (전체 / Web / XR / DB)
- 스크롤 등장 애니메이션, 숫자 카운트, 타이핑 효과
- 현재 섹션에 맞춰 메뉴 강조
- 접근성: 본문 바로가기 링크, 키보드 포커스 표시, 애니메이션 줄이기 설정 존중

## 폴더 구조

```
portfolio/
├── index.html        # 메인 페이지 (소개 · 기술 스택 · 프로젝트 · 연락처)
├── about.html        # 상세 소개 페이지
├── css/
│   └── style.css     # 전체 스타일 (맨 위 :root 에서 색상 변경)
├── js/
│   └── script.js     # 다크 모드, 메뉴, 필터, 애니메이션
├── images/
│   ├── logo.svg      # 로고 · 파비콘
│   └── og-image.png  # 링크 공유 미리보기 이미지
├── .nojekyll         # GitHub Pages가 파일을 그대로 쓰도록 하는 설정
└── README.md
```

## 올리기 전에 바꿔야 할 것

| 위치 | 바꿀 내용 |
|------|-----------|
| `index.html`, `about.html` | `lsoyeno` → 본인 이름 (원하면) |
| `index.html` 연락처 | `your-email@example.com` → 본인 이메일 |
| `index.html` `og:url` | 실제 배포 주소 |
| 프로젝트 카드의 `GitHub ↗` 링크 | 각 프로젝트 저장소 주소 |

## GitHub Pages 배포 방법

1. GitHub에서 **New repository** 클릭 → 이름 입력(예: `portfolio`) → **Public** 선택 → Create
2. 저장소 화면에서 **uploading an existing file** 클릭
3. 이 폴더 **안의 파일과 폴더 전부**를 끌어다 놓기 (`index.html`이 저장소 맨 위에 있어야 함)
   - `.nojekyll`처럼 점(.)으로 시작하는 파일은 탐색기에서 숨겨질 수 있어요. 안 올라가도 사이트는 정상 동작합니다.
4. **Commit changes** 클릭
5. **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `/(root)` → **Save**
6. 1~2분 뒤 `https://<GitHub아이디>.github.io/<저장소이름>/` 에서 확인

### Git 명령어로 올리는 경우

```bash
cd portfolio
git init
git add .
git commit -m "포트폴리오 첫 배포"
git branch -M main
git remote add origin https://github.com/<GitHub아이디>/<저장소이름>.git
git push -u origin main
```

## 사용 기술

HTML5 · CSS3 (Flex, Grid, CSS 변수) · Vanilla JavaScript (IntersectionObserver) · [Pretendard 폰트](https://github.com/orioncactus/pretendard)
