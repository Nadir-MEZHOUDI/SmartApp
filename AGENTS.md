# AGENTS.md — SmartApp brand repository

Public brand repository for the SmartApp studio. Markdown and SVG/PNG assets only: no code, package manifest, build, test, lint, or CI. "Verification" means previewing the Markdown and opening exported PNGs.

`CLAUDE.md` mirrors this guidance for Claude Code; keep the two consistent when conventions change.

## Files

- `README.md` — GitHub landing page: English, then short French and Arabic sections. The Arabic section must stay wrapped in `<div dir="rtl" align="right">`.
- `APPS.md` — catalog grouped by field. Status legend: 🟢 Live · 📦 Download available · 🔒 Private · 🧪 In development · 🗄️ Archived. It carries an "All public links were checked on <date>" line.
- `BRAND.md` — name rules, taglines, logo usage, palette, typography, voice, social kit.
- `assets/` — hand-written SVG sources in `logo/` and `social/`, plus `banner.svg`. Only `facebook-cover.png` and `profile-picture.png` are committed exports.

## Sources of truth

On this machine, the sibling site project `D:\Projects\Best 2026\SmartApp.Site` is canonical for app data and brand tokens:

- `assets/js/data.js` — apps, download links, categories, statuses
- `assets/css/site.css` — colors and fonts
- `assets/js/i18n.js` — EN/FR/AR copy

When an app is added, renamed, or removed, update `APPS.md` and the site's `data.js`; update the README "Flagship products" table only for flagships. Re-check links before changing the "checked on" date, and never invent a URL.

## Invariants

- **SmartCHIFA** is the product name; `CHIFA.Pro` is its codebase name.
- The Facebook page is **SmartApp DZ**. The GitHub org `SmartAppDZ` does not exist — link to `Nadir-MEZHOUDI`.
- Write **SmartApp** (one word, two capitals), never "Smart App", "Smartapp", or "SMARTAPP". Use the **Smart** prefix only for SmartApp's own product line; client/publishing projects keep their names.
- Follow `BRAND.md` voice: concrete, honest status, no invented clients or numbers. Arabic is written natively (RTL), not as a literal translation.

## Editing assets

SVGs are the sources; never edit the PNGs directly.

After changing `facebook-cover.svg` (1640×624) or `profile-picture.svg` (1080×1080), re-export the PNG with headless Edge from the repo root, setting `--window-size` to the SVG's viewBox size:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --hide-scrollbars --virtual-time-budget=6000 --window-size=1640,624 --screenshot="$PWD\assets\social\facebook-cover.png" "file:///$($PWD -replace '\\','/')/assets/social/facebook-cover.svg"
```

`--virtual-time-budget=6000` gives `facebook-cover.svg`'s `@import`ed Google Fonts (Sora, Manrope, IBM Plex Mono, Tajawal) time to load. Open the resulting PNG and confirm the fonts rendered and nothing is clipped. For `profile-picture`, use its own filename and `--window-size=1080,1080`. The other text-bearing SVGs (`wordmark*.svg`, `og-image.svg`) have no `@import`, so their Sora/Manrope text depends on fonts installed on the machine.
