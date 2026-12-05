# HANDOVER — SARAB site (minasarab/Yeb)

Read this before changing anything. It is the state of the site and the rules that go with it.

## What this repo is

- **The site is one file: `/index.html` at the repo root.** Self-contained: all CSS, SVG and JS inline, no build step, no dependencies. Assets beside it: `song.m4a` (the one song), `og.jpg`, `hero.mp4`, `Staticfile`.
- **Live:** https://yeb-production.up.railway.app — Railway deploys `main` automatically, roughly 30–45 s after a push. No CDN, no service worker, and Railway sends no `Cache-Control`, so a phone can hold the old page until a hard reload or a new query string.
- Railway project `d4641f76-fe13-4c3f-a19a-5124699bd861`, service `Yeb` `834e9d42-a4ef-47d0-94fc-bf0816368d8b`.
- **Do not touch** the `node-hosting-test` service, the sticker bot project, or anything named sarab/3adm on Mina's Telegram.
- Older working copies are committed and publicly reachable but are **not** the site: `clean.html`, `new/`, `final/`, `final2/`, `redesign/`. `redesign/index.html` is the file the last few rounds were edited in and then copied to the root; keep using that flow or edit the root directly, but only the root `index.html` is served as the site.

## Hard constraints

- Never change the copy, links, labels, or the green status dots.
- Keep both languages (EN + AR, `[dir="rtl"]` rules) and both themes (`html[data-theme="light"]` / `dark`, default follows the toggle, stored in localStorage).
- No real name on branding. No phone number, no WhatsApp/contact link anywhere: no `wa.me`, no `tel:`, no substitute contact. ("WhatsApp bots" as a skill label is fine.)
- Clean at 390 px: `documentElement.scrollWidth` must equal `clientWidth`. Fast on a phone on mobile data: no new libraries, no extra network requests, no long tasks.
- Every change easy to revert: one commit per change set, one push.
- Tell main before anything that changes how the site **behaves** for a visitor rather than how it looks.

## Verify before every push

Run the page locally in headless Chrome at 1440 and 390, in EN and AR, in light and dark (6–8 combinations). For each: no console errors, no horizontal overflow. Then screenshot the changed area and **look at the pixels** — do not trust computed styles alone (a stroke that computes correctly can still be painted over the text).

Two checks worth repeating after motion changes:
- **Reduced motion:** with `prefers-reduced-motion: reduce` emulated, every new animation must compute to `none` and the drawing marks must show their final state (`clip-path: none`).
- **Mobile cost:** 4× CPU throttling, scroll the page, no long tasks over ~50 ms.

A working harness: `puppeteer-core` driving `/usr/bin/google-chrome`, `deviceScaleFactor: 2`, and for the live page remove `#loader` and add `body.entered` to get past the intro. The intro (`#loader`) is a separate first screen; it must be removed before screenshotting the hero, or every shot will be of the intro.

## How to push

Pushing needs a GitHub token, minted per push and deleted right after:

1. In the cloud browser (config-h, signed in), open `https://github.com/settings/tokens/new`.
2. If GitHub demands "Confirm access", "Verify via email" sends a 6-digit code to Mina's Gmail — **only Mina can supply it**; ask main for it.
3. Note it, tick `repo`, Generate, read the page as text, copy the `ghp_...` string.
4. `git push https://x-access-token:$TOK@github.com/minasarab/Yeb.git HEAD:main`, then delete the token at `/settings/tokens` → `Delete` → `I understand, delete this token`, and remove the token from disk.
5. Verify the live build: `curl -s -o /tmp/live.html -w '%{http_code} %{size_download}'` in a retry loop until the byte size and `last-modified` change, then grep the live HTML for a marker string from the new CSS.

Never upload `index.html` through the GitHub web UI: it renames instead of replacing, and delete-then-upload caused a 13-minute outage. Always push.

## The visual system, as it stands

