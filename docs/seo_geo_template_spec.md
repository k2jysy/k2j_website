# K2J 每日研报生成器 SEO & GEO 模板规范

> 供外部自动化生成 `stocks_YYYYMMDD.{en,zh}.html` 与 `options_YYYYMMDD.{en,zh}.html` 的流水线遵循，避免新生成的日报再次引入 SEO/GEO 退化。

## 1. 美股期权异动研报（`reports/options/options_YYYYMMDD.{en,zh}.html`）

1. **禁止内联 Plotly.js 与巨量 CSS**：
   - `<head>` 中统一外链 `<link rel="stylesheet" href="/assets/options-report.css" />` 与 `<script type="text/javascript" src="/assets/plotly-4.1.1.min.js"></script>`（单文件从 ~5 MB 降至 ~165 KB，`<body>` 位于前 9 KB，确保 AI 爬虫完整读取正文）。
2. **必填 `<head>` SEO/GEO 标签**：
   - `<meta name="description">`（包含当期美东日期、市场概览、关键模块）；
   - `<meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1">`；
   - `<link rel="canonical" href="https://k2j.net/reports/options/options_YYYYMMDD.{en|zh}.html">`；
   - **绝对 URL** `hreflang`（`en` / `zh-Hant` / `zh` / `x-default`）；
   - `og:title` / `og:description` / `og:url` / `og:image: https://k2j.net/og-image.png`（1200×630）/ `og:locale`（`en_US` 或 `zh_TW`）；
   - `twitter:card=summary_large_image` + `twitter:image`；
   - Favicon（`/favicon.svg`、`/favicon.ico`、`/apple-touch-icon.png`）、`/site.webmanifest`、`llms.txt`、`llms-full.txt` 与 `feed.xml`；
   - JSON-LD `@graph`：`AnalysisNewsArticle` + `BreadcrumbList`（`https://k2j.net/` → `https://k2j.net/reports/` → 当期报告）+ `FAQPage`。
3. **页头双语互跳与归档返回**：
   - 保留 `.k2j-top-nav` 中的 `← Archive`（`/reports/`）和 `./options_YYYYMMDD.{zh|en}.html` 互跳链接。

## 2. 美股多因子研报（`reports/stocks/stocks_YYYYMMDD.{en,zh}.html`）

1. **路径必须指向 `reports/stocks/stocks_YYYYMMDD.{en,zh}.html`**：
   - `canonical`、`og:url`、`hreflang`、`JSON-LD` `@id`/`mainEntityOfPage`/`BreadcrumbList` item 3 均使用**完整绝对 URL**。
2. **语言标记统一为繁体中文 `zh-Hant` / `zh_TW`**（严禁 `zh-CN`）。
3. **社交分享图**：
   - `og:image`、`twitter:image` 与 JSON-LD `image` 必须指向真实存在的文件（默认 `https://k2j.net/og-image.png`），不要引用未提交的 `youtube_thumbnail_YYYYMMDD.png`。
4. **面包屑第 2 项**：统一指向 `https://k2j.net/reports/`（对应静态 Hub 页 `reports/index.html`）。
5. **GEO / Feed 发现入口**：保留 `favicon`、`llms.txt`、`llms-full.txt`、`feed.xml`。

## 3. 每日发布后同步更新文件

1. `index.html`：`var REPORTS = [` 顶部追加 `'YYYYMMDD',`，`var OPTIONS_REPORTS = [` 顶部追加 `'YYYYMMDD',`。
2. `reports/index.html`：追加当期股票/期权静态链接条目。
3. `sitemap.xml`：追加当期规范 HTML URL（含绝对 `xhtml:link`，不要加入 JS 跳转页或 `.txt`）。
4. `feed.xml`：在 `<channel>` 顶部追加最新双语 `<item>` 并更新 `<lastBuildDate>`。
