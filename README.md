<p align="center">
  <img src="assets/logo.svg" width="96" alt="Fluence Atlas logo">
</p>

<h1 align="center">Fluence Atlas</h1>

<p align="center"><b>Laser Beam Accumulation &amp; Exposure Analysis</b><br>
Accumulated-fluence simulator for overlapping Gaussian laser pulses 🔬</p>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-demo%20%C2%B7%20work%20in%20progress-orange">
  <img alt="version" src="https://img.shields.io/badge/version-1.1.1--demo-blue">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
</p>

> ⚠️ **Demo version — work in progress.** Features, UI and result formats may still change. Check results before using them in reports or papers.

## What it does

Fluence Atlas computes single-pulse and accumulated incident fluence for line and raster scans of a Gaussian beam, counts how many pulses hit each point in each threshold regime, and summarises the result per region, so it can be compared with SEM morphology.

- **Beam:** circular or axis-aligned elliptical Gaussian, from F0 and D (1/e²), from power / pulse energy, or from a measured threshold width (D = W / √(ln(F0/F_th)/2))
- **Scan:** single shot, line, orthogonal raster; pitch from px, overlap N = D_ref/p, or speed and repetition rate
- **Maps:** single pulse, accumulated F_acc, maximum single-pulse F, (k_in, k_out) region map, region mean, shot counts — 2D, 3D and line profiles
- **Region table:** area, area %, mean/min/max F_acc and energy per (k_in, k_out) region, plus mean and CV of the whole area
- **N-sweep:** one axis at a time, stacked area fractions, mean F_acc and CV vs N
- **Checks:** analytic checks (cell mean, line centreline, single-shot energy, periodic boundary, tail support) and automatic grid-convergence checks, shown as Pass / Warning / Fail / N/A
- **Export:** CSV with the run conditions, PNG, case conditions as JSON

## Model assumptions

- Thresholds (default inner 290, outer 140 mJ/cm²) are empirical single-shot SEM classes, not general melting thresholds, and the same thresholds are applied to every pulse.
- Accumulated incident fluence is not absorbed energy, temperature or crystallinity.
- Results are for the steady-state unit cell of an infinite scan; finite-scan edges are not modelled.

## Run

Open `index.html` in a modern browser. It is a single file and needs no server. The 3D view loads Plotly.js from a CDN; the rest works offline.

## Planned

RayCi beam-profile import (measured diameter first, measured 2D kernel later) once real export samples are available.

## License

MIT © HongHyun
