# Ryutaro Okuma — Quarto website starter

This is a minimal Quarto website prepared for migration from Google Sites.

## First setup (PC)

1. Install Git and Quarto. VS Code is recommended but not required.
2. Create a **public** GitHub repository. For a personal site, naming it `YOUR_GITHUB_USERNAME.github.io` gives the cleanest URL.
3. Put all files in this folder into that repository and commit them to the `main` branch.
4. In a terminal in this folder, preview locally with:

   `quarto preview`

5. Before relying on the included GitHub Action, do the first GitHub Pages publish once from the PC:

   `quarto publish gh-pages`

   This creates Quarto's publish record and the `gh-pages` branch.

6. Commit any newly created `_publish.yml` file and push it to `main`.
7. On GitHub, go to **Settings → Actions → General → Workflow permissions** and enable **Read and write permissions**.
8. Check **Settings → Pages**. The published source should be the `gh-pages` branch.

After that, pushing a change to `main` automatically rebuilds and publishes the site.

## Routine: short News update

The simplest and most robust option is to edit `news.qmd` and put the newest item at the top.

Copy this:

```markdown
## 2026-09-17 — Conference

Presented our recent work on GdGaI at the JPS meeting.
```

Then commit the change. On a phone, this can be done from GitHub's web editor; GitHub Actions handles the Quarto build.

`news-latest.qmd` controls the short Latest News list on the Home page. Update it when you want an item to appear on Home. This starter intentionally avoids a custom YAML parser so that GitHub Actions needs only Quarto and has fewer moving parts.

## Routine: diary / Notes

For a text-only note, copy `notes/example.qmd`, rename it, remove `draft: true`, and write the note.

For a note with images, recommended structure:

```
notes/
  2026-09-20/
    index.qmd
    crystal.jpg
    xrd.png
```

Inside `index.qmd`:

```markdown
---
title: "Crystal growth this week"
date: 2026-09-20
categories: [Crystal growth]
---

Some text.

![Single crystals](crystal.jpg)
```

The Notes index is generated automatically.

## Google Sites migration checklist

- Copy the short biography and research description into `index.qmd` / `research.qmd`.
- Copy publication information into `publications.qmd`.
- Copy only useful recent Updates into `news.qmd`; there is no need to reproduce every old update.
- Use original image files where possible instead of downloading compressed copies from Google Sites.
- Keep the old Google Site online until the new site is stable.

## Files you will edit most often

- `news.qmd` — short research news
- `news-latest.qmd` — selected recent items shown on Home
- `notes/` — longer diary/research notes
- `publications.qmd` — publications

Files such as `_quarto.yml`, `styles.css`, and `.github/workflows/publish.yml` normally do not need routine editing.
