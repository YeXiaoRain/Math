---
title: Hexo 功能清单与 MkDocs 迁移评估
date: 2026-12-01
slug: hexo-to-mkdocs-migration
draft: true
---

# Hexo 功能清单与 MkDocs 迁移评估

## 0. 结论

- 本站内容以纯 Markdown 为主，**没有使用任何 Hexo 标签插件**（`{% %}`），迁移的主要内容成本在 front-matter、URL 和资源路径。
- MkDocs 侧功能覆盖度高：博客、分类、标签、归档、分页、TOC、搜索、代码高亮、数学公式都有成熟方案，`mkdocs-jupyter` 还能直接补上 Hexo 缺失的 ipynb 能力。
- 按本次需求澄清：基础能力（Markdown、静态页、永久链接、RSS、搜索）各候选没有决定性差距；真正的差异是层级 categories、中文静态搜索、yearmonth、ipynb 工作流和主题维护。
- 需求形态更接近「带时间戳的个人数学笔记站」，不是以时间流为核心的博客；categories 层级优先，tags 只做辅助。
- 主要自定义点收敛为：二进制分页、年月归档、文章列表折叠、字数统计；其中后两项可放弃。
- 生态风险需要正视：**Material for MkDocs 已进入维护期**（关键修复到 2027-05-05），继任者为 Zensical（0.1，2026-11-05）；MkDocs 2.0 长期只有 pre-release，不纳入评估。
- 建议目标：**MkDocs 1.6.1 + Material 9.8.2 + 内置 blog/tags 插件 + mkdocs-rss-plugin**，先并行迁移验证，再评估 Zensical；只考虑稳定的 MkDocs 1.x，2.0 不纳入本次评估。选型 PoC 必须把「层级 categories + 中文搜索 + ipynb 预转换」列为验收项。

## 1. 站点现状

| 项 | 现状 |
| --- | --- |
| 生成器 | Hexo 7.2.x，CI 使用 Node 20 |
| 主题 | NexT 8.16.0 的 fork（`themes/next` submodule，分支 `cmmblog`） |
| 站点地址 | `https://yexiaorain.github.io/Math`，`root: /Math/` |
| 永久链接 | `permalink: :title/`，按文件名 slug 生成 |
| 内容 | `source/_posts` 53 篇；`source/_drafts` 8 篇 + `specs/` |
| 页面 | `categories`、`tags`、`yearmonth` 三个索引页 |
| 语言 | `zh-TW` |
| 部署 | GitHub Actions，`yarn build` 后发布 `public/` |
| 自定义主题 | 背景图、年月归档、大屏宽度、文章列表折叠、反引号高亮 |

### 1.1 需求澄清（2026-12-01）

| 维度 | 本站的真实需求 | 对选型的影响 |
| --- | --- | --- |
| 用户意图 | 个人记录，找答案/查用法；有时间戳，但时间戳不重要 | 不需要“最新优先”的博客首页，分类浏览更重要 |
| 组织方式 | 需要层级 categories、时间序、yearmonth；categories 最重要，tags 不稳定 | 优先看层级分类能力，tags 只做辅助 |
| 时间属性 | 弱，长期原地更新 | 不需要以时间流为核心 |
| 版本 | 很少版本化，只保留最新版 | 不需要 Docusaurus 式版本文档 |
| 元数据 | 分类、标签；其它不重要 | front-matter 简单，迁移成本低 |
| 发现方式 | RSS、永久链接、GitHub Pages 静态生成 | 必须有静态 RSS 和稳定 URL |
| 交互 | 本地 Markdown/Jupyter 编辑；页面编辑和分享不需要；评论、访问统计可有可无；永久链接即可 | 不依赖 CMS；评论/统计不作为选型因素 |
| 搜索 | 简单文本搜索，纯静态无服务 | 需要客户端搜索；中文匹配质量是关键差异 |
| 代码高亮 | 需要；是否用 Prism 不固定 | Pygments/Shiki/Prism 均可，不作为选型差异 |
| 标签插件 | Hexo 标签插件（如 note/tabs）后续需要用 | 目标工具需有等价短代码/扩展，或做语法映射 |
| 典型内容 | 数学笔记、手稿 | 数学、代码、长文 TOC 是核心 |
| ipynb | 只需生成静态页放 GitHub；本地已有其它 ipynb 工具 | 不要求构建时执行，nbconvert 预转换即可 |

