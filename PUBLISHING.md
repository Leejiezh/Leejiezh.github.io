# 博客文章发布手册（AI 可执行版）

> 适用仓库：`D:\workProject\Leejiezh.github.io`
> 站点：<https://leejiezh.github.io>（GitHub Pages，仓库 `Leejiezh/Leejiezh.github.io`）
> 生成器：Hexo 8.1.1 + 本地内置的 Matery 主题（`themes/matery/`，随仓库版本管理）
> 本文档描述的是**当前仓库的真实配置**。执行前如发现仓库结构与文中不符，先停下来核对，不要凭猜测操作。

---

## 0. 给 AI 的阅读方式

用户会给你一个本地 Markdown 文件（可能还有封面图、正文配图），要求发布到博客。你应当：

1. 先读第 1、2 节了解仓库模型和硬性规则。
2. 按第 7 节的「AI 执行清单」逐步执行，不要跳步。
3. 每一步都有校验命令，校验不通过就不要继续下一步。
4. 涉及 `git push`、`hexo deploy` 这类对外可见的操作，执行前向用户确认一次（除非用户已明确说"直接发布"）。

**绝对不要做的事：**

- 不要手工编辑 `public/`、`.deploy_git/`，也不要把源码合并进 `main` 分支。
- 不要编辑仓库根目录下的 `index.html`、`2022/`、`2024/`、`medias/`、`css/`、`js/`、`libs/` 等目录——它们是旧部署遗留的**陈旧副本**，Hexo 根本不读取。真正被读取的只有 `source/` 和 `themes/`。
- 不要把封面图放进根目录的 `medias/featureimages/`（那是陈旧副本，只有 24 张默认图，没有自定义封面）。封面必须放 `themes/matery/source/medias/featureimages/`。
- 不要把 `.idea/`、`db.json`、`public/`、`.deploy_git/` 提交进 git。

---

## 1. 仓库模型（先理解这一节）

### 1.1 两条分支

| 分支 | 内容 | 谁来写 |
| --- | --- | --- |
| `dev` | 源码：`source/`、`themes/`、`_config.yml`、`package.json`、`scaffolds/` | 你（人工编辑、提交、推送） |
| `main` | **生成后的静态站点**：HTML、`libs/`、`medias/` 等 | 只有 `hexo deploy` 会写，禁止手工改 |

GitHub Pages 直接服务 `main` 分支根目录。`hexo deploy` 用 `git push --force` 把 `public/` 推到 `main`，所以 `main` 的历史每次都会被覆盖，这是设计如此，不是事故。

### 1.2 构建链路

```
source/_posts/*.md  ──hexo generate──▶  public/  ──hexo deploy──▶  main 分支  ──▶  GitHub Pages
themes/matery/**                       (gitignored)
```

- `public/` 和 `.deploy_git/` 都在 `.gitignore` 里，不会进源码仓库。
- 部署缓存目录是 `.deploy_git/`，Hexo 用它记录上次发布的内容；一般不需要手动碰它。

### 1.3 关键路径速查

| 用途 | 路径 |
| --- | --- |
| 文章 Markdown | `source/_posts/<文件名>.md` |
| 单篇文章的配图目录 | `source/_posts/<文件名>/`（必须与 md 同名） |
| 文章封面图 | `themes/matery/source/medias/featureimages/` |
| 站点头像 / banner / logo / 赞赏码等公共图 | `themes/matery/source/medias/` |
| 主题行为配置（菜单、轮播、评论、密码验证、featureImages 池） | `themes/matery/_config.yml` |
| 站点配置（URL、permalink、部署目标、搜索、代码高亮） | `_config.yml` |
| 新文章模板 | `scaffolds/post.md` |
| 构建产物（勿手改） | `public/` |
| 部署缓存（勿手改） | `.deploy_git/` |
| 友链数据 | `source/_data/friends.json` |

### 1.4 站点的几个既成事实

