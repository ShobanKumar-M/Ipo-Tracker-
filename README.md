# Mainboard IPO Intelligence & Subscription Dashboard (2026 PRO)

A single-file, zero-build analytical dashboard (`index.html`) for screening Indian **Mainboard IPOs** on BSE and NSE. It combines strict quantitative gating rules, a live background subscription sync engine, Red Herring Prospectus (RHP) de-leveraging simulations, a 1,000-trial Monte Carlo listing price model, and an offline-capable HTML table ingestion tool inside a dark Glassmorphism 2.0 interface.

---

## Key Features

- **Single-File Architecture:** Runs directly in any modern web browser with zero backend servers or build tooling required.
- **Strict Mainboard-Only Gatekeeper:** Automatically excludes all SME IPOs and filters out issues failing minimum demand or lot-profit criteria.
- **Left-Side In-Column Accordion Deck:** All six analytical modules expand and collapse vertically inside the left navigation deck with toggleable up/down chevron indicators.
- **Live Background Sync Engine:** Polls Chittorgarh subscription and summary pages every 45 seconds (plus automatic refresh on tab focus) with configurable CORS relay failover, `AbortController` timeouts (8s), truthful diagnostics logging, and `localStorage` caching.
- **RHP Restated Financials & "Profit After Debt" Simulator:** Interactive sliders for debt repayment allocation and borrowing interest rates calculate pro-forma post-issue PAT, diluted EPS, and debt-to-equity ratios.
- **Forensic RHP Auditor & Monte Carlo Engine:** Rule-based prospectus scoring paired with a 1,000-iteration Gaussian simulation displaying Bear ($P_{10}$), Median ($P_{50}$), and Bull ($P_{90}$) listing price bands alongside retail allotment lottery odds.
- **Subscription Trajectory Visualization:** Interactive Chart.js curve tracking Day 1, Day 2, and Day 3/Total subscription multiples for the top 6 Mainboard IPOs against a dashed $100\times$ benchmark line.
- **Manual Quick Edit & Raw HTML Scraper:** Edit subscription/GMP values directly on any card, or paste raw HTML tables to parse and update records immediately.
- **Instant Search & CSV Export:** Real-time filtering by IPO name, status, or trend, plus one-click export to `mainboard-ipo-screen-2026-YYYY-MM-DD.csv`.
- **Clean, Silent UI:** No audio APIs, external sound assets, or blocking browser `alert()` dialogs (uses non-blocking toast notifications).

---

## Screening Rules & Evaluation Logic

### 1. Primary Screening Gatekeeper (`Qualified` vs. `Excluded / Audit`)
An IPO qualifies only when **all three** conditions evaluate to true:

| Rule | Criterion | Calculation / Check |
| :--- | :--- | :--- |
| **Rule 1: Category** | Mainboard only | Excludes all SME IPOs unconditionally |
| **Rule 2: Demand** | Total subscription $\ge 100\times$ | Verified against Day 3 / Total combined BSE+NSE multiple |
| **Rule 3: Lot Profit** | Estimated profit per lot $> ₹500$ | $\text{Estimated Profit} = \text{GMP} \times \text{Market Lot Size}$ |

> **Audit Reference Case — Bombay Coated and Special Steels Ltd.:**  
> Upper Price: ₹82 | GMP: ₹10 | Lot Size: 182 shares  
> $\text{Estimated Profit per Lot} = ₹10 \times 182 = ₹1,820$ ($> ₹500$, passes)  
> Subscription: $3.98\times$ (Day 2) / $63.89\times$ (Day 3) ($< 100\times$, fails)  
> **Result:** Correctly placed under **Excluded / Audit Filter**.

### 2. Upcoming & Rules Checklist (4-Point Scoring)
Upcoming and open Mainboard IPOs are evaluated across an additional balance sheet criterion:

- **Mainboard Category:** Issue must belong to Mainboard.
- **Subscription Hurdle:** Projected or live total subscription $\ge 100\times$.
- **Lot Profit Threshold:** $\text{GMP} \times \text{Lot Size} > ₹500$.
- **Debt / Moat Health:** Debt repayment allocation $\ge 40\%$ **or** post-issue Debt-to-Equity ratio $< 1.0\times$.

**Verdict Badges:**
- `VERIFIED APPLY (4/4)` — Passes all four rules.
- `DAY 3 CONFIRM (3/4)` — Passes fundamentals, category, and profit, but awaits Day 3 subscription crossing $100\times$.
- `SPECULATIVE (2/4)` — Passes Mainboard and profit hurdle, but fails demand/debt checks.
- `AVOID (RULE FAIL)` — Fails critical screening thresholds.

