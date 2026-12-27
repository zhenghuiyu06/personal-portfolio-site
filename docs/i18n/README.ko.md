# Personal Portfolio Site — 위정후이(俞政晖) · AI 프로덕트 오퍼레이션

> 🌐 **언어 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | **한국어**

별도의 빌드 도구나 외부 프레임워크 의존성 없이 순수 네이티브 HTML5와 CSS3만으로 제작된 에디토리얼 스타일의 미니멀 개인 포트폴리오 및 온라인 이력서 웹사이트입니다. **'위정후이(俞政晖) · AI 프로덕트 오퍼레이션(AI Product Operations)'** 포지셔닝을 중심으로 핵심 역량, 대표 프로젝트, 기술 스택, 커뮤니티 및 행사 활동, 수상 경력, 연락처 정보를 반응형 단일 페이지에 담아냈습니다.

---

## ✨ 주요 특징

- **에디토리얼 미니멀리즘 디자인**: 따뜻한 오프화이트 배경(`#FAFAF7` / `#F2F2ED`)과 딥 포레스트 그린 포인트 컬러(`#1A5C48`)를 조화시키고, Google Fonts의 세리프 타이틀 폰트 `Cormorant Garamond`와 산세리프 본문 폰트 `Outfit`을 매치하여 매거진처럼 깔끔한 가독성을 제공합니다.
- **제로 의존성(Zero-Dependency) 단일 파일 아키텍처**: 모든 레이아웃, 스타일시트, 인터랙션이 단일 [index.html](../../index.html) 파일과 정적 이미지 에셋으로만 구성되어 Node.js 빌드 파이프라인이나 서드파티 JS 프레임워크 없이 즉시 실행됩니다.
- **체계적인 포트폴리오 섹션 구성**:
  - **글래스모피즘 상단 내비게이션 (`nav`)**: `backdrop-filter: blur(24px)` 반투명 블러 효과와 부드러운 앵커 스크롤 지원.
  - **히어로 섹션 & 핵심 지표 바 (`.hero` & `.stats-bar`)**: 비정형 곡선 프로필 프레임, 핵심 슬로건, 액션 버튼 및 주요 성과 통계 바로 구성된 2단 레이아웃.
  - **핵심 역량 매트릭스 (`.abilities-grid`)**: 넘버링 인덱스, 중·영문 부제, 호버 그라데이션 마이크로 인터랙션을 갖춘 2열 역량 카드.
  - **카테고리별 프로젝트 쇼케이스 (`.projects-grid`)**: 배지 태그(국가급 / 수상 / 1인 개발 / 오픈소스), 프로젝트 스크린샷, 기술 태그 및 외부 링크를 포함한 카드 그리드.
  - **스킬 맵 (`.skills-grid`)**: 4열 캡슐형 태그(`.skill-pill`)로 정리된 직관적인 스킬 스택.
  - **행사 참여 및 수상 내역 (`.events-grid` & `.honors-row`)**: 업계 및 커뮤니티 활동 사진과 수상 이력을 보여주는 비주얼 카드.
  - **고대비 푸터 (`footer`)**: 다크 톤 배경으로 시각적 무게감을 잡아주는 다채널 연락처 영역.
- **반응형 레이아웃 & 모션 디테일**: CSS Grid, Flexbox 및 `@media (max-width: 900px)` 미디어 쿼리로 데스크톱과 모바일 화면에 모두 대응하며, `cubic-bezier` 등장 애니메이션과 스크롤 페이드인 전환 효과를 제공합니다.

---

## 📂 디렉터리 구조

```text
personal-portfolio-site/
├── index.html                   # 단일 페이지 포트폴리오 엔트리 (HTML5 + 내장 CSS 및 스크립트)
├── images/                      # 프로필, 프로젝트 및 행사 이미지 에셋 폴더
│   ├── avatar.jpg               # 프로필 사진
│   ├── erya.png                 # 프로젝트 쇼케이스 프리뷰
│   ├── zhangjian-viz.png        # 프로젝트 쇼케이스 프리뷰 (장젠 발자취 시각화)
│   ├── ancientbooks-fetch.png   # 프로젝트 쇼케이스 프리뷰 (고서 수집 도구)
│   ├── jd-resume.png            # 프로젝트 쇼케이스 프리뷰 (JD·이력서 도구)
│   ├── tvirus-1.png             # 프로젝트 쇼케이스 프리뷰
│   ├── 2050-people.jpg          # 행사 활동 사진
│   └── dingtalk.jpg             # 행사 활동 사진
├── avatar.jpg                   # 호환성을 위한 루트 경로 이미지 사본
├── 2050-people.jpg              # 루트 경로 이미지 사본
├── dingtalk.jpg                 # 루트 경로 이미지 사본
├── erya.png                     # 루트 경로 이미지 사본
├── tvirus-1.png                 # 루트 경로 이미지 사본
└── README.md                    # 프로젝트 문서
```

---

## 🚀 빠른 시작

### 1. 저장소 클론

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
```

### 2. 로컬 미리보기

순수 정적 웹사이트이므로 브라우저에서 [index.html](../../index.html) 파일을 직접 열거나, 가벼운 로컬 HTTP 서버를 실행하여 확인할 수 있습니다.

```bash
# Python 3 내장 HTTP 서버 실행
python3 -m http.server 8000
```

실행 후 브라우저에서 `http://localhost:8000`에 접속합니다.

---

## 🌐 배포 안내

별도의 빌드 명령어가 필요하지 않으므로 모든 정적 웹 호스팅 플랫폼에 즉시 배포할 수 있습니다.

- **GitHub Pages**: 저장소의 **Settings → Pages** 메뉴에서 브랜치를 `main`, 폴더를 `/ (root)`로 선택한 뒤 저장합니다.
- **Vercel / Netlify / Cloudflare Pages**: GitHub 저장소를 연결한 뒤 **Build Command**를 비워 두고 **Output Directory**를 `.`(루트)로 설정합니다.

---

## 🛠️ 기술 스택

- **마크업 & 스타일링**: 시맨틱 HTML5, 모던 CSS3 (CSS 변수 / Custom Properties, CSS Grid, Flexbox, `backdrop-filter`, Keyframe 애니메이션)
- **타이포그래피**: Google Fonts (`Cormorant Garamond` & `Outfit`)
- **배포 환경**: GitHub Pages 및 주요 CDN에서 즉시 호스팅 가능한 정적 에셋 구조

---

## 🎨 커스터마이징 가이드

이 템플릿을 바탕으로 나만의 포트폴리오를 만들려면 다음 항목을 수정하세요.

1. **테마 컬러 변경**: [index.html](../../index.html) 상단의 `:root` CSS 변수(`--bg`, `--accent`, `--accent-light`, `--max` 등)를 원하는 색상으로 조정합니다.
2. **콘텐츠 및 프로젝트 수정**: [index.html](../../index.html) 내부의 히어로, 핵심 역량, 프로젝트 카드, 스킬 태그, 행사 및 푸터 섹션의 텍스트와 링크를 업데이트합니다.
3. **이미지 에셋 교체**: `images/` 폴더 안의 프로필 사진과 프로젝트 스크린샷을 교체하고 해당 `<img>` 태그의 `src` 경로를 맞춰 줍니다.
