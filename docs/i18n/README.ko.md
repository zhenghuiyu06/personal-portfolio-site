# Personal Portfolio Site — 위정후이(俞政晖) · AI 프로덕트 오퍼레이션

> 🌐 **언어 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | **한국어**

라이브 사이트: https://zhenghuiyu06.github.io/personal-portfolio-site/

프레임워크나 빌드 도구 없이 순수 네이티브 HTML5와 CSS3로 구축한 에디토리얼 스타일의 미니멀 개인 포트폴리오 및 온라인 이력서 웹사이트입니다. **「디지털 인문학 × AI 프로덕트 오퍼레이션」** 포지션을 중심으로 핵심 역량, 13개의 대표 프로젝트 및 오픈소스 Agent Skills 생태계, 기술 스택, 컨퍼런스 참여 및 수상 이력을 한눈에 정리했습니다.

---

## ✨ 주요 특징

- **에디토리얼 미니멀 비주얼**: 따뜻한 아이보리 배경(`#FAFAF7` / `#F2F2ED`)과 딥 포레스트 그린(`#1A5C48`) 포인트 컬러에 `Cormorant Garamond` 세리프와 `Outfit` 산세리프 서체를 조화롭게 결합했습니다.
- **제로 의존성 단일 파일 아키텍처**: 모든 마크업, 스타일 및 인터랙션 스크립트가 [index.html](../../index.html)과 `images/` 정적 리소스에 깔끔하게 담겨 있습니다.
- **3개 카테고리 · 13개 프로젝트 및 실시간 필터링**:
  - **📜 디지털 인문학 & 인터랙티브 내러티브 (4개)**: 《산성유해(山城有解)》 WAKEATHON 2027 WebGL2 인터랙티브 게임, 《장건 시로 · 난퉁 만유 & 시공간 나침반》, 국가사회과학기금 《이아(尔雅)》 온톨로지 구축, `ancientbooks-fetch`.
  - **⚡ AI 프로덕트 개발 & 비즈니스 실천 (5개)**: `HangTodo · Bookmark Edition`(macOS 네이티브 Swift 앱), 《어휘 리콜 룸(Vocabulary Recall Room)》, `JobQuest Companion`, `T바이러스 소셜`(해커톤 3등상), 대입 진학 컨설팅 1인 비즈니스.
  - **🧩 오픈소스 Agent Skills 생태계 (4개)**: `youtube-material-research-skill`, `image-story-video-wizard`, `lower-english-ai-rate`, `kaoyan-english-one-distill`.
- **반응형 레이아웃 & 부드러운 인터랙션**: 상단 카테고리 필터 바, 글래스모피즘 고정 내비게이션, `IntersectionObserver` 기반 스크롤 페이드인 애니메이션을 지원합니다.

---

## 📂 디렉터리 구조

```text
personal-portfolio-site/
├── index.html                   # 단일 페이지 포트폴리오 진입점 (HTML5 + 인라인 CSS/JS)
├── images/                      # 프로필, 프로젝트 커버 및 행사 사진
│   ├── avatar.jpg
│   ├── shancheng-youjie.jpg     # 《산성유해》 실기 시연 커버 이미지
│   ├── zhangjian-viz.png        # 장건 시로 시각화 이미지
│   ├── erya.png                 # 《이아》 온톨로지 작업 화면
│   ├── ancientbooks-fetch.png
│   ├── jd-resume.png            # JobQuest Companion 화면
│   ├── tvirus-1.png
│   ├── 2050-people.jpg
│   └── dingtalk.jpg
├── docs/i18n/                   # 영문·일문·국문 README 디렉터리
└── README.md                    # 간체 중국어 메인 문서
```

---

## 🚀 빠른 시작

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000`에 접속하거나 [index.html](../../index.html)을 직접 열어 확인할 수 있습니다.

---

## 🌐 배포

`main` 브랜치 루트를 기준으로 **GitHub Pages**에 자동 배포되어 있습니다:
https://zhenghuiyu06.github.io/personal-portfolio-site/
