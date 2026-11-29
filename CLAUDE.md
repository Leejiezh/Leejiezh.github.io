# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在本仓库中工作时提供指引。

## 项目概览

Hexo 8 静态博客，发布中文技术文章到 <https://leejiezh.github.io>（GitHub Pages，仓库 `Leejiezh/Leejiezh.github.io`；自定义域名配置已移除）。Matery 主题直接内置于 `themes/matery/`（由 git 跟踪，不是 submodule），因此主题改动就是普通的源码修改。

## 分支与部署模型

- `dev` 是源码分支：`source/`、`themes/`、配置文件与 `package.json` 都在这里。
- `main` **只存放生成后的站点**（HTML、`libs/`、`medias/`），由 GitHub Pages 提供服务。永远不要手工编辑 `main`，也不要把源码合并进去。
- `hexo deploy`（通过 `hexo-deployer-git`）把 `public/` 强制推送到 `https://github.com/Leejiezh/Leejiezh.github.io` 的 `main` 分支。
- 仓库根目录在 `dev` 上跟踪的 HTML/资源（`index.html`、`404.html`、`2022/`、`2024/`、`tags/`、`css/`、`js/`、`libs/`、`medias/` 等）是旧部署遗留的陈旧文件。它们与 `themes/matery/source/` 提供的内容逐字节相同，Hexo **不会**读取它们。不要编辑它们；真正的构建产物是 `public/`，它已被 gitignore。
- 没有 CI 构建——只有 Dependabot。部署完全手动。
- `db.json`、`public/`、`.deploy_git/` 已被 gitignore；`.idea/` 是未跟踪的 IDE 状态，不应提交。

## 常用命令

```bash
npm install                    # 安装依赖
npm run server                 # 本地预览 http://localhost:4000
npm run clean                  # hexo clean
npm run build                  # hexo generate -> public/
npm run deploy                 # hexo deploy（发布现有 public/，不会重新构建）
npx hexo deploy --generate     # 一步完成构建与部署
npx hexo new post "文章标题"    # 生成 source/_posts/文章标题.md 及其资源目录
npx hexo new page "名称"        # 在 source/ 下生成独立页面
```

本项目没有测试或 lint 套件。

完整的发布流程（新建文章、封面、正文配图、预览、构建、提交到 `dev`、部署 `main`、线上验证、常见问题，以及一份可直接交给 AI 执行的清单）见 `PUBLISHING.md`。

## 内容结构

- 文章：`source/_posts/<标题>.md`。由于 `post_asset_folder: true`，新建文章时还会生成同名目录 `source/_posts/<标题>/` 用于放图片，在 Markdown 中用 `{% asset_img image-name.png alt text %}` 引用。
- 封面图：在 front matter 中把 `img:` 设为 `/medias/featureimages/` 下的路径，并把实际文件放到 `themes/matery/source/medias/featureimages/`（主题的 `post-cover.ejs`/`index-cover.ejs` 读取 `page.img`）。这是唯一会进入构建的 `medias/`——根目录下的 `medias/` 是陈旧副本。公共资源（头像、banner、logo、赞赏二维码）也放在主题的 `source/medias/` 目录树中。front matter 里引用了但磁盘上不存在的封面会静默产生 404 图片。
- 独立页面（about、contact、friends、tags、categories、archives、404）位于 `source/<名称>/index.md`，使用 `layout: "<名称>"`/`type: "<名称>"`。友链数据在 `source/_data/friends.json`。
- 永久链接为 `:year/:month/:day/:title/`，因此中文文章标题会保留在生成的 URL 中。

文章 front matter 遵循 `scaffolds/post.md`；典型文章如下：

```yaml
---
title: 文章标题
top: false
cover: false
img: /medias/featureimages/xxx.png
toc: true
mathjax: true
date: 2026-04-01 22:03:00
password:            # SHA256 哈希，启用主题的单篇密码访问
summary:             # 用于 SEO / 列表摘要
tags:
  - minio
categories: 运维
---
```

## 配置分工

- `_config.yml` —— 站点元信息、URL/永久链接、目录布局、生成器、Prism 高亮，以及 git 部署目标。
- `themes/matery/_config.yml` —— 全部主题行为：菜单、首页各区块（封面轮播、梦想文字、音乐播放器）、`featureImages` 图池、目录、代码块工具、评论（Gitalk 配置已移除）、统计、busuanzi 计数器、友链页面、密码验证设置。做展示/导航类改动时主要编辑这个文件。
- 搜索：`hexo-generator-search` 根据文章内容生成 `search.xml`；主题的搜索界面读取它。
- Mermaid 图表通过主题启用（`mermaid.enable: true`）。

注意：`_config.yml` 中包含 `permalink_pinyin` 与 `feed` 配置段，但 `package.json` 里**没有** `hexo-permalink-pinyin` 和 `hexo-generator-feed`，所以这两段目前不生效（URL 仍为中文，也没有 `rss.xml`）。依赖它们之前请先安装对应插件。

## 实践提示

- 文件名和路径包含中文字符，在 shell 命令中要用引号包起来。
- 编辑 `public/` 下的文件或根目录的生成 HTML 没有意义——用 Hexo 重新构建。
- 已安装 `hexo-wordcount`，负责字数统计显示。
