# Project Plan: FIFO Cache Simulator (STAR Method)

## Goal
Build a beginner-friendly, single-file (`index.html`) Computer Architecture web simulation demonstrating **FIFO (First In, First Out)** cache replacement, organized around the **STAR method**.

## Requirements Checklist
- [x] Single-page web app in `index.html` using pure **HTML, CSS, and vanilla JavaScript** (no external libraries, no server required).
- [x] Explanation organized around the **STAR method**:
  - **Situation:** Why CPUs use small, fast caches.
  - **Task:** Simulate memory address requests and observe hits, misses, and replacements.
  - **Action:** FIFO cache replacement algorithm (evict oldest entry when full).
  - **Result:** Step-by-step trace table, total accesses, hits, misses, and hit rate.
- [x] Comma-separated address sequence input, prefilled with `1, 2, 3, 1, 4, 2, 5, 1`.
- [x] Cache capacity control (integer `1`–`16`, default `3`).
- [x] **Run Simulation** and **Reset** buttons.
- [x] Readable results table with address, hit/miss outcome, replacement note, and cache contents after each step.
- [x] Input validation, accessible labels (`label`, `aria-*`, `role="alert"`), and responsive desktop/mobile layout.
- [x] Organized code with brief comments explaining the simulation logic.

## Demo Enhancements (Zero External Dependencies)
- Live **FIFO Queue Visualizer** showing `Oldest (Next Evicted)` → `Newest (Last Inserted)` slots.
- **Step-by-step playback** (`Prev`, `Next`, `Play/Pause`, and clickable table rows).
- **Preset sequences** (`Default`, `High Locality`, `FIFO Thrashing`) for quick classroom demos.
- **Key FIFO Insight** callout explaining why a hit does not change queue position.

## Implementation Steps
1. Check git configuration and remote repository (`https://github.com/srahul04/demo_work1-2.git`).
2. Author `index.html`, `PLAN.md`, and `README.md`.
3. Verify FIFO simulation logic and hit-rate formula (`hits ÷ total accesses × 100`) on default and edge-case inputs.
4. Visually verify the rendered UI, controls, and interactive playback in a browser.
5. Commit changes with descriptive commit messages and push to GitHub.
