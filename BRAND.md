# SmartApp — Brand Guide

How SmartApp looks and sounds across apps, websites, installers and social pages.

## Name

| Use | Write it as |
| --- | --- |
| Studio name | **SmartApp**, one word with a capital S and a capital A |
| Social pages | **SmartApp DZ** |
| Arabic | **سمارت آب** |
| Website | **smartappdz.org** |

Never write *Smart App*, *Smartapp* or *SMARTAPP*.

Products take the **Smart** prefix when they are SmartApp's own line: **SmartCHIFA**, **SmartPharm**, **SmartApp CardReader**. Client and publishing projects keep their own names (A3lam, Modawana, StoreDz…).

## Taglines

| Language | Primary | Short |
| --- | --- | --- |
| English | We build software that businesses run on. | Software built around real work. |
| Français | Nous construisons les logiciels qui font tourner les entreprises. | Logiciels pour pharmacies et entreprises. |
| العربية | نبني البرمجيات التي تدير الأعمال. | برامج ذكية صُنعت في الجزائر. |

Descriptor: **Software Engineering Studio · Algeria** / **Studio d'Ingénierie Logicielle · Algérie** / **استوديو هندسة البرمجيات · الجزائر**

## Logo

The mark is a hexagon holding an **S**-shaped path between two nodes. The hexagon is the solid structure; the path is the flow of work between two points.

| File | Use on |
| --- | --- |
| [`assets/logo/mark.svg`](assets/logo/mark.svg) | Light backgrounds |
| [`assets/logo/mark-on-dark.svg`](assets/logo/mark-on-dark.svg) | Dark backgrounds |
| [`assets/logo/wordmark.svg`](assets/logo/wordmark.svg) | Headers on light backgrounds |
| [`assets/logo/wordmark-on-dark.svg`](assets/logo/wordmark-on-dark.svg) | Headers on dark backgrounds |
| [`assets/logo/app-icon.svg`](assets/logo/app-icon.svg) | App icons and favicons (cream tile, 512 px) |

Rules:

- Leave empty space around the mark of at least half its width.
- Smallest size: 16 px for the mark, 96 px wide for the wordmark.
- Do not stretch, rotate, outline, add shadows to, or recolor the mark outside the palette below.

## Colors

Teal is the main color, rust is the accent. On dark surfaces use the bright pair; on light surfaces use the deep pair.

| Name | Hex | Use |
| --- | --- | --- |
| Teal 400 | `#4fd8c6` | Accent on dark, links, highlights |
| Teal 500 | `#14b8a6` | Buttons on dark |
| Teal 600 | `#0d8b83` | Buttons on light |
| Teal 700 | `#065f5b` | Accent on light, the mark's end color |
| Teal 900 | `#02201f` | Deep panels |
| Rust 400 | `#f07a44` | Secondary accent on dark |
| Rust 500 | `#d9541f` | Warnings, emphasis |
| Rust 600 | `#b43d12` | Secondary accent on light, the mark's start color |
| Ink | `#070b0d` | Dark background |
| Surface | `#0f171b` | Cards on dark |
| Paper | `#f4efe4` | App-icon tile, warm light background |
| Mist | `#f7f9f8` | Light background |
| Text light | `#e8f1f2` / `#9fb2b6` / `#6d8288` | Primary / secondary / muted text on dark |
| Text dark | `#08201f` | Primary text on light |

Gradient: teal → rust at 135°. On dark: `#4fd8c6 → #f07a44`. On light: `#b43d12 → #065f5b`.

## Typography

| Role | Latin | Arabic |
| --- | --- | --- |
| Headings | **Sora** 600–700 | **Noto Kufi Arabic** 600–700 |
| Body | **Manrope** 400–600 | **Tajawal** 400–500 |
| Labels, code, eyebrows | **IBM Plex Mono** 400–500, uppercase, wide letter spacing | Tajawal |

All are free Google Fonts. Fallback: Segoe UI, then system sans-serif.

## Voice

- **Plain and concrete.** Say what the software does at the counter or in the office: "reads your CHIFA invoices", not "revolutionizes healthcare".
- **Expert, not loud.** Founded by a pharmacist with 15+ years in .NET, so speak like someone who knows the job.
- **Three languages, all equal.** Arabic is written as Arabic (right to left, proper vowels where they matter), not as a translation afterthought. French is the default for pharmacy screens and documents.
- **Honest status.** Call a product live, private or in development as it really is. No invented clients or numbers.

## Social media kit

| File | Size | Where |
| --- | --- | --- |
| [`assets/social/profile-picture.png`](assets/social/profile-picture.png) | 1080 × 1080 | Facebook, GitHub, WhatsApp Business avatar |
| [`assets/social/facebook-cover.png`](assets/social/facebook-cover.png) | 1640 × 624 | Facebook page cover |
| [`assets/social/og-image.svg`](assets/social/og-image.svg) | 1200 × 630 | Link previews for smartappdz.org |
| [`assets/banner.svg`](assets/banner.svg) | 1280 × 360 | README and documentation headers |

The SVG files are the sources. To export a PNG again after editing one:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --hide-scrollbars --virtual-time-budget=6000 --window-size=1640,624 --screenshot="$PWD\assets\social\facebook-cover.png" "file:///$($PWD -replace '\\','/')/assets/social/facebook-cover.svg"
```
