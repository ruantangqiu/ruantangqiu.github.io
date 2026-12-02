# 个人网站 · Hugo + PaperMod

一个面向开发者的通用个人主页：首页名片、项目展示、技术随笔、归档、标签、全站搜索、明暗主题、代码复制。
纯静态构建，推送到 `main` 分支由 GitHub Actions 自动发布到 GitHub Pages。

---

## 目录结构

```text
.
├── .github/
│   └── workflows/
│       └── gh-pages.yml          # GitHub Actions：构建 + 部署到 Pages
├── archetypes/
│   └── default.md                # hugo new 时的文章模板
├── assets/
│   └── css/
│       └── extended/
│           └── custom.css        # 自定义样式（主题会自动合并，无需注册）
├── content/
│   ├── about/_index.md           # 关于页：个人介绍 / 技能 / 社交链接
│   ├── projects/
│   │   ├── _index.md             # 项目列表页说明文字
│   │   ├── pulse.md              # 项目示例 ×4
│   │   ├── atrium.md
│   │   ├── cli-forge.md
│   │   └── ledgerly.md
│   ├── posts/
│   │   ├── _index.md             # 随笔列表页说明文字
│   │   └── *.md                  # 随笔示例 ×4
│   ├── archives.md               # 归档页（layout: archives）
│   ├── search.md                 # 搜索页（layout: search）
│   └── tags/_index.md            # 标签总览页
├── layouts/
│   ├── _default/
│   │   └── about.html            # 关于页外壳模板
│   ├── partials/
│   │   ├── project-card.html     # 项目卡片组件
│   │   ├── extend_head.html      # <head> 追加内容（theme-color / 验证码 / RSS）
│   │   └── extend_footer.html    # 阅读进度条
│   └── projects/
│       ├── list.html             # 项目网格
│       └── single.html           # 项目详情
├── static/
│   ├── images/
│   │   ├── avatar.png            # 头像（首页名片）
│   │   ├── og-cover.png          # 社交分享默认封面
│   │   ├── projects/*.png        # 项目封面
│   │   └── posts/*.png           # 文章封面
│   ├── favicon.ico
│   ├── favicon-16x16.png
│   ├── favicon-32x32.png
│   ├── apple-touch-icon.png
│   └── safari-pinned-tab.svg
├── themes/
│   └── PaperMod/                 # git submodule，固定在 v8.0
├── hugo.yaml                     # 全站配置
└── README.md
```

---

## 一、Windows 安装 Hugo

需要 **Extended** 版本（主题的 CSS 压缩与图片处理依赖它）。

### 方式 A：winget（推荐）

```powershell
winget install --id Hugo.Hugo.Extended -e --accept-source-agreements
```

装完**新开一个 PowerShell 窗口**，验证：

```powershell
hugo version
# hugo v0.145.0+extended windows/amd64 ...
```

> 看到 `extended` 字样才算成功。没有的话说明装成了标准版，卸载重装。

### 方式 B：Scoop（喜欢包管理器的话）

```powershell
scoop install hugo-extended
```

### 方式 C：手动 zip（无法访问 winget 时）

