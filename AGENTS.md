# AGENTS.md

本文件为在 `liugaoyong.github.io`（Young's Blog）仓库中工作的 AI 智能体提供统一规范。本仓库是基于 Hugo Extended 与 PaperMod 主题构建的**中英双语**个人技术博客（许可证 `GPL-3.0`），通过 GitHub Actions 自动校验并部署至 `https://liugaoyong.github.io/`（中文主站 `/`、英文站点 `/en/`）。

## 硬性规范

1. **严禁擅自提交与改写 Git 历史**：除非用户在当前对话中明确指示，严禁运行 `git commit`、`git push`、`git tag`、`git rebase`、`git merge`、`git reset --hard`、`git stash` / `git stash drop` 或任何创建提交、改写历史、丢弃改动的命令；所有修改均保留在工作树供维护者审阅。仅操作暂存区的命令（如 `git rm --cached`）须提前告知。
2. **默认简体中文交互与规划产物**：日常对话、分析说明以及 `/plan` 模式下的规划与总结文档（`implementation_plan.md`、`walkthrough.md`、审阅清单等）统一使用**简体中文**（代码、标识符、命令、文件路径、配置键与日志/报错保留原文）。站内中英文双语内容分别维护于 `content/zh/` 与 `content/en/`。
3. **严禁直接修改主题子模块 `themes/PaperMod/`**：`themes/PaperMod` 是指向 `adityatelange/hugo-PaperMod` 的 Git submodule，严禁手改其中任何文件。所有样式、脚本与模板定制均须通过仓库根目录的覆盖层（`layouts/_partials/extend_*.html`、`assets/css/extended/*.css` 等）实现；主题升级仅经 Dependabot PR 或 `git submodule update --remote themes/PaperMod` 完成（且不擅自提交）。
4. **保护既有 URL、`aliases` 与草稿发布状态**：中文主站位于根路径 `/`（`defaultContentLanguage = "zh"`、`defaultContentLanguageInSubdir = false`），博文路由固定为 `/posts/:slug/`，多篇历史迁移博文保留旧站 `aliases`（如 `/gaussian_install/`、`/vasp_install/`、`/grep/`）以防外链失效。未经用户明确指示，不得修改已发布文章的 `slug`、删除已有 `aliases` 或擅自变更文章的 `draft` 状态（公开草稿或下线已发布文章）。
5. **保持仓库精简，严禁提交构建产物与临时文件**：`public/`、`resources/_gen/` 与 `.hugo_build.lock` 始终保留在 `.gitignore` 中，绝不入库；临时草稿或分析报告不得提交入库。新增站内图片与动图须控制体积（优先压缩 PNG/JPG/WebP），避免大体积未压缩二进制资产膨胀 `.git` 历史。
6. **只读历史归档区边界**：本博客已整合原 `Old-jekyll-blog`、`hexo-blog`、`Gaussian-FAQ` 与 `resources_archive` 内容，原始历史仓库位于严格只读归档区 `/Users/lgy/Github-Archive/`；如需对照溯源历史文章或素材，严禁修改归档区中任何文件。

## 环境与必跑检查（与 CI 一致）

本仓库依赖 **Hugo Extended**（`themes/PaperMod` 要求 `>= 0.158.0`，CI 当前锁定版本见 `.github/workflows/hugo.yml` 中的 `HUGO_VERSION`，当前为 `0.172.4`）。以下命令均在仓库根目录执行：

```bash
# 首次克隆或主题目录为空时初始化子模块
git submodule update --init --recursive

# 本地实时预览（含草稿；中文 http://localhost:1313/，英文 http://localhost:1313/en/）
hugo server -D
```

汇报任务完成前，必须运行以下检查并确保全部通过（零报错、无异常 warning）：

```bash
hugo --gc --minify --printI18nWarnings --printPathWarnings
hugo --gc --minify --buildDrafts --destination /tmp/hugo-drafts-check && rm -rf /tmp/hugo-drafts-check
git status --porcelain themes/PaperMod    # 必须输出为空（确认未污染主题子模块）
```

修改配置、双语结构、布局模板、CSS、搜索页或数学公式后，还须核验中英文核心产物均存在且非空：
- 中文：`public/index.html`、`public/index.json`、`public/index.xml`、`public/archives/index.html`、`public/search/index.html`
- 英文：`public/en/index.html`、`public/en/index.json`、`public/en/index.xml`、`public/en/archives/index.html`、`public/en/search/index.html`

