# FIFO Cache Simulator Flowchart

This flowchart illustrates the complete execution flow of the **FIFO (First In, First Out) Cache Simulator** implemented in [`index.html`](index.html).

```mermaid
flowchart TD
    Start(["Start Simulation"]) --> Input["Read Address Sequence & Cache Capacity"]
    Input --> Validate{"Inputs Valid?\n(1–100 addresses, capacity 1–16)"}
    Validate -- "No" --> ShowError["Display Validation Error Banner\n& Highlight Invalid Field"]
    ShowError --> Input

    Validate -- "Yes" --> Init["Initialize:\ncache = [], steps = [],\nhits = 0, misses = 0, evictions = 0, i = 0"]
    Init --> Loop{"More Addresses?\n(i < total)"}

    Loop -- "Yes" --> Check{"Is address\nin cache?"}
    Check -- "Yes (HIT)" --> HitAction["hits += 1\nKeep FIFO queue order unchanged"]
    HitAction --> Record["Record Step:\n(step, address, HIT/MISS,\nevicted, cacheAfter)"]

    Check -- "No (MISS)" --> MissAction["misses += 1"]
    MissAction --> Full{"cache.length >= capacity?"}
    Full -- "Yes" --> Evict["evicted = cache.shift()\n(Remove oldest entry)\nevictions += 1"]
    Evict --> Insert["cache.push(address)\n(Add newest at back)"]
    Full -- "No" --> Insert
    Insert --> Record

    Record --> Inc["i += 1"]
    Inc --> Loop

    Loop -- "No" --> CalcRate["Calculate Hit Rate:\n(hits ÷ total) × 100"]
    CalcRate --> Render["Render Summary Metrics,\nFIFO Queue Visualizer &\nTrace Table"]
    Render --> End(["End"])
```

## Key FIFO Rule
- **Front of Queue (`index 0`):** Oldest loaded address — evicted first when the cache is full.
- **Back of Queue (`index length - 1`):** Most recently inserted address.
- **On a HIT:** The entry stays in its original position (FIFO does **not** promote hits like LRU does).
