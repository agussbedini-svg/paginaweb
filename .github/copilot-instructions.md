## Purpose

This file gives concise, actionable guidance to AI coding agents (Copilot-style) working on this repository so they can be productive immediately.

## Big picture (what this repo is)

- A small static website (pure HTML) for "Elevate Importados". Main entry: `index.html`.
- Site pages live in `pages/` (e.g. `pages/productos.html`, `pages/contacto.html`).
- A `style/` folder exists (empty today) and is the intended place for CSS. The `assets/` folder is referenced in code but currently has no files.

## Major patterns & structure

- Navigation header is duplicated in `index.html` and every file in `pages/`. There is no templating engine; edits to header/navigation must be applied to every HTML file manually.
- Images/resources are referenced with relative paths (e.g. `./assets/LOGO LETRA-42.png`) from pages. Note: the actual logo file currently sits at the repository root (`LOGO LETRA-42.png`) not inside `assets/` — be careful when moving/renaming assets and update all references.
- No JS frameworks, build tools, or package manifests detected. Changes are applied directly to the HTML/CSS files.

## Files to check when making UI changes

- `index.html` — homepage and global nav example.
- `pages/*.html` — content pages that replicate the header/nav. Update them together when changing navigation or global pieces.
- `style/` — intended location for CSS files; prefer adding CSS here and linking from HTML.
- `LOGO LETRA-42.png` (root) — logo image referenced by pages. If you reorganize assets, update paths across files.

## Developer workflows (discovered / recommended)

- There is no build step. To preview locally, serve the directory as static files. A minimal option: run a local static server from the repo root (e.g. `python -m http.server 8000`) and open `http://localhost:8000` in a browser.
- When changing global layout (header/nav), open each `pages/*.html` and `index.html` to update duplicated markup.

## Project-specific conventions and gotchas

- Keep relative links as `./pages/...` and `./index.html` — pages use relative linking, so preserve `.` prefix to maintain link correctness when editing files in place.
- Filenames are lowercase for pages (e.g. `galeria.html`, `productos.html`); keep that convention for new pages.
- Avoid introducing templating or build tooling without agreement — repo is currently hand-edited static HTML.
- Watch for filenames with spaces (e.g. `LOGO LETRA-42.png`). Spaces in filenames are supported but error-prone; prefer replacing spaces with `-` and updating all page references if you rename.

## Examples from this repo (do exactly these)

- Navigation update: if you add a new page `pages/blog.html`, add a link `<a href="./pages/blog.html">Blog</a>` to the `<nav>` block in `index.html` and every file under `pages/`.
- Asset relocation: if you move `LOGO LETRA-42.png` into `assets/`, update every page reference from `./assets/LOGO LETRA-42.png` (or if pages currently point to `./assets/...` but the file is at root, update either the file location or references consistently).

## What an AI agent should *not* do automatically

- Do not change site-wide markup (header/nav) in only one file — do it across `index.html` and all files in `pages/` to avoid broken UX.
- Do not introduce a build tool or new deps without an explicit note in the PR; keep changes minimal and easy to review.

## PR checklist for small edits

1. Update `index.html` and every file in `pages/` when touching the navigation or header.
2. If moving/renaming assets, run a quick search for the old filename and update all references.
3. Prefer adding CSS files into `style/` and link them from HTML (e.g. `<link rel="stylesheet" href="./style/site.css">`).
4. Keep filenames and links relative and lowercase for pages.

## Questions for the maintainer (include in PR description if uncertain)

- Would you like assets moved under `assets/` and filenames normalized (no spaces)?
- Do you plan to add a build step/templating system later, or should changes remain static-HTML-first?

If anything above is unclear or you want this file to include more precise local commands (deploy steps, CI, or preferred code style), tell me and I'll update it.