## 仓库结构

```text
hugo.toml                             双语站点与 PaperMod 主题配置（module.mounts、languages.{zh,en}、Goldmark）
.github/
  dependabot.yml                      Dependabot 月度自动更新（github-actions + gitsubmodule）
  workflows/
    hugo.yml                          PR 双语构建校验与 main 分支 GitHub Pages 自动部署
    update-hugo.yml                   月度自动检测并试构建验证后提 PR 更新 HUGO_VERSION
.gitmodules                           PaperMod 主题子模块声明
layouts/
  _partials/extend_head.html          PaperMod 头部扩展（按需加载 KaTeX、圆形头像、<mark> 与宽表样式）
content/
  zh/                                 中文主站内容（路由 /）
    posts/*.md                        中文博文（保留旧站 aliases；draft: true 为未发布草稿）
    archives.md search.md resources.md about.md
  en/                                 英文站点内容（路由 /en/，与 content/zh/ 一一对应）
    posts/*.md                        英文博文（与中文版同名同 slug 以自动关联译文）
    archives.md search.md resources.md about.md
static/images/                        中英文共享的站内静态图片与动图（零冗余复制）
  avatar.jpg                          站点导航头像
  posts/<slug>/                       各博文专属站内配图目录（新博文配图统一放此）
  resources/ archive/ 2018-01-07_for_blog/   历史迁移媒体目录（保持路径兼容，勿随意移动重命名）
themes/PaperMod/                      PaperMod 主题子模块（严禁直接编辑）
README.md                             仓库说明、双语结构与本地预览命令
LICENSE                               GPL-3.0 开源许可证（勿擅自变更）
```

## 双语内容与博文创作约定

### 双语目录与挂载机制（Hugo v0.172）

- `hugo.toml` 使用现代 `[[module.mounts]]` + `[module.mounts.sites.matrix]` 将 `content/zh` 挂载至 `zh`、`content/en` 挂载至 `en`（同时显式声明 `static`、`layouts`、`assets`、`data`、`i18n`、`archetypes` 标准挂载）；语言块使用新版键 `label`、`locale`、`hasCJKLanguage`（中文 `true`、英文 `false`），**不要回退使用已废弃的 `contentDir`、`lang`、`languageName`、`languageCode`**。
- 新增或修改公开博文及功能页时，保持 `content/zh/` 与 `content/en/` 的相对路径、文件名与 `slug` 一一对应，使 Hugo 自动建立 `.IsTranslated` 译文互跳与 `<link rel="alternate" hreflang="...">` SEO 关联。
- **功能页禁写硬编码根 `url`**：`archives.md`、`search.md`、`resources.md`、`about.md` 均省略 Front Matter 中的 `url` 字段，由 Hugo 自动路由至 `/xxx/` 与 `/en/xxx/`，避免英文页覆盖中文根路径；PaperMod 的 `fastsearch.js` 会分别拉取 `/index.json` 与 `/en/index.json`。

### Front Matter、分类标签与内链规范

所有博文采用 YAML Front Matter（`---` 包裹），文件名与 `slug` 保持一致（小写 `kebab-case`，如 `content/{zh,en}/posts/my-new-post.md` 对应 `slug: "my-new-post"`）：

```yaml
---
title: "文章标题"
date: 2026-12-22T16:00:00+08:00
draft: true
slug: "my-new-post"
categories:
  - "化学"
  - "量子化学计算"
tags:
  - "Computational Chemistry"
  - "Gaussian"
---
```