---

## Dashboard Modules (Left Navigation Deck)

1. **Qualified IPOs ($\ge 100\times$ & $> ₹500$):** Displays Mainboard issues passing all primary gatekeeper rules, including Day 1/Day 2/Total multiples, upper price band, GMP trend, lot profit, and velocity surge badges.
2. **Upcoming & Rules Checklist:** Lists open, allotment-stage, and listing-day Mainboard IPOs with prominent **Price Band**, **Lot Size** (with minimum lot investment), **GMP** (% gain), **Estimated Profit** formula, 4-point checklist score, and strategic guidance.
3. **RHP Financials & Debt Simulator:** Displays Restated Consolidated Financials (FY25, FY26, Q1 FY27), margins (EBITDA %, PAT %, RoNW), valuation metrics (Pre-issue P/E vs. Industry P/E, Pre-EPS, Pre-D/E, EV/EBITDA), and interactive sliders for debt-reduction impact.
4. **AI RHP & Monte Carlo Sim:** Runs a rule-based forensic RHP audit alongside a 1,000-trial normal-distribution histogram projecting listing day outcomes ($P_{10}$, $P_{50}$, $P_{90}$) and estimated retail lottery allotment probability.
5. **Excluded / Audit Filter:** Full transparency log showing every disqualified Mainboard issue and its exact failure reason.
6. **All Mainboard (2026):** Unified view of every tracked Mainboard IPO in the dataset.

---

## Profit After Debt & Simulation Formulas

The **RHP Financials & Debt Simulator** computes de-leveraging impact using the standard Indian domestic corporate tax rate ($T = 25.17\%$ under Section 115BAA):

$$\text{Gross Annual Interest Savings} = D_{\text{repay}} \times i$$

$$\text{Net Annual PAT Expansion} = \text{Gross Annual Interest Savings} \times (1 - T)$$

$$\text{Post-Issue Pro-Forma PAT} = \text{PAT}_{\text{base}} + \text{Net Annual PAT Expansion}$$

$$\text{Post-Issue Diluted EPS} = \frac{\text{Post-Issue Pro-Forma PAT}}{\text{Pre-Issue Shares} + \text{Fresh Issue Shares}}$$

$$\text{Post-Issue Debt-to-Equity} = \frac{\max(0,\; \text{Total Debt} - D_{\text{repay}})}{\text{Base Net Worth} + (\text{Fresh Issue Shares} \times \text{Upper Price})}$$

---

## Baseline Dataset (Verified Dec 28, 2026)

### Mainboard IPO Summary 2026 (Baseline)
| Metric | Value | Notes |
| :--- | :--- | :--- |
| Mainboard Listed | **134** | FY 2026 cumulative |
| Upcoming / Ongoing | **7** | Active pipeline |
| Gain on Listing | **85** | $63.4\%$ win rate |
| Loss on Listing | **49** | $36.6\%$ loss rate |
| IPOs in Gain | **95** | As on Dec 24, 2026 |
| IPOs in Loss | **39** | As on Dec 24, 2026 |

### Pre-Loaded Tracked IPOs
- **Mainboard Screen:** Atomberg Technologies Ltd., Anjali Labtech Ltd., Oswal Cables Ltd., Supreet Chemicals Ltd., Carlsberg India Ltd., Krishna Buildspace Ltd., Sagar Defence Engineering Ltd., and Bombay Coated and Special Steels Ltd. (audit reference).
- **Upcoming / Open Checklist:** Oswal Cables Limited, Transline Technologies Limited, Shriram Food Industry Limited, Supreet Chemicals Limited, and Anjali Labtech Limited.
- **RHP Financials Dataset:** Oswal Cables Limited, Shriram Food Industry Limited, Anjali Labtech Limited, Supreet Chemicals Limited, and Bombay Coated and Special Steels Limited.

---

## Live Auto-Sync Architecture

When opened, the dashboard attempts to fetch live data from:
- **Subscription Report:** `https://www.chittorgarh.com/report/ipo-subscription-status-live-bidding-data-bse-nse/21/`
- **Summary Dashboard:** `https://www.chittorgarh.com/ipo/ipo_dashboard.asp`

