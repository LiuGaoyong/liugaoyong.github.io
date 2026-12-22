# Young's Blog (`liugaoyong.github.io`)

基于 [Hugo](https://gohugo.io/) 与 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的中英双语个人技术博客，通过 GitHub Actions 自动校验并部署至 [https://liugaoyong.github.io/](https://liugaoyong.github.io/)（中文主站 `/`、英文站点 `/en/`）。

## 本地预览与构建检查

```bash
# 拉取主题子模块（首次克隆时）
git submodule update --init --recursive

# 启动本地开发服务器（含草稿；中文 http://localhost:1313/，英文 http://localhost:1313/en/）
hugo server -D

# 生产构建检查（与 CI 一致）
hugo --gc --minify --printI18nWarnings --printPathWarnings

# 含草稿构建检查
hugo --gc --minify --buildDrafts --destination /tmp/hugo-drafts-check && rm -rf /tmp/hugo-drafts-check
```

## 目录说明

- `hugo.toml`：中英双语站点、模块挂载与 PaperMod 主题配置
- `AGENTS.md`：仓库 AI 智能体协作规范、双语维护与 CI 约定
- `content/zh/`：中文主站内容（`posts/` 博文与 `archives.md` / `search.md` / `resources.md` / `about.md` 功能页）
- `content/en/`：英文站点内容（与 `content/zh/` 一一对应，自动生成译文互跳与 `hreflang`）
- `layouts/_partials/extend_head.html`：KaTeX 按需加载与自定义样式扩展
- `static/images/`：中英文共享的站内静态图片与动图资源
- `.github/workflows/hugo.yml`：PR 双语构建校验与 GitHub Pages 自动部署工作流
- `.github/dependabot.yml`：Dependabot 按月自动更新 GitHub Actions 与 `themes/PaperMod` 子模块
- `.github/workflows/update-hugo.yml`：按月检测并验证新版 Hugo Extended 后自动提 PR 更新 `HUGO_VERSION`
