# FIFO Cache Simulator (Computer Architecture Demo)

A beginner-friendly, responsive, single-page **FIFO (First In, First Out) Cache Simulator** built with pure HTML, CSS, and vanilla JavaScript — no external libraries or server required.

## Live Demo (GitHub Pages)
- **URL:** `https://srahul04.github.io/demo_work1-2/`
- Deployed automatically from `main` via [`.github/workflows/pages.yml`](.github/workflows/pages.yml) once GitHub Pages is set to **Source: GitHub Actions** in repository Settings.

## How to Run Locally
Open [`index.html`](index.html) directly in any modern web browser.

## STAR Method Overview
- **Situation:** CPUs use small, fast caches to keep frequently needed data close to the processor.
- **Task:** Simulate memory address requests and observe cache hits, misses, and replacements.
- **Action:** Check each address against the FIFO queue. On a miss when full, evict the oldest loaded entry before inserting the new address. Hits do **not** reorder the queue.
- **Result:** View the visual queue state, step-by-step trace table, total accesses, hits, misses, replacements, and hit rate (`hits ÷ total accesses × 100`).

## Default Example Verification
Input sequence: `1, 2, 3, 1, 4, 2, 5, 1` with cache capacity `3`:

| Step | Address | Outcome | Evicted | Cache After Step |
|---:|:---:|:---:|:---:|:---|
| 1 | 1 | MISS | — | `[1]` |
| 2 | 2 | MISS | — | `[1, 2]` |
| 3 | 3 | MISS | — | `[1, 2, 3]` |
| 4 | 1 | HIT | — | `[1, 2, 3]` |
| 5 | 4 | MISS | 1 | `[2, 3, 4]` |
| 6 | 2 | HIT | — | `[2, 3, 4]` |
| 7 | 5 | MISS | 2 | `[3, 4, 5]` |
| 8 | 1 | MISS | 3 | `[4, 5, 1]` |

- **Total accesses:** `8`
- **Hits:** `2`
- **Misses:** `6` (3 replacements)
- **Hit rate:** `2 ÷ 8 × 100 = 25.0%`

## Files
- `index.html` — Complete self-contained simulator (HTML, CSS, vanilla JS, inline SVG flowchart).
- `FLOWCHART.md` — Mermaid flowchart of the FIFO simulation algorithm.
- `.github/workflows/pages.yml` — GitHub Actions workflow for GitHub Pages deployment.
- `PLAN.md` — Project plan and checklist.
- `VERIFICATION.md` — Logic and UI verification record.
- `requirements.txt` — Original project requirements.
