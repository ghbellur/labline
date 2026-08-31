# LabLine

**Every draw, one line.**

LabLine is a longitudinal lab-result tracking app built to solve a real problem: patients who've had lab work drawn across multiple providers have no single place to see how a value is trending over time. Each portal shows a single point-in-time result — LabLine turns scattered, single-provider data points into one continuous line per test, normalized across labs, units, and reference ranges.

This started as a personal tool and became a product case study exploring patient data interoperability, the 21st Century Cures Act's information-blocking rule, and what it actually takes to turn "patient access to data" into something a patient can use. The full write-up is in [`lablink-case-study.md`](./lablink-case-study.md).

![LabLine dashboard](./screenshots/dashboard.png)

## What it does

- **Tracks results across providers.** Every entry keeps its source lab, so you can see if two labs reported different reference ranges for the same test.
- **Normalizes mismatched units automatically.** If you've got creatinine logged in both mg/24hr and g/24hr, LabLine converts and charts them on one consistent scale instead of silently plotting garbage — and flags anything it genuinely can't reconcile instead of guessing.
- **Handles specialized and chronic-condition markers**, not just a generic panel — including 24-hr urine tests and markers like estrone, galectin-3, and glutathione that don't have one standardized reference range.
- **Lets you set your own reference range** for tests with no single medical standard, with sourced suggested ranges where they genuinely exist (and an honest "there isn't one" when they don't).
- **Flags in-range vs. out-of-range visually** — green in range, orange out of range — across cards, charts, and tables.
- **Exports to PDF** — pick which tests to include and get one document with every chart and full result table, ready to bring to an appointment.

## Screenshots

| Dashboard | Add a result | Export to PDF |
|---|---|---|
| ![Dashboard grouped by category](./screenshots/dashboard.png) | ![Add result form](./screenshots/add-result.png) | ![Export panel](./screenshots/export-panel.png) |

Trend chart with reference-range shading, colored by in/out-of-range status:

![Trend chart example](./screenshots/trend-chart.png)

## How to use it

1. **Open `lablink-prototype.html`** in any browser — no install, no build step, no server.
2. Click **Load sample history** to see it populated with two years of realistic multi-provider data, or click **+ Add result** to log a real one (test, value, unit, date, provider, and reference range).
3. Click any test card to open its **trend view** — full chart, reference range, and a table of every entry with source lab.
4. If a test has no standard reference range, you'll be prompted to either pick a suggested, sourced range or enter your own.
5. Click **Export PDF**, choose which tests to include, and export — either through the in-app print flow, or by copying your data as text to regenerate the PDF elsewhere.

## Tech

Single self-contained HTML file — HTML/CSS/JavaScript with [Chart.js](https://www.chartjs.org/) for charting. No backend, no build step, no dependencies to install.

## A couple of honest notes

- **This was product-managed with AI-assisted development**, not hand-coded line by line — I scoped the requirements, prioritized what went into v1, made the calls on unit-normalization and reference-range logic, and found (and specified fixes for) two real data-integrity bugs through my own testing with real lab data. The case study covers this process in detail.
- **Data persistence depends on where you run it.** Inside the environment it was built in, entries persist between visits. Opened as a plain file (like this repo), it runs perfectly but starts empty each time — there's no backend to save to. That's a known, deliberate v1 boundary, not a bug — see the case study's roadmap section for what a persisted, multi-device version would need.
- **This is a tracking tool, not a diagnostic one.** It deliberately avoids any interpretive language beyond "in range / out of range" — it's meant to support a conversation with a real clinician, not replace one.
