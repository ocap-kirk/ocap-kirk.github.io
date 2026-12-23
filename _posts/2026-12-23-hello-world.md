---
title: "Setting up this site"
date: 2026-12-23 09:00:00 -0500
categories:
  - notes
tags:
  - meta
  - jekyll
excerpt: "A minimal Jekyll site on GitHub Pages using Minimal Mistakes and a Runlayer-inspired monochrome palette."
---

This site is built with [Jekyll](https://jekyllrb.com/) and [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes), deployed straight from GitHub Pages via GitHub Actions.

I wanted a layout that stays out of the way of the writing, paired with the restrained monochrome palette we use at [Runlayer](https://www.runlayer.com): white `#FFFFFF` and `#F2F2F2` surfaces, `#111111` ink, `#6B6B6B` secondary text, crisp `#EAEAEA` hairlines, and Geist / Fragment Mono typography.

Adding a new post is just dropping a Markdown file in `_posts/`:

```markdown
---
title: "My next post"
date: 2026-12-24
categories:
  - notes
tags:
  - field-engineering
---

Write here.
```

Right now the site lives at `ocap-kirk.github.io`, with `thomaskirk.io` queued up next as the custom domain.