### 1.2 这些需求下，工具差距在哪

| 能力 | 是否有差距 | 说明 |
| --- | --- | --- |
| Markdown/静态页/永久链接/RSS | 无 | 所有候选都能做，不构成选型差异 |
| 层级 categories | 有 | Jekyll 原生层级分类；MkDocs/Docusaurus/Starlight 靠 docs 导航层级；Hugo/Quarto 的 blog 分类偏扁平，需模板 |
| 中文静态搜索 | 有 | 都能做客户端搜索，但中文分词/子串匹配质量不同，必须用中文查询实测 |
| yearmonth 归档 | 有 | MkDocs 可用 archive 区间，Jekyll 有 archives；Hugo/Docusaurus/Starlight 需主题或组件 |
| ipynb 静态化 | 有，但可消除 | 预转换成 Markdown/HTML 后无差距；直接渲染 `.ipynb` 则 MkDocs/Quarto/Hugo 更顺 |
| 主题与长期维护 | 有 | Material 维护期；Hugo/Jekyll 主题活跃；Docusaurus 核心稳定 |
| 评论/版本/页面编辑 | 无（不需要） | 你的需求已排除，不构成选型因素 |

## 2. 功能清单与 MkDocs 对应方案

<div class="migration-table" markdown>

| # | 功能 | 当前实现/证据 | 使用状态 | MkDocs 对应方案 | Hugo 对应方案（评估） | MkDocs 类型/成熟度 | 差距/备注 | 迁移优先级 | 可迁移（MkDocs） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 文章与页面 | `source/_posts/*.md`、`source/*/index.md`；53 篇文章、3 个索引页 | 使用中 | MkDocs core：Markdown + YAML front-matter | `content/` + YAML/TOML front matter，Markdown 可直接复用 | 核心，稳定 | 大部分内容可直接复用 | P0 | ✓ |
| 2 | front-matter | `title/date/categories/tags/description/mathjax`；9 篇有 `description`，2 篇有 `mathjax: true` | 使用中 | MkDocs meta + Material blog 插件 front-matter | 原生 `title/date/categories/tags/description`；数学走全局配置 | 核心/主题，稳定 | 需要做字段映射 | P0 | ✓ |
| 3 | URL 规则 | `permalink: :title/`、`root: /Math/`；如 `/Math/rubicks_cube/` | 使用中 | `site_url` + `use_directory_urls` + blog `post_url_format` | `permalinks` 可设为 `/:slug/`，也可用 front matter `url` 覆盖 | 核心/主题，稳定 | 尽量保持 `/<slug>/`；变更用 `mkdocs-redirects` | P0 | ✓ |
| 4 | 首页分页 | `index_generator` 每页 10；站点 `per_page: 15` | 使用中 | Material blog 插件 pagination | 内置 Paginator，`paginate` 可配；需主题模板 | 主题内置，稳定 | 标准分页 | P1 | ✓ |
| 5 | 二进制分页 | `hexo-bin-pagination` 替换默认 `helper.paginator` | 使用中 | 无直接替代 | 无内置，需自定义模板；可放弃 | 无现成 | 时间序不是重点，可放弃或自定义 | P3 | ? |
| 6 | 归档 | `hexo-generator-archive`；`/archives/` | 使用中 | Material blog archive（可按年/月等区间） | 无内置归档生成器；主题或 `layouts` 按日期分组实现 | 主题内置，稳定 | 可替代 | P1 | ✓ |
| 7 | 分类 | `hexo-generator-category` + `source/categories/index.md`；数学分析、数论/数论基础、游戏/立直麻将、魔方等 | 使用中 | Material blog categories；层级用 docs nav/自定义 | **原生 taxonomies，term 支持 `父/子` 嵌套，自动生成 `/categories/` 与 `/categories/<term>/`** | 主题内置，稳定 | **层级分类是重点**；Hugo 在这一项明显强于 MkDocs | P0 | ? |
| 8 | 标签（组织） | `hexo-generator-tag` + `source/tags/index.md`；大量数学/数论标签 | 使用中 | Material 内置 tags 插件 | 原生 taxonomy，自动生成标签页与标签总览 | 主题内置，稳定 | tags 不稳定，只做辅助，不追求层级 | P2 | ✓ |
| 9 | 年月归档 | 自定义 layout `_partials/page/yearmonth.njk` + `source/yearmonth/index.md` | 使用中 | blog archive 区间 + override 模板 | 无内置；模板里 `GroupByDate "2006-01"` 实现 | 主题内置+自制，中 | 现有页面需要重写 | P1 | ? |
| 10 | 文章目录 TOC | NexT `toc.enable: true`、`number: true`、`max_depth: 6` | 使用中 | Material 内置 TOC | 内置 `.TableOfContents`，主题渲染 | 主题内置，稳定 | 支持编号、层级 | P1 | ✓ |
| 11 | 代码高亮 | Hexo highlight，`line_number: true` | 使用中 | Pygments + `pymdownx.highlight`；Prism 非必须 | 内置 Chroma，行号/复制靠主题或 JS | 核心扩展，稳定 | 支持行号、复制、标注；高亮实现可替换 | P0 | ✓ |
| 12 | 字数与阅读时长 | `hexo-word-counter` + `symbols_count_time` | 使用中 | blog `post_readtime` | 内置 `.WordCount`/`.ReadingTime`；中文计数需验证 | 主题内置，稳定 | 元数据只保留分类/标签，字数可放弃 | P3 | ? |
| 13 | 数学公式 | MathJax；`rubicks_cube.md`、`2021-12-31-donut.md` | 使用中 | `pymdownx.arithmatex` + MathJax/KaTeX | Goldmark passthrough + MathJax/KaTeX 配置即可 | 核心扩展，稳定 | 支持 `$...$`、`$$...$$` | P0 | ✓ |
| 14 | 主题布局 | NexT Muse、左侧栏、`post_meta`、更新日期、分类 | 使用中 | Material for MkDocs 9.8.2 | 主题生态大，但需重选/重做；Material 风格无直接等价 | 第三方主题，维护模式至 2027-05-05 | 视觉差异，需要 CSS/override | P1 | ? |
| 15 | 背景图 | `base.styl` 自定义 `body:after`；`source/images/bg.jpg` + `/Blog` 兜底 | 使用中 | `docs/stylesheets/extra.css` + `extra_css` | 主题/CSS 自定义 | 主题扩展，稳定 | 需改写主题选择器 | P2 | ✓ |
| 16 | Feed | `hexo-generator-feed`，Atom，`atom.xml`，limit 20 | 使用中 | `mkdocs-rss-plugin` 1.20.0 | 内置 RSS/Atom 输出，条数与字段可配 | 第三方插件，活跃（2026-11） | RSS 是硬需求；Atom 可改 RSS | P0 | ✓ |
| 17 | 外部链接新窗口 | `external_link.enable: true` | 使用中 | 自定义 JS 或 override | render hook 或主题配置，可自制 | 自制 | 永久链接即可，新窗口不关键 | P3 | ? |
| 18 | 草稿 | `source/_drafts`，`render_drafts: false`；dev 用 `--drafts` | 使用中 | MkDocs `draft: true` + blog 插件 draft | 原生 `draft: true`，`hugo server -D` | 核心/主题，稳定 | 需要改造目录 | P1 | ✓ |
| 19 | 部署 | GitHub Actions + `Cecilapp/GitHub-Pages-deploy` | 使用中 | Python + `mkdocs build` + 官方 Pages action | GH Actions + `hugo --minify` | 核心 | 工作流需要重写 | P0 | ✓ |
| 20 | 主题定制 | submodule fork：yearmonth、width、post-collapse、background | 使用中 | `overrides/` + `docs/stylesheets/extra.css` | `layouts/partials` + assets pipeline 重写 | 主题扩展 | 自定义项需要逐项重写 | P1 | ? |
| 21 | 本地搜索 | `local_search.enable: false`、`algolia_search.enable: false`；但安装了 `hexo-generator-searchdb` | 已关闭 | MkDocs 内置搜索 + Material 增强 | 无内置；主题集成 Lunr/Pagefind/Algolia，中文分词需实测 | 核心/主题，稳定 | **纯静态搜索是硬需求**；Hugo 需额外接入 | P0 | ✓ |
| 22 | 评论 | `comments.active` 为空 | 已关闭（可有可无） | Material overrides 集成 Giscus/Utterances | 主题集成 Giscus/Utterances | 自制，中 | 不重要；需要时可用 partial 接入 | P3 | ✓ |
| 23 | 访问统计 | 无 `analytics` 配置 | 未配置（可有可无） | Material `extra.analytics` | 主题/配置接入 | 主题内置，稳定 | 不重要；需要时再接 | P3 | ✓ |
| 24 | 博客加密 | 安装了 `hexo-blog-encrypt`，无 `password` front-matter | 未使用 | `mkdocs-encryptcontent-plugin` 3.1.0 | 无内置，需外部方案 | 第三方插件，活跃（2025-12） | 当前未使用，可选 | P3 | ✓ |
| 25 | Prism 高亮 | `prismjs.enable: false` | 已关闭 | Pygments + `pymdownx.highlight`（Prism 非必须） | Chroma 取代，Prism 非必须 | 核心扩展，稳定 | 不需要保留 Prism，高亮能力可迁移 | - | ✓ |
| 26 | Hexo 标签插件（`{% %}`） | 当前内容无使用；后续需要用 | 需要使用 | `pymdownx`：admonitions/tabbed/details + 自定义映射 | shortcodes 等价，需语法映射 | 核心扩展/自制 | Hexo 语法不通用，需要映射或改用目标语法 | P1 | ? |

