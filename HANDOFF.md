# Handoff: gloriashin.me

For a local agent with a terminal, git credentials and a browser. Everything
below runs in `~/portfolio`.

## Where things stand

The static redesign is **live**. `main` carries it (PR #1 merged in November,
PR #2 with the December résumé update merged after). Vercel deploys `main` to
gloriashin.me automatically.

**Pull before you branch.** This clone sat three weeks behind `origin/main` and
that stale ref caused a wrong diagnosis once already.

```bash
git checkout main && git pull
```

## What this repo is

Static site. No build step, no dependencies, no framework.

```
index.html      the entire page — markup, styles, scripts
img/            photos and videos
img/gfx/        teapot mesh, texture/normal/displacement maps, cube map faces
vercel.json     static config, long cache on /img
```

The v0 Next.js app (`app/`, `components/`, `package.json`, configs) was removed
in `3cd0109` and is in git history. **Do not restore it or add a build step.**

## Normal change flow

```bash
git checkout main && git pull
git checkout -b <topic>
# edit index.html
git add -A && git commit -m "..."
git push -u origin <topic>
```

Open the PR, check the Vercel preview, merge. The merge is the moment the live
site changes.

## Verifying a deploy

- Hero shader animates (pastel wash: pink, yellow, lilac). It falls back to a
  CSS gradient where WebGL is unavailable — that fallback is intentional.
- Projects → Computer graphics: the teapot viewer loads, drags to rotate, and
  all four shading modes plus Wireframe work. It needs `fetch()` over HTTP and
  will not work from `file://` — test with `python3 -m http.server`.
- Both videos on "Genie from the Lamp" play, as does the character animation
  under 3D modeling.
- Photo lightbox opens on click, closes on Escape.
- Works at ~400px wide with no horizontal scroll.

If a build ever fails looking for `next build` or a missing `package.json`, the
Vercel project's framework preset is stale: dashboard → the portfolio project →
Settings → **Builds and Deployment** → Framework Preset **Other**, clear the
build command and output directory, redeploy. Do not add a `package.json` to
satisfy it.

## Open follow-ups

- **`spec-extract` repo visibility.** The Source link on the lead project card
  points at <https://github.com/bestcreator01/spec-extract>. If that repo is
  private the link 404s for every visitor, and it is the first project anyone
  sees.
- **Phone number** is deliberately absent (scraping). The résumé has it. Add it
  to the contact section only if asked.
- **Commit authorship** on this repo is `g.shin@xsolla.com`. The owner has said
  they don't mind. Don't rewrite history over it.

## Conventions

- **Palette.** Five ship in the CSS; Pastel is the default. Switch by setting
  `data-palette` on `<html>`: `riso`, `sage`, `butter`, `plum`, `violet`. The
  page tokens and the hero shader both follow it. Change tokens in `:root`,
  never hand-edit hex values in component rules.
- **Images.** ~1200px long edge, JPEG quality ~80; existing ones are 30–170 KB.
  Put them in `img/`, reference as `img/name.jpg`. `vercel.json` caches `/img`
  for a year, so give an edited image a **new filename** rather than reusing
  one.
- **Adding a project.** Copy an existing `<article class="panel work">` block
  and swap image, title and text; the grid reflows on its own. The `.metrics`
  row is for projects with real numbers behind them.
- **External dependencies.** Google Fonts (Anybody, Manrope, JetBrains Mono)
  and three.js r128 from cdnjs, which loads only when the teapot viewer scrolls
  into view. Keep it lazy; don't bundle it.
- **`img/gfx/teapot.txt`** is base64 of a binary vertex buffer, not editable
  text. It came from `teapot.obj` in the owner's Computer Graphics Project 4.
  The mesh is Z-up and is rotated −90° about X at load. Don't "fix" that.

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

## Content rules

**The résumé is one page and gets trimmed for space. The site is not.** When
syncing from a new résumé, add and update — never delete existing detail just
because the résumé dropped it.

**Mark unshipped work as unshipped.** The Xsolla Access bullets distinguish
what is live from what is in review ("Building…", "now with database review").
Keep that distinction accurate as things land; it is what makes the rest of the
page credible in an interview.
