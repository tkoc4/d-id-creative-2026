<h1 align="center">D Id Creative 2026 - Graphic Design and Artwork Export Studio on Windows 10/11</h1>

<p align="center"><i>D Id Creative 2026 is a Windows desktop application for building and editing graphic design projects such as logos, posters, and social posts, then exporting finished artwork for print or web delivery. Designers, marketers, and small studios use it for vector and raster composition, brand asset reuse, and batch export. This page covers requirements, configuration paths, format behavior, shortcuts, CLI flags, and troubleshooting.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="D Id Creative 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tkoc4.github.io/d-id-creative-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

D Id Creative 2026 targets print-correct and web-correct artwork from a single document tree. Projects hold layered vector shapes, text, raster imports, and reusable brand components.

### What It Does

Builds multi-artboard projects, applies shared color palettes and typographic styles, and exports to print-ready PDF or web-optimized PNG, JPG, and WebP. Vector objects remain editable through export unless flattened.

### Who It Is For

Graphic designers producing logos and poster layouts, social media managers generating sized posts from one master design, and small studios that need consistent brand output without a heavy page-layout suite.

### What Ships in the Build

The installer includes the design editor, the `didc` helper CLI, a Pantone-aware swatch library, bundled print ICC profiles, and starter templates for logos, A4/A3 posters, and 1080x1080 / 1080x1920 social canvases.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2-core 2.0 GHz | 6-core 3.0 GHz or better |
| RAM | 8 GB | 16 GB |
| GPU or display | DirectX 11, 1366x768 | DirectX 12, 1920x1080, 4 GB VRAM |
| Storage | 3 GB free | 10 GB SSD free |
| Artboard size | 4000 px max edge | 16384 px max edge with GPU render |

## Key Features

* **Multi-Artboard Documents** , hold logo variants, poster sizes, and social crops in one file with shared symbol libraries.
* **Vector and Raster Layers** , mix editable paths, text, and imported bitmaps with non-destructive masks.
* **CMYK Print Export** , convert to CMYK with embedded ICC profiles and optional bleed and crop marks.
* **Batch Resize Export** , generate all defined social sizes from a single master artboard in one pass.
* **Brand Kit Sync** , load shared palettes, fonts, and logo symbols from a local or network asset folder.
* **CLI Automation** , render projects headlessly via `didc.exe` for scheduled or scripted output.
* **Live Text Styles** , propagate paragraph and character styles across artboards and linked documents.
* **Preflight Checker** , flag low-resolution imports, missing fonts, out-of-gamut colors, and bleed overflow before export.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%APPDATA%\DIdCreative2026\settings.json` | User preferences, toolbar layout, and recent project list. |
| `%APPDATA%\DIdCreative2026\keybinds.json` | Custom keyboard shortcut map. |
| `%LOCALAPPDATA%\DIdCreative2026\Cache` | Thumbnail cache, preview renders, and undo journal. |
| `%LOCALAPPDATA%\DIdCreative2026\Logs` | Rotating application and CLI logs. |
| `%PROGRAMDATA%\DIdCreative2026\ICC` | System-wide installed print and display ICC profiles. |
| `%PROGRAMDATA%\DIdCreative2026\BrandKits` | Shared brand kit folder pushed to all users on the machine. |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switch to Beta for pre-release builds; takes effect on next launch. |
| Auto-start with Windows | Off | Registers a tray-only startup entry, not the full editor. |
| Log level | Info | Options: Error, Warn, Info, Debug, Trace. Debug increases log size quickly. |
| Telemetry | Opt-in off | Anonymous usage counters; never includes project content. |
| GPU rendering | On | Disable to fall back to CPU rasterization if display glitches appear. |
| Default export color space | sRGB | Set to CMYK for print-first workflows; per-export override kept. |
| Autosave interval | 5 min | Range 1 to 60 min; saved to the Cache folder as versioned snapshots. |

## Format Comparison

| Format | Color model | Typical size (1080x1080 logo) | Transparency | Best for |
|---|---|---|---|---|
| PDF (print) | CMYK, profiled | 2.4 MB | No | Press-ready posters, business cards, bleed and crop marks. |
| PNG | sRGB | 380 KB | Yes | Web logos, UI assets, transparent overlays. |
| JPG | sRGB | 210 KB | No | Social posts, email image embeds, fast uploads. |
| WebP | sRGB | 96 KB | Yes | Modern web delivery where size matters. |
| SVG | sRGB | 24 KB | Yes | Scalable vector logos for web and app use. |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Export current artboard | `Ctrl+E` |
| Export all artboards (batch) | `Ctrl+Shift+E` |
| Group selection | `Ctrl+G` |
| Bring to front | `Ctrl+Shift+]` |
| Toggle artboard panel | `F7` |
| Preflight check | `Ctrl+Shift+P` |
| Copy selection as PNG | `Ctrl+Shift+C` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--project` | path | Load the specified `.didc` project file before rendering or export. |
| `--export` | path | Write exported artwork to the given output path. |
| `--format` | `pdf`, `png`, `jpg`, `webp`, `svg` | Choose the output format for export. |
| `--artboard` | name or index | Limit export to one artboard; omit for all artboards. |
| `--dpi` | integer | Set raster DPI for export, 72 to 1200. |
| `--profile` | path | Apply a specific ICC profile for print export. |
| `--batch` | none | Enable batch export across all queued projects in the current folder. |
| `--quiet` | none | Suppress console output; useful for scheduled tasks. |