- `date` 必须使用东八区 ISO 8601 格式（`YYYY-MM-DDTHH:MM:SS+08:00`）；新建博文如未明确要求立即发布，默认设为 `draft: true` 并在回复中说明。
- 英文版博文同步保持 `date` 与 `draft` 一致，但**不要复制**仅用于中文旧站重定向的根路径 `aliases`（防止与中文页路径冲突）。
- 站内博文互链：中文正文使用 `/posts/<slug>/`，英文正文使用 `/en/posts/<slug>/`；共享图片统一使用 `/images/...`。
- **复用统一双语分类与标签体系**（避免近义碎片化）：
  - 分类对照：`化学`↔`Chemistry`、`计算化学软件安装`↔`Computational Chemistry Software`、`量子化学计算`↔`Quantum Chemistry`、`Gaussian 入门`↔`Gaussian Basics`、`单点能`↔`Single-Point Energy`、`Linux运维`↔`Linux Ops`、`Bash编程`↔`Bash Scripting`、`系统基础`↔`System Basics`、`系统管理`↔`System Administration`、`服务管理`↔`Service Management`、`系统监控`↔`System Monitoring`、`Gentoo`↔`Gentoo`、`奇淫巧技`↔`Tips & Tricks`、`生活小技巧`↔`Practical Tips`、`Origin软件的使用`↔`Origin Tips`、`随笔`↔`Notes`。
  - 英文标签（`Computational Chemistry`、`Gaussian`、`VASP`、`Amber`、`GaussView`、`Linux`、`Shell`、`bash`、`Chrome`、`Origin` 等）在中英文两侧直接复用；中文标签 `生活记录` 对应 `Daily Life`。

### 数学公式（KaTeX 与 Goldmark Passthrough）

- `hugo.toml` 全局 `params.math = false`；仅当页面 Front Matter 显式设置 `math: true` 时，`layouts/_partials/extend_head.html` 才会按需加载 KaTeX `0.16.11`。
- Goldmark passthrough 仅启用块级 `$$...$$`、`\[...\]` 与行内 `\(...\)`，**刻意未开启单美元符号行内公式**（避免与 Linux/Bash/正则博文中的 `$var`、`^$` 冲突）。写含公式博文时，行内公式一律用 `\(...\)`，块级用 `$$...$$` 或 `\[...\]`，并务必在 Front Matter 中开启 `math: true`。

### Markdown、内嵌 HTML 与静态资源

- `hugo.toml` 开启 `markup.goldmark.renderer.unsafe = true`，允许必要内嵌 HTML（如 `<mark>高亮</mark>`、合并单元格表格等）；`extend_head.html` 已定制 `.post-content mark` 与 `.post-content table` 横向滚动。
- 围栏代码块须标明语言标识（`bash`、`python`、`yaml`、`toml` 等），并保持 `markup.highlight.noClasses = false`（PaperMod Chroma 样式表依赖此项）。
- 新博文配图统一置于 `static/images/posts/<slug>/`，以 `/images/posts/<slug>/<filename>` 引用；**严禁新引入易失效的第三方免费图床外链**（旧文残留的七牛云外链仅属历史遗留）；严禁随意移动或重命名历史图片目录及 `avatar.jpg`。

## 主题定制与 CI / 机器人维护约定

- **Hugo 新版模板目录约定**：模板覆写必须置于带前导下划线的目录（`layouts/_partials/`、`layouts/_markup/`、`layouts/_shortcodes/`），**严禁使用已废弃的 `layouts/partials/`**。大段样式覆写优先放入 `assets/css/extended/*.css`（PaperMod 自动打包压缩），轻量头部扩展维护于 `layouts/_partials/extend_head.html`。
- **搜索与菜单完整性**：`/search/` 与 `/en/search/` 依赖 `[outputs] home = ["HTML", "RSS", "JSON"]` 及 `search.md` 的 `layout: "search"`，切勿移除 `"JSON"` 输出；`[[languages.{zh,en}.menus.main]]` 使用带首尾斜杠的相对站点路径（如 `"/archives/"`，PaperMod 通过 `absLangURL` 自动附加 `/en/`），`socialIcons` 中 RSS 链接按语言分别指向 `/index.xml` 与 `/en/index.xml`。
- **CI 与自动更新机器人**：
  - `.github/dependabot.yml` 按月分组自动更新 `github-actions` 与 `gitsubmodule`（`themes/PaperMod`）；
  - `.github/workflows/hugo.yml` 在 `pull_request` 上执行双语生产构建、产物完整性断言与 `--buildDrafts` 校验（不部署），在推送 `main` 或手动触发时自动部署至 GitHub Pages；
  - `.github/workflows/update-hugo.yml` 按月检测 `gohugoio/hugo` 新版，先使用新版试跑完整双语与草稿构建验证通过后再在 `chore/update-hugo` 分支开/刷新 PR 更新 `HUGO_VERSION`。
- 站点结构、构建命令或目录约定发生变更时，须同步更新 `README.md` 与本文件。
