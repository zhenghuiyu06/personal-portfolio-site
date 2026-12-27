# Personal Portfolio Site — 俞政晖 · AI 产品运营

> 🌐 **语言 / Languages**: **简体中文** | [English](./docs/i18n/README.en.md) | [日本語](./docs/i18n/README.ja.md) | [한국어](./docs/i18n/README.ko.md)

基于纯原生 HTML5 与 CSS3 构建的编辑风（Editorial Style）极简个人作品集与在线简历网站，零框架与构建工具依赖，开箱即用。站点围绕 **“俞政晖 · AI 产品运营”** 的职业定位，在响应式单页中系统呈现核心能力矩阵、代表项目作品、技能图谱、活动经历、荣誉奖项与联系渠道。

---

## ✨ 核心亮点

- **编辑风极简视觉美学**：采用暖白纸感底色（`#FAFAF7` / `#F2F2ED`）搭配深森林绿主题色（`#1A5C48`），融合 Google Fonts `Cormorant Garamond` 衬线标题字体与 `Outfit` 无衬线正文字体，兼具杂志级排版质感与清晰的信息层级。
- **零依赖原生单文件架构**：全部页面结构、样式体系与交互动效均内聚于单个 [index.html](./index.html) 与静态图片资源中，无需安装 Node.js 依赖或任何打包工具。
- **清晰完整的作品集信息架构**：
  - **毛玻璃悬浮导航栏 (`nav`)**：`backdrop-filter: blur(24px)` 半透明吸顶导航，支持页内锚点平滑滚动。
  - **首屏名片与核心指标栏 (`.hero` & `.stats-bar`)**：双栏首屏布局，包含有机曲线轮廓头像框、角色定位、个人主张引述、行动按钮及关键成果统计栏。
  - **核心能力矩阵 (`.abilities-grid`)**：双列编号卡片展示核心业务与产品能力，附带中英双语副标题与悬停渐变微交互。
  - **分组项目作品集 (`.projects-grid`)**：按主题分组展示代表项目卡片，支持多类型徽章标签（国家级 / 获奖 / 独立开发 / 开源项目）、项目预览截图、技术栈标签与外部访问链接。
  - **技能图谱 (`.skills-grid`)**：四列胶囊标签（`.skill-pill`）分类呈现工具与技术栈。
  - **活动经历与荣誉奖项 (`.events-grid` & `.honors-row`)**：图文卡片记录行业社区活动参与和荣誉奖项。
  - **高对比度页脚 (`footer`)**：深色沉浸式页脚汇总多维联系方式。
- **响应式适配与丝滑动效**：基于 CSS Grid、Flexbox 与 `@media (max-width: 900px)` 断点适配桌面端与移动端屏幕，内置 `cubic-bezier` 首屏渐次入场动画与滚动视口渐显过渡。

---

## 📂 目录结构

```text
personal-portfolio-site/
├── index.html                   # 单页作品集主入口（HTML5 + 内联 CSS 样式与交互脚本）
├── images/                      # 规范化归档的头像、项目截图与活动照片目录
│   ├── avatar.jpg               # 个人头像照片
│   ├── erya.png                 # 项目作品展示配图
│   ├── zhangjian-viz.png        # 项目作品展示配图（张謇足迹可视化）
│   ├── ancientbooks-fetch.png   # 项目作品展示配图（古籍获取工具）
│   ├── jd-resume.png            # 项目作品展示配图（JD 与简历工具）
│   ├── tvirus-1.png             # 项目作品展示配图
│   ├── 2050-people.jpg          # 行业/社区活动纪实配图
│   └── dingtalk.jpg             # 行业/社区活动纪实配图
├── avatar.jpg                   # 根目录兼容图片副本
├── 2050-people.jpg              # 根目录图片副本
├── dingtalk.jpg                 # 根目录图片副本
├── erya.png                     # 根目录图片副本
├── tvirus-1.png                 # 根目录图片副本
└── README.md                    # 项目说明文档
```

---

## 🚀 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
```

### 2. 本地预览

本项目为纯静态站点，你可以直接用浏览器双击打开 [index.html](./index.html)，或使用任意轻量本地 HTTP 服务预览：

```bash
# 使用 Python 3 内置 HTTP 服务器
python3 -m http.server 8000
```

启动后在浏览器访问 `http://localhost:8000` 即可查看完整效果。

---

## 🌐 部署指南

无需配置任何构建命令（Build Command），可一键托管至主流静态网站平台：

- **GitHub Pages**：进入仓库 **Settings → Pages**，在 Branch 中选择 `main` 分支与 `/ (root)` 目录并保存即可上线。
- **Vercel / Netlify / Cloudflare Pages**：导入本 GitHub 仓库，保持 **Build Command** 为空，**Output Directory** 设为 `.`（根目录）即可自动部署。

---

## 🛠️ 技术栈

- **结构与样式**：语义化 HTML5、现代 CSS3（CSS 自定义属性 / 变量、CSS Grid、Flexbox、`backdrop-filter` 毛玻璃、Keyframe 关键帧动画）
- **字体排印**：Google Fonts（`Cormorant Garamond` & `Outfit`）
- **托管方式**：纯静态资源架构，原生适配 GitHub Pages 与各类 CDN

---

## 🎨 二次定制说明

如需基于此模板定制个人主页，只需按以下步骤修改：

1. **调整主题配色**：编辑 [index.html](./index.html) 顶部 `:root` 中的 CSS 变量（如 `--bg`、`--accent`、`--accent-light`、`--max` 等）。
2. **更新文案与履历**：修改 [index.html](./index.html) 中首屏介绍、核心能力、项目卡片、技能胶囊标签、活动经历及页脚联系方式。
3. **替换图片素材**：替换 `images/` 目录下的头像、项目截图与活动照片，并同步更新对应 `<img>` 标签的 `src` 路径。
