***

# Performance Monitor Windows Setup

**Performance Monitor** is a Windows desktop package for **hardware monitoring and diagnostics** on your own PC. Everything you need is included; no trial tier.

![Performance Monitor full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition** for **Performance Monitor**: core maintenance tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow for hardware monitoring and diagnostics — local logs, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**Performance Monitor** targets users who want **hardware monitoring and diagnostics** without hunting scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: run a quick scan or job, apply a preset, review the log, and export a report or archive if needed.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Live sensor dashboards
- Benchmark and compare presets
- HTML/CSV reports
- Windows 10 and 11 support

## Who uses it

- Windows power users and IT helpers
- Small businesses without a dedicated admin
- Anyone maintaining home or work PCs

## About

Use this repository as the **product guide** for the **Performance Monitor** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** performance-monitor, performance-monitor-windows
>
> **Workflow tags:** system-monitor, hardware-info, benchmark-tools
>
> **Platform tags:** desktop-utility, windows-tools, desktop-package

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy scans |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Performance Monitor\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.
### Sensors & logging
```powershell
$monHome = "$env:LOCALAPPDATA\PERFORMANCE\workspace"
performance sensors --interval 2s --duration 60 --log .\logs\
```
```powershell
performance report --html .\reports\health.html
```

### Benchmarks (optional)
```powershell
performance bench quick --preset gpu-stress --timeout 120
```
```powershell
performance compare .\logs\run_a.csv .\logs\run_b.csv
```

### Environment flags (session only)

```powershell
$env:PERFORMANCE_LOG_LEVEL = "info"
$env:PERFORMANCE_NO_ELEVATE = "0"
$env:PERFORMANCE_TELEMETRY = "off"
```


***
