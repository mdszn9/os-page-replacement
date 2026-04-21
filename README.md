# Page Replacement Algorithms — Step-by-Step Visualizer

Interactive JavaScript demo for teaching **page replacement algorithms** (LRU, LFU, Optimal, FIFO) in an undergraduate Operating Systems course.

**Live demo:** (filled in after deployment)

Companion to:
- [Address Translation demo](https://mdszn9.github.io/address-translation-demo/)
- [Virtual Memory / Demand Paging demo](https://mdszn9.github.io/virtual-memory-demo/)

## What it does

Given any **page reference string** and a number of physical frames, the tool:

1. Simulates execution step-by-step.
2. Shows the **frame assignment grid** in the same format as the textbook question (reference string across the top, one row per frame, H/F status row at the bottom).
3. Tracks **hits, faults, and replacements**.
4. Displays the **algorithm's internal state** after every step:
   - **LRU** — last-used timestamp per frame
   - **LFU** — access count per frame
   - **Optimal** — next-use position per frame
   - **FIFO** — load order per frame
5. Narrates **why** a victim was chosen on every page fault.

## Default example (from the textbook)

- Reference string: `1, 2, 3, 4, 4, 3, 2, 1, 5, 6, 2, 1, 2, 3, 7, 8, 3, 2, 1, 5`
- Frames: **4**

Expected results:

| Algorithm | Faults | Hits | Replacements |
|----------:|:------:|:----:|:------------:|
| FIFO      | 14     | 6    | 10           |
| LRU       | 11     | 9    | 7            |
| LFU       | 11     | 9    | 7            |
| Optimal   | 9      | 11   | 5            |

## How to use in class

- Type your own reference string and frame count → click **Apply & Reset**.
- Click an algorithm tab (LRU / LFU / Optimal / FIFO).
- Click **Step ▶** to advance one reference at a time, **Auto Run** for continuous playback, or **Run to End** to jump.
- Discuss the difference between algorithms by re-running the same reference string under each tab.

## Running locally

```bash
open index.html
```

No build, no dependencies.

## License

MIT.
