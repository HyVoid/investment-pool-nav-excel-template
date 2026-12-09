# Investment Pool Excel Template, Profit Split Calculator & Fund Unitization NAV Spreadsheet

<img width="1079" height="790" alt="Investment Pool Excel Template and Fund Unitization NAV Dashboard showing live share price, partner ownership percentages, and buyout balances" src="https://github.com/user-attachments/assets/38949e33-2c8f-4f28-b36a-a3edd5c3ed4a" />

<div align="center">

![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel%20365%20%7C%202021%2B-217346)
![Engine](https://img.shields.io/badge/formulas-100%25%20Native%20%7C%20Zero%20Macros-informational)
![Privacy](https://img.shields.io/badge/privacy-100%25%20Local%20Offline-critical)
![Guarantee](https://img.shields.io/badge/guarantee-30--Day%20Money--Back-success)

**Split shared investment profits fairly—even when partners deposit or withdraw cash on different dates.**

</div>

A plug-and-play Microsoft Excel investment pool tracker, shared portfolio profit-split calculator, and automated Net Asset Value (NAV) unitization workbook. Built for friends-and-family funds, investment clubs, real estate syndicates, co-investors, and trading groups who need accurate unitized accounting in a local `.xlsx` file—without recurring cloud fund administration fees or third-party data uploads.

By applying mutual-fund share pricing to a repeatable copy-paste Excel ledger, the workbook calculates **NAV per unit**, locks in early investors' prior gains, prevents unfair dilution on late deposits, and updates every partner's exact buyout value automatically using native dynamic array formulas (zero VBA macros).

- **Try the workflow:** [Open the interactive browser trial experience](https://hyvoid.github.io/investment-pool-nav-excel-template/) — Explore a representative unitization workflow with sample deposits, market changes, and partial buyouts in your browser. This experience demonstrates the problem-solving process; it does not include the full ledger, saving, or reporting capabilities of the Excel workbook.
- **Use the Excel workbench:** [Get the Core Excel Workbook (One-Time Purchase · 30-Day Guarantee)](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_hero_cta) — Download the complete offline `.xlsx` workbook for live pool accounting across unlimited periods and pools.

---

## Browser Trial vs. Core Excel Workbook at a Glance

This product is offered as one **Core Edition** Microsoft Excel workbook (`.xlsx`), paired with an online **GitHub Pages browser trial experience** so you can inspect the unitization math before downloading. The browser experience walks through a representative calculation flow; all real pool tracking, reusable ledgers, and permanent local records take place in the Excel workbook.

| Capability / Component | Browser Trial Experience (GitHub Pages) | Core Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring how NAV unitization handles staggered cash flows | Running ongoing, audit-ready accounting for a real investment pool |
| **Delivery / Format** | Browser-based interactive walkthrough | Native local `.xlsx` file (Excel 365 / 2021+, Windows & macOS) |
| **Privacy & Offline Use** | Runs in browser for testing (use synthetic numbers only) | **100% local offline Excel**; sensitive partner data stays on your device |
| **Save & Reuse Across Pools** | Session-only demonstration; no persistent ledger | Save locally and reuse across unlimited pools and tax years |
| **NAV Unitization Engine** | Representative web demonstration of unit issuance & pricing | **Full automated dynamic-array engine** (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) |
| **Chronological Transaction Ledger** | Guided sample entries | Copy-paste ledger for deposits, withdrawals, and valuation checkpoints with zero formula dragging |
| **Live Partner Dashboard & Cap Table** | Basic illustrative summary | Full live dashboard tracking units, ownership %, net P&L, and exact buyout balances |
| **Reconciliation & Audit Checks** | — | Built-in pool-to-brokerage reconciliation checks and chronological audit trail |
| **Commercial Terms & Access** | Free online walkthrough (no signup) | One-time purchase via [Theseus Workshop](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_comparison_cta) · 30-day money-back guarantee |

---

## What It Helps You Track

Whenever co-investors add or withdraw cash at different times, the pool organizer needs a transparent, verifiable answer to one core question: **"Exactly how much is every partner's share worth today?"**

| User Question / Operational Problem | What the Workbook Handles | Result or Decision Supported |
|---|---|---|
| **How do we split profits fairly when partners deposit on different dates?** | Converts each deposit into units using the live share price (NAV) immediately prior to the cash transfer | Locks in early investors' gains and prevents late entrants from diluting existing profits |
| **What is the fair payout when a member requests a partial or full buyout?** | Prices redeemed units at the valuation date's live NAV and adjusts total outstanding units | Produces an exact dollar buyout figure and automatically rebalances remaining ownership % |
| **How much is each partner's stake worth after market gains or drawdowns?** | Recalculates NAV per unit whenever a new brokerage or total account balance is pasted | Live partner-by-partner dollar balance, cost basis, net P&L, and true ownership percentage |
| **How do we add monthly transactions without breaking Excel formulas?** | Uses native dynamic array formulas anchored to structured ledger inputs (zero macros) | Paste new rows with zero formula dragging and eliminate `#REF!` / `#VALUE!` copy errors |
| **How do we hand a clean record to partners or a CPA at year-end?** | Maintains a chronological log of valuation dates, cash flows, unit counts, and reconciliation checks | Transparent capital account history ready for partner updates and external tax preparation |

---

## Quick Start Workflow

The workbook organizes shared portfolio accounting into five repeatable steps:

1. **Configure Pool Setup & Partner Roster**
   Open the `.xlsx` workbook in Microsoft Excel, list your participating partners, set your reporting currency, and establish your initial unit price (for example, `$1.000`).
2. **Paste Initial & Subsequent Deposits**
   For each cash contribution, enter the date, partner name, deposit amount, and the pool's total market value immediately *before* the deposit arrives. Dynamic formulas calculate that day's NAV and issue the exact number of units automatically.
3. **Log Periodic Market Valuations**
   Whenever you review your brokerage, crypto, or bank balance (weekly, monthly, or prior to any cash transfer), paste the updated total portfolio value. Every partner's market value, unrealized/realized P&L, and ownership share refresh immediately.

   <img width="1198" height="790" alt="Automated Investment Pool Ledger showing chronological deposits, market valuations, and partner ownership updates" src="https://github.com/user-attachments/assets/c94542ca-18ff-4b0b-ae54-1c5eb4c1defb" />

4. **Record Partial Withdrawals or Full Buyouts**
   When a partner withdraws cash or exits the pool, enter the pre-withdrawal portfolio value and the withdrawal amount (or redeemed units). The workbook prices the redemption at that day's live NAV and updates the remaining cap table.
5. **Review Reconciliation Checks & Share Partner Summaries**
   Confirm that total partner balances reconcile to your actual brokerage balance, then share clean snapshot updates from the dashboard without exposing fragile calculation tabs.

> **Using the Browser Trial First?** You can test Steps 2–4 with sample deposits, market swings, and partial buyouts in the [interactive browser trial experience](https://hyvoid.github.io/investment-pool-nav-excel-template/). Permanent partner ledgers, brokerage reconciliation checks, and local offline storage require the Core Excel Workbook.

---

## The Business Logic & Methodology

This workbook implements **Unitized Net Asset Value (NAV) accounting**—the same share-pricing framework used by mutual funds, ETFs, and pooled investment vehicles (aligned with [FASB ASC 946](https://www.fasb.org), [IOSCO Valuation Principles](https://www.iosco.org), and [CFA Institute Pooled Vehicle Standards](https://www.cfainstitute.org)).

Instead of tracking fixed percentages of total contributed cash, the pool tracks **units** and a floating **Share Price (NAV)**:

```text
1. Share Price (NAV)   = Pre-Transaction Pool Market Value / Total Units Already Issued
2. Units Issued / Redeemed = Cash Deposited (or Withdrawn) / Current Share Price (NAV)
3. Partner Cash Value  = Partner's Units Held * Current Share Price (NAV)
4. True Ownership %    = Partner's Units Held / Total Pool Units
```

### Worked Example: Staggered Deposits, Market Swings & Partial Buyouts

The illustrative example below demonstrates how unitization preserves fair ownership across five consecutive events:

| Event Entered Into the Ledger | Total Pool Value | Total Units | Auto Share Price (NAV) | Resulting Partner Balances & Ownership |
|---|---:|---:|---:|---|
| **1. Investor A starts pool with $100,000** | $100,000 | 100,000 | **$1.000** | A receives **100,000 units** at $1.000 (**$100,000** · 100.00%) |
| **2. Portfolio grows +30% in the market** | $130,000 | 100,000 | **$1.300** | Units stay 100,000; NAV rises to **$1.300** (A = **$130,000**) |
| **3. Investor B deposits $65,000** | $195,000 | 150,000 | **$1.300** | B buys **50,000 units** at $1.300 (**$65,000** · 33.33%); A keeps **$130,000** (66.67%) intact |
| **4. Market drops -15% the next month** | $165,750 | 150,000 | **$1.105** | NAV drops to **$1.105** (A = **$110,500**; B = **$55,250**—exact -15% change each) |
| **5. Investor A redeems 50,000 units** | $110,500 | 100,000 | **$1.105** | A withdraws **$55,250** (`50,000 * $1.105`); remaining pool rebalances to 50/50 (A = **$55,250**; B = **$55,250**) |

### The Industry Logic Behind Pooled Investment Accounting (and 3 Costly Blind Spots)

> **Core Principle:** Ownership in a fluctuating investment pool must be priced at *market value at the moment cash enters or leaves*—never by historical cumulative dollars contributed.

Most informal investment groups start by dividing each person's total cash put in by the pool's total historical cash (`Your Cash / Total Cash`). That shortcut works only when everyone invests on day one and nobody adds or withdraws cash afterward. Once cash flows stagger across different market prices, three predictable blind spots appear:

1. **Blind Spot 1: Flat Contributed-Cash Dilution (Giving Away Early Profits)**
   - *What happens in practice:* Investor A puts in **$100,000** and grows the pool to **$130,000** (+$30,000 gain). Investor B later joins with **$65,000**, bringing total market value to **$195,000** and cumulative contributed cash to **$165,000**.
   - *Why the common approach fails:* Computing ownership by historical cash (`$65,000 / $165,000 = 39.39%`) ignores that the portfolio already appreciated before Investor B arrived.
   - *The consequence:* Applying `39.39%` to the `$195,000` pool values Investor B's stake at **$76,818**—silently transferring **$11,818** of Investor A's pre-entry profit to Investor B on day one.
   - *How this workbook addresses it:* New cash is priced against the pre-deposit NAV (`$1.300`), issuing Investor B exactly `50,000` units (`33.33%` = `$65,000`) while keeping Investor A's `$130,000` balance fully protected.

2. **Blind Spot 2: The Dip-Buying Loss Subsidy (Penalizing New Cash in a Drawdown)**
   - *What happens in practice:* A **$100,000** pool drops 20% to **$80,000**. A new partner adds **$40,000** to invest during the dip, raising the total pool value to **$120,000** (total historical cash: **$140,000**).
   - *Why the common approach fails:* Under a historical cash split (`$40,000 / $140,000 = 28.57%`), the new entrant absorbs a share of prior losses they were never exposed to.
   - *The consequence:* `28.57% * $120,000` values the new partner's `$40,000` deposit at just **$34,286**—an instant **$5,714** paper loss caused purely by flawed spreadsheet math.
   - *How this workbook addresses it:* Pricing the deposit at the live `$0.800` NAV issues `50,000` units (`33.33%` of `150,000` total units), valuing the new partner's day-one stake at an exact **$40,000**.

3. **Blind Spot 3: The `XIRR` Payout Gap (Return Rate ≠ Dollar Buyout)**
   - *What happens in practice:* Organizers turn to Excel's `XIRR` function to handle irregular cash-flow dates and assume it solves partner accounting.
   - *Why the common approach fails:* `XIRR` outputs a single annualized percentage return; it does not track unit ownership, isolate pre-entry gains per investor, or allocate dollar balances when partners exit partially.
   - *The consequence:* When someone asks to cash out, the organizer still cannot reconcile individual dollar payouts to the brokerage balance without manually reconstructing historical monthly tabs.
   - *How this workbook addresses it:* Every cash event updates an explicit unit ledger tied directly to mark-to-market balances, giving each partner an auditable dollar liquidation value at any checkpoint.

### Why Understanding Mutual Fund Unitization Is Easy — But Applying It Yourself Breaks Down

The four unitization equations look simple on paper, yet maintaining them accurately in a homemade Excel sheet quickly becomes fragile as dates, partners, and cash flows accumulate:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Pre-Money vs. Post-Money Valuation Timing** | Confusing the brokerage balance *before* a deposit with the balance *after* cash settles misprices the NAV and corrupts every subsequent row | Enforces a clear pre-transaction market value input so NAV is locked prior to issuing or redeeming units |
| **Chronological Running Unit Totals** | Dragging cumulative `SUM` formulas down across growing tables frequently causes broken ranges, missed rows, or `#REF!` errors | Uses native dynamic array formulas (`LET`, `LAMBDA`, `FILTER`) that expand automatically as new rows are pasted |
| **Mid-Period Partial Withdrawals** | Manually reducing a partner's percentage after a partial cash-out requires re-normalizing every other partner's weight by hand | Redeems the exact unit count at live NAV and recalculates remaining partner percentages automatically |
| **Multi-Partner Cap Table Synchronization** | Adding a new partner mid-year often forces inserting new columns across multiple historical sheets | Dynamically aggregates unit holdings and net P&L per partner from a single normalized ledger |
| **Brokerage Balance Reconciliation** | Small rounding drifts or omitted valuation checkpoints quietly decouple calculated partner totals from real account cash/equity | Runs continuous reconciliation checks comparing total partner equity against the latest reported pool market value |

### Everyday DIY Spreadsheets vs. Cloud Fund SaaS vs. This Workbook

| Real-World Challenge | DIY Percentage / `XIRR` Sheet | Cloud Fund Admin SaaS | Core Excel Workbook (This Tool) |
|---|---|---|---|
| **Routine Ledger Updates** | Manual column edits and formula dragging as transactions grow | Structured web portals; often overkill for small informal pools | Fixed copy-paste workflow with zero formula dragging |
| **Anti-Dilution Accuracy** | Flat cash ratios misallocate gains/losses across staggered dates | Institutional NAV unitization | Institutional NAV unitization in native Excel |
| **Buyout Calculations** | Requires manually reconstructing historical tabs per exit | Automated, but tied to an ongoing subscription | Instant mark-to-market buyout valuation on the live dashboard |
| **Data Privacy & Control** | Local file, though difficult to audit once formulas drift | Partner names and balances hosted on third-party servers | **100% local offline `.xlsx`**; financial records stay on your machine |
| **Cost Structure** | Free upfront, but prone to disputes and manual cleanup effort | Recurring annual SaaS subscriptions | One-time purchase reusable across unlimited pools and years |

---

## Who Uses It & Supported Scenarios

This workbook is built for hands-on organizers and small groups who need transparent unitized capital accounting without enterprise fund administration overhead:

| Role / Group | Typical Application & Workflow Fit |
|---|---|
| **Friends & Family Pool Organizers** *(Shared Stock / ETF / Crypto Accounts)* | Pool capital with relatives or close friends and share clear, dispute-proof balance snapshots whenever someone tops up or withdraws |
| **Investment Club Treasurers** *(Member Dues & Club Accounting)* | Track uneven monthly contributions, skipped dues, extra deposits, and partial or full member redemptions without manual re-weighting |
| **Small Syndicate & SPV Leads** *(Rolling Closes & Partner Cap Tables)* | Onboard additional backers across staggered closing dates while protecting earlier investors from valuation dilution |
| **Co-Investing & JV Partners** *(Shared Capital Account Ledger)* | Maintain an offline, CPA-ready ledger of uneven capital injections and periodic profit draws |
| **Trading Groups & Emerging Managers** *(Offline Shadow NAV Ledger)* | Track margin contributions and mark-to-market withdrawals alongside Interactive Brokers, Schwab, or exchange statements |

### Scope & Core-Edition Boundaries

To keep the **Core Edition** fast, transparent, and easy to operate, the following scope boundaries apply:

- **Excel Compatibility:** Requires **Microsoft Excel Desktop (Microsoft 365 or Excel 2021+, Windows & macOS)**. Uses modern native dynamic array formulas (`LET`, `LAMBDA`, `XLOOKUP`, `FILTER`) with **zero VBA macros**. Older versions of Excel (2019 and earlier) are not supported.
- **Recommended Pool Scale:** Designed and tested out of the box for **3 to 20 active participants** recording weekly, monthly, or event-driven cash flows and valuations.
- **Manual Offline Valuations:** Total pool market values are entered manually at each valuation or cash-flow checkpoint so the file remains 100% offline with zero external API or brokerage login dependencies.
- **Intentional Core-Edition Exclusions:** Complex institutional fee waterfalls (GP/LP carried interest, preferred return hurdles, high-water marks), side-pocket illiquid asset schedules, and automated multi-currency FX hedging are excluded from this Core Edition.
- **Operational Tool (Not Tax or Legal Advice):** The workbook provides an auditable unit ledger and capital account log. It does not generate formal partnership tax filings (such as IRS Schedule K-1 or IRC Section 704(b) allocations); consult a licensed CPA or tax advisor for statutory tax reporting.

---

## Technical Details

<details>
<summary>Expand technical specifications, formula architecture, and browser trial notes</summary>

### Workbook Architecture & Formula Engine
- **100% Native Excel (Zero Macros):** No VBA, no external add-ins, and no Power Query cloud connections. All calculations run transparently in standard Excel cells so partners or accountants can inspect every formula.
- **Dynamic Array Functions:** Built using `LET`, `LAMBDA`, `XLOOKUP`, and `FILTER` to dynamically spill chronological unit balances, running NAV calculations, and partner-level cap tables without manual row-by-row formula dragging.
- **Data Flow:**
  1. *Setup & Partner Registry* → defines pool metadata, currency, initial unit price, and participant list.
  2. *Chronological Transaction & Valuation Ledger* → records dates, event types (deposit, valuation checkpoint, withdrawal), pre-transaction market values, and partner cash flows.
  3. *Automated Unitization Engine* → calculates pre-money NAV per unit, issues/redeems units per event, and updates cumulative pool units.
  4. *Live Partner Dashboard & Reconciliation View* → aggregates units held, true ownership %, net cash contributed, current buyout balance, net P&L, and total-to-brokerage reconciliation variance.

### Valuation & Rounding Conventions
- **Pre-Money Pricing Rule:** All subscriptions and redemptions are priced against the pool's mark-to-market value immediately *before* the cash movement.
- **Reconciliation Check:** The sum of all partners' individual mark-to-market values is continuously checked against the post-transaction pool total to surface input omissions or timing mismatches immediately.

### GitHub Pages Browser Trial Implementation
- **Purpose & Scope:** The [GitHub Pages trial](https://hyvoid.github.io/investment-pool-nav-excel-template/) is a client-side interactive walkthrough designed solely to illustrate how staggered deposits, market returns, and partial buyouts affect unit counts and NAV.
- **Intentional Omissions:** It does not replicate the full Excel workbook's persistent multi-year ledger, partner reporting layout, brokerage reconciliation checks, or local `.xlsx` file portability. Do not enter real investor data into the browser demo—test with synthetic numbers only.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the workbook or are evaluating whether it fits your pool—including requesting advanced features such as management fees or carried interest waterfalls for a future edition—you can participate through the links below:

- **Questions & workflow fit:** [Ask a question in Community Discussions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & Pro-edition requests:** [Submit a feature or scenario request](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=feature-pro-request.yml) or [share an idea in Discussions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the product bug report form](https://github.com/HyVoid/investment-pool-nav-excel-template/issues/new?template=bug-report.yml)
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy reminder: Share anonymized or synthetic figures only. Never post real investor names, bank account details, brokerage statements, tax documents, or live portfolio balances in public GitHub issues, discussions, or browser demos._

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Fund Unitization & Investment Pool NAV Workbook](https://www.theseusworkshop.com/l/FundUnitizationDashboad?utm_source=github&utm_medium=github_readme&utm_campaign=core_paid&utm_content=readme_about_cta)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If you manage shared capital, personal-versus-entity cash flows, or pooled real estate investments, these adjacent workbooks complement the Investment Pool NAV Tracker:

- [**family-loan-tracker-excel**](https://github.com/HyVoid/family-loan-tracker-excel) — Reconcile long-term informal transfers and accrued interest into a clear current balance when capital is structured as debt rather than equity.
- [**Personal-Business-Dual-Track-Budget-Manager**](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager) — Separate personal and business cash flows into independently tracked tracks to prevent commingled capital.
- [**Real-Estate-Valuation-all-in-one-calculator**](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator) — Evaluate target properties across multiple valuation methods with tax and CapEx modeling before deploying pooled capital.
- [**Multifamily-Value-Add-Acquisition-Model**](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model) — Underwrite multifamily acquisition returns, renovation financing, and operating scenarios for syndicated deals.
- [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) *(Free / Pay What You Want)* — Forecast 16-week rolling cash visibility and upcoming liquidity needs using our zero-macro Excel design style.

---

## License

The documentation, README content, and browser trial source files in this GitHub repository are distributed under the [MIT License](https://opensource.org/licenses/MIT).

The complete **Core Edition Excel Workbook (`.xlsx`)** is a commercial product distributed separately through [Theseus Workshop](https://www.theseusworkshop.com/l/FundUnitizationDashboad) under its product purchase terms and is not covered by the repository's MIT License.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your investment pool accounting clearer, smoother, and more rewarding.
