---
title: Hexo 功能清单与 Hugo 迁移评估
date: 2026-12-01
draft: true
---

# Hexo 功能清单与 Hugo 迁移评估

## 0. 结论

- 本站内容以纯 Markdown 为主，没有使用 Hexo 标签插件，迁移成本主要在 front-matter、URL 与资源路径。
- 最终选型 **Hugo + PaperMod**：层级分类、归档、标签、RSS、搜索都能用原生能力或少量模板完成，不需要自写构建脚本。
- 原始需求中的二进制分页、年月归档、文章列表折叠、字数统计，已在 Hugo 试用站中实现前两项。

## 1. 站点现状

| 项 | 现状 |
| --- | --- |
| 生成器 | Hexo 7.2.x，CI 使用 Node 20 |
| 主题 | NexT 8.16.0 fork（`themes/next` submodule） |
| 站点地址 | `https://yexiaorain.github.io/Math`，`root: /Math/` |
| 永久链接 | `permalink: :title/`，按文件名生成 |
| 内容 | `source/_posts` 53 篇；`source/_drafts` 8 篇 + `specs/` |
| 页面 | `categories`、`tags`、`yearmonth` 三个索引页 |
| 部署 | GitHub Actions，`yarn build` 后发布 `public/` |

### 1.1 真实需求

| 维度 | 需求 |
| --- | --- |
| 组织方式 | 层级 categories 最重要；tags 只做辅助 |
| 时间属性 | 弱；yearmonth 归档需要保留 |
| 搜索 | 纯静态、中文可用 |
| 内容形态 | 数学公式、代码块、长文 TOC、ipynb 静态页 |
| 交互 | 评论/统计可有可无；不需要 CMS |
| 分发 | 稳定永久链接 + Atom/RSS |

## 2. 功能清单与方案对照

| 需求 | Hexo 方案 | Hugo 方案 |
| --- | --- | --- |
| 文章与页面 | `source/_posts/*.md` + `source/*/index.md` | `content/posts/*.md`，Markdown 直接复用 |
| front-matter | `title/date/categories/tags/description` | 原生支持同名 YAML 字段 |
| URL 规则 | `permalink: :title/`，`root: /Math/` | `content/posts` 挂载为内容根，URL 取文件相对路径 |
| 首页分页 | `index_generator`，每页 10 | 内置 Paginator，每页 10 |
| 二进制分页 | `hexo-bin-pagination` | 自定义分页模板（已实现 `1 2 4 7 »`） |
| 归档 | `hexo-generator-archive` | 自定义 `layouts/archives.html`，按年分组并分页 |
| 年月归档 | 自定义 `yearmonth.njk` + 索引页 | `GroupByDate "2006-01"` 即可 |
| 分类层级 | `hexo-generator-category`，扁平 URL | 原生 taxonomy，支持父/子层级与总览页 |
| 标签 | `hexo-generator-tag` | 原生 taxonomy，可按数量/名称排序 |
| 文章目录 | NexT TOC，支持编号与深度 | `.TableOfContents` + 自定义侧栏 |
| 代码高亮 | Hexo highlight，行号 | Chroma，行号/复制由模板控制 |
| 字数/阅读时长 | `hexo-word-counter` | `.WordCount` / `.ReadingTime` |
| 数学公式 | MathJax | Goldmark passthrough + MathJax |
| Feed | `hexo-generator-feed`，`atom.xml` | 自定义 Atom 输出格式，路径保持一致 |
| 本地搜索 | `hexo-generator-searchdb`（已关闭） | 主题 Fuse.js 搜索页 |
| 草稿 | `source/_drafts`，`--drafts` | `content/drafts` + `draft: true`，`hugo server -D` |
| 图片资源 | `source/img`，文章内相对路径 | `static/img`，路径直接复用 |
| ipynb | 无原生支持 | 自定义 shortcode 解析 `.ipynb` |
| 主题 | NexT fork（背景图、宽屏、列表折叠） | PaperMod + `layouts/` 覆盖 |
| 部署 | GitHub Actions + Hexo | GitHub Actions + `hugo --minify` |
| 评论/统计 | 未启用 | 主题 Giscus/Utterances 可接 |
| 加密 | 安装但未使用 | 无内置，暂不需要 |
| Hexo 标签插件 | 当前未使用 | Hugo shortcodes 等价 |

## 3. 结论与遗留

- **已选型 Hugo**：层级分类、归档分页、标签排序、Atom、搜索、数学、ipynb 均已在试用站验证。
- **URL 保持一致**：文章地址按 `content/posts` 下的相对路径生成，与原有 `/<文件名>/` 对应。
- **草稿隔离**：草稿放在 `content/drafts`，仅在 `hugo server -D` 开发模式可见，生产构建不输出。
- **未迁移项**：评论/访问统计/博客加密当前不需要，暂不接入。

## 4. 与 Hexo `_posts` 的内容差异

原则：当前只做框架迁移，不做文章整理；除资源路径与元数据外，正文保持原样。

### 4.1 文件对应

- 正式文章：`source/_posts` 53 篇 ↔ `content/posts` 53 篇，文件名一一对应，无新增、无缺失。
- 草稿：从 `source/_drafts` 拆分到 `content/drafts`，仅在 `hugo server -D` 可见。
  - 原有 8 篇草稿全部保留；迁移评估文档改名为 `hexo-to-hugo-migration.md`。
  - 新增 2 篇：ipynb 测试页、从 `specs/` 移入的魔方文稿。

### 4.2 元数据差异

| 差异 | 数量 | 文件示例 |
| --- | --- | --- |
| `category` → `categories` | 2 | `2021-12-31-donut.md`、`Fermat_s_two_square_theorem.md` |
| 移除 `mathjax: true`（改为全局开启） | 2 | `2021-12-31-donut.md`、`rubicks_cube.md` |
| 标题去掉行尾空格 | 3 | `2026-01-29-gupiao.md`、`Complex_Analysis_3.md`、`Mathematical_analysis_problems_5.md` |

Hugo 不再使用 `slug` 字段，URL 直接取文件相对路径。

### 4.3 正文差异

53 篇中 38 篇正文完全一致；15 篇有改动，共 39 行，全部属于资源与标记调整：

| 差异 | 数量 | 说明 |
| --- | --- | --- |
| 外链图片本地化 | 10 张 / 7 篇 | 下载到 `static/img/external/<文章名>-N.ext`，正文改为 `../img/external/...` |
| Obsidian 图片语法 | 1 篇 | `MIT_18.06_linear_algebra.md` 的 `![[mit_la_10.png]]` 改为标准 Markdown |
| 摘要标记规范化 | 7 篇 | `<!-- more -->` 统一为 `<!--more-->`，摘要位置不变 |

图片本地化示例：

- `2021-12-31-donut.md`：3 张外链图片 → `2021-12-31-donut-1.png` ~ `-3.png`
- `2023-07-23-Japanese_Mahjong.md`：2 张 → `2023-07-23-Japanese_Mahjong-1.avif`、`-2.jpg`
- `Fermat_s_two_square_theorem.md`、`the_probability_lifesaver.md` 等：各 1 张

### 4.4 结论

- 没有文章增删、标题改写、段落调整或公式改写。
- 差异集中在：图片资源路径、`categories` 字段拼写、`mathjax` 开关、摘要标记空格、标题尾随空格。
- 草稿物理隔离后，生产构建只包含 53 篇正式文章。
