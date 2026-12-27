# Personal Portfolio Site — 俞政暉 · AI プロダクトオペレーション

> 🌐 **言語 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | **日本語** | [한국어](./README.ko.md)

公開サイト：https://zhenghuiyu06.github.io/personal-portfolio-site/

純粋な HTML5 と CSS3 のみで構築した、エディトリアルスタイルのミニマルな個人ポートフォリオ兼オンライン履歴書サイトです。フレームワークやビルドツールに依存せず、**「デジタル・ヒューマニティーズ × AI プロダクトオペレーション」** を軸に、コア能力、13 件の代表プロジェクトおよびオープンソース Agent Skills、スキルスタック、イベント参加実績・受賞歴を 1 ページで分かりやすく紹介しています。

---

## ✨ 主な特徴

- **エディトリアル調のミニマルデザイン**：温かみのあるアイボリー基調（`#FAFAF7` / `#F2F2ED`）に深緑のアクセント（`#1A5C48`）を合わせ、`Cormorant Garamond` と `Outfit` による洗練されたタイポグラフィを採用しています。
- **ゼロ依存のシングルファイル構成**：HTML・CSS・軽量スクリプトを [index.html](../../index.html) に集約し、ビルド手順なしで即座に公開可能です。
- **3 カテゴリ・13 件のプロジェクト＆絞り込みフィルター**：
  - **📜 デジタル・ヒューマニティーズ＆インタラクティブ表現（4 件）**：『山城有解』（WAKEATHON 2027 WebGL2 体験ゲーム）、『張謇詩路・南通漫遊＆時空羅針盤』、国家社会科学基金『爾雅』オントロジー構築、`ancientbooks-fetch`。
  - **⚡ AI プロダクト開発＆ビジネス実践（5 件）**：`HangTodo · Bookmark Edition`（macOS ネイティブ Swift アプリ）、『語彙リコールルーム』、`JobQuest Companion`、`Tウイルス社交`（ハッカソン 3 等賞）、大学受験進路コンサルティング事業。
  - **🧩 オープンソース Agent Skills エコシステム（4 件）**：`youtube-material-research-skill`、`image-story-video-wizard`、`lower-english-ai-rate`、`kaoyan-english-one-distill`。
- **レスポンシブ＆スムーズな操作感**：カテゴリフィルター、すりガラス調の固定ナビゲーション、および `IntersectionObserver` によるスクロール表示アニメーションを備えています。

---

## 📂 ディレクトリ構成

```text
personal-portfolio-site/
├── index.html                   # ポートフォリオ本体（HTML5 + インライン CSS / JS）
├── images/                      # アバター・プロジェクト画面・イベント写真
│   ├── avatar.jpg
│   ├── shancheng-youjie.jpg     # 『山城有解』実機デモカバー画像
│   ├── zhangjian-viz.png        # 張謇詩路ビジュアライゼーション
│   ├── erya.png                 # 『爾雅』オントロジー画面
│   ├── ancientbooks-fetch.png
│   ├── jd-resume.png            # JobQuest Companion 画面
│   ├── tvirus-1.png
│   ├── 2050-people.jpg
│   └── dingtalk.jpg
├── docs/i18n/                   # 英語・日本語・韓国語ドキュメント
└── README.md                    # 簡体字中国語メインドキュメント
```

---

## 🚀 クイックスタート

```bash
git clone https://github.com/zhenghuiyu06/personal-portfolio-site.git
cd personal-portfolio-site
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` にアクセスするか、[index.html](../../index.html) を直接開いてプレビューできます。

---

## 🌐 デプロイ

`main` ブランチのルートから **GitHub Pages** に自動公開されています：
https://zhenghuiyu06.github.io/personal-portfolio-site/