- **自定义域名已移除**（2026-11-29 提交 `939a4de` 删除了 `CNAME` 和 `source/CNAME`）。当前站点地址是 `https://leejiezh.github.io`，`_config.yml` 的 `url` 也是它。如果以后要恢复自定义域名，需要新建 `source/CNAME`（放在 `source/` 下才会被生成到 `public/CNAME`），否则下次部署会把域名配置冲掉。
- 文章永久链接是 `:year/:month/:day/:title/`，其中日期取 front matter 的 `date`，`:title` 取 **Markdown 文件名**（不是 front matter 的 `title`）。所以改名 = 改线上 URL。
- 中文文件名和中文 URL 是正常的，站点就是这么用的。
- 评论（Gitalk）配置已移除；`verifyPassword`（文章密码）和 `mermaid` 是开启状态。
- 没有 CI 构建，部署完全手动；仓库里只有 Dependabot 配置。

---

## 2. 环境准备（只需做一次）

前置：Node.js（当前机器 `v24.11.1`，npm `11.6.2`）与 Git。

```bash
cd "D:/workProject/Leejiezh.github.io"
git checkout dev            # 必须在 dev 分支工作
git pull origin dev         # 先同步远端，避免推送冲突
npm install                 # 首次或依赖变化后执行
```

校验：

```bash
git branch --show-current   # 期望输出 dev
npx hexo version            # 期望能看到 hexo: 8.1.1
```

> Hexo 相关命令建议用 `npx hexo ...` 或 `npm run ...`。本机全局可能没有 hexo，`npx` 会使用项目内依赖。

---

## 3. 新建文章

### 方式 A：用脚手架新建（推荐，会自动建配图目录）

```bash
cd "D:/workProject/Leejiezh.github.io"
npx hexo new post "文章标题"
```

生成：

- `source/_posts/文章标题.md`（内容来自 `scaffolds/post.md`）
- `source/_posts/文章标题/`（因为 `post_asset_folder: true`，用于放正文图片）

注意：`hexo new` 会按当前时间填 `date`，按你给的字符串填 `title` 和文件名。文件名就是 URL 的一部分。

### 方式 B：导入一个已有的本地 md（用户的常见需求）

`hexo new` 不会帮你搬内容。做法：

```bash
cd "D:/workProject/Leejiezh.github.io"

# 1) 选定目标文件名（= 线上 URL 的最后一段），建议直接用文章标题
POST_NAME="文章标题"

# 2) 复制文件（源路径按用户提供的实际路径替换）
cp "/d/某处/用户给的.md" "source/_posts/${POST_NAME}.md"

# 3) 手工创建同名配图目录（方式 B 不会自动建）
mkdir -p "source/_posts/${POST_NAME}"

# 4) 把用户给的配图复制进该目录
cp /d/某处/images/*.png "source/_posts/${POST_NAME}/"
```

如果用户只给了一个 md、没有配图，第 3、4 步可以省略；但**只要正文里用了 `{% asset_img %}`，目录就必须存在且名字一致**。

### 3.1 文件命名规则

- 文件名可以带中文、空格、`+`、`-`、`_`，但**不要**带 `#`、`?`、`%`、`&` 这类需要 URL 转义或会被解析的字符。
- 文件名不要以 `.` 开头。
- 不要在 `source/_posts/` 下放与文章无关的 `.md`（比如 README），Hexo 会把它当成文章生成页面。
- 已发布文章不要随意改名，否则旧链接 404。

---

## 4. Front matter 规范

`scaffolds/post.md` 的默认模板：

```yaml
---
title: {{ title }}
date: {{ date }}
top: false
cover: false
password:
toc: true
mathjax: true
summary:
tags:
categories:
---
```

