# .github

Org-level assets for [**3sln**](https://github.com/3sln) — Stubbs Software Solutions LLC.

| Path | What it is |
|---|---|
| `profile/` | The README on our [GitHub page](https://github.com/3sln). |
| `FUNDING.yml` | The Sponsor button of every repository without a funding file of its own. |
| `docs/` | The former 3sln.com, on GitHub Pages. Only the redirect from www.3sln.com still depends on it. |
| `logo/` | Logo assets. |

## Logo

| File | Use |
|---|---|
| `logo/3sln-lockup.svg` | The lockup. Letters are `currentColor`, so it takes the colour of whatever it sits in. Use this on the web. |
| `logo/3sln-lockup-ondark.svg` | Letters baked off-white, for dark backgrounds. GitHub renders README images in an `<img>`, where `currentColor` cannot resolve — so markdown needs a baked variant. |
| `logo/3sln-lockup-onlight.svg` | The same, baked deep slate for light backgrounds. |
| `logo/3sln-mark.svg` | The mark alone on a rounded plate. Avatars, app icons. |
| `logo/3sln-avatar.png` | 512×512 raster of the mark — GitHub's org avatar upload wants a bitmap. |

The `3` is drawn as a single stroked centreline with uniform weight, so it stays even at
any size. The wordmark is [Inter](https://rsms.me/inter/) Semibold, converted to outlines
so the file needs no font to render. Inter is licensed under the SIL Open Font License.

**Palette** — deep slate `#0F172A`, off-white `#F8FAFC`, and a sky→violet ramp
(`#38BDF8` → `#3B82F6` → `#8B5CF6`) carried across the products.

## Running the page locally

```sh
bun install     # or npm install
bun run dev     # or npm run dev
```

`@web/dev-server` serves `docs/` at <http://localhost:8000> with live reload, and opens a
browser. There is no build step and no bundler: what is served is exactly what ships.

## Publishing

`docs/` is a single self-contained page — no external requests, nothing to compile. GitHub
Pages serves the folder.

`docs/CNAME` claims **3sln.com**, which makes Pages redirect www.3sln.com there. The site
itself is a Cloudflare Worker, built from the `3sln.com` repository. Don't point the DNS
records of `3sln.com` at GitHub: that would take the site down.
