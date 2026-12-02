---
title: "ipynb 渲染测试"
date: 2026-12-01
categories:
- 测试
tags:
- ipynb
---

下面这个 notebook 由 Hugo 构建时直接从 `.ipynb` 的 JSON 解析渲染：

{{< ipynb "ipynb-test.ipynb" >}}

## 说明

- Markdown 单元格按 Markdown 渲染，公式交给 MathJax
- Code 单元格使用 Chroma 的 python 高亮
- `text` 类型的输出以等宽块展示
- 图片输出（`image/png` 等）以内嵌图片展示
- 源文件位于 `assets/notebooks/ipynb-test.ipynb`
