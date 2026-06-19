# Section Tag Remover

A lightweight, browser-based tool for stripping `<section>` and `</section>` tag lines from HTML — no install, no server, no dependencies.

## What it does

Paste any HTML into the left panel and click **Remove Section Lines**. The tool scans every line and removes any that contain a `<section` or `</section` tag (case-insensitive). The cleaned HTML appears instantly in the right panel.

## Features

- Side-by-side input / output view
- Line count stats for both panels
- Audit log of every removed line with its original line number
- One-click **Copy Output** to clipboard
- Fully offline — runs entirely in the browser

## Usage

1. Open `section-remover.html` in any modern browser
2. Paste your HTML into the **Input HTML** panel
3. Click **Remove Section Lines**
4. Copy the cleaned HTML from the **Output HTML** panel

No build step, no dependencies, no internet connection required.

## Live Demo

Hosted on GitHub Pages: https://jbmassae.github.io/Section-Tag-Remover/section-remover.html

## License

MIT