</div>

> Hugo 列仅做能力评估（官方能力 + 主题/模板配合），未实际搭建。相对 MkDocs，Hugo 的**嵌套 taxonomies 与自动分类总览**是明显优势；但主题、搜索、数学、URL 与现有 Material 观感都要重做。

符号：`✓` 可迁移；`?` 需验证/部分可迁移；`✗` 不建议或不可迁移。

## 3. 补充说明

### 3.1 不建议使用的旧 MkDocs 插件

| 插件 | 最后发布 | 原因 |
| --- | --- | --- |
| `mkdocs-blog-plugin` | 2020-04 | 长期停更，功能被 Material blog 覆盖 |
| `mkdocs-blogging-plugin` | 2023-07 | 维护弱，功能被 Material blog 覆盖 |
| `mknotebooks` | 2023 后基本停更 | ipynb 直接用 `mkdocs-jupyter` |

### 3.2 版本选择

- MkDocs 只考虑稳定 `1.6.x`；2.0 长期停留在 pre-release，不纳入本次迁移评估。
- Material 锁定 `9.8.x`：维护模式，关键修复到 2027-05-05。
- Zensical 并行评估，不阻塞主迁移；其 blog/RSS 原生替代仍在 roadmap。

## 4. 生态与版本风险

| 项目 | 当前状态 | 对迁移的影响 |
| --- | --- | --- |
| MkDocs | 1.6.1 稳定；2.0 长期只有 pre-release（2.0.dev6，2026-09） | 只考虑稳定 1.x；2.0 不纳入评估 |
| Material for MkDocs | 9.8.2（2026-11-19）；维护模式，关键修复至 2027-05-05 | 可用、稳定，但不再有新功能 |
| Zensical | 0.1（2026-11-05），同团队继任者，读取 `mkdocs.yml` | 方向正确，但 blog/RSS 原生替代仍在 roadmap，暂不适合直接承载本博客 |
| mkdocs-jupyter | 0.27.0（2026-10-22），要求 Python >= 3.12 | 本机 Python 3.12.3 满足；CI 需固定 3.12 |
| mkdocs-rss-plugin | 1.20.0（2026-11-02） | Feed 替代方案可用 |

