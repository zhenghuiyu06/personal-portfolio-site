# Personal Portfolio Site — Yu Zhenghui · AI Product Operations

> 🌐 **Languages**: [简体中文](../../README.md) | **English** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

Live Site: https://zhenghuiyu06.github.io/personal-portfolio-site/

An editorial-style minimalist personal portfolio and online resume built with pure native HTML5 and CSS3—zero frameworks, zero build tools, ready out of the box. Centered around **Digital Humanities × AI Product Operations**, this responsive single-page site showcases core capabilities, 13 featured projects & open-source Agent Skills, tech stack, industry events, and honors.

---

## ✨ Highlights

- **Editorial Minimalist Aesthetic**: Warm paper-ivory palette (`#FAFAF7` / `#F2F2ED`) paired with deep forest emerald (`#1A5C48`), using `Cormorant Garamond` display serif and `Outfit` geometric sans-serif typography.
- **Zero-Dependency Architecture**: All markup, styles, and interactive scripts live inside [index.html](../../index.html) alongside static media in `images/`, requiring no bundler or Node.js setup.
- **13 Curated Projects Across 3 Filterable Categories**:
  - **📜 Digital Humanities & Interactive Narrative (4)**: *Shancheng Youjie* (WAKEATHON 2027 interactive WebGL2 game), *Zhang Jian Poetry Trail & Spatiotemporal Compass*, National Social Science Fund *Erya* Ontology, and `ancientbooks-fetch`.
  - **⚡ AI Products & Business Practice (5)**: `HangTodo · Bookmark Edition` (native macOS Swift app), *Vocabulary Recall Room* (local-first OCR + spaced repetition), `JobQuest Companion`, *T-Virus Social* (Hackathon 3rd Prize), and *Gaokao Advisory* (100% satisfaction solo business).
  - **🧩 Open-Source Agent Skills Ecosystem (4)**: `youtube-material-research-skill`, `image-story-video-wizard`, `lower-english-ai-rate`, and `kaoyan-english-one-distill`.
- **Responsive & Smooth Interactions**: Interactive category filter bar, frosted-glass sticky navigation, adaptive CSS Grid layouts, and `IntersectionObserver` scroll reveal animations.

---

## 📂 Directory Structure

```text
personal-portfolio-site/
├── index.html                   # Single-page portfolio entry (HTML5 + inline CSS & JS)
├── images/                      # Avatar, project covers, and event photos
│   ├── avatar.jpg
│   ├── shancheng-youjie.jpg     # Shancheng Youjie gameplay cover
│   ├── zhangjian-viz.png        # Zhang Jian Poetry Trail visual
│   ├── erya.png                 # Erya ontology Leaf-Writer screenshot
│   ├── ancientbooks-fetch.png
│   ├── jd-resume.png            # JobQuest Companion screenshot
│   ├── tvirus-1.png
│   ├── 2050-people.jpg
│   └── dingtalk.jpg
├── docs/i18n/                   # English, Japanese, and Korean READMEs
└── README.md                    # Primary Simplified Chinese README
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser (or open [index.html](../../index.html) directly).

---

## 🌐 Deployment

Hosted live on **GitHub Pages** from the `main` branch root:
https://zhenghuiyu06.github.io/personal-portfolio-site/
