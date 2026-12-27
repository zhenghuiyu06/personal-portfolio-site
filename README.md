# Personal Portfolio Site — 俞政晖 · AI 产品运营

> 🌐 **语言 / Languages**: **简体中文** | [English](./docs/i18n/README.en.md) | [日本語](./docs/i18n/README.ja.md) | [한국어](./docs/i18n/README.ko.md)

在线访问：https://zhenghuiyu06.github.io/personal-portfolio-site/

基于纯原生 HTML5 与 CSS3 构建的编辑风（Editorial Style）极简个人作品集与在线简历网站，零框架与构建工具依赖，开箱即用。站点围绕 **“数字人文 × AI 产品运营”** 定位，在响应式单页中系统呈现核心能力矩阵、13 项代表作品与开源 Agent Skills 生态、技能图谱、行业峰会参与及荣誉奖项。

---

## ✨ 核心亮点

- **编辑风极简视觉美学**：采用暖白纸感底色（`#FAFAF7` / `#F2F2ED`）搭配深森林绿主题色（`#1A5C48`），融合 `Cormorant Garamond` 衬线标题与 `Outfit` 无衬线正文，兼具杂志级排版质感与清晰的信息层级。
- **零依赖原生单文件架构**：全部页面结构、样式体系与交互脚本内聚于 [index.html](./index.html) 与 `images/` 静态素材，无需 Node.js 构建流程。
- **三大板块 13 项作品与交互式分类筛选**：
  - **📜 数字人文与互动叙事（4 项）**：《山城有解》雾客松互动解惑游戏、`张謇诗路 · 南通漫游 & 时空罗盘`、国家社科基金《尔雅》本体构建、`ancientbooks-fetch` 古籍自动化提取工具。
  - **⚡ AI 产品开发与商业实践（5 项）**：`HangTodo · Bookmark Edition`（macOS 原生 Swift 书签挂绳待办）、`词汇回忆室`（本地优先英语词汇主动回忆工具）、`JobQuest Companion`（JD 简历智能修改助手）、`T 病毒社交`（黑客松三等奖）、`高考志愿填报咨询`（独立商业闭环）。
  - **🧩 开源 Agent Skills 生态（4 项）**：`youtube-material-research-skill`、`image-story-video-wizard`、`lower-english-ai-rate`、`kaoyan-english-one-distill`。
- **响应式适配与精致微交互**：支持项目顶部分类筛选、桌面/移动端自适应网格、毛玻璃吸顶导航与 `IntersectionObserver` 视口渐显过渡。

---

## 📂 目录结构

```text
personal-portfolio-site/
├── index.html                   # 单页作品集主入口（HTML5 + 内联 CSS 与筛选/动效脚本）
├── images/                      # 规范化归档的头像、项目截图与活动照片目录
│   ├── avatar.jpg               # 个人头像照片
│   ├── shancheng-youjie.jpg     # 《山城有解》实机演示封面图
│   ├── zhangjian-viz.png        # 张謇诗路 / 时空罗盘可视化配图
│   ├── erya.png                 # 《尔雅》本体构建 Leaf-Writer 配图
│   ├── ancientbooks-fetch.png   # ancientbooks-fetch 项目配图
│   ├── jd-resume.png            # JobQuest Companion（JD 简历助手）配图
│   ├── tvirus-1.png             # T 病毒社交项目配图
│   ├── 2050-people.jpg          # 杭州 2050 大会纪实照
│   └── dingtalk.jpg             # 钉钉 AI 峰会纪实照
├── docs/i18n/                   # 英、日、韩多语种文档目录
└── README.md                    # 简体中文主文档
```

---

## 🚀 快速开始

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
python3 -m http.server 8000
```

在浏览器访问 `http://localhost:8000` 即可预览完整页面，或直接双击打开 [index.html](./index.html)。

---

## 🌐 部署方式

仓库已开启 **GitHub Pages**（`main` 分支根目录自动构建），访问地址：
https://zhenghuiyu06.github.io/personal-portfolio-site/
