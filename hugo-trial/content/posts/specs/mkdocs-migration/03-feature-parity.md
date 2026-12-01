---
title: Issue 03：功能对齐
date: 2026-12-01
---

# Issue 03：功能对齐

- 状态：待开始
- 阶段：B
- 前置：Issue 01、Issue 02

## 范围

按现状功能逐项对齐，优先级以 `hexo-to-mkdocs-migration.md` 为准。

## 必做项

| 功能 | MkDocs 方案 | 验收 |
| --- | --- | --- |
| 纯静态搜索 | MkDocs/Material 内置搜索 | 10 个中文关键词全部命中 |
| 数学公式 | `pymdownx.arithmatex` + MathJax | 行内、块级公式正常 |
| 代码高亮 | Pygments + `pymdownx.highlight` | 行号、复制、语言高亮正常 |
| Feed | `mkdocs-rss-plugin` | RSS 可解析 |
| TOC | Material 内置 TOC | 长文目录正确 |
| 层级分类 | docs 导航或 blog categories + 自定义 | 分类层级与 URL 符合预期 |
| Hexo 标签插件 | `pymdownx` admonitions/tabbed/details + 映射 | 新文章可用等价语法 |

## 可选项

- yearmonth 归档
- 文章列表折叠
- 字数统计
- 外部链接新窗口
- 评论、访问统计（可有可无）

## 验收标准

- [ ] 必做项全部通过
- [ ] 可选项明确保留或放弃
- [ ] 主题视觉达到可接受程度
