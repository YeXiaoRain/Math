---
title: MkDocs 迁移总览
date: 2026-12-01
---

# MkDocs 迁移总览

## 目标

在不删除 Hexo 的前提下，引入 MkDocs 作为并行构建目标；验证通过后，用 MkDocs 接管 GitHub Pages 的 `/Math` 站点，最后再移除 Hexo。

## 共存迁移流程

1. **阶段 A：Hexo + MkDocs 共存**
   - Hexo 继续负责现有发布。
   - MkDocs 只做本地/CI 构建验证，不接管 `/Math`。
2. **阶段 B：内容与功能迁移**
   - 文章、分类、标签、Feed、数学、代码、ipynb 迁移完成。
   - CI 同时构建 Hexo 和 MkDocs，MkDocs 产物只做预览。
3. **阶段 C：切换发布**
   - GitHub Pages 改为发布 MkDocs 产物。
   - 保留 Hexo 分支/旧构建作为回滚点。
4. **阶段 D：移除 Hexo**
   - 确认无回滚需求后，删除 Hexo 配置、依赖和主题 submodule。

## URL 原则

- 目标文章地址尽量保持 `/Math/<slug>/`。
- MkDocs 侧使用：
  - `blog_dir: .`
  - `post_dir: posts`
  - `post_url_format: "{slug}"`
- 无法保持的地址用 `mkdocs-redirects` 兜底。
- 分类层级优先于时间序；tags 只做辅助。

## Issues

| 编号 | 主题 | 状态 |
| --- | --- | --- |
| 01 | MkDocs 环境搭建 | 完成 |
| 02 | 内容与 front-matter 迁移 | 待开始 |
| 03 | 功能对齐（搜索/数学/代码/标签插件/Feed） | 待开始 |
| 04 | ipynb 静态页支持 | 待开始 |
| 05 | CI 双构建与发布切换 | 待开始 |

## 完成定义

- Hexo 仍可正常构建和发布。
- MkDocs 能独立 `mkdocs build --strict` 成功。
- 阶段 A 不修改现有 Hexo 发布流程。
