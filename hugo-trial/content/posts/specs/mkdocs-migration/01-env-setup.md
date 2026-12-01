---
title: Issue 01：MkDocs 环境搭建
date: 2026-12-01
---

# Issue 01：MkDocs 环境搭建

- 状态：完成（2026-12-01）
- 阶段：A（Hexo + MkDocs 共存）
- 前置：无

## 范围

- 新增 MkDocs 配置和依赖，不删除、不修改 Hexo 构建链路。
- 建立 `docs/` 内容骨架，验证 Material、blog、tags、search、rss 能构建。
- 确定 URL 兼容策略：目标 `/Math/<slug>/`。

## 不在本 Issue 范围

- 不迁移 53 篇文章。
- 不切换 GitHub Pages 发布。
- 不实现完整主题视觉。
- 不处理 ipynb（见 Issue 04）。

## 交付物

- `mkdocs.yml`
- `requirements.txt`
- `docs/index.md`
- `docs/posts/`
- `docs/javascripts/mathjax.js`
- `docs/stylesheets/extra.css`
- `.github/workflows/mkdocs-build.yml`
- `.gitignore` 增加 MkDocs 构建产物和虚拟环境

## 验收标准

- [x] `python3 -m venv .venv` 可用
- [x] `.venv/bin/pip install -r requirements.txt` 成功
- [x] `.venv/bin/mkdocs build --strict` 成功
- [x] `site/index.html` 生成
- [x] Hexo 构建命令仍可执行，现有发布工作流未修改
- [x] URL 策略已写入文档：`blog_dir: .` + `post_url_format: "{slug}"`

## 验证结果

- `.venv/bin/mkdocs build --strict` 退出码 0，生成 `site/index.html`、搜索索引和 RSS。
- `node_modules/.bin/hexo generate` 退出码 0，生成 `public/index.html`。
- 临时测试文章生成 `site/smoke-test/index.html`，验证 `post_url_format: "{slug}"` 对应 `/Math/<slug>/`；测试后已删除。
- archive 生成在 `/archive/2026/`；month 级归档留到 Issue 03。

## 风险

- `blog_dir: .` 会让博客索引占用 `docs/index.md`；后续文档页需要避开根路径冲突。
- Material 内置 blog 的 categories 偏扁平，层级分类需后续用导航或自定义模板增强。
- `mkdocs-rss-plugin`、`mkdocs-jupyter` 的版本需要与 Python 3.12 兼容，已固定版本。
