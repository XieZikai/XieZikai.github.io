# 学术主页维护指南

| 内容                                  | 修改位置                                                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 首页简介、单位、头像                  | [`_pages/about.md`](../_pages/about.md)                                                          |
| 首页 News                             | [`_news/`](../_news/)                                                                            |
| 公开邮箱、Google Scholar、CV 下载入口 | [`_data/socials.yml`](../_data/socials.yml)                                                      |
| 博客文章                              | [`_posts/`](../_posts/)                                                                          |
| Publications 和首页精选论文           | [`_bibliography/papers.bib`](../_bibliography/papers.bib)                                        |
| People                                | [`_pages/profiles.md`](../_pages/profiles.md)                                                    |
| CV 网页及 PDF                         | [`_pages/cv.md`](../_pages/cv.md)、[`assets/pdf/CV-XieZikai.pdf`](../assets/pdf/CV-XieZikai.pdf) |
| 深蓝色配色                            | [`assets/css/main.scss`](../assets/css/main.scss)                                                |

## 添加首页 News

在 `_news/` 里给每条动态建一个独立的 Markdown 文件，例如 `paper-announcement.md`。修改头部的 `date` 就能改显示日期，第二条 `---` 以下是正文，可以加 Markdown 链接。

```markdown
---
layout: post
date: 2026-01-22
inline: true
related_posts: false
---

Our new paper is available online.
```

首页会按日期从新到旧显示动态，内容超过方框高度后可以在框内向下滚动。点击 **News** 标题可打开完整列表。仓库里已有一条可参考的 [JACS 论文动态](../_news/pet-glycolysis-jacs.md)。

## 写一篇 Blog

在 `_posts/` 新建文件，文件名用 `YYYY-MM-DD-english-slug.md`。例如 `2026-12-26-bayesian-optimization-notes.md`，把日期换成实际发布日期。

```markdown
---
layout: post
title: 贝叶斯优化笔记
description: 记录一次实验中如何选择下一组参数
tags: [bayesian-optimization]
---

从实验目标、搜索空间和初始观测写起。

## 实验结果

在这里写正文，可以插入图片、公式和代码块。
```

保存后，Jekyll 会把文章加入 `/blog/`、归档和 RSS。暂不发布可以在头部加 `published: false`。`featured: true` 会把文章放到 Blog 顶部的精选区。想在首页展示近期文章，可以在 `_pages/about.md` 把 `latest_posts.enabled` 改成 `true`，并用 `limit: 3` 控制显示数量。

模板原有文章仍在 `_posts/`，并通过 `_config.yml` 的 `exclude` 按文件名排除。用一个新的文件名写自己的文章即可。

## 添加论文与首页 Selected Publications

在 `_bibliography/papers.bib` 里每篇论文写一个 BibTeX 条目。期刊论文用 `@article`，会议论文用 `@inproceedings`，每篇论文的键名（例如 `xie2026sorting`）要唯一。下面是可供填写的期刊论文示例。

```bibtex
@article{xie2026example,
  title={Your paper title},
  author={Xie, Zikai and Wang, Firstname},
  journal={Journal Name},
  year={2026},
  selected={true}
}
```

- 保存条目后，它会出现在 `/publications/`。首页的 `selected_papers: true` 已开启，带 `selected={true}` 的论文会同时出现在首页。取消精选时删掉那一行，并留意上一行末尾的逗号。
- 作者用 `and` 分隔。站点用 `_config.yml` 的 `scholar.first_name` 和 `scholar.last_name` 识别并标出你的名字。
- 加 `html={https://...}` 可以链接到论文页面，加 `doi={...}` 可以记录 DOI。若有可以公开分发的 PDF，把文件放到 `assets/pdf/`，在条目中加 `pdf={文件名.pdf}`。

## 修改 People

打开 `_pages/profiles.md`，编辑第二条 `---` 以下的内容。现在按共同指导的研究项目分组，每组写项目名、学生姓名和学位、项目简介。两名学生做同一项目时，可以写在同一组。

```markdown
## 项目名称

**Student Name** (MSc student)

用一两句话介绍项目。
```

有个人主页时，可以把名字写成 `[Student Name](https://example.com)`。有可公开的照片时，可以把照片放入 `assets/img/`，再用 Markdown 图片语法引用。页面头部的 `nav` 控制是否显示在导航栏，`nav_order` 控制排序。

## 更新 CV、照片和配色

- CV 网页的文字在 `_pages/cv.md`。更新下载版时，导出公开版 PDF 并替换 `assets/pdf/CV-XieZikai.pdf`。原始材料可放在本地的 `materials/`，该目录已从构建和 Git 跟踪中排除。
- 首页照片在 `assets/img/zikai-xie.jpg`。若改用新的文件名，同时更新 `_pages/about.md` 的 `profile.image`。
- `assets/css/main.scss` 先加载主题样式，再定义本站配色。`--site-navy` 是导航、页脚和亮色模式强调色，当前为 `#112b4b`。`--site-navy-dark` 是暗色模式的页面底色，`--site-blue-light` 用于深底上的链接和选中状态。

## 本地预览与上线

本地预览需要 Ruby、Bundler 和 Node.js。本站会生成 WebP 图片，ImageMagick 的安装步骤见 [al-folio 安装说明](INSTALL.md)。在仓库根目录运行以下命令。

```bash
bundle install
bundle exec jekyll serve --livereload
```

打开 `http://localhost:4000/` 核对首页以及 `/blog/`、`/publications/`、`/people/`、`/cv/`。本项目使用 `xiezikai.github.io` 根域名，`baseurl` 留空。修改 `_config.yml` 后需重启预览进程。

预览无误后，将要上线的文件提交并推送到仓库的 `main` 或 `master` 部署分支。上线进度可以在 GitHub 查看。[Deploy site](https://github.com/XieZikai/XieZikai.github.io/actions/workflows/deploy.yml)
