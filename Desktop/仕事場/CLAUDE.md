# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repository contains a single project: **google-ads-dashboard**, a build-free, dependency-free, single-file HTML dashboard for visualizing Google Ads CSV exports entirely client-side (no server, no data leaves the browser).

The root also contains `note_収益化ロードマップ_詳細版.md`, an unrelated personal planning document (note.com monetization roadmap) — it is not part of the dashboard codebase and can be ignored for engineering tasks.

## Commands

There is no build system, package manager, linter, or test suite in this repo — it's plain HTML/CSS/JS with zero dependencies.

- **Run the app**: open `google-ads-dashboard/index.html` directly in a browser (double-click, or `open google-ads-dashboard/index.html` on macOS). No dev server needed.
- **Verify changes**: manually reload the file in a browser and drag in sample Google Ads CSV export(s), since there are no automated tests.

## Architecture

Everything lives in one file: `google-ads-dashboard/index.html`. It has three parts, in order: `<style>` (CSS custom properties for theming), markup (dropzone + dashboard containers), and a single IIFE `<script>` containing all logic.

Data flow through the script:

1. **File ingestion** — `handleFiles()` reads dropped/selected `.csv` files via `FileReader`, and `parseCSV()` hand-parses CSV text (handles quoted fields, embedded commas/newlines, BOM stripping).
2. **Type detection** — `detectType(headers)` classifies each parsed CSV by inspecting its header row, since Google Ads exports don't have a fixed filename convention. Detection rules (in `google-ads-dashboard/README.md`):
   - `campaign`: headers include `キャンペーンのステータス`
   - `compare`: any header contains `(比較)`
   - `score`: headers include `最適化スコア`
   - `daily`: first header is `日付`
   Rows land in the module-level `state` object (`state.campaign`, `state.compare`, `state.score`, `state.daily`), keyed by detected type — multiple files of the same type are concatenated.
3. **Rendering** — `render()` fans out to `renderTiles()`, `renderCharts()`, `renderDailyTable()`, `renderCampaignTable()`, each reading from `state` and rebuilding its DOM section from scratch (no diffing/framework). Charts are hand-built inline SVG line charts (`buildLineChart()`) with custom hover/tooltip/crosshair logic — not an external charting library.
4. All CSV field names and UI text are Japanese, matching Google Ads' Japanese-locale export format (e.g. `費用`, `クリック数`, `表示回数`, `最適化スコア`).

Theming: CSS custom properties on `:root` define the light palette; a `prefers-color-scheme: dark` media query and a `[data-theme="dark"]` attribute selector both override them, so dark mode follows the OS by default but can be force-set via `data-theme`.
