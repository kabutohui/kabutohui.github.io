# Kabuto_hui 的小屋

个人主页与博客，基于 [academic-homepage](https://github.com/luost26/academic-homepage)（Jekyll）模板重建。
博客内容（读书笔记）迁移自原 Hexo / Yilia 站点。

线上地址：<https://kabutohui.github.io/>

## 目录结构

```
_data/profile.yml        个人信息：姓名、单位、邮箱、社交链接、简介、教育/经历/荣誉
_data/navigation.yml     导航栏
_data/display.yml        首页各模块开关、页脚文字
_data/authors.yml        论文作者列表的加粗与链接规则
_posts/                  博客文章（读书笔记）
_publications/           论文条目，按年份分目录
_news/                   首页动态新闻
_showcase/               展示页卡片
_layouts/                布局：default / blog_post / prompt / redirect
_includes/widgets/       卡片组件
redirects/               旧站地址跳转页（每个文件用 permalink 声明一个旧地址）
assets/                  样式、脚本、图片
index.html               主页
index_layout2.html       主页（另一种版式，单栏）
publications.html        论文列表
blog.html                博客列表
showcase.html            展示页
```

## 页面与模块

| 页面 | 地址 | 说明 |
| --- | --- | --- |
| 主页 | `/` | 个人信息、教育经历、News、精选论文、最新文章 |
| 主页（另一版式） | `/index_layout2/` | 单栏大卡片版本，未挂到导航栏 |
| 论文 | `/publications/` | 按年份分组，含引用数徽章 |
| 博客 | `/blog/` | 按年份分组列出全部文章 |
| 展示 | `/showcase/` | Masonry 瀑布流卡片 |

首页各模块的显示开关与条数都在 `_data/display.yml`：

```yaml
homepage:
  show_experience: true
  show_news: true
  show_selected_publications: true
  num_news: 5                      # News 最多几条
  num_selected_publications: 5     # 精选论文最多几条
  num_recent_posts: 4              # 最新文章最多几条
```

三个 `num_*` 都只是「最多显示几条」：条目不足时有多少显示多少。
精选论文按 `selected: true` 过滤后按日期倒序取前 N 篇，所以标了 7 篇也只显示最新的 5 篇，
其余仍在 `/publications/` 页可按年份看到。想换显示数量只改这里，不用动模板。

## 内容维护

**个人信息**：改 `_data/profile.yml`。`positions` 是头衔，`education` / `experience` / `awards`
分别对应首页的「教育经历」卡片，留空则自动隐藏。`custom_links` 可加任意社交图标
（图标名用 Font Awesome 类名，例如 `fab fa-github`）。

**论文**：在 `_publications/<年份>/` 下新建 `.md`，格式参考已有文件：

```yaml
---
title:          "论文标题"
date:           2026-02-20 00:01:00 +0800
selected:       true            # true 会出现在首页「精选论文」
pub:            "会议或期刊全称, 卷(期), 页码"
pub_last:       ' <span class="badge badge-pill badge-light">被引 8</span>'   # 可选，尾部徽章
pub_date:       "2026"
abstract: >-
  一两句话的简介，支持 $\LaTeX$。
authors:
  - Q Hui
  - 合作者姓名
# cover:        /assets/images/covers/cover1.jpg   # 可选封面，不放会生成随机气泡图
# links:
#   Paper: https://example.com
---
```

作者加粗由 `_data/authors.yml` 控制，`Q Hui` 已设为加粗。

**如今要自动刷新引用数**：论文条目里填 `semantic_scholar_id`（[Semantic Scholar](https://www.semanticscholar.org/)
上的论文 ID），页面会通过 `assets/js/semantic_scholar_citation_count.js` 实时拉取。
当前这些条目用的是手工抓取的 Google Scholar 引用数徽章。

**News**：在 `_news/` 下新建 `YYYY-xxx.md`，只有 `title` 和 `date` 两个字段，标题里可以嵌 HTML
（比如加徽章、加「阅读更多」链接）。

**展示页**：在 `_showcase/` 下新建 `.md`。front matter 里 `show: true` 才显示，
`width` 是 1~12 的栅格宽度，`group` 相同的卡片会归到一组。

**写新文章**：在 `_posts/` 下新建 `YYYY-MM-DD-英文短名.md`：

```yaml
---
layout: blog_post
title: '文章标题'
date: 2026-12-02 21:00:00 +0800
tags:
  - 读书笔记
---
正文用 Markdown 写。
```

文件名里的日期决定排序，`title` 决定显示标题。文章地址由 `_config.yml` 的 `permalink`
规则生成：`/:year/:month/:day/:title/`，其中 `:title` 取文件名去掉日期前缀后的部分。

## 本地预览

```bash
bundle install
bundle exec jekyll serve
```

打开 <http://127.0.0.1:4000/>。

> 如果本机无法运行 Ruby（例如被应用控制策略拦截），可以用仓库外的 `jekyll-lite`
> 脚本预览：`node ../jekyll-lite/build.js --serve --port=4000`。它复刻了本站用到的
> Jekyll 子集（layouts / includes / data / collections / permalink），**只用于本地预览**，
> 线上仍由 GitHub Pages 原生构建。

## 部署

推送到 `master` 分支后 GitHub Pages 自动构建。仓库设置：
Settings → Pages → Source 选 `Deploy from a branch`，分支 `master`、目录 `/ (root)`。

## 迁移说明

- 4 篇读书笔记正文由原站 HTML 转换，文字逐字校验无丢失。
- 文章地址沿用原博客格式，旧链接继续可用。
- 原站的归档页、分类页、标签页、Hexo 示例文共 13 个地址做了跳转页，指向 `/blog/`；
  原 2013 版《乡关何处》与 2018 版正文相同，跳转到 2018 版。
- 论文数据抓取自 [Google Scholar](https://scholar.google.com/citations?user=II-Svc0AAAAJ&hl=zh-CN)（2026-12-02）。
