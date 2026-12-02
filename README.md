[Math](https://yexiaorain.github.io/Math/)
==========================================

Hugo 站点，主题 PaperMod 以 git submodule 引入。

## 前置

- Hugo extended ≥ 0.171
- 拉取主题子模块：

```bash
git clone --recursive <repo>
# 或已克隆后
git submodule update --init --recursive
```

## 本地预览

```bash
# 正式文章 + 草稿（content/drafts 下的文章会自动作为草稿包含）
hugo server

# 局域网访问
hugo server --bind 0.0.0.0 --baseURL http://<局域网IP>:1313/Math/
```

默认 `baseURL` 为 `https://yexiaorain.github.io/Math/`，本地预览时用 `--baseURL` 覆盖。

## 构建静态页面

```bash
hugo --minify
```

产物在 `public/`。

## 目录

| 路径 | 说明 |
| --- | --- |
| `content/posts/` | 正式文章，URL 按相对路径生成 |
| `content/drafts/` | 草稿，是否草稿由所在目录决定（不写 `draft:` front matter）；本地预览可见，生产构建不输出（见 `config/production/hugo.yaml`） |
| `content/archives/` | 归档页 |
| `layouts/` | 主题覆盖模板 |
| `static/img/` | 图片资源 |
| `themes/PaperMod/` | 主题 submodule |