**版本策略**：迁移目标锁定 `mkdocs==1.6.*`、`mkdocs-material==9.8.*`、`mkdocs-jupyter==0.27.*`、`mkdocs-rss-plugin==1.20.*`，用 `requirements.txt` 固定版本；只考虑稳定 1.x，2.0 不纳入；Zensical 并行评估，不阻塞主迁移。

## 5. 迁移计划

### Phase 0：盘点与冻结

- 确认功能清单和取舍（本文档评审通过）。
- 冻结 Hexo 内容写入，创建迁移分支。
- 验收：功能清单无遗漏；明确放弃/自制的 4 个自定义点。

### Phase 1：最小可用站点

- 新建 `mkdocs.yml`、`docs/` 目录、Material 主题、blog/tags 插件。
- 迁移 3-5 篇代表性文章：含数学公式、代码块、长 TOC、图片、多级分类。
- 配置 `site_url: https://yexiaorain.github.io/Math/`、`use_directory_urls: true`。
- 验收：`mkdocs build --strict` 通过；公式、代码、图片、TOC 正常；样例 URL 与旧站一致；层级 categories 可用；中文搜索能命中；一个预转换 ipynb 页面正常。

### Phase 2：全量内容迁移

- 脚本批量转换 53 篇文章的 front-matter：`date`、`categories`、`tags`、`description`、`mathjax`。
- 处理 `<!--more-->`、`/img/` 资源路径、外部图片、内部链接。
- 配置 `mkdocs-redirects` 覆盖 URL 变化；配置 `mkdocs-rss-plugin`。
- 验收：全站 0 个 404；10 篇抽查渲染正确；Feed 可解析；中文搜索抽查 10 个关键词全部命中；分类层级 URL 与预期一致。

