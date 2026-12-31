# Verification Report

## Automated Logic & Validation Tests (Passed)
Executed directly against the `parseInputs` and `simulateFIFO` functions extracted from [`index.html`](index.html) using Node.js:

| Test Case | Input | Capacity | Expected | Result |
|---|---|---:|---|---|
| Default sequence | `1, 2, 3, 1, 4, 2, 5, 1` | 3 | 8 total, 2 hits, 6 misses, 3 evictions, `25.0%` hit rate | PASS |
| High locality preset | `1, 2, 1, 2, 3, 3, 2, 1` | 3 | 8 total, 5 hits, 3 misses, 0 evictions, `62.5%` hit rate | PASS |
| FIFO thrashing preset | `1, 2, 3, 4, 1, 2, 3, 4` | 3 | 8 total, 0 hits, 8 misses, 5 evictions, `0.0%` hit rate | PASS |
| Capacity 1 edge case | `A, A, B, A` | 1 | 4 total, 1 hit, 3 misses, 2 evictions, `25.0%` hit rate | PASS |
| Empty sequence | `""` | 3 | Validation error | PASS |
| Empty token | `"1, , 2"` | 3 | Validation error | PASS |
| Capacity below min | `"1, 2, 3"` | 0 | Validation error | PASS |
| Capacity above max | `"1, 2, 3"` | 17 | Validation error | PASS |
| Non-integer capacity | `"1, 2, 3"` | 2.5 | Validation error | PASS |
| Invalid character | `"bad@addr"` | 3 | Validation error | PASS |

### Default Sequence Step Trace Check
- Step 1 (`1`): MISS → `[1]`
- Step 2 (`2`): MISS → `[1, 2]`
- Step 3 (`3`): MISS → `[1, 2, 3]`
- Step 4 (`1`): HIT → `[1, 2, 3]` (FIFO order unchanged)
- Step 5 (`4`): MISS (evict `1`) → `[2, 3, 4]`
- Step 6 (`2`): HIT → `[2, 3, 4]` (FIFO order unchanged)
- Step 7 (`5`): MISS (evict `2`) → `[3, 4, 5]`
- Step 8 (`1`): MISS (evict `3`) → `[4, 5, 1]`
- Hit Rate Formula: `2 ÷ 8 × 100 = 25.0%`

## Static Self-Containment Checks (Passed)
- Inline `<script>` parses without syntax errors.
- All `document.getElementById(...)` references (20/20) match elements present in `index.html`.
- Zero external `http://` or `https://` dependencies (runs fully offline by opening `index.html`).

## Live Browser Check
- Not executed in this session because Chrome remote debugging (`DevToolsActivePort`) was unavailable (`ENOENT`). Open `index.html` directly in a browser to visually confirm layout and click through the playback controls.
