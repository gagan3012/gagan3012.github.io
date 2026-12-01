# Updating this site

This site is built with [Hugo](https://gohugo.io) and deploys automatically
to GitHub Pages whenever you push to `main`. Most changes can be made
directly in the GitHub web editor — no local setup needed.

## Add a new paper

Edit [`data/papers.yaml`](data/papers.yaml) and add a new entry:

```yaml
- title: "Paper Title Here"
  authors: ["Gagan Bhatia", "Coauthor Name"]
  year: 2026
  month: 9 # publication month (1–12), when known
  venue: "arXiv" # or the conference/journal, e.g. "EMNLP 2025"
  link: "https://arxiv.org/abs/xxxx.xxxxx"
  summary: "One short sentence describing the main contribution or finding."
```

Papers are sorted automatically by year and month, newest first. Use the
publication month from the citation, or the submission month for an arXiv
preprint. Papers without a known month appear last within their year.
The `venue` label is shown as
a small tag next to each paper — write `arXiv` (or `TechRxiv`) for preprints,
which renders as a plain outlined tag, and a real venue name for anything
peer-reviewed, which renders in the accent colour.

Each paper's `summary` appears below its title. Keep it to one short sentence
based on the abstract. Add summaries manually for papers imported by the
weekly sync; existing summaries are preserved.

This repo also has a scheduled workflow (`.github/workflows/papers-sync.yml`)
that checks Semantic Scholar weekly and appends any new paper it finds — it
never edits or removes entries you've already added, so feel free to hand-edit
`venue` or `link` afterward. Auto-added venue labels come straight from
Semantic Scholar and are often long, so it's worth shortening them by hand.

## Update your bio

Edit the body of [`content/_index.md`](content/_index.md).

## Update your CV

Save changes in Overleaf or push them to the Overleaf Git remote. The
**Sync CV from Overleaf** workflow checks the project daily at 06:00 UTC.
When the Overleaf Git revision changes, it compiles `resume.tex` with XeLaTeX,
updates `static/files/cv.pdf` and `.github/cv-source-revision`, and deploys the
site. Run the workflow manually in the Actions tab to check immediately.

The website repository needs two GitHub Actions secrets. Set
`OVERLEAF_PROJECT_ID` to the ID in the project's Git URL and
`OVERLEAF_GIT_TOKEN` to a dedicated Git token generated in Overleaf Account
Settings. Replace that secret when the token expires.

## Change your photo

Replace `static/images/photo.jpg` with a new image (keep the same filename,
roughly square, at least 400x400px).

## Add a teaching entry

Create `data/teaching.yaml` (if it doesn't exist yet) with entries like:

```yaml
- course: "Course Name"
  role: "Teaching Assistant"
  institution: "University of Technology Nuremberg"
  term: "Winter 2026"
```

## Add an award or fellowship

Create `data/awards.yaml`:

```yaml
- name: "Award Name"
  year: 2026
```

## Add a software project

Create `data/projects.yaml`:

```yaml
- name: "ProjectName"
  description: "One-sentence description of what it does."
  url: "https://github.com/gagan3012/project"
```

## Add a blog post

Create `content/blog/your-post-slug/index.md`:

```yaml
---
title: "Post Title"
date: 2026-09-04
description: "One-sentence summary."
---
Post content in Markdown.
```

## A preprint got accepted

Change its `venue` in `data/papers.yaml` from `"arXiv"` to the venue name
(e.g. `"EMNLP 2026"`). The tag then renders in the accent colour instead of
the dimmed preprint style. Keep the arXiv `link` until the paper appears on
the ACL Anthology.

Once it *is* on the Anthology: update `link` to the anthology URL, **delete
the paper's `bibtex:` block**, and run `python scripts/fetch_bibtex.py` (or
wait for the weekly sync). The script only fills in missing entries, so
deleting the block is what lets it pull the official citation with pages,
DOI, and editors.

All changes auto-deploy within about two minutes of pushing to `main`.
