# Revenue Ambition Planner

Sets leadership's top-down revenue target against the teams' bottom-up plan: how much of the target the plan already covers, the stretch by stream with an owner, the run rate the year really starts from, new-sales scenarios and a five-year path built from deal cohorts.

<p align="center">
  <a href="https://athar-karim.github.io/revenue-ambition-bridge/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/FP%26A-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: FP&A">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/revenue-ambition-bridge/"><img src="https://athar-karim.github.io/img/revenue-ambition-bridge.png" alt="Revenue Ambition Planner live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/revenue-ambition-bridge/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Leadership's top-down target and the teams' bottom-up plan rarely agree, and the gap is often left as one number with no owner. This model splits revenue into streams with different owners, shows how much of each stream's target the plan already covers, names who owns each stretch, and tests whether the plan is within reach of the run rate the year really starts from.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Target Coverage** | Each stream (existing clients, new sales, projects and one-time) measured against its own target = FY26 × (1 + target growth), with the bottom-up plan, the stretch still to find and its owner, and the table of bottom-up against ambition by stream. |
| **Assumptions** | Target growth per stream, churn, renewal price effect and new-sales scenario (A, B or C), all recalculated in the browser. |
| **Exit Run Rates** | Monthly revenue at mid-year and year-end, actual and planned, stacked by cohort, corrected for renewals due and churn, giving the run rate the next year really starts from. |
| **New-Sales Scenarios** | Three mixes of deal sizes: deals by tier, first-year recurring revenue, one-time revenue and the recurring base carried into the next year. |
| **Long-Range Path** | A five-year path: existing clients grow at a tapering rate, and new sales come from yearly deal cohorts landing by a ramp-up pattern. |
| **KPI Strip** | Revenue and growth by stream, then revenue per client, per head and per device; incomplete years are annualised and marked. |
| **Checks and Changes** | Checks before trusting it, such as the stream total tying to the client plans and cohorts adding up at every exit point, plus a list of every change after the first draft. |

**Screens in the Demo:** Target Coverage · Exit Run Rates · New-Sales Scenarios · Long-Range Path · KPI Strip · Checks and Changes · Method

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Target Coverage by Stream** | Each stream's bottom-up plan against its target = FY26 × (1 + target growth). |
| **Stretch Still to Find** | The gap between the bottom-up plan and the ambition for each stream, with its owner. |
| **Exit Run Rates** | Monthly revenue at mid-year and year-end, actual and planned, corrected for renewals due and churn. |
| **Revenue and Growth by Stream** | Revenue and growth for existing clients, new sales, and projects and one-time. |
| **Revenue per Client, per Head and per Device** | Unit revenue measures in the KPI strip; incomplete years are annualised and marked. |

## How It Works

```text
revenue-ambition-bridge/
├── index.html         # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/revenue-ambition-bridge.git
cd revenue-ambition-bridge
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Scope.** This is a browser demonstration on synthetic data, not a production application or a release of any private workbook or service. Scenario outcomes are not forecasts or booked revenue.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