**Palette** (sampled from the page's own artwork, light / dark):

| role | light | dark |
|---|---|---|
| gold (stroke A) | `#B4761F` | `#E0AD4E` |
| orange | `#D2451A` | `#FF7A45` |
| red | `#BF2F32` | `#F0524F` |
| green | `#177A28` | `#4FBF63` |
| blue (stroke B) | `#2C43C0` | `#7C93FF` |

Page dark background is `#0F0E0D`; light is paper `#F4EFE4`.

**Two-colour filament.** `--drift-a` / `--drift-b` are the gold and blue pair above. `--line2` is a three-stop gradient with `background-size: 200% 100%` animated by `@keyframes lineDrift` (26 s ease-in-out) so the colour drifts slowly instead of sitting still. Used on `.line2`, `.hero__set::before`, `.sec__head::after`, `#prog`, `.band-edge`. Numbers use `toneA`/`toneB` (34 s) and `.sec__idx` uses `strokeA`.

**Brush tiles.** Three inline data-URI SVG masks in `:root`, all used with `mask-size: 100% 100%` and `no-repeat` (stretched to the box, never tiled):
- `--brush` — 520×6, one thin tapered stroke (rules, dividers).
- `--brush2` — 520×9, tapered plus a second thin stroke.
- `--brush3` — 520×14, one bold tapered stroke (~40 % of tile height). Use this whenever the mark needs to read as a real brush stroke rather than a hairline.

**Drawn marks** (the "same hand" language):
- `.hero h1::after` — the brush underline under the hero headline. Sits **below** the h1 text: the h1 carries `padding-bottom`, and the stroke is anchored at `bottom: calc(-1*clamp(8px,1.8vw,13px))`. Keep it below the glyph box; a stroke anchored inside the box paints across the last line's letters.
- `.sec__idx::after` — a short drawn rule under each section number, `inset-inline-start: 21px` so it clears the three-stroke mark that `.sec__idx::before` already draws.
- Both animate with `@keyframes brushIn` (`clip-path: inset(0 100% 0 0)` → `inset(0 0 0 0)`), `brushInR` mirrors it for `[dir="rtl"]`. The section rules are triggered by a second IntersectionObserver (`io2`, threshold 0.35) adding `.drawn` to `.sec__head`, with a no-IO fallback that marks them all.
- Every drawn mark must be disabled in the `prefers-reduced-motion: reduce` block (`animation: none !important; clip-path: none`).

**Ink band** (the closing contact band, `?band=3` is now the default and variants 1 and 2 are gone from the code path). It must read as ink in both themes, never navy:
- light: `--band-bg: #0A0E14` → `--band-bg-2: #05070B`, with a radial gold wash at ~0.16.
- dark: `--band-bg: #1A1E26` → `--band-bg-2: #0E1218`, wash at ~0.22, deliberately lifted above the `#0F0E0D` page so the band is visibly a separate surface.
- `.band-edge` is the torn brush edge at `top: -15px`, `height: 16px`, with the dark variant fill `#1A1E26` and a gold stroke; `.band-edge::after` carries the gold+blue `--line2` brush stroke.

## Recent commits and their revert lines

| commit | what it did |
|---|---|
| `0a1f4d4` | brush underline under the hero headline; drawn rule under each section number |
| `36ba571` | ink closing band with painted edge becomes the default; variants 1 and 2 removed |
| `4bb4fb5` | colour in slow motion on section numbers, index numbers and marks; more air in the closing band |
| `b683a42` | two-colour drawn lines (gold+blue, slow drift) across rules, filament and band seam; three band variants behind `?band=1\|2\|3` |
| `e22e642` | (was live before this round) |

Revert one change: `git revert --no-edit <sha>` and push. Revert a run of them: `git revert --no-edit <oldest>..<newest>`. To roll the live site back without a commit, point the Railway service at an earlier commit.

## Open questions, no rush

- The signature currently reads مصر. Mina was asked whether he wants القاهرة; no answer yet.
- The site 404s on `/favicon.ico`. Pre-existing, untouched; a real icon is his call.
