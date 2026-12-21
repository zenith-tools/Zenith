

&lt;div align=&quot;center&quot;&gt;

# Zenith





**[The project](#the-project)　·　[Getting started](#getting-started)　·　[Features](#features)　·　[Get involved](#get-involved)**

&lt;/div&gt;

## The project

**Zenith** is an open-source deep-sky framing and optics simulator built to run right inside your browser—fast enough for a phone in the backyard, and detailed enough for planning a multi-panel mosaic at your desk.

Picture a clear winter night. You pull up Orion, test a 72mm refractor with a `0.85×` reducer against your camera sensor, tap `+1°` to snap your rotation to a clean whole degree, and check the live image scale and airmass before heading outside. No account, no backend, no waiting on slow server-rendered cutouts—just real HiPS sky imagery streaming at 60 fps.

## Getting started

**Supported platforms**　Any modern desktop or mobile browser with WebGL2 (Chrome, Brave, Firefox, Edge, Safari)

> [!NOTE]
> **Live app**  
> Open Zenith instantly at `https://zenith-tools.github.io/Zenith/` — or download `index.html` and open it directly on your device.

All custom scopes, cameras, and observing lists save privately in your browser via `localStorage` (`zenith_custom_scopes_v1`, `zenith_custom_cameras_v1`, `zenith_observing_lists_v1`). No data ever leaves your device.

## Features

Everything built into Zenith's single self-contained `index.html`.

| Feature | What it does in Zenith |
| :--- | :--- |
| **Live WebGL2 sky** | Pan and zoom real HiPS surveys (`DSS2`, `2MASS`, `allWISE`, `Finkbeiner`, `SDSS9`, `Mellinger`) with live brightness, contrast, saturation, and inversion controls. |
| **Three modes** | Switch seamlessly between **Imaging** (camera + scope), **Visual** (eyepiece AFOV & exit pupil), and **Binoculars**. |
| **Custom gear** | Add, save, and delete your own telescopes and camera sensors right inside the **Optics** and **Sensor** panels—preserved across visits in `localStorage`. |
| **Spherical projection** | Toggle tangent-plane projection (`aladin.world2pix()`) on or off to compare curved meridian convergence with a flat centered frame. |
| **Snap rotation** | Step buttons (`-5°`, `-1°`, `+1°`, `+5°`, `+90°`) snap to the nearest whole degree first (`143.6°` + `+1°` → **`145°`**) so framing on touchscreens feels effortless. |
| **Mosaic planner** | Configure rows, columns, overlap %, and position angle, then copy or export CSV plans ready for **N.I.N.A.**, **ASIAIR**, **APT**, and **StellaMate**. |
| **Scientific stats** | Live FOV, image scale (`"/px`), Nyquist sampling, Rayleigh/Dawes/Sparrow limits, Airy disk, CFZ, airmass, extinction, moon phase, and altitude curve. |
| **Target catalog** | Search **99 built-in J2000 objects**—**43 nebulae**, **24 galaxies**, **13 star clusters**, and **19 bright & double stars**—or enter custom RA/DEC coordinates. |
| **Comet overlay** | Preview configurable dust and ion tail vectors across your frame before shooting fast-moving targets. |

## Get involved

Spot a framing quirk, want another telescope/sensor preset, or have a target missing from the catalog? Open a GitHub issue with your setup and what you'd like to see improved.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Bug report template&lt;/strong&gt;&lt;/summary&gt;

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

For alignment or projection issues, include your current FOV (`°`), whether **Spherical sky projection** was toggled on, and a screenshot if you can.

&lt;/details&gt;

---

&lt;div align=&quot;center&quot;&gt;

**[Back to top ↑](#zenith)**

&lt;sub&gt;Open-source project under the MIT License · Sky imagery powered by &lt;a href=&quot;https://cds-astro.github.io/aladin-lite/&quot;&gt;Aladin Lite v3&lt;/a&gt; (CDS).<br>Built with Lucide icons and Tailwind CSS.&lt;/sub&gt;

&lt;/div&gt;
