# Personal Portfolio Site — Yu Zhenghui · AI Product Operations

> 🌐 **Languages**: [简体中文](../../README.md) | **English** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

A minimal, editorial-style personal portfolio and online resume website built with pure native HTML5 and CSS3—zero build tools or external framework dependencies required. Designed around the positioning of **Yu Zhenghui · AI Product Operations**, it presents core competencies, representative projects, skill sets, community events, honors, and contact channels on a single responsive page.

---

## ✨ Key Highlights

- **Editorial Minimalist Aesthetic**: Crafted with a warm off-white palette (`#FAFAF7` / `#F2F2ED`) paired with deep forest green accents (`#1A5C48`), combining `Cormorant Garamond` serif display typography with `Outfit` sans-serif body text for a clean, magazine-like reading experience.
- **Zero-Dependency Native Architecture**: All layout, styling, and interactive transitions live inside a single [index.html](../../index.html) file alongside static image assets—no Node.js build pipeline or third-party JS frameworks needed.
- **Structured Portfolio Sections**:
  - **Frosted-Glass Navigation (`nav`)**: Fixed top bar with `backdrop-filter: blur(24px)` and smooth anchor scrolling.
  - **Hero & Metrics Bar (`.hero` & `.stats-bar`)**: Two-column introduction with an organic-shaped portrait frame, role statement, call-to-action buttons, and key achievement statistics.
  - **Core Competencies Grid (`.abilities-grid`)**: Two-column cards featuring numbered indices, bilingual subtitles, and subtle gradient hover micro-interactions.
  - **Categorized Project Showcase (`.projects-grid`)**: Grouped project cards equipped with category badges (National / Award / Solo Build / Open Source), screenshots, tech tags, and external links.
  - **Skills Matrix (`.skills-grid`)**: Four-column pill-based skill taxonomy for rapid scanning.
  - **Events & Honors (`.events-grid` & `.honors-row`)**: Visual cards highlighting industry/community event participation and awards.
  - **High-Contrast Footer (`footer`)**: Dark-themed footer summarizing contact channels.
- **Responsive & Motion-Enhanced**: Built with CSS Grid, Flexbox, and `@media (max-width: 900px)` breakpoints for desktop and mobile devices, enhanced with smooth `cubic-bezier` entrance animations and scroll-reveal transitions.

---

## 📂 Directory Structure

```text
personal-portfolio-site/
├── index.html                   # Single-page portfolio entry (HTML5 + embedded CSS & scripts)
├── images/                      # Structured visual assets for portrait, projects, and events
│   ├── avatar.jpg               # Profile portrait
│   ├── erya.png                 # Project showcase preview
│   ├── zhangjian-viz.png        # Project showcase preview (Zhang Jian footprint visualization)
│   ├── ancientbooks-fetch.png   # Project showcase preview (Ancient books tool)
│   ├── jd-resume.png            # Project showcase preview (JD & resume tool)
│   ├── tvirus-1.png             # Project showcase preview
│   ├── 2050-people.jpg          # Event highlight photo
│   └── dingtalk.jpg             # Event highlight photo
├── avatar.jpg                   # Root-level image copy for compatibility
├── 2050-people.jpg              # Root-level image copy
├── dingtalk.jpg                 # Root-level image copy
├── erya.png                     # Root-level image copy
├── tvirus-1.png                 # Root-level image copy
└── README.md                    # Project documentation
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
```

### 2. Preview Locally

Since this is a pure static site, you can open [index.html](../../index.html) directly in any modern browser, or serve it via a lightweight local HTTP server:

```bash
# Using Python 3 built-in HTTP server
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## 🌐 Deployment

This repository can be deployed out of the box to any static hosting platform without a build command:

- **GitHub Pages**: Go to repository **Settings → Pages**, select branch `main` and folder `/ (root)`, then save.
- **Vercel / Netlify / Cloudflare Pages**: Import the GitHub repository, leave the **Build Command** empty, and set the **Output Directory** to `.` (root).

---

## 🛠️ Tech Stack

- **Markup & Styling**: Semantic HTML5, Modern CSS3 (Custom Properties / CSS Variables, CSS Grid, Flexbox, `backdrop-filter`, Keyframe Animations)
- **Typography**: Google Fonts (`Cormorant Garamond` & `Outfit`)
- **Deployment**: Pure static assets compatible with GitHub Pages and mainstream CDNs

---

## 🎨 Customization Guide

To adapt this template for your own portfolio:

1. **Theme Colors**: Edit the `:root` CSS variables at the top of [index.html](../../index.html) (such as `--bg`, `--accent`, `--accent-light`, and `--max`).
2. **Content & Projects**: Update the text, badges, tags, and links inside the Hero, Abilities, Projects, Skills, Events, and Footer sections in [index.html](../../index.html).
3. **Visual Assets**: Replace the portrait, project screenshots, and event photos inside the `images/` directory and update the corresponding `src` attributes.
