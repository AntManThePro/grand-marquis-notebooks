# Publish audit — Grand Marquis Notebooks

Assembled 2026-12-01 (Dec 2, ~02:10 UTC) for the proposed repo `AntManThePro/grand-marquis-notebooks`,
one site, both notebooks. Local folder only — nothing pushed to GitHub, no Netlify site created.
The main agent does the push / Netlify link next, via the browser.

## Repo check

- `https://github.com/AntManThePro/grand-marquis-notebooks` fetched via browser returned
  "not found" (upstream fetch failure, no source HTTP status) — consistent with the repo name
  being free, NOT a confirmed existence check. The follow-up fetch was not repeated per the
  runtime instruction. The main agent must confirm the name is free (or reuse it knowingly)
  before creating the repo. If the repo already exists with different content, do not overwrite it.

## Sources (already exported, independently verified — PASS on re-check)

- `workspace/your_files/torque-notebook/torque-notebook.html` (58,346 bytes) — Torque Notebook v2.
  Head bolts 30 lb-ft / 40 Nm +90 +90, intake 2 Nm → 25 Nm, upper plenum 2 Nm → 10 Nm,
  rods flagged UNVERIFIED for 2005.
- `workspace/your_files/tune-up-notebook/tune-up-notebook.html` (37,032 bytes) — Tune-Up Notebook v2.
  Coolant 18.6 qt, 7mm coil bolts, plugs 13 lb-ft, SP-493 .054, NOT SP479.

## Files in this folder

| File | Bytes | Notes |
| --- | --- | --- |
| `index.html` | 9,144 | New hub page, same spiral-bound notebook style |
| `torque-notebook.html` | 58,626 | Copy of source export, head icon links only |
| `tune-up-notebook.html` | 37,314 | Copy of source export, head icon links only |
| `README.md` | 4,718 | Site, notebooks, verified specs, rod flag, Easter egg |
| `manifest.json` | 476 | Name "Grand Marquis Notebooks", points at the PNGs |
| `netlify.toml` | 39 | Publish ".", no build command |
| `favicon.ico` | 5,624 | 48/32/16 multi-size ICO |
| `favicon-192.png` | 27,157 | 192×192 PNG |
| `favicon-512.png` | 122,324 | 512×512 PNG |
| `apple-touch-icon.png` | 24,871 | 180×180 PNG |
| `icon-src/media-generation-grand-marquis-notebook-mark-0-….webp` | 150,992 | Source mark (1600×1600): dark notebook, neon-green spiral, "GM", torque wrench crossed with a spark plug |
| `AUDIT.md` | — | This file |

## Icons

Generated with the media image tool (one mark), then resized locally with PIL.
All four deliverable files exist, open as valid PNG/ICO at the right sizes, and are linked
from `index.html` and both notebook pages (`favicon.ico` + both PNGs + `apple-touch-icon.png`
+ `manifest.json`). No SVG-only favicon anywhere.

## Spec content — NOT changed

- `diff` of each copied notebook against its source export shows exactly one changed line:
  the placeholder `<link rel="icon" href="data:,">` replaced by the five icon/manifest
  `<link>` tags. No spec, torque number, or body content was touched.
- Forbidden-value greps on the copies: `22 lb-ft` in torque = 0; `~14 qt` in tune-up = 0;
  `8mm` in tune-up = 0. Correct values present: `30 lb-ft` in torque, `18.6 qt` in tune-up.

## Local verification (headless Chromium, 390px viewport)

- Hub (`index.html`): `documentElement.scrollWidth = 375 = clientWidth`, `body.scrollWidth = 375` —
  no horizontal overflow at phone width. Parses cleanly (79 tags, html/head/body/script present).
- `torque-notebook.html`: scrollWidth 375 = clientWidth 375, no overflow.
- `tune-up-notebook.html`: scrollWidth 375 = clientWidth 375, no overflow.
- All local `href`/`src` references in all three pages resolve to files in this folder
  (icons, manifest, both notebook pages). External references are Google Fonts only,
  same as the source notebooks.
- Hub content checks: both notebook links present, plug warning (13 lb-ft ONLY, never 22–25),
  Easter egg toast script present (3 clicks on the spiral binding → "Ant's 9th spark plug is
  still in the glovebox. Don't look for it."), egg explained in fine small print in the footer.

## Known open items (carried over, not introduced here)

- Torque Notebook rod bolts remain flagged ⚠ UNVERIFIED for 2005 — factory sources disagree.
  Do not torque rod bolts off that page until the 2005 factory manual is checked.
- Tune-up notebook coil-bolt span defaults to "6 Nm (53 lb-in)" until the lb-ft pill is clicked,
  then shows "4.4 lb-ft" — value correct either way; cosmetic nit from the re-check.
- Live URL in README (`https://grand-marquis-notebooks.netlify.app/`) is a placeholder —
  update it if Netlify picks a different site name.
- Repo-name check above was a failed fetch, not a confirmed 404 — re-confirm in the browser
  before creating the repo.
