​![Zenith banner](zenith-banner.png)

# Zenith





**[Overview](#overview)** · **[Getting started](#getting-started)** · **[Features](#features)** · **[Modes & surveys](#modes--surveys)** · **[Target catalog](#target-catalog)** · **[Get involved](#get-involved)**

## Overview

**Zenith** is an open-source deep-sky framing and optics simulator built as a single self-contained `index.html` file. It runs directly in any modern browser with WebGL2 support and streams real astronomical HiPS surveys through Aladin Lite v3.

All optical calculations, mosaic layouts, and saved gear configurations execute locally on the client. No backend server, account, or database is required.

## Getting started

**Supported platforms:** Desktop and mobile browsers with WebGL2 (Chrome, Brave, Firefox, Edge, Safari)

> **Live app:** Open Zenith at [zenith-tools.github.io/Zenith](https://www.google.com/search?q=https%3A%2F%2Fzenith-tools.github.io%2FZenith%2F), or download `index.html` and open it locally.

Custom telescopes, camera sensors, and observing lists persist inside browser `localStorage`. Updating `index.html` on GitHub Pages keeps saved presets intact as long as the site URL remains unchanged.

## Features

| Feature | Technical description |
| :--- | :--- |
| **Live HiPS sky engine** | Streams real astronomical surveys via Aladin Lite v3 WebGL2 with real-time brightness, contrast, saturation, inversion, and catalog annotation controls. |
| **Three observing modes** | Switches between **Imaging** (telescope + camera sensor), **Visual** (eyepiece AFOV and exit pupil), and **Binoculars** (magnification and objective aperture). |
| **Custom gear presets** | Inline save and delete forms inside **Optics** and **Sensor** store custom telescopes and cameras in `localStorage` alongside the built-in presets. |
| **Spherical sky projection** | Toggleable tangent-plane projection via `aladin.world2pix()` displays meridian convergence and field curvature, or switches to a flat centered frame. |
| **Whole-degree snap rotation** | Step buttons (`-5°`, `-1°`, `+1°`, `+5°`, `+90°`) round to the nearest whole degree before stepping (`143.6°` + `+1°` becomes `145°`). |
| **Multi-panel mosaic planner** | Configurable columns, rows, overlap percentage, and position angle with live pane overlays and CSV export for **N.I.N.A.**, **ASIAIR**, **APT**, **StellaMate**, and **Astromatic**. |
| **Scientific metrics panel** | Real-time FOV, image scale (`"/px`), Nyquist sampling, Rayleigh/Dawes/Sparrow limits, Airy disk, CFZ, relative speed vs f/5, etendue, airmass, extinction, moon illumination, and altitude curve. |
| **Comet overlay** | Configurable dust tail and ion tail vectors rendered across the current sky view. |
| **Viewport alignment** | Uses `100dvh` locking and `visualViewport` resize tracking so the sky canvas, framing reticle, and compass stay aligned on mobile browsers. |
| **Clean default view** | External border dimming defaults to `0%` and adjusts up to `95%` from the **Display** panel. |

## Modes & surveys

| Mode | Configuration inputs | Calculated outputs |
| :--- | :--- | :--- |
| **Imaging** | Focal length, aperture, reducer/Barlow, obstruction, sensor size, pixel resolution, binning | FOV (`°` and `'`), `"/px` scale, focal ratio, CFZ, Airy disk, Nyquist status, mosaic panes |
| **Visual** | Telescope focal length, aperture, eyepiece focal length, AFOV | Magnification, true FOV, exit pupil, theoretical limiting magnitude |
| **Binoculars** | Magnification, objective aperture | True FOV, exit pupil, twilight factor |

### Available HiPS surveys

| Survey ID | Band / coverage |
| :--- | :--- |
| `P/DSS2/color` | Digitized Sky Survey 2 optical color (default) |
| `P/DSS2/red` | Digitized Sky Survey 2 red band |
| `P/DSS2/blue` | Digitized Sky Survey 2 blue band |
| `P/2MASS/color` | Two Micron All Sky Survey near-infrared |
| `P/allWISE/color` | Wide-field Infrared Survey Explorer mid-infrared |
| `P/Finkbeiner` | Full-sky H-alpha emission map |
| `P/SDSS9/color` | Sloan Digital Sky Survey DR9 |
| `P/Mellinger/color` | Mellinger all-sky optical Milky Way mosaic |

## Target catalog

Search **many built-in J2000 objects** by common name, Messier, NGC, IC, Caldwell, or Bayer designation, or enter custom RA/DEC coordinates directly.

| Category | Count | Included examples |
| :--- | :---: | :--- |
| **Nebulae** | 43 | Orion (M42), Horsehead & Flame, Rosette, California, North America, Pelican, Heart, Soul, Veil, Carina, Tarantula, Rho Ophiuchi, Dumbbell, Ring, Helix, Cat's Eye |
| **Galaxies** | 24 | Andromeda (M31), Triangulum (M33), Whirlpool (M51), Pinwheel (M101), Bode's (M81), Cigar (M82), Sombrero, Leo Triplet, Markarian's Chain, Needle, Centaurus A, LMC |
| **Star clusters** | 13 | Pleiades (M45), Hercules (M13), Double Cluster, Omega Centauri, Beehive (M44), M3, M5, M15, M22, M92, M35, M37, M67 |
| **Bright & double stars** | 19 | Sirius, Vega, Arcturus, Capella, Rigel, Betelgeuse, Procyon, Altair, Aldebaran, Antares, Spica, Pollux, Fomalhaut, Deneb, Regulus, Polaris, Alnitak, Albireo, Mizar & Alcor |
| **Total** | **99** | All stored with J2000 RA/DEC, angular size, and magnitude |

## Storage & mosaic CSV

### Local storage keys

| Key | Saved data |
| :--- | :--- |
| `zenith_custom_scopes_v1` | Custom telescopes (name, focal length, aperture, reducer/Barlow, obstruction) |
| `zenith_custom_cameras_v1` | Custom camera sensors (name, sensor dimensions, pixel resolution) |
| `zenith_observing_lists_v1` | Custom observing lists |

### Mosaic CSV header

```csv
Pane, RA, DEC, Position Angle (East), Pane width (arcmins), Pane height (arcmins), Overlap, Row, Column
```

## Get involved

Open a GitHub issue for bugs, additional telescope or camera presets, or catalog additions.

### Bug report template

```text
Device & OS:
Browser (Chrome, Brave, Safari, etc.):
Screen size / orientation:

Observing mode (Imaging / Visual / Binos):
Scope & camera setup:
Target or coordinates:
Steps to reproduce:
Expected behavior:
Actual behavior:
How often it happens:
```

For alignment or projection reports, include your current FOV (`°`), whether **Spherical sky projection** is enabled, and a screenshot.

---

**[Back to top ↑](#zenith)**

*MIT License · Sky imagery powered by [Aladin Lite v3](https://cds-astro.github.io/aladin-lite/) (CDS). Icons by Lucide. Styling by Tailwind CSS.*
