---
title: "How to write a post on this site"
date: 2026-12-19
summary: "A template post. Drafts like this one are not published; copy it into _posts to start a real post."
tags: [template]
---

This file lives in `_drafts/`, so GitHub Pages does **not** publish it. To write a real post:

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, for example `2027-01-10-why-memory-bandwidth-matters.md`.
2. Copy the block between the `---` lines at the top of this file, and change the title, date and summary.
3. Write the post below it in Markdown, then commit. The site rebuilds in about a minute.

## Formatting you can use

Plain paragraphs, **bold**, *italics* and [links](https://github.com/ss22ongithub).

- Bullet lists
- like this one

Code blocks get syntax highlighting:

```c
static int __init regulator_init(void)
{
        pr_info("hello from a kernel module\n");
        return 0;
}
```

> Block quotes work too.

Images: put the file in `assets/img/` and write `![Description](/assets/img/figure.png)`.