字段含义与取值：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | 是 | 页面显示标题。可以用中文、空格、`&`，不影响 URL。 |
| `date` | 是 | `YYYY-MM-DD HH:mm:ss`。决定 URL 里的年月日，也决定首页排序（新→旧）。`_config.yml` 里 `future: true`，未来日期也会生成。 |
| `top` | 否 | `true` 时文章置顶（主题支持）。默认 `false`。 |
| `cover` | 否 | `true` 时这篇文章会进入**首页顶部轮播**（`index-cover.ejs` 只收集 `cover: true` 的文章）。默认 `false`，普通文章保持 `false`。 |
| `img` | 否 | 封面图路径，以 `/` 开头的站点绝对路径，例如 `/medias/featureimages/xxx.png`。**不写**时会按标题哈希从主题的 `featureImages` 池里自动挑一张默认图；写了但文件不存在 → 线上 404（Hexo 不会报错）。 |
| `coverImg` | 否 | 仅首页轮播使用，优先级高于 `img`。一般不用。 |
| `toc` | 否 | 是否显示文章目录，建议 `true`。 |
| `mathjax` | 否 | 是否启用数学公式，按需。 |
| `password` | 否 | 填**密码的 SHA256 小写十六进制**，主题 `verifyPassword.enable: true` 已开启。留空表示不加密。 |
| `summary` | 否 | 首页卡片摘要与 SEO 描述。留空时主题会截取正文前 120 字。建议写 1–2 句。 |
| `tags` | 否 | 标签，YAML 数组或单个值。会生成 `/tags/` 页面。 |
| `categories` | 否 | 分类，建议统一用已有分类（如 `后端`、`运维`、`工具`），避免出现"未分类"。 |

参考真实文章：

```yaml
---
title: 让 Claude 直接发邮件：Gmail MCP 从零配置
top: false
cover: false
img: /medias/featureimages/GmailMCP从零配置文章封面图生成需求.png
toc: true
mathjax: true
date: 2026-09-02 11:00:00
password:
summary: 从零配置 Gmail MCP，让 Claude Code 直接完成发件、读件、搜索、标签管理，附 OAuth 授权全流程与三大踩坑实录。
tags:
  - Claude Code
  - MCP
  - Gmail
categories:
  - 工具
---
```

### 4.1 给文章加密码

```bash
printf '%s' '用户的明文密码' | sha256sum | cut -d' ' -f1
```

把输出填进 `password:`。注意：

- 必须是 SHA256 的**小写十六进制**，不要填明文。
- 主题的密码校验只是前端门槛，不能保护真正敏感的内容。
- 别把明文密码写进 md、提交信息或文档里。

### 4.2 修正导入 md 的 front matter

用户给的 md 常见问题及处理：

| 问题 | 处理 |
| --- | --- |
| 没有 front matter | 在文件最前面补完整的 YAML 块（见上）。 |
| 用了 `---` 以外的分隔符，或 front matter 未闭合 | 改成标准 `---` 开头和结尾。 |
| `date` 是未来时间或格式奇怪 | 统一成 `YYYY-MM-DD HH:mm:ss`；如果要"现在发布"，用当前时间。 |
| `published: false` 或 `draft: true` | 删掉。`render_drafts: false`，草稿不会生成。 |
| 有标签/分类但格式是逗号串 | 转成 YAML 列表或单值。 |
| `summary` 里有 `:`、`#`、`{` 等 YAML 敏感字符 | 整个值用双引号包起来。 |
| 正文里有 Hexo 不认识的模板标签 | 按第 6 节处理。 |

---

## 5. 配置封面图

### 5.1 规则

1. 图片文件放到 `themes/matery/source/medias/featureimages/`。
2. front matter 写 `img: /medias/featureimages/<文件名>`（注意开头 `/`，路径里**不要**带 `themes/matery/source`）。
3. 文件名建议用英文/数字/短横线；中文也能用（仓库里已有中文封面），但**不要有空格**、`#`、`?`、`%`。
4. 建议尺寸 16:9 左右、宽度 ≥ 1200px，单张控制在 500KB 以内，避免首页加载过慢。
5. `img` 只影响封面图；要不要进首页轮播由 `cover: true/false` 决定，两者独立。

### 5.2 操作

```bash
cd "D:/workProject/Leejiezh.github.io"

# 假设用户给的封面是 /d/tmp/cover.png，目标名 my-post-cover.png
cp "/d/tmp/cover.png" "themes/matery/source/medias/featureimages/my-post-cover.png"
```

front matter：

```yaml
img: /medias/featureimages/my-post-cover.png
```

### 5.3 校验

```bash
test -f "themes/matery/source/medias/featureimages/my-post-cover.png" && echo "封面存在" || echo "封面缺失"
```

构建后再确认它进了产物：

```bash
test -f "public/medias/featureimages/my-post-cover.png" && echo "已进 public" || echo "没进 public"
```

> 封面放错到根目录 `medias/featureimages/` 是最常见的 404 原因：那里是旧副本，构建不会用它。

---

