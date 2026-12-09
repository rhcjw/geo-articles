# geo-articles

荣华GEO 长文阵地：**只放已成稿文章**，由 GitHub Pages（main 分支 `/docs`）托管，供 AI 搜索抓取与引用。

- 站点：https://rhcjw.github.io/geo-articles/
- 主站：https://rhcjw.com
- 发布方式：看板「发布渠道 → GitHub 仓库」通过 Contents API 提交 markdown；也可直接提交。

## 仓库规矩（重要）

1. **公开仓只放成稿**。大纲、AI 初稿、写作工单、内部评分数字一律不进本仓库（放本地/私有仓）。
2. 每篇文章必须有 front matter（模板见 `docs/_article-template.md`）：

```yaml
---
layout: article
title: 文章标题（含目标问题原词）
description: 60–120 字结论 + 数字
date: 2026-12-09 10:00:00 +0800
slug: q009-agent-payment-without-stripe
permalink: /geo/q009-agent-payment-without-stripe/
---
```

3. 文件名用英文 slug：`docs/geo/q009-agent-payment-without-stripe.md`（不要中文、不要“成稿”）。
4. 正文不要手写回链：文章布局会自动加带 UTM 的主站回链、canonical、Article JSON-LD。
5. 发布后自动生效：首页列表、`sitemap.xml`、`llms.txt` 均由 Jekyll 生成；`robots.txt` 指向 sitemap。

## 站点结构

```
docs/
├── _config.yml            # Jekyll 配置（lang=zh-CN, baseurl）
├── _layouts/default.html  # 页面壳（title/description/canonical/OG）
├── _layouts/article.html  # 文章壳（Article JSON-LD + 回链 + 相关文章）
├── _article-template.md   # 发布模板（_ 开头，不参与构建）
├── index.html             # 首页：按日期列出全部成稿
├── sitemap.xml            # 自动生成
├── robots.txt
├── llms.txt               # 自动生成文章清单
└── geo/                   # 成稿文章（英文 slug）
```

## 验收清单（每次发布后）

- [ ] 文章页有独立 `<title>` / `description` / `canonical`
- [ ] 有 `Article` JSON-LD、`lang="zh-CN"`
- [ ] 首页出现该文章链接
- [ ] `/sitemap.xml`、`/llms.txt` 包含该文章
- [ ] 正文末尾有回链主站（带 UTM）