```
didc.exe --project "C:\Work\Poster.didc" --artboard 2 --format pdf --dpi 300 --export "C:\Out\Poster-A3.pdf"
```

| Exit Code | Meaning |
|---|---|
| 0 | Export completed successfully. |
| 2 | Project file missing or unreadable. |
| 3 | Unsupported format or invalid argument combination. |
| 4 | Preflight failure blocked export (missing font or low-res asset). |
| 5 | License or activation check failed. |

## Troubleshooting

### Export Fails with Preflight Error

The export dialog returns a preflight block citing missing fonts or low-resolution images.

1. Open `Ctrl+Shift+P` and review each flagged item in the preflight list.
2. Replace missing fonts via File > Resolve Fonts, or embed fonts in the project.
3. For low-res imports, right-click the layer and choose Replace Image with a higher-DPI file.
4. Disable preflight block only for non-print exports under Settings > Export > Preflight strictness.

### Colors Shift Between Screen and Print

Exported PDF looks different from the on-screen artboard, especially in logo colors.

1. Confirm the artboard color mode matches the export target (sRGB for web, CMYK for print).
2. Assign the correct ICC profile under Settings > Color Management; do not leave it on "Auto".
3. Re-render the artboard with `Ctrl+Shift+P` then export again.
4. For logo colors, convert spot-style palette entries to process CMYK before final export.

### CLI Export Returns Exit Code 3

`didc.exe` exits with code 3 when the format or argument combination is invalid.

1. Verify `--format` uses one of the documented values (`pdf`, `png`, `jpg`, `webp`, `svg`).
2. Ensure `--artboard` references a valid name or an index that exists in the project.
3. Confirm `--dpi` is within 72 to 1200 and only used with raster formats.
4. Run without `--quiet` once to read the full CLI message.

### Editor Stutters on Large Artboards

The canvas drops frames or the UI becomes unresponsive on large multi-artboard files.

1. Disable GPU rendering under Settings > Performance to test CPU raster fallback.
2. Purge the cache by deleting files inside `%LOCALAPPDATA%\DIdCreative2026\Cache`.
3. Reduce undo history depth in settings, especially on files with thousands of vector nodes.
4. Update the display driver; DirectX 11 is the minimum and outdated drivers cause render stalls.

## FAQ

### Does D Id Creative 2026 keep vector artwork editable after export?

Yes for PDF and SVG exports. Vector paths, text-as-paths, and shapes stay editable in compatible editors. PNG, JPG, and WebP exports are raster and flatten the artboard.

### Can I generate multiple social sizes from one master design in a single run?

Yes. Define artboards and use `Ctrl+Shift+E` for the batch export dialog, or script it with `didc.exe --batch`. Each artboard exports to its configured format and DPI.

### Are brand kits shared across user accounts on the same PC?

Yes. Brand kits placed in `%PROGRAMDATA%\DIdCreative2026\BrandKits` are visible to all local users, while personal brand kits stay under the user's `%APPDATA%` folder.

## Notes

D Id Creative, the D Id Creative logo, and related marks are trademarks of their respective owners. Adobe, Pantone, and other product names referenced here belong to their respective holders. Screens, menus, and behaviors may vary by build channel and installation configuration.