1. 打开 <https://github.com/gohugoio/hugo/releases>
2. 下载 `hugo_extended_0.145.0_windows-amd64.zip`
3. 解压得到 `hugo.exe`，放到 `C:\Tools\hugo\`
4. 把 `C:\Tools\hugo` 加入系统环境变量 `Path`
5. 重开终端，执行 `hugo version` 验证

### 顺带装个 Git

```powershell
winget install --id Git.Git -e
```

---

## 二、拉取项目与主题

```powershell
git clone https://github.com/你的用户名/你的仓库.git
cd 你的仓库
```

主题已作为 submodule 记录，克隆时带 `--recursive` 即可自动拉取；如果忘了，补一条：

```powershell
git submodule update --init --recursive
```

手动添加主题（从零开始的情况）：

```powershell
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
cd themes/PaperMod
git checkout v8.0          # 锁定版本，避免主题更新导致构建失败
cd ../..
```

> **版本锁定很重要**：PaperMod 的 master 分支已迁移到 Hugo 新模板体系（要求 Hugo ≥ 0.158）。
> 本项目锁定 `v8.0`，与 Hugo 0.145 配套，请勿混用。

---

## 三、本地预览

```powershell
hugo server -D --navigateToChanged
```

浏览器打开 <http://localhost:1313>。

常用参数：

| 参数 | 作用 |
|---|---|
| `-D` / `--buildDrafts` | 显示草稿文章 |
| `--navigateToChanged` | 保存文件后自动跳到改动的那一页 |
| `--disableFastRender` | 改动后整页重载，样式调试时更准 |
| `-p 1414` | 换端口（1313 被占用时） |
| `--cleanDestinationDir` | 清掉 public 里的残留文件 |

只想构建不启动服务：

```powershell
hugo --minify
# 产物在 public/
```

---

## 四、写内容

### 新增一篇随笔

```powershell
hugo new content posts/my-first-note.md
```

或直接建文件。Front matter 常用字段：

```yaml
---
title: "标题"
date: 2026-01-01
draft: false
description: "列表页和 SEO 描述"
tags: ["Go", "后端"]
categories: ["工程"]
showtoc: true      # 显示目录
tocopen: false     # 目录默认展开
cover:
  image: "/images/posts/xxx.png"
  alt: "封面说明"
---
```

### 新增一个项目

在 `content/projects/` 下新建 `项目名.md`：

```yaml
---
title: "项目名"
date: 2026-01-01
weight: 5                 # 越小越靠前
description: "一句话说明它解决什么问题"
cover:
  image: "/images/projects/xxx.png"
  alt: "封面"
tech: ["Go", "React"]     # 技术栈标签
source: "https://github.com/you/repo"
demo: "https://demo.example.com"   # 可选
status: "活跃维护"         # 右上角角标，可选
featured: true            # true 则整行宽卡片展示
---
```

### 关于页

直接改 `content/about/_index.md`。里面用了几个 HTML 模块（`focus-grid`、`skill-grid`、
`timeline`、`social-grid`），结构照抄、文字替换即可；对应的样式在 `custom.css` 第 07 节。

---

## 五、静态资源放哪

| 资源 | 路径 | 说明 |
|---|---|---|
| 头像 | `static/images/avatar.png` | 建议 400×400 以上正方形，显示时裁成圆形 |
| 项目封面 | `static/images/projects/` | 建议 1200×675（16:9），文件体积 < 300KB |
| 文章封面 | `static/images/posts/` | 同上 |
| 社交分享默认图 | `static/images/og-cover.png` | 1200×630，微信/Twitter 分享卡片 |
| 站点图标 | `static/favicon.*` | 已有占位，可直接替换 |

引用方式：以 `/` 开头写站点根路径，例如 `/images/projects/pulse.png`。
也可以把图片和文章放在同一个目录做成 **page bundle**，此时 `cover.image` 写文件名即可，Hugo 会自动压缩与生成多尺寸。

---

## 六、部署到 GitHub Pages

### 1. 建仓库

两种类型，`baseURL` 不同：

| 类型 | 仓库名 | 访问地址 |
|---|---|---|
| 用户主页 | `你的用户名.github.io` | `https://你的用户名.github.io/` |
| 项目主页 | 任意名字，如 `blog` | `https://你的用户名.github.io/blog/` |

用户主页要放在**根路径**，项目主页要带子路径 —— 这一步错了，CSS/图片会全挂。

### 2. 推送代码

```powershell
git init
git add .
git commit -m "init: hugo + papermod personal site"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库.git
git push -u origin main
```

### 3. 打开 Pages

仓库 → **Settings** → **Pages** → **Build and deployment** → Source 选 **GitHub Actions**。

工作流已放在 `.github/workflows/gh-pages.yml`，推上去就会自动跑：

```text
push → 安装 Hugo → hugo --minify → 上传 artifact → deploy-pages
```

首次部署约 1~2 分钟，之后每次推送自动更新。构建日志在仓库的 **Actions** 标签页。

