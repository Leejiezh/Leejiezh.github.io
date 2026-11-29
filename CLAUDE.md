# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Hexo 8 static blog publishing Chinese technical posts to https://leejiezh.github.io (custom domain via `CNAME`). The Matery theme is vendored directly in `themes/matery/` (tracked in git, not a submodule), so theme changes are normal source edits.

## Branch and deployment model

- `dev` is the source branch: `source/`, `themes/`, configs, and `package.json`.
- `main` is the **generated site only** (HTML, `libs/`, `medias/`), served by GitHub Pages. Never edit `main` by hand or merge source into it.
- `hexo deploy` (via `hexo-deployer-git`) force-pushes `public/` to `main` of `https://github.com/Leejiezh/Leejiezh.github.io`.
- The HTML/assets tracked at the repo root on `dev` (`index.html`, `404.html`, `2022/`, `2024/`, `tags/`, `css/`, `js/`, `libs/`, `medias/`, etc.) are stale leftovers from an old deployment. They are byte-identical to what `themes/matery/source/` provides and are **not** read by Hexo. Do not edit them; the real build output is `public/`, which is gitignored.
- There is no CI build — only Dependabot. Deployment is manual.
- `db.json`, `public/`, and `.deploy_git/` are gitignored; `.idea/` is untracked IDE state and should not be committed.

## Commands

```bash
npm install                    # install dependencies
npm run server                 # local preview at http://localhost:4000
npm run clean                  # hexo clean
npm run build                  # hexo generate -> public/
npm run deploy                 # hexo deploy (publishes existing public/; does not build)
npx hexo deploy --generate     # build and deploy in one step
npx hexo new post "文章标题"    # create source/_posts/文章标题.md plus its asset folder
npx hexo new page "名称"        # create a standalone page under source/
```

There is no test or lint suite.

## Content structure

- Posts: `source/_posts/<标题>.md`. With `post_asset_folder: true`, a new post also gets a sibling folder `source/_posts/<标题>/` for its images, referenced in Markdown as `{% asset_img image-name.png alt text %}`.
- Cover images: set `img:` in front matter to a path under `/medias/featureimages/`, and put the actual file in `themes/matery/source/medias/featureimages/` (the theme's `post-cover.ejs`/`index-cover.ejs` read `page.img`). This is the only `medias/` that reaches the build — the root-level `medias/` is the stale copy. Shared assets (avatar, banner, logo, reward QR codes) live in the same theme `source/medias/` tree. A cover referenced in front matter but missing from disk silently produces a 404 image.
- Standalone pages (about, contact, friends, tags, categories, archives, 404) live at `source/<name>/index.md` with `layout: "<name>"`/`type: "<name>"`. Friend links are data in `source/_data/friends.json`.
- Permalinks are `:year/:month/:day/:title/`, so Chinese post titles remain in the generated URLs.

Post front matter follows `scaffolds/post.md`; typical post:

```yaml
---
title: 文章标题
top: false
cover: false
img: /medias/featureimages/xxx.png
toc: true
mathjax: true
date: 2026-04-01 22:03:00
password:            # SHA256 hash enables the theme's per-post password gate
summary:             # used for SEO/list excerpt
tags:
  - minio
categories: 运维
---
```

## Configuration split

- `_config.yml` — site metadata, URL/permalink, directory layout, generators, Prism highlighting, and the git deployment target.
- `themes/matery/_config.yml` — all theme behavior: menu, homepage sections (cover carousel, dream text, music player), `featureImages` pool, TOC, code-block tools, comments (Gitalk enabled), analytics, busuanzi counters, friends page, password verification settings. This is the main file to edit for presentation/navigation changes.
- Search: `hexo-generator-search` emits `search.xml` from post content; the theme's search UI reads it.
- Mermaid diagrams are enabled through the theme (`mermaid.enable: true`).

Note: `_config.yml` contains `permalink_pinyin` and `feed` sections, but `hexo-permalink-pinyin` and `hexo-generator-feed` are **not** in `package.json`, so those sections currently have no effect (URLs stay Chinese, no `rss.xml`). Install the packages before relying on them.

## Practical notes

- File names and paths contain Chinese characters; quote them in shell commands.
- Editing files under `public/` or the root-level generated HTML is pointless — rebuild with Hexo.
- `hexo-wordcount` is installed and drives the word-count display.