## 6. 正文配图

因为 `_config.yml` 里 `post_asset_folder: true`，图片放在与 md **同名的目录**里，用 Hexo 标签引用：

```
{% asset_img 图片文件名.png 图片说明 %}
```

示例（来自现有文章）：

```
{% asset_img image-20260902090853916.png 新建Google Cloud项目 %}
```

规则：

1. 目录必须叫 `source/_posts/<md 文件名去掉 .md>/`，差一个字都会 404。
2. 图片文件名不要有空格；中文可以有，但建议先用英文/哈希名（现有文章两种都有）。
3. 引用写**相对该目录**的文件名，不要写 `./xxx.png`，也不要写 `/source/_posts/...`。
4. 说明文字可选，但建议写，利于 SEO 和无障碍。
5. 同一张图被多处引用时，重复写 `{% asset_img %}` 即可，不要用 Markdown 相对路径 `![](x.png)`——后者在 Hexo 资源目录模式下经常失效。
6. 公共图（所有文章共用、或想固定 URL）可以放 `themes/matery/source/medias/` 下，正文里直接用 Markdown 绝对路径 `![](/medias/xxx.png)`。

### 6.1 导入 md 时替换图片引用

用户给的 md 里可能是这些形式：

```markdown
![说明](images/foo.png)
![说明](./images/foo.png)
<img src="images/foo.png" alt="说明">
![](C:\Users\x\Desktop\foo.png)
```

处理方式：

1. 把实际图片复制到 `source/_posts/<文章名>/`。
2. 把引用统一替换成 `{% asset_img foo.png 说明 %}`。
3. `<img>` 标签如果带样式/宽度，可以保留 `<img>` 但把 `src` 改成 `/medias/...` 或直接改用 `asset_img`（`asset_img` 不支持宽度参数）。
4. 绝对本地路径（`C:\...`、`file:///...`）必须替换，否则线上一定 404。

批量替换示例（Git Bash，先把旧引用列出来人工确认）：

```bash
grep -nE '!\[|<img|asset_img' "source/_posts/文章标题.md"
```

### 6.2 校验图片是否齐全

```bash
cd "D:/workProject/Leejiezh.github.io"
POST="source/_posts/文章标题.md"
DIR="source/_posts/文章标题"

# 列出正文里引用的 asset 图，逐个检查文件是否存在
grep -oE '\{% asset_img [^ ]+' "$POST" | sed 's/{% asset_img //' | while read -r img; do
  if [ -f "$DIR/$img" ]; then echo "OK   $img"; else echo "MISS $img"; fi
done
```

任何一行 `MISS` 都必须先补齐图片，再继续。

---

## 7. 本地预览

```bash
cd "D:/workProject/Leejiezh.github.io"
npm run server          # 等价于 npx hexo server，默认 http://localhost:4000
```

打开 <http://localhost:4000> 检查：

- 首页是否出现新文章卡片，封面是否正常显示。
- 点进文章：封面（`img`）、标题、目录、正文图片、代码高亮、Mermaid/公式是否符合预期。
- 如果加了密码：未输入密码时是否被拦截。
- 标签/分类页是否包含新文章。

预览是热更新的，但改 `_config.yml`、主题配置、新增资源目录后如果页面没变化，就 `Ctrl+C` 停止，然后：

```bash
npm run clean
npm run server
```

> 预览看的是内存/实时生成，不等于 `public/`。最终上线前仍必须跑一次完整 `hexo generate`。

---

## 8. 构建（生成 public/）

```bash
cd "D:/workProject/Leejiezh.github.io"
npm run clean
npm run build
```

`npm run build` = `hexo generate`，产物在 `public/`。

校验：

```bash
# 首页存在
test -f public/index.html && echo "index OK"

# 新文章页面存在（日期和文件名来自 front matter 与 md 文件名）
ls "public/2026/09/02/文章标题/index.html"

# 封面进了产物
test -f "public/medias/featureimages/封面文件.png" && echo "cover OK"

# 搜索索引包含新文章（搜索功能依赖 search.xml）
grep -c "文章标题" public/search.xml
```

如果文章页面没生成，按顺序排查：