> 工作流里的 `hugo --baseURL "${{ steps.pages.outputs.base_url }}/"` 会自动取真实地址，
> 因此 `hugo.yaml` 里的 `baseURL` 写错也不会影响线上（本地预览除外）。

### 4. 绑定自定义域名（可选）

1. 在 `static/` 下新建 `CNAME` 文件，内容为你的域名，如 `blog.example.com`
2. 域名 DNS 添加 `CNAME` 记录指向 `你的用户名.github.io`
3. Pages 设置里勾选 **Enforce HTTPS**

---

## 七、自定义清单

上线前建议把这几个地方换成自己的：

1. `hugo.yaml`：`baseURL`、`title`、`params.title/description/keywords/author`、
   `profileMode`（昵称、副标题、头像）、`socialIcons`、`editPost.URL`、`footer.text`
2. `content/about/_index.md`：自我介绍、技能、经历、社交链接
3. `content/projects/*.md`：换成自己的项目，删掉示例
4. `static/images/`：头像、封面
5. `assets/css/extended/custom.css`：主色 `--accent`（浅色/深色两处）

全局搜索 `ruantangqiu` 和 `阮唐丘`，可以一次性定位所有待替换内容。

---

## 八、评论区（Giscus）

基于 GitHub Discussions，无后端、无数据库、无追踪。

1. **装 App**：打开 <https://github.com/apps/giscus/installations/new>，选择本仓库安装（只授予 Discussions 读写权限）
2. **改开关**：`hugo.yaml` 里把 `params.comments: false` 改成 `true`
3. **推送**：`git push` 后文章底部出现评论区

仓库 ID、分类 ID 已经写好（分类用的是 `Announcements`，只有维护者能发起讨论，避免垃圾话题）。
单篇文章想关闭评论，在 front matter 加 `comments: false` 即可。

> 原理：`layouts/partials/comments.html` 里用 `params.giscus` 渲染官方 client.js，
> 并监听 `body` 的 class 变化，通过 `postMessage` 让评论框跟随站点的明暗主题切换。

## 九、访问统计（Umami）

1. 在 [Umami Cloud](https://cloud.umami.is)（或自建实例）添加站点，拿到 Website ID
2. 填进 `hugo.yaml`：

```yaml
params:
  analytics:
    umami:
      websiteId: "3f9a1c2e-xxxx-xxxx-xxxx-xxxxxxxx"
      scriptUrl: "https://cloud.umami.is/script.js"   # 自建改自己的地址
      domains: "yourdomain.com"                        # 可选
```

`websiteId` 为空时不会输出任何脚本，本地预览也不会产生统计请求。

## 十、绑定自定义域名

1. 在 `static/` 下新建 `CNAME` 文件，内容只有一行域名：

```text
blog.example.com
```

2. 域名服务商处添加记录：

| 类型 | 主机记录 | 记录值 |
|---|---|---|
| CNAME | `blog` | `你的用户名.github.io` |

（根域名 `example.com` 需用 A 记录指向 GitHub Pages 的四个 IP，或用服务商的 CNAME 拉平）

3. 推送后回到仓库 **Settings → Pages**，填 Custom domain 并勾选 **Enforce HTTPS**。
   证书签发通常几分钟，最长 24 小时。

## 十一、常见问题

**Q：`hugo` 命令找不到？**
装完必须**重开终端**，Path 才会生效。

**Q：页面能开但样式全丢？**
`baseURL` 与仓库类型不匹配，检查末尾斜杠与子路径。

**Q：Actions 报 `theme not found`？**
submodule 没拉全。workflow 里已加 `submodules: recursive`；本地执行
`git submodule update --init --recursive`。

**Q：搜索没结果？**
`hugo.yaml` 的 `outputs.home` 必须包含 `JSON`，且 `content/search.md` 的 `layout` 为 `search`。

**Q：代码复制按钮不出现？**
检查 `params.ShowCodeCopyButtons: true`；该脚本只对普通页面（非归档/搜索页）注入。

**Q：中文标题在列表里挤成一行？**
`hasCJKLanguage: true` 已开启按字统计摘要长度，可按需调 `summaryLength`。
