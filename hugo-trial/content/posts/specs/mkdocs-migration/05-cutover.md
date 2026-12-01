---
title: Issue 05：CI 双构建与发布切换
date: 2026-12-01
---

# Issue 05：CI 双构建与发布切换

- 状态：待开始
- 阶段：B/C/D
- 前置：Issue 01-04

## 阶段 B：双构建

- 保留现有 Hexo 发布工作流。
- 新增 MkDocs 构建工作流，只上传 artifact，不发布。
- 验收：同一提交下 Hexo 与 MkDocs 都能构建成功。

## 阶段 C：切换发布

- GitHub Pages 改为发布 MkDocs `site/`。
- 保留旧 Hexo 构建产物或分支作为回滚点。
- 配置 `site_url: https://yexiaorain.github.io/Math/`。
- 验收：
  - [ ] `/Math/` 首页可访问
  - [ ] 文章 URL 与旧站大部分一致
  - [ ] RSS、搜索、分类、标签可用
  - [ ] 回滚流程演练通过

## 阶段 D：移除 Hexo

- 确认稳定运行后，删除 Hexo 配置、依赖、主题 submodule。
- 保留历史提交以便追溯。
- 验收：仓库不再依赖 Node/Hexo 即可构建站点。
