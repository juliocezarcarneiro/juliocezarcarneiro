# How to post (GitHub profile)

Your GitHub profile is now the portfolio. Everything shows on github.com/juliocezarcarneiro from `README.md`.

**New note**
1. Add a file in `notes/`, named `YEAR-MONTH-DAY-short-title.md`. Start it with `# Title`, a date line, then the text.
2. In `README.md`, add one line at the top of **Notes**: `` `Nov 4, 2026` &nbsp;[Title](https://github.com/juliocezarcarneiro/juliocezarcarneiro/blob/main/notes/FILE.md) ``

**New project**
The four case study cards are the best work. To feature a new project, add a 1200 x 600 icon card PNG to `assets/cards/` (same style: grey tile, white circle, one dark line icon from lucide.dev), copy one card block (`<td> ... </td>`) in `README.md` and change its image, title, question, answer, result and links. Move the card it replaces into the **More projects** table as one row. Smaller projects go straight into **More projects**.

**New free resource**
Add a line under **Free resources** in `README.md`.

---

# Website instructions (old, for the GitHub Pages site)


Everything is a small text file. Add one on GitHub (**Add file → Create new file**), click **Commit changes**, and the site updates in about a minute. New items appear on **Latest** automatically.

---

## New note (blog post)

Folder: `_posts/`
File name: `YEAR-MONTH-DAY-short-title.md`, for example `_posts/2026-11-04-sql-joins.md`

~~~markdown
---
title: SQL joins explained with one example
summary: One sentence that shows on the Latest and Notes pages.
tags: [sql]
---

Write the post here in Markdown.

## A heading

- a list
- of points

```sql
SELECT 1;
```
~~~

Tags are lowercase, one word each (use a dash for two words, like `looker-studio`). Each tag becomes a filter button on the Notes page.

---

## New project

Folder: `_projects/`
File name: `short-name.md`, for example `_projects/sales-forecast.md`

```markdown
---
title: Sales Forecast Dashboard
date: 2026-11-10
summary: One or two sentences: the business question and what you found.
metric_name: forecast_error
metric: 4.8%
trend: up
tags: [tableau, sql]
repo: https://github.com/juliocezarcarneiro/sales-forecast
live: https://link-to-dashboard
live_label: dashboard
---
```

- `trend` colours the metric: `up` is green, `down` is red, `wip` is amber (use it with `metric: in progress`).
- Add `featured: true` to show the project on the home page under Featured projects.
- `metric_name`, `metric`, `trend`, `live`, `live_label` and `featured` are optional. Delete the lines you don't need.

---

## New free book or resource

Folder: `_resources/`
File name: `short-name.md`, for example `_resources/storytelling-guide.md`

```markdown
---
title: Book title
author: Author Name
date: 2026-11-12
type: book
link: https://where-to-read-it-free
summary: One sentence on why it's worth reading.
tags: [sql, beginner]
---
```

`type` can be `book`, `course`, `tool` or anything else. Only add resources that are free and legal to read online.

---

## Other pages

- **About:** edit `about.html`
- **Home page intro:** edit `index.html` (top part only)
- **Menu, name and links:** edit `_config.yml` (`links:` section) and `_layouts/default.html`
- **Colours and fonts:** edit `assets/style.css`
- **Resume:** replace `resume-julio-carneiro.pdf` with a new file of the same name
