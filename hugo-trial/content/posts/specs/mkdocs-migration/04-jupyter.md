---
title: Issue 04：ipynb 静态页支持
date: 2026-12-01
---

# Issue 04：ipynb 静态页支持

- 状态：待开始
- 阶段：B
- 前置：Issue 01

## 需求

- ipynb 只需要生成静态页并发布到 GitHub。
- 不要求在站点构建时执行 notebook；本地已有其它 ipynb 工具。
- 需要保留公式、代码、图片和已有输出。

## 方案

- 首选：`mkdocs-jupyter` 直接把 `.ipynb` 渲染为页面。
- 备选：本地 `jupyter nbconvert --to markdown --embed-images`，把结果放入 `docs/posts/` 或 `docs/notebooks/`。
- 不在 CI 中默认执行 notebook；如需要执行，必须显式开启并评估安全风险。

## 验收标准

- [ ] 至少 1 个 ipynb 能生成静态页
- [ ] 公式、代码高亮、图片、输出正常
- [ ] 不依赖运行时服务
- [ ] 构建时间可接受