### Relay Failover Order
Each request carries an 8-second `AbortController` timeout and falls through in order:
1. Optional **Custom Proxy / Google Apps Script Web App URL** (stored in `localStorage`)
2. `https://api.allorigins.win/get?url=...` (JSON wrapper)
3. `https://corsproxy.io/?url=...`
4. `https://api.codetabs.com/v1/proxy?quest=...`

### Header-Aware HTML Parser
- Dynamically inspects `<thead>` column titles (`Company`/`IPO Name`, `Total`, `Closing`, `As on`/`Updated`) so date columns are never misread as subscription multiples.
- Skips rows containing SME identifiers.
- Updates matching existing records **and** automatically inserts newly launched Mainboard IPOs (up to 40 tracked records).
- Refreshes the 6 executive summary cards when summary HTML is matched.

### Local Storage Keys
| Key | Purpose |
| :--- | :--- |
| `mainboard_ipo_live_state_v2` | Persists summary stats, Mainboard IPO list, and upcoming checklist |
| `mainboard_ipo_custom_proxy_v2` | Stores the optional custom CORS relay / Google Apps Script URL |

Click **Reset Cache to Verified Dec 2026 Seed** inside the **Diagnostics** modal at any time to restore baseline records.

---

## Guaranteed 24x7 Sync Setup (Free Google Apps Script Relay)

Because browsers enforce CORS restrictions and Cloudflare often blocks free public proxies, deploying a personal Google Apps Script Web App gives reliable automated background updates every 45 seconds:

1. Go to [script.google.com](https://script.google.com) and create a new project.
2. Paste the following snippet (also available via **Copy Script** inside the dashboard's **Diagnostics** modal):

```javascript
function doGet(e) {
  var target = e.parameter.url || 'https://www.chittorgarh.com/report/ipo-subscription-status-live-bidding-data-bse-nse/21/';
  var resp = UrlFetchApp.fetch(target, {
    muteHttpExceptions: true,
    headers: { 'User-Agent': 'Mozilla/5.0' }
  });
  return ContentService.createTextOutput(resp.getContentText())
    .setMimeType(ContentService.MimeType.TEXT);
}
```

3. Click **Deploy -> New deployment -> Web app**.
4. Set **Execute as:** `Me` and **Who has access:** `Anyone`.
5. Copy the generated Web App URL and append `?url=` at the end:  
   `https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec?url=`
6. In the dashboard, click **Diagnostics**, paste the URL, and click **Save & Test**.

### Offline Alternative (Scraper Input)
If you prefer manual updates, click **Scraper Input** in the top bar, paste raw HTML from the Chittorgarh Mainboard subscription table (or full page source), and click **Parse & Update Dashboard**.

---

## Tech Stack & Dependencies

All external libraries load via CDN directly inside `index.html`:

| Library | Source | Role |
| :--- | :--- | :--- |
| **Tailwind CSS** | `cdn.tailwindcss.com` | Glassmorphism 2.0 layout, dark theme, responsive grid |
| **Lucide Icons** | `unpkg.com/lucide@latest` | Crisp vector UI icons and accordion chevrons |
| **Chart.js** | `cdn.jsdelivr.net/npm/chart.js` | Day 1–3 trajectory line chart & Monte Carlo histogram |

---

## Quick Start & Deployment

### Local Usage
1. Download or save `index.html` locally.
2. Double-click `index.html` to open it in Chrome, Edge, Safari, or Firefox.

### Free Public Hosting (Zero Config)
- **Netlify Drop:** Visit [app.netlify.com/drop](https://app.netlify.com/drop) and drag the folder containing `index.html` to get an instant HTTPS URL.
- **GitHub Pages:** Push `index.html` to a repository, open **Settings -> Pages**, choose your branch (`main`), and save.
- **Cloudflare Pages / Vercel:** Upload the folder as a static site with no build command and output directory set to `/`.

### Recommended Project Structure
```text
mainboard-ipo-dashboard/
├── index.html   # Complete self-contained production application
└── README.md    # Documentation, rules specification & deployment guide
```

---

## Important Notices & Disclaimer

- **SEBI Advisory (Dec 16, 2026):** Chittorgarh discontinued live IPO GMP display following SEBI's advisory. Subscription counts continue to sync live; GMP figures should be sourced from secondary trackers or updated using the card **Edit** button.
- **Informational Use Only:** This tool is strictly for analytical tracking and educational evaluation. Always verify final price bands, lot sizes, financials, and bidding statuses against the official SEBI Red Herring Prospectus (RHP), NSE/BSE filings, and registered broker disclosures before investing.
