# Young’s Fieldnotes

Redamency 的个人博客。GitHub Pages 从 `master` 根目录构建 Jekyll 站点。

## 更新个人资料

修改 `_data/profile.yml` 可以更新首页上的名字、头像、简介、所在地、机构、兴趣和联系方式。

## 写手记

在 `_posts/` 添加 `YYYY-MM-DD-slug.md`，然后写入标题、摘要和正文。例如：

```markdown
---
title: 一次查询经过的路径
description: 追踪一条查询，记录每一步的输入和输出。
---

正文从这里开始。
```

站点会生成 `/notes/slug/`，同时更新首页、RSS 和站点地图。旧文保留在原来的 `/post/` 地址，首页只索引新手记。

## 本地预览

使用 Ruby 和 Bundler，在仓库根目录运行：

```sh
bundle install
bundle exec jekyll serve
```

打开终端显示的本地地址。运行 `bundle exec jekyll build` 可在 `_site/` 生成静态站点。

共用页面布局在 `_layouts/`，样式和封面位于 `assets/`。修改首页编辑 `index.html`。
