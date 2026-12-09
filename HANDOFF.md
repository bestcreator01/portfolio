# Handoff: finish deploying the portfolio redesign

For a local agent with a terminal, git credentials and a browser. Everything
below runs in `~/portfolio` on this machine.

## Where things stand

- `main` is at `3f3717a` — still the **old v0 Next.js app**. gloriashin.me
  currently serves that.
- `redesign-2026` is at `3cd0109` — the static redesign. It is pushed to
  `origin/redesign-2026`. A PR may already be open; it has **not** been merged.
- `index.html` has **uncommitted changes** on `redesign-2026`: the December
  2026 résumé update (spec-extract project, AI/LLM skills, revised Xsolla
  metrics).

So: one commit to make, one push, one merge.

## What this repo is now

Static site, no build step, no dependencies.

```
index.html      the entire page — markup, styles, scripts
img/            photos and videos
img/gfx/        teapot mesh, texture/normal/displacement maps, cube map faces
vercel.json     static config, long cache on /img
```

The Next.js app (`app/`, `components/`, `package.json`, configs) was removed in
`3cd0109`. It is in git history. **Do not restore it or add a build step.**

## Tasks

### 1. Commit and push the résumé update

```bash
cd ~/portfolio
git add index.html
git commit -m "Update content from December 2026 resume

Adds spec-extract as the lead project with its eval metrics, reframes the
AI skills around LLM evaluation, and updates the Xsolla readiness numbers."
git push
```

### 2. Merge to main

Via the PR on GitHub (preferred — gives a reviewable diff and a Vercel preview):
<https://github.com/bestcreator01/portfolio/compare/main...redesign-2026>

Or locally:

```bash
git checkout main && git merge redesign-2026 && git push origin main
```

The merge is the moment gloriashin.me changes. Everything before it is
reversible.

### 3. Check the Vercel framework preset

The project was created as a Next.js project. `vercel.json` sets
`"framework": null`, but if the build fails looking for `next build` or a
missing `package.json`, go to the Vercel dashboard → the portfolio project →
Settings → **Builds and Deployment** → set Framework Preset to **Other**, clear
the build command and output directory, and redeploy.

Do not add a `package.json` to satisfy a stale preset — fix the preset.

### 4. Verify the deploy

Open gloriashin.me and confirm:

- Hero shader animates (pastel wash, pink/yellow/lilac). Falls back to a CSS
  gradient if WebGL is unavailable — that fallback is intentional.
- The teapot viewer under Projects → Computer graphics loads, drags to rotate,
  and all four shading modes plus Wireframe work. It needs `fetch()` over HTTP,
  so it will not work from `file://` — use `python3 -m http.server` to test
  locally.
- Both videos on the "Genie from the Lamp" card play, and the character
  animation under 3D modeling plays.
- Photo lightbox opens on click and closes on Escape.
- Page works at ~400px wide with no horizontal scroll.

## Known follow-ups

- **`spec-extract` repo visibility.** The Source link on the lead project card
  points at <https://github.com/bestcreator01/spec-extract>. If that repo is
  private, the link 404s for every visitor. Make it public or remove the link.
- **Phone number** is deliberately not on the page (scraping). The résumé has
  it. Add it to the contact section only if asked.
- **Commit authorship.** `3cd0109` was authored as `g.shin@xsolla.com`. The
  owner has said they don't mind. Don't rewrite history over it.

## Conventions

- **Palette.** Five ship in the CSS; Pastel is the default. Switch by setting
  `data-palette` on `<html>`: `riso`, `sage`, `butter`, `plum`, `violet`. The
  page tokens and the hero shader both follow it. Don't hand-edit hex values —
  change the tokens in `:root`.
- **Images.** Resize to ~1200px on the long edge, JPEG quality ~80. Existing
  ones are 30–170 KB. Put them in `img/`, reference as `img/name.jpg`.
  `vercel.json` caches `/img` for a year, so give an edited image a new
  filename rather than reusing one.
- **Adding a project.** Copy an existing `<article class="panel work">` block
  and swap the image, title and text. The grid reflows on its own. The
  `.metrics` row pattern is for projects with real numbers.
- **External dependencies.** Google Fonts (Anybody, Manrope, JetBrains Mono)
  and three.js r128 from cdnjs, which loads only when the teapot viewer
  scrolls into view. Keep it that way; don't bundle three.js into the page.
- **`img/gfx/teapot.txt`** is base64 of a binary vertex buffer, not editable
  text. It came from `teapot.obj` in the owner's Computer Graphics Project 4.
  The mesh is Z-up and is rotated −90° about X at load; don't "fix" that.

## Section map for `index.html`

| Section           | Find                     |
|-------------------|--------------------------|
| Hero              | `class="hero__blurb"`    |
| Player card       | `class="card-id"`        |
| Skills            | `id="loadout"`           |
| Jobs              | `id="experience"`        |
| Projects + viewer | `id="projects"`          |
| Art and making    | `id="studio"`            |
| About + timeline  | `id="about"`             |
| Contact           | `id="contact"`           |

## Content rule

The résumé is one page and gets trimmed for space. **The site is not.** When
syncing from a new résumé, add and update, but do not delete existing detail
just because the résumé dropped it.
