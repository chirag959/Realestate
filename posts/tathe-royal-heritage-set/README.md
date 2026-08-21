# TATHE Agarbatti — "Royal Heritage" Ad Set

A matching set of single-fragrance social posts (1080×1080) for the TATHE / Pandharpur
Agarbatti range, in one royal-blue + gold campaign system so they run as a series.

## Fragrances in this set (9)
| # | Post | Fragrance |
|---|------|-----------|
| 1 | `tathe-rukhmini-prasanna-1080x1080.png` | Gugal–Chandan |
| 2 | `tathe-saraswati-1080x1080.png` | Mysore Sandal (Kewda–Chandan) |
| 3 | `tathe-shardha-1080x1080.png` | Antar–Kasturi |
| 4 | `tathe-kartiki-1080x1080.png` | Gulab–Chandan |
| 5 | `tathe-11-maharudra-1080x1080.png` | Sandal |
| 6 | `tathe-aashadhi-1080x1080.png` | Mogra–Chandan |
| 7 | `tathe-chandrabhaga-1080x1080.png` | Hina–Khus |
| 8 | `tathe-gokul-shubham-1080x1080.png` | Gulab–Chandan–Kasturi (No. 555) |
| 9 | `tathe-hariprasad-1080x1080.png` | Tulsi–Chandan |

The flagship **Deccan Queen (No. 1515)** post is in `../tathe-deccan-queen/` and uses the
same visual system with heritage-specific copy. `contact-sheet.png` shows all ten together.

## How the product images are handled
- Each box is the **real product photograph, cut out and composited untouched** — no AI
  redraw of packaging, so every logo, Marathi/Hindi line and reg. number stays exact.
- Boxes were extracted from the brand's existing creatives (the site
  `pandharpuragarbatti.com` is blocked by this environment's network policy).
- Copy and benefit claims reuse the brand's own approved lines. Benefits are kept uniform
  across the set for a cohesive series; only the name, fragrance and box change per post.

## Files
- `*-1080x1080.png` — the finished posts, ready to publish.
- `sources/*.html` — self-contained editable source per post (fonts + box embedded).
  Edit copy in the HTML and re-render at 2× with headless Chromium, downscale to 1080².
- `contact-sheet.png` — all ten posts at a glance.
