---
title: "用 Hugo + PaperMod 搭一个自己的站点"
date: 2025-11-20
draft: false
description: "从零开始搭建的过程记录：为什么选静态站点、目录怎么规划、部署怎么做，以及几个容易踩的坑。"
summary: "静态站点不是「过时」，而是「刚刚好」。记录一次完整的搭建过程，包括那些文档里不会写的小问题。"
tags: ["Hugo", "建站", "前端"]
categories: ["工程"]
series: ["个人站点搭建"]
showtoc: true
tocopen: false
cover:
  image: "/images/posts/hugo-site.png"
  alt: "Hugo 站点搭建"
  caption: "静态站点构建流程示意"
---

## 为什么是静态站点

博客最麻烦的从来不是写作，而是**维护**。数据库要备份、服务要升级、插件要打补丁——
一个半年不更新的博客，往往死于某次「顺手升个级」。

静态站点把这部分成本几乎降到了零：

- 内容就是 Markdown 文件，存在 Git 里，天然有版本历史
- 构建产物是纯 HTML，扔在 CDN 上，没有运行时
- 换个地方部署，改一行配置就行

代价是：**没有动态能力**。评论、搜索、统计得靠第三方服务或构建期解决。
对我来说这个交换很划算。

## 为什么是 Hugo

候选有三个：Hexo（Node）、Hugo（Go）、Astro（Node/现代）。

最后选 Hugo 的理由很朴素：**构建快**。装完是单个二进制，不需要 Node 运行时，
几百篇文章构建时间仍是毫秒级。对于「写完就想立刻看到」的场景，这个体验差别很明显。

对比表：

| 方案 | 构建速度 | 依赖 | 生态 |
|---|---|---|---|
| Hugo | 极快 | 单二进制 | 主题多但更新慢 |
| Hexo | 中等 | Node | 插件丰富 |
| Astro | 快 | Node | 现代，适合内容站 |

## 目录怎么规划

一个容易后悔的地方是内容结构。建议一开始就按 URL 结构建目录：

```text
content/
├── about/_index.md      # 单页
├── projects/_index.md   # 项目列表
├── projects/pulse.md
├── posts/_index.md      # 随笔列表
└── posts/hello.md
```

Hugo 里 `_index.md` 表示「这个目录本身是一个页面」，普通的 `.md` 是子页面。
搞混这两个是新手最常见的错误——比如把 `about.md` 放进 `about/` 目录却忘了改名 `_index.md`，
结果生成出来是 `/about/about/`。

## 一个真实的坑：baseURL

本地跑 `hugo server` 一切正常，部署到 GitHub Pages 后 CSS 全丢——十有八九是 `baseURL` 写错了。

- 用户主页仓库（`ruantangqiu.github.io`）：`https://ruantangqiu.github.io/`
- 项目主页仓库（`ruantangqiu/blog`）：`https://ruantangqiu.github.io/blog/`

末尾的斜杠不能省，子路径也不能省，否则 `absURL` 拼出来的链接会少一级。

## 构建与部署

本地预览：

```bash
hugo server -D --navigateToChanged
```

`-D` 显示草稿，`--navigateToChanged` 在保存文件后自动跳转到改动页面，写长文时很省事。

部署交给 GitHub Actions，推送到 `main` 就自动构建发布，不用本地留 `public/` 目录。
具体配置我写在了[项目的 README](https://github.com/ruantangqiu/ruantangqiu.github.io) 里。

## 小结

搭站这件事，70% 的时间花在「选主题 + 调样式」上，20% 在内容，10% 在部署。
知道自己要什么，比折腾工具重要得多。
