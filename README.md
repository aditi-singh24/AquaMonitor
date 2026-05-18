# 💧 AquaMonitor

**A browser-based water quality monitoring and analysis dashboard.**

AquaMonitor lets you input water sample measurements, instantly calculates a composite Water Quality Index (WQI) score, visualises parameter trends over multiple readings, and gives actionable treatment recommendations — all in a single, zero-dependency HTML file.

---

## Features

- **8-parameter analysis** — pH, Turbidity, Dissolved Oxygen, TDS, Nitrates, Temperature, Chlorine, Hardness
- **WQI scoring** — weighted composite score (0–100) with colour-coded status: Good / Moderate / Poor
- **Live charts** — score trend line, per-parameter bar chart, and multi-parameter trend (Chart.js)
- **Actionable recommendations** — specific treatment steps generated per reading (coagulation, RO, aeration, pH dosing, etc.)
- **Reading history table** — click any row to inspect full raw values, scores, and suggestions for that entry
- **Quick-load test cases** — four preset scenarios (Ideal Water, Hard Borehole, Agricultural Runoff, Over-chlorinated) for instant exploration
- **Export to CSV** — download the full session history as `AquaMonitor_Session_Report.csv`
- **Dark mode** — respects `prefers-color-scheme` automatically
- **Keyboard-friendly** — press Enter in any input field to trigger analysis

---

## Getting Started

No installation or build step required.

```bash
git clone https://github.com/aditi-singh24/AquaMonitor.git
cd AquaMonitor
```

Then open `index.html` in any modern browser. That's it.

---

## How to Use

1. **Enter a source name** — e.g. "Well A" or "River Krishna" (optional but recommended for history tracking).
2. **Fill in the 8 parameters** or select a preset from the *Quick Load Test Case* dropdown.
3. Click **Run quality analysis** (or press Enter).
4. Review the **WQI score**, **parameter breakdown bars**, and **recommendations** on the right.
5. Add more readings to populate the **trend charts** and **history table**.
6. Click any row in the history table to inspect that reading in detail.
7. Hit **Export CSV** to download the full session log.

---

## Parameters & Scoring

Each parameter is scored 0–100 against WHO/BIS safe limits and an ideal range. The overall WQI is a weighted average.

| Parameter | Unit | Safe Range | Ideal Range | Weight |
|---|---|---|---|---|
| pH | — | 6.5 – 8.5 | 7.0 – 7.5 | 20% |
| Turbidity | NTU | 0 – 4 | 0 – 1 | 15% |
| Dissolved Oxygen | mg/L | 6 – 14 | 7 – 9 | 15% |
| TDS | ppm | 0 – 500 | 50 – 300 | 15% |
| Nitrates | mg/L | 0 – 10 | 0 – 5 | 10% |
| Temperature | °C | 10 – 30 | 15 – 25 | 10% |
| Chlorine | mg/L | 0.2 – 1.0 | 0.2 – 0.5 | 8% |
| Hardness | mg/L CaCO₃ | 60 – 500 | 60 – 300 | 7% |

**Score interpretation:**

| WQI Score | Status | Action |
|---|---|---|
| 80 – 100 | Good quality | Suitable for consumption (standard treatment) |
| 60 – 79 | Moderate quality | Treatment required before consumption |
| 0 – 59 | Poor quality | Not suitable — immediate remediation needed |

---

## Tech Stack

| Technology | Role |
|---|---|
| HTML5 + CSS3 | Structure and styling (dark mode via CSS custom properties) |
| Vanilla JavaScript | WQI computation, UI logic, history management, CSV export |
| [Chart.js 4.4.1](https://www.chartjs.org/) | Trend and breakdown charts (CDN) |

No frameworks, no bundler, no back-end. Fully self-contained.

---

## Project Structure

```
AquaMonitor/
├── index.html   # Complete application (HTML + CSS + JS in one file)
└── README.md
```

---

## Limitations

- Session data is in-memory only — history is lost on page refresh. (A localStorage or back-end integration would be needed for persistence.)
- Scoring weights are based on general WHO/BIS guidelines and are not a substitute for certified laboratory analysis.

---

## Author

**Aditi Singh** — [github.com/aditi-singh24](https://github.com/aditi-singh24)
