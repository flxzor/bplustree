# B+ Tree Visualizer

**Made by:** flxzor
**Created using:** Claude Sonnet 4.6 (Anthropic)
**Type:** Single-file HTML — no installation needed, just open in any browser
**Purpose:** An interactive educational tool for understanding how B+ Tree data structures work

---

## About

This application was built entirely by **Claude AI** (model: Claude Sonnet 4.6) as a learning aid. No external frameworks were used — pure HTML, CSS, and JavaScript in a single file.

The goal is to **visually demonstrate B+ Tree behavior in real time**, so that students or anyone studying algorithms and data structures can directly observe how insertion, deletion, splitting, merging, and rebalancing work inside the tree.

---

## Features

### Tree Operations
- **Insert Key** — insert a single integer, tree updates instantly
- **Batch Insert** — insert multiple keys at once, separated by commas or spaces (e.g. `46, 24, 89, 67, 25`)
- **Delete Key** — remove a key, tree automatically rebalances via borrow or merge
- **Click any key** directly on the canvas to delete it
- **Search Key** — highlights the search path from root to leaf
- **Range Find** — highlights all keys in range `[lo, hi]` by traversing the leaf linked list
- **Random Insert** — bulk-insert a number of random keys
- **Play** — animated step-by-step insertions

### Visualization
- **Inner nodes** (blue) and **leaf nodes** (green) are visually distinct
- Bezier curve arrows from parent to child
- Dashed lines between leaf nodes illustrating the linked list
- Color-coded highlights for search path, range results, and not-found cases
- Live stats: key count, node count, tree height, and current order

### Configuration
- **Tree Order 3–7** — change the max keys per node; tree resets on change
- **5 Color Themes:** Dark, Light, Sepia, Forest, Ocean
  - Use **Light** theme for screenshots or pasting into Word documents

### Export
- **Export PNG** — saves the current tree view as a `.png` image using the active theme

### History Log
- Every operation (insert, delete, search, range find) is logged with a timestamp

---

## What You Can Learn

- The difference between **inner nodes** (store separator keys only) and **leaf nodes** (store actual data)
- How **node splitting** works when a node exceeds its key capacity
- How **borrow and merge** operations maintain balance after deletion
- The **leaf linked list** — all leaf nodes are chained in order for efficient range queries
- How **tree order** affects tree height and the total number of nodes

---

## Technical Info

| Property | Detail |
|---|---|
| Created by | Claude Sonnet 4.6 (Anthropic) |
| Date | June 2026 |
| Stack | HTML5, CSS3, Vanilla JavaScript |
| External dependencies | Google Fonts (JetBrains Mono, Syne) — optional, graceful fallback |
| Browser support | All modern browsers |
| File | Single `.html` file — no server or build process required |

---

## License & Usage

This project was built for **educational purposes only**. Free to use, modify, and share for learning.