1. 文件是否在 `source/_posts/` 下、扩展名是 `.md`。
2. front matter 是否闭合、`published` 是否为 false、日期是否被误写。
3. `hexo clean` 后重新 `build`。
4. 看终端是否有渲染报错（YAML 缩进、未闭合的模板标签）。

---

## 9. 上传源码到 dev

只提交源码相关路径，**不要** `git add .`（会把 `.idea/` 之类的未跟踪文件带进去）。

```bash
cd "D:/workProject/Leejiezh.github.io"
git status                       # 先看清楚改了哪些文件

git add "source/_posts/文章标题.md" \
        "source/_posts/文章标题" \
        "themes/matery/source/medias/featureimages/封面文件.png"

# 如果还改了配置：
# git add _config.yml themes/matery/_config.yml

git commit -m "post: 文章标题"
git push origin dev
```

提交信息约定（沿用仓库现有风格，可中可英）：

- 新文章：`post: 文章标题`
- 修图/改封面：`fix: 修正《文章标题》封面图`
- 配置调整：`config: 说明`

确认推送成功：

```bash
git log --oneline -1
git status -sb          # 期望没有 "ahead"
```

> `dev` 是源码备份，部署并不依赖它；但务必推送，否则换机器/重装就丢了源文件。

---

## 10. 部署 main 到 GitHub Pages

### 10.1 标准做法（推荐）

```bash
cd "D:/workProject/Leejiezh.github.io"
npm run clean
npx hexo deploy --generate
```

`--generate` 会先构建再部署，避免"改了源码却发布旧 `public/`"这一经典错误。

或者分两步：

```bash
npm run build
npm run deploy          # = hexo deploy，只发布现有 public/，不重新构建
```

### 10.2 这一步实际发生了什么

- Hexo 把 `public/` 复制进 `.deploy_git/`。
- 在 `.deploy_git/` 里提交一次 `Site updated: <时间>`。
- 用 `git push --force` 推到 `https://github.com/Leejiezh/Leejiezh.github.io` 的 `main` 分支。
- GitHub Pages 检测到 `main` 更新后重新发布，通常 30 秒到 2 分钟生效。

因为用了 `--force`：**`main` 上的手工修改一定会被覆盖**。所有内容改动都必须回到 `dev` 的 `source/` 里做。

### 10.3 认证失败的排查

部署走的是 HTTPS 远端（`_config.yml` 的 `deploy.repo`）。如果 push 被拒：

```bash
# 方案一：确认 Git 凭据管理器可用（Windows 一般已配置）
git config --global credential.helper

# 方案二：把部署地址改成 SSH（本机需已有可用的 GitHub SSH key）
#   编辑 _config.yml：
#   deploy:
#     type: git
#     repo: git@github.com:Leejiezh/Leejiezh.github.io.git
#     branch: main
```

改完 `_config.yml` 后重新执行 `npx hexo deploy --generate`，并把配置改动提交到 `dev`。

### 10.4 关于自定义域名（CNAME）

- 当前没有自定义域名，部署产物里也不会生成 `CNAME`，站点走 `https://leejiezh.github.io`。
- 若要重新绑定域名：新建 `source/CNAME`，内容只写域名（如 `blog.example.com`），提交到 `dev`，再部署；同时到 GitHub 仓库 Settings → Pages 配置 DNS/证书。只改 GitHub 设置而不加 `source/CNAME`，下次部署会把域名配置冲掉。
- 不要在根目录建 `CNAME`（不会被 `source_dir` 读取）。

---

## 11. 上线验证

```bash
# 首页状态码
curl -sI https://leejiezh.github.io | head -3

# 文章页（中文路径直接请求通常没问题；若 404 用浏览器打开确认）
curl -s "https://leejiezh.github.io/2026/09/02/文章标题/" | grep -o '<title>[^<]*' | head -1

# 封面是否可访问
curl -sI "https://leejiezh.github.io/medias/featureimages/封面文件.png" | head -1
```

人工确认：

1. 浏览器打开首页，`Ctrl+F5` 强制刷新（避免 CDN/浏览器缓存看到旧版本）。
2. 文章页封面、正文图片、目录、代码块都正常。
3. 标签页、分类页、归档页能找到新文章。
4. 站内搜索（依赖 `search.xml`）能搜到标题。

