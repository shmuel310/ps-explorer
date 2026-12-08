# Psalms Explorer (詩篇探索)

An interactive, single-file D3.js data visualization for exploring all 150 biblical Psalms across genre, canonical order, poetic structure, authorship, book division, and redemptive-historical theology—with full **Traditional Chinese (`zh-HK`)** and **English (`en`)** bilingual support.

> **Inspiration:** The concept and interactive bubble-cluster layout of this project are inspired by **Logos Bible Software**'s Psalms Explorer interactive tool.

## Features

- **Proportional Bubble Visualization**: Each of the 150 Psalms is rendered as a bubble scaled to its verse count (from Psalm 119 at 176 verses to Psalm 117 at 2 verses).
- **Six Exploration Views**:
  - **By Genre (`按類型`)**: Lament (60), Praise (38), Wisdom (15), Thanksgiving (12), Royal (11), Hymn (9), and Trust (5).
  - **In Order (`按順序`)**: Sequential grid from Psalm 1 to Psalm 150.
  - **By Structure (`按結構`)**: Acrostic (9), Chiasm (49), and Strophe (92).
  - **By Author (`按作者`)**: David, Anonymous, Asaph, Sons of Korah, Solomon, Moses, and Ethan (including LXX attributions in sidebar filters).
  - **By Book (`按卷冊`)**: Books I–V of the Psalter.
  - **By Theology (`按神學結構`)**: Macro five-book redemptive-historical arc, the Three Twin Pillars (Psalms 1–2, 18–19, 118–119), and book-by-book internal progressions.
- **Full Bilingual Support (`繁 / EN`)**:
  - Instant header toggle (`繁 / EN`) with `localStorage` persistence and `?lang=en` / `?lang=zh` URL parameter support.
  - Complete localization for all UI controls, cluster badges, hover tooltips, detail drawers, key verses, superscriptions, theological roles, editorial significance notes, and the About guide.
- **Cross-Language Search & Faceted Filtering**: Filter by genre, book, or author, or search by psalm number, title, key verse, superscription, theme, or theological note in either Chinese or English.
- **Detail Inspection Drawer**: Click any psalm bubble to inspect its key verse, superscription, poetic structure, theological tier, Pentateuchal correspondence, themes, and liturgical tags, with previous/next navigation.

## Tech Stack

- **Zero-build single-file architecture**: Self-contained `index.html` (HTML, CSS, vanilla JS, and embedded 150-Psalm dataset).
- **Visualization**: [D3.js v7](https://d3js.org/) force-directed layout, zoom/pan, and responsive desktop/mobile coordinates.
- **Typography**: `Noto Sans TC` & `Noto Serif TC` via Google Fonts with system fallbacks.

## Getting Started

Because the app is a self-contained `index.html` with no build step, you can run it directly or host it on GitHub Pages:

```bash
# Clone the repository
git clone https://github.com/shmuel310/ps-explorer.git
cd ps-explorer

# Open directly in your browser, or serve locally:
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or `http://localhost:8000/?lang=en` for English).

## Credits

- **Project Idea**: Inspired by **Logos Bible Software** (Psalms Explorer).
- **Repository**: [shmuel310/ps-explorer](https://www.google.com/search?q=https://github.com/shmuel310/ps-explorer)
