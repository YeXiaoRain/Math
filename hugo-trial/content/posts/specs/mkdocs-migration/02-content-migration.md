---
title: Issue 02：内容与 front-matter 迁移
date: 2026-12-01
---

# Issue 02：内容与 front-matter 迁移

- 状态：待开始
- 阶段：B
- 前置：Issue 01

## 范围

- 将 `source/_posts` 的 53 篇文章迁移到 `docs/posts/`。
- 将 Hexo front-matter 映射为 MkDocs/Material blog 字段。
- 保持文章 URL 尽量为 `/Math/<slug>/`。

## 字段映射

| Hexo | MkDocs/Material blog |
| --- | --- |
| `title` | `title` |
| `date` | `date` |
| `categories` | `categories` |
| `tags` | `tags` |
| `description` | `description` |
| `mathjax: true` | 全局 arithmatex，无需逐篇开启 |

## 处理项

- `<!--more-->` 摘要分隔符：配置 `post_excerpt_separator: "<!--more-->"` 或批量替换。
- 图片与附件：迁移到 `docs/assets/`，修正 `/img/`、相对路径和外部图片。
- 内部链接：按新目录调整；无法保持的 URL 用 `mkdocs-redirects`。
- 草稿：`source/_drafts` 中的文章加 `draft: true` 或暂时排除。
- 分类：优先保留层级；tags 只做辅助，不做强制校验。

## 验收标准

- [ ] 53 篇文章全部进入 `docs/posts/`
- [ ] 抽查 10 篇：标题、日期、分类、标签、公式、代码、图片正确
- [ ] 文章 URL 符合 `/Math/<slug>/`
- [ ] 全站构建 0 个 404
- [ ] 需要改 URL 的文章有重定向
