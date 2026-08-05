# Photo galleries

Every gallery is **one file in `_galleries/`** plus **one image folder in here**:

```
_galleries/tenerife-2024.markdown   →   /photography/tenerife-2024/
resources/gallery/tenerife-2024/    ←   its photos
```

The galleries collection is configured in `_config.yml` (`permalink: /photography/:name/`),
so the file name becomes the URL. The index at `/photography/` lists every
gallery automatically, newest `date:` first.

## Adding a gallery

Create `_galleries/<slug>.markdown`:

```yaml
---
title: Tenerife on film
date: 2024-07-05             # sorts the index, shown as "Jul 2024"
location: Tenerife, Canary Islands
lead: One sentence under the title, also used on the index card.
description: Longer sentence for search engines / social previews.
cover: /resources/gallery/tenerife-2024/portra-800-sunrise.jpg   # index card image
roll: Roll 01 · Tenerife · 2024   # label on the home-page film strip leader
post: /photography/2024/07/05/tenerife_on_film.html   # optional "Read the story →"

defaults:                    # optional — inherited by photos that omit these
  camera: Minolta XD7
  lens: Minolta 50mm f/1.4

photos:
  - src: /resources/gallery/tenerife-2024/portra-800-sunrise.jpg
    caption: Sunrise above the clouds
    alt: Sunrise over a sea of clouds        # falls back to the caption
    stock: Kodak Portra 800
    camera: Minolta XD7
    lens: Minolta 24-35mm f/3.5
    featured: true
---

Optional markdown prose, shown above the grid.
```

Everything except `src` is optional. `stock`, `camera` and `lens` render as
edge-printing under each frame and in the lightbox — whichever ones are missing
are simply left out, no empty labels. `defaults:` fills in what a photo doesn't
specify, so a whole roll shot on one body only needs the camera named once.

Two more per-photo keys:

- `featured: true` puts the frame on the **home-page film strip**, linking to
  its gallery. Each gallery gets its own leader on the strip, newest first.
- `full: /resources/gallery/…-large.jpg` makes the **lightbox** load a bigger
  file than the grid thumbnail. Without it the lightbox uses `src`.
- `fit: cover` crops the frame edge-to-edge instead of fitting the whole photo
  inside the 3:2 window (letterboxed for portrait shots).

Photos appear in the order they are listed; the frame numbers on the film edge
are generated from that order.

## Image requirements

- **3:2 landscape** fits the frame exactly. Other ratios letterbox inside the
  black 3:2 window rather than being cropped — add `fit: cover` if you would
  rather crop.
- **900px wide** is the current baseline (Tenerife) — fine for the grid, a
  little soft full-screen. For new galleries prefer **~1800px wide, JPEG
  quality 80**, or keep 900px thumbnails and point `full:` at the large file.
- Name files `<film-stock>-<subject>.jpg`, lowercase and hyphenated.