如果线上没变化：

- 等 1–2 分钟再刷新。
- 到 GitHub 仓库的 Actions / Pages 页面看最近一次发布是否成功。
- 确认部署命令输出里出现了 `Deploy done: git`。
- 确认 `public/` 里确实是新内容（`ls public/<日期路径>`）。

---

## 12. 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 本地预览没有新文章 | 没 `clean`、缓存、文件不在 `source/_posts` | `npm run clean` 后重启 `npm run server`；确认路径和 `.md` 扩展名 |
| 线上文章 404，本地正常 | 没重新构建就 deploy，或文件名/日期和预期不同 | `npx hexo deploy --generate`；用 `public/` 里的实际路径核对 URL |
| 封面 404 | 图放到了根目录 `medias/`；`img` 路径少了开头 `/`；文件名拼错 | 移到 `themes/matery/source/medias/featureimages/`，`img` 写 `/medias/featureimages/xxx` |
| 正文图片 404 | 资源目录名与 md 不同名；用了 Markdown 相对路径；图片没复制 | 目录改成完全同名；引用改成 `{% asset_img 文件名 说明 %}`；补齐文件 |
| 首页没有轮播 | `cover: false` | 需要轮播的文章设 `cover: true`（并用 `img` 或 `coverImg` 指定图） |
| 文章不显示 | `published: false` / `draft: true` / front matter 未闭合 | 修正 front matter，`clean` 后重建 |
| YAML 报错 | 缩进用了 Tab；`summary` 里含 `:` `#` 未加引号 | 用空格缩进；敏感值加双引号 |
| 中文 URL 404 | 文件名被改名；大小写/特殊字符不一致；未 URL 编码 | 以 `public/` 下实际目录名为准；避免 `#?%&`；浏览器会自动编码 |
| 部署提示认证失败 | HTTPS 凭据失效 | 配置 credential helper，或改用 SSH remote（见 10.3） |
| 部署成功但页面还是旧的 | GitHub Pages 发布延迟；浏览器缓存 | 等 1–2 分钟，`Ctrl+F5` 或隐私窗口 |
| 搜索搜不到新文章 | 没重建 `search.xml` | `npm run clean && npm run build` 后重新部署 |
| `main` 上的手工修改消失 | `hexo deploy` 强制推送覆盖 | 正常行为；改动请回到 `dev` 的源码 |

---

## 13. 回滚

### 13.1 回滚源码

```bash
cd "D:/workProject/Leejiezh.github.io"
git log --oneline -5
git revert <提交哈希>        # 推荐 revert，保留历史
git push origin dev
```

### 13.2 回滚线上内容

线上内容只能由 `dev` 重新生成，所以流程是：把源码恢复到想要的状态 → 重新构建部署。

```bash
git revert <出问题的提交>
npm run clean
npx hexo deploy --generate
```

不要在 `main` 上 `git revert` 后手动 push——下次部署照样覆盖。

---

## 14. AI 执行清单（可直接照做）

> 输入：用户提供的 Markdown 路径 `SRC_MD`；可选封面图 `COVER`；可选配图目录 `IMAGES`。
> 输出：文章出现在 <https://leejiezh.github.io>，源码已推送到 `dev`。

### 第 0 步：收集信息

向用户确认（缺省值可自行采用，但要告诉用户）：

- 文章标题 `TITLE`（默认取 md 的 front matter title，没有就用文件名）
- 目标文件名 / URL 段 `SLUG`（默认 `TITLE`，去掉 `#?%&`，空格可保留但建议换成 `-`）
- 发布日期 `DATE`（默认当前时间）
- 标签 `TAGS`、分类 `CATEGORIES`（默认沿用现有分类，如 `后端`/`运维`/`工具`）
- 摘要 `SUMMARY`（默认留空，或从正文提炼一句）
- 是否置顶 `top`、是否进首页轮播 `cover`（默认都为 `false`）
- 封面图路径与目标文件名

### 第 1 步：准备工作区

```bash
cd "D:/workProject/Leejiezh.github.io"
git checkout dev
git pull origin dev
git status --short          # 记录已有改动，避免覆盖用户未提交的工作
```

### 第 2 步：落地文章