### Phase 3：部署切换

- GitHub Actions 改为 Python + `mkdocs build`，用官方 Pages action 发布。
- 保留旧 Hexo 分支/构建产物作为回滚点。
- 验收：生产地址可访问；回滚流程演练通过；CI 无报错。

### Phase 4：Zensical 评估

- 等 Zensical 的 blog/RSS 原生替代落地后，用同一份 `mkdocs.yml` 和内容做并行构建。
- 验收：功能对齐清单全部通过；再决定是否切换。

## 6. 迁移风险清单

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| URL 变化 | SEO、外链失效 | blog `post_url_format` 尽量保持 `/<slug>/`；`mkdocs-redirects` 兜底 |
| `<!--more-->` 分隔符 | 首页摘要异常 | 配置 `post_excerpt_separator` 或批量替换 |
| CJK 阅读时长 | 统计不准 | 用 front-matter `readtime` 覆盖 |
| 二进制分页 | 交互差异 | 接受标准分页，或自定义模板 |
| 年月归档 | 页面结构差异 | blog archive 区间 + override |
| 文章列表折叠 | 样式差异 | 迁移自定义 CSS |
| 符号统计 | 功能缺失 | 自定义模板/插件，或放弃 |
| 数学公式 | 渲染失败 | `pymdownx.arithmatex` + MathJax 配置验证 |
| 外部图片 | 防盗链/失效 | 迁移到本地 `docs/assets` 或保留远程并抽检 |
| 主题维护 | 长期风险 | Material 维护到 2027-05；Zensical 并行评估 |
| MkDocs 2.0 | 长期没有稳定版 | 不考虑 2.0；锁定 1.6.x |

## 7. 已确认与待确认

### 已确认

- categories 层级优先于时间序；tags 是辅助且不稳定的组织方式。
- 时间戳不重要；不做版本化，只保留最新。
- 需要 RSS、永久链接、GitHub Pages 静态生成。
- 需要纯静态文本搜索和代码高亮；页面编辑、分享不需要；评论、访问统计可有可无。
- 代码高亮需要，但 Prism 非必须；Hexo 标签插件后续需要用。
- ipynb 只需生成静态页放入 GitHub，允许 nbconvert 预转换。
- 典型内容是数学笔记、手稿。

### 待确认

- 是否保留二进制分页、年月归档、文章列表折叠、字数统计（低优先级，可放弃）。
- 是否保留 `_drafts` 的本地预览。
- 主题视觉还原度要求：必须接近 NexT Muse，还是接受新主题。
- 层级 categories 的 URL 形式：`/category/数学分析/级数/` 还是仅侧边栏层级。

## 8. 参考

- Material for MkDocs Changelog（维护模式与 2027-05-05）：https://squidfunk.github.io/mkdocs-material/changelog/
- Material 内置 blog 插件：https://squidfunk.github.io/mkdocs-material/plugins/blog/
- Material 内置 tags 插件：https://squidfunk.github.io/mkdocs-material/plugins/tags/
- Insiders 功能免费化说明：https://squidfunk.github.io/mkdocs-material/blog/2025/11/11/insiders-now-free-for-everyone/
- Zensical roadmap：https://zensical.org/roadmap/
- Zensical MkDocs 插件兼容：https://zensical.org/docs/compatibility/mkdocs/plugins/
- MkDocs 2.0 说明：https://squidfunk.github.io/mkdocs-material/blog/2026/02/18/mkdocs-2.0/
- mkdocs-jupyter：https://github.com/danielfrg/mkdocs-jupyter
- mkdocs-rss-plugin：https://pypi.org/project/mkdocs-rss-plugin/
