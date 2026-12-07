# Callis

Cross-platform Obsidian Community Plugin (`id: "callis"`, `isDesktopOnly: false`) built for Desktop (Windows, macOS, Linux) and Mobile (iOS, Android) with 100% offline vector rendering and zero external dependencies.

## Features

1. **Interactive 3D Shell View**
   - Organizes your vault's densest tag groups and Maps of Content (MOCs) across **14 interconnected Topic Cells** so tightly linked clusters sit side by side along shared borders.
   - Smooth pointer and single-finger touch drag rotation, zoom controls, and **Depth Tilt / Focus Shift / Layer Drift** sliders that separate high-centrality hub notes from leaf notes along a visual depth axis.
   - Click any topic cell to inspect its notes and jump across neighboring cells; click any note dot to open that note directly in Obsidian.

2. **Zero-Overlap Flat Map View**
   - Unfolds all 14 Topic Cells into a crisp, verified **zero-overlap flat map** with clear fold seams and curved inter-cell wikilink bridge arcs.
   - Deterministically packs note markers strictly inside each topic cell boundary without clipping or overlap, with touch pan and zoom support.

3. **Smart Tag & MOC Cluster Mapper**
   - Automatically detects MOC hubs via `#moc`, frontmatter `type: moc` / `moc: true`, or high outgoing link count, and groups remaining notes by primary tag or folder (explicitly labeling ungrouped notes rather than guessing).
   - Places the top 14 clusters onto adjacent cells guided by cross-cluster wikilinks, and tracks any overflow clusters cleanly in the **Outer Ring** summary.

4. **Non-Destructive Cluster Map Export**
   - Exports a clean Markdown overview (`# Callis Cluster Map Summary`) listing all 14 Topic Cells, inter-cell bridges, and Outer Ring overflow clusters.
   - Enforces non-destructive custody: only updates an existing report carrying `callis_generated_report: true` in YAML frontmatter, and automatically writes a UTC-timestamped sibling file if a user-authored note already occupies the target path.

## Commands

- **Open Callis (3D Shell View)** (`open-callis-3d`)
- **Open Callis (Flat Map View)** (`open-callis-flat`)
- **Export Callis Cluster Summary** (`export-callis-summary`)

## Build & Test

```bash
npm install && npm run build && npm test
```

Release artifacts in the repository root:
- `main.js`
- `manifest.json`
- `styles.css`

## License

Copyright (c) 2026 Sean Patrick Casey (FractalKannon). All rights reserved. See [LICENSE](LICENSE) for terms.
