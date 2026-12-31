# Moving Block — Solar Cycles (`animint2`)

Interactive `animint2` port of `animation::moving.block()` using R's built-in `sunspot.month` dataset (1749–2024.8).

**[Live Visualization](https://khushisgh01.github.io/moving-block-viz/)** | **[Source Repository](https://github.com/Khushisgh01/moving-block-src)** | **[R Source](https://github.com/Khushisgh01/moving-block-src/blob/main/moving_block.R)** | **[Original Animation](https://yihui.org/animation/example/moving-block/)**

## Question

Is every solar cycle the same size, and does the choice of block length change what we see?

## What's on the page

This visualization slides windows of **9, 11, and 13 years** (108, 132, and 156 months) across `sunspot.month` starting every 24 months (132 steps):

1. **Full series** — Complete monthly sunspot record with a shaded rectangle showing the selected block.
2. **Inside the block** — Monthly values inside the active window on fixed axes, with a dashed red mean line and a label showing length, start/end year, mean, and peak.
3. **Block summary** — Block start year vs. mean sunspots for all three block lengths, with the active block highlighted.

## How to interact

- **Click a line** in Plot 3 to switch block length (`9`, `11`, or `13` years).
- **Click a vertical band** in Plot 3 to jump to any start year (`step`).
- **Hover** over points and bands for exact dates, sunspot counts, block means, and peaks.
- **Play the animation** (under *Show animation controls*) to step through the full timeline every 800 ms.

Defaults start at `step = 1` and `years = 11`.

## Key findings

Solar cycles vary widely in size across 1749–2024.8 (all three window lengths reach a peak of **398.2**). Window means differ by length: **9-year** blocks swing most sharply (**16.4–148.7**), **11-year** blocks span the narrowest range (**24.1–135.4**) because they closely match the ~11-year solar cycle, and **13-year** blocks range from **29.4–145.9**.