```bash
cp "SRC_MD" "source/_posts/SLUG.md"
mkdir -p "source/_posts/SLUG"
# 如有配图：
cp IMAGES/* "source/_posts/SLUG/"
```

### 第 3 步：改写 front matter

按第 4 节生成完整 front matter；把正文里的本地图片引用按第 6.1 节替换为 `{% asset_img %}`；删除 `published: false` 等会隐藏文章的字段。

### 第 4 步：配置封面（用户提供时）

```bash
cp "COVER" "themes/matery/source/medias/featureimages/封面文件名"
```

front matter 加 `img: /medias/featureimages/封面文件名`。

### 第 5 步：校验

```bash
# front matter 存在且闭合（第一行必须是 ---，且至少有第二个 --- 作为结束）
head -1 "source/_posts/SLUG.md"
grep -c '^---$' "source/_posts/SLUG.md"   # 期望 >= 2
head -20 "source/_posts/SLUG.md"          # 人工看一眼字段

# 封面存在
test -f "themes/matery/source/medias/featureimages/封面文件名" && echo COVER_OK

# 正文图片齐全（见 6.2 的命令，把 MISS 全部清零）
```

### 第 6 步：本地预览

```bash
npm run server
```

让用户（或你自己）打开 <http://localhost:4000> 确认渲染正常。确认后停止服务。

### 第 7 步：构建并验证产物

```bash
npm run clean
npm run build
test -f "public/index.html" && echo BUILD_OK
ls "public/<YYYY>/<MM>/<DD>/SLUG/index.html"
test -f "public/medias/featureimages/封面文件名" && echo COVER_IN_PUBLIC
```

### 第 8 步：提交并推送源码

```bash
git add "source/_posts/SLUG.md" "source/_posts/SLUG"
# 如改了封面：git add "themes/matery/source/medias/featureimages/封面文件名"
# 如改了配置：git add _config.yml themes/matery/_config.yml
git commit -m "post: TITLE"
git push origin dev
```

### 第 9 步：部署（对外操作，先向用户确认）

```bash
npm run clean
npx hexo deploy --generate
```

### 第 10 步：验证并汇报

```bash
curl -sI https://leejiezh.github.io | head -1
```

给用户的汇报必须包含：

- 文章线上地址（完整 URL）
- 封面图线上地址
- 本次提交哈希、是否已推送 `dev`、是否已部署 `main`
- 任何未解决的问题（例如某张图缺失、某处渲染异常）

---

## 15. 附录：现有文章参考

`source/_posts/` 下现有文章可直接作为格式样例：

- 带封面 + 正文配图：`让Claude直接发邮件-Gmail-MCP从零配置.md`
- 带封面、无配图：`设计模式-策略模式.md`、`Spring-Security登录认证.md`
- 无封面（走默认 featureImages 池）：`Redis.md`、`分布式事务.md`
- 中文文件名 + 配图目录：`RocketMQ可视化界面安装.md`

> 注意：`Redis.md` 引用了 `{% asset_img %}`，但仓库里没有 `source/_posts/Redis/` 目录，那几张图目前是失效的。若用户要求修，按第 6 节补齐目录与图片即可——这是已知的历史问题，不要当成新引入的 bug。

封面池：`themes/matery/_config.yml` 的 `featureImages`（`0.jpg`–`23.jpg`，实际文件在 `themes/matery/source/medias/featureimages/`）。不写 `img` 的文章会按标题哈希从这里取图，因此不同文章可能重复，但不影响使用。

---

## 16. 一页速查

```bash
cd "D:/workProject/Leejiezh.github.io" && git checkout dev && git pull origin dev

npx hexo new post "标题"                    # 新建
npm run server                              # 预览 http://localhost:4000
npm run clean && npm run build              # 构建到 public/
git add "source/_posts/标题.md" "source/_posts/标题"
git commit -m "post: 标题" && git push origin dev
npx hexo deploy --generate                  # 发布到 main（force push）
```

- 封面 → `themes/matery/source/medias/featureimages/`，front matter `img: /medias/featureimages/文件名`
- 正文图 → `source/_posts/<文章名>/`，引用 `{% asset_img 文件名 说明 %}`
- 永远不要手改 `public/`、`main`、根目录那些旧 HTML 目录
