# Young's Blog (`liugaoyong.github.io`)

基于 [Hugo](https://gohugo.io/) 与 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的个人技术博客，通过 GitHub Actions 自动构建并部署至 [https://liugaoyong.github.io/](https://liugaoyong.github.io/)。

## 本地预览

```bash
# 拉取主题子模块（首次克隆时）
git submodule update --init --recursive

# 启动本地开发服务器（包含草稿）
hugo server -D

# 生产构建检查
hugo --gc --minify
```

## 目录说明

- `hugo.toml`：站点与主题配置
- `content/posts/`：博文 Markdown 源文件（`draft: true` 为未发布草稿）
- `content/archives.md` / `search.md` / `resources.md` / `about.md`：功能页面
- `static/images/`：站内静态图片与动图资源
- `.github/workflows/hugo.yml`：GitHub Pages 自动构建部署工作流
