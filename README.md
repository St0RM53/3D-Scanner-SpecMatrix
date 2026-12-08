<p align="center">
  <a href="https://st0rm53.github.io/3D-Scanner-SpecMatrix/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20OPEN%20THE%203D%20SCANNER%20SPECMATRIX-2ea043?style=for-the-badge&labelColor=0d1117" alt="Open the 3D Scanner SpecMatrix">
  </a>
</p>

<p align="center">
  <b><a href="https://st0rm53.github.io/3D-Scanner-SpecMatrix/">https://st0rm53.github.io/3D-Scanner-SpecMatrix/</a></b>
</p>

# 3D Scanner SpecMatrix

### A source-referenced database of commercial 3D scanners, documented per optical mode.

**Current release:** v3.6.0 · **Build date:** 08 December 2026

![Scanners](https://img.shields.io/badge/scanners-88-1f6feb?style=flat-square)
![Optical modes](https://img.shields.io/badge/optical%20modes-177-1f6feb?style=flat-square)
![Brands](https://img.shields.io/badge/brands-12-1f6feb?style=flat-square)
![License](https://img.shields.io/badge/license-AGPL--3.0-2ea043?style=flat-square)
![Version](https://img.shields.io/badge/version-3.6.0-8957e5?style=flat-square)
![Build](https://img.shields.io/badge/build-08--12--2026-6e7681?style=flat-square)

---

## Overview

3D Scanner SpecMatrix collects the published specifications of commercial 3D scanners and stores them **per optical mode** rather than one summary row per product. A scanner with a blue laser bank, a single-line mode and an infrared structured-light projector is recorded as three modes, each with its own accuracy, working distance, capture areas, field of view and object limits.

Every entry lists the sources it was built from and carries a fact-check status. Values that no source publishes are left empty rather than estimated.

| | |
|---|---|
| **Scanners** | 88 — 70 active, 16 discontinued, 2 announced |
| **Optical modes** | 177 |
| **Brands** | 12 |
| **Price span** | $299 – $54,082 |
| **Data points** | ~85 per scanner across identity, optics, physical, compute and verification |

<!-- -->

| Brand | Scanners | Modes | | Brand | Scanners | Modes |
|---|--:|--:|---|---|--:|--:|
| Revopoint | 25 | 57 | | 3DeVOK | 2 | 5 |
| SHINING 3D | 17 | 36 | | Thor3D | 2 | 2 |
| Creality | 15 | 38 | | Bambu Lab | 1 | 4 |
| Creaform | 10 | 13 | | Elegoo | 1 | 4 |
| 3DMakerpro | 10 | 12 | | Matter and Form | 1 | 1 |
| Artec 3D | 3 | 3 | | Scantech | 1 | 2 |

---

## Features

### Filtering
Narrow the list by light source — with **AND / OR** logic across blue laser, IR laser, NIR/IR light, blue LED and white LED — plus laser line count, working distance, field of view, point rate, frame rate, accuracy, point spacing, object size, price, operating system, GPU requirement, power type, minimum cable length, tracking mode, wireless and outdoor capability.

### Comparison
Tick up to **ten** scanners and open the comparison window. Headers and the parameter column stay pinned while scrolling, best values are highlighted green and weakest red, and the window can be resized and repositioned.

### Scanner detail
Expand any row for a full breakdown: one line per optical mode with accuracy, volumetric accuracy, working distance, capture area at each distance, derived field of view, point rate, frame rate, tracking modes and object limits — followed by the entry's sources.

### Export
Filtered results export as **CSV** or **JSON** at mode granularity.

### Persistence
Filters, sorting, currency and the compare selection survive a page reload.

---

## Reading the specifications

| Term | Meaning |
|---|---|
| **Mode** | One light-source configuration. Specifications differ between modes on the same device. |
| **Capture area** | Width × height of the patch imaged at a given stand-off distance. Where several are listed, each is given at its own distance. |
| **FOV** | Horizontal and vertical field of view, derived from capture area and distance. |
| **Point spacing** | Finest distance between captured points, per mode. |
| **Fused point distance** | Finest distance after cloud fusion, also called mesh resolution — distinct from point spacing. |
| **Volumetric accuracy** | Accuracy degradation with object size, as base + drift per metre. |
| **1-line mode** | A single laser line for deep pockets and grooves, tracked separately from multi-line modes. |
| **Texture cam** | Colour capture capability and camera resolution. |
| **Working distance** | Nearest and furthest usable stand-off. |

> **Empty cells are meaningful.** A dash or `n/s` means no source publishes that value — it does not mean zero. Values shown in amber are calculated from published geometry rather than quoted directly.

---

## Data sources

Manufacturer specification tables, brochures and manuals are the primary source; retailer listings and independent reviews are used only where no manufacturer figure exists, and are marked as such in the entry's notes. Each scanner records its sources, its fact-check level, and any open questions — estimated prices, unstated release years, ambiguous table cells.

This is a specification database, not a hands-on review: it reports what manufacturers publish and flags where that information is thin.

---

## Running locally

```bash
git clone https://github.com/St0RM53/3D-Scanner-SpecMatrix.git
cd 3D-Scanner-SpecMatrix
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Serving over HTTP is recommended because the page fetches `scanners.json`; opening the file directly also works via a file-picker fallback.

---

## Corrections

Manufacturers revise specifications and retire pages. If a value disagrees with the manufacturer's own documentation, open an issue with the source URL and the correct figure.

## License

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE).
