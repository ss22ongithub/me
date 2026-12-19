# Sudarshan Srinivasan — personal website

A small Jekyll site that GitHub Pages builds automatically. Pages: Home, Publications, Blog, CV.

## Put it online (one time, about 10 minutes)

1. On GitHub, create a **public** repository named exactly `ss22ongithub.github.io`.
2. Upload everything in this folder to it (on the repo page: **Add file → Upload files**, drag the files and folders in, then **Commit changes**).
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at **https://ss22ongithub.github.io**.

Every later change works the same way: edit or upload a file on GitHub, commit, and the site rebuilds in about a minute.

## Everyday edits

| To change | Edit this file |
|---|---|
| Name, title, email, links, photo, Google Scholar | `_config.yml` |
| News items on the home page | `_data/news.yml` |
| Papers (Publications page, CV, home page) | `_data/publications.yml` |
| Bio, research interests, current projects | `index.html` |
| CV page | `cv.html` |
| CV PDF behind the Download button | replace `assets/cv.pdf` |

**Photo:** upload a square image as `assets/img/profile.jpg`, then in `_config.yml` set `photo: /assets/img/profile.jpg`.

## Writing a blog post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, e.g. `_posts/2027-01-10-why-memory-bandwidth-matters.md`.
2. Start it with:

   ```
   ---
   title: "Why memory bandwidth matters"
   summary: "One sentence shown in the post list."
   tags: [linux, performance]
   ---
   ```

3. Write the post below in Markdown and commit. It appears on the Blog page, on the home page under *Recent posts*, and in the RSS feed at `/blog/feed.xml`.

`_drafts/how-to-write-a-post.md` shows the formatting you can use. Files in `_drafts/` are never published.

## Previewing on your own computer (optional)

Install Ruby and Jekyll, then run `jekyll serve` in this folder and open http://localhost:4000.
