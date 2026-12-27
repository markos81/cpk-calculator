# Process Capability (Cp/Cpk) Calculator

![Cp/Cpk calculator with sample data](screenshot.png)

A single-file, dependency-free web app for computing process capability indices from measurement data—with live statistics, a run chart, and a histogram with normal curve overlay.

**Live demo:** [https://markos81.github.io/cpk-calculator/](https://markos81.github.io/cpk-calculator/)

## Worked example

Click **Load sample data** to load 60 net-weight measurements of 500 g coffee bags (LSL 495 / Target 500 / USL 505). The calculator reports:

| Statistic | Value |
|---|---:|
| n | 60 |
| Mean | 500.09 |
| σ within (MR̄ / 1.128) | 1.32 |
| Cp | 1.26 |
| Cpk | 1.24 |
| Verdict | Marginal (1.00 ≤ Cpk < 1.33) |

## Features

- Paste measurements or load a CSV/TXT file (one value per line, or comma/semicolon-separated)
- Sample data for 500 g coffee bag net weights (LSL 495 / Target 500 / USL 505)
- Live descriptive statistics: n, mean, median, sample SD, min, max, MR̄, σ_within
- Capability indices: **Cp, Cpl, Cpu, Cpk** (within) and **Pp, Ppl, Ppu, Ppk** (overall)
- Observed and expected % out of specification (normal approximation via erf)
- Verdict banner: Capable (Cpk ≥ 1.33), Marginal, or Not capable
- Process spread & Box Plot comparison against LSL/Target/USL (Within vs Overall 6σ)
- Individuals (I) chart with LSL/USL/Target/mean lines and optional ±3σ control limits
- Moving Range (MR) control chart with UCL (D₄ = 3.267) and out-of-control highlighting
- Histogram with scaled Overall (s) and Within (σw) normal curve overlays
- Normal Probability Plot (Q-Q) with Pearson correlation r
- Interactive hover tooltips, per-chart PNG export, and CSV/TXT drag-and-drop
- Copy summary and download CSV (value + in-spec flag)
- Automatic localStorage persistence across page reloads, with a Clear button to reset
- Responsive Dark/Light UI; retina-ready Canvas charts; no CDN or build step

## How to use

1. Open `index.html` in a browser (or use the live demo).
2. Paste measurements into the textarea, or load a `.csv` / `.txt` file. Optionally click **Load sample data**.
3. Enter **LSL**, optional **Target**, and **USL**.
4. Review statistics, indices, and charts as they update live.
5. Use **Copy summary** or **Download CSV** to export results, or **Clear** to reset inputs and saved state.

## Formulas

- **Within-subgroup sigma** is estimated from the average moving range of consecutive observations:

\[
\bar{MR} = \frac{1}{n-1}\sum_{i=2}^{n}|x_i - x_{i-1}|,\qquad
\sigma_{\text{within}} = \frac{\bar{MR}}{1.128}
\]

(1.128 is the $d_2$ constant for subgroup size 2.)

- **Cp / Cpk** use $\sigma_{\text{within}}$; **Pp / Ppk** use the overall sample standard deviation ($n-1$).
- **Cpk** = $\min(\text{Cpl}, \text{Cpu})$ when both limits are defined; likewise for **Ppk**.

## Built with

Built with [Grok](https://x.ai/grok).

## License

MIT
