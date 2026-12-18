# Goal Investor

**Start small. Grow big.** — A student-friendly, single-file web app that turns everyday financial goals and spare UPI change into clear SIP plans, habit streaks, and simple portfolio insights.

> **Note:** This app does not invest money. It only simulates calculations and tracks the investments you manually enter from other apps. For learning purposes only—not financial advice.

---

## The Problem (Paytm Investments & Wealth)

Millions of students and first-time earners in India use Paytm every day for UPI payments—buying chai, paying canteen bills, or booking tickets—yet very few take the step into **Paytm Investments and Wealth**. Common blockers include:

- **High perceived complexity:** Financial terms like CAGR, asset allocation, and SIP compounding feel intimidating to beginners.
- **No connection to daily life:** Investing feels abstract rather than tied to tangible student goals like a laptop, bike, trip, or emergency fund.
- **Low repeat engagement:** Users rarely open wealth tabs unless they can see everyday progress, small wins, and how spare change adds up over time.

**Goal Investor** demonstrates a beginner-first onboarding flow that turns routine UPI spends into micro-investments, explains risk in plain language, and keeps users engaged with live goal progress and streaks—driving more first-time investors, higher daily engagement, and more repeat mutual fund transactions.

---

## Features

- **1. Tappable Goal Cards:** Quick presets for *Laptop*, *Bike*, *Trip*, *Emergency Fund*, or a custom *Other Goal* that auto-fill the calculator.
- **2. SIP Calculator with Inflation Adjustment:** Computes the exact monthly SIP needed (standard monthly compounding) with an editable yearly inflation toggle (`6%` default), side-by-side *Price today* vs. *Future price*, and an interactive Chart.js growth chart.
- **3. Find My Risk Level Quiz:** A 3-question check (investment horizon, reaction to a 10% drop, income stability) that recommends Low (`8%`), Medium (`12%`), or High (`15%`) risk and updates the slider automatically.
- **4. UPI Payment Simulator & Round-Up Projection:** Rounds payments up to the next `₹10` (e.g., `₹143 → ₹150`, saving `₹7`), animates a live Piggy Balance, includes a quick *Add 5 sample payments* demo button, and projects 1, 3, and 5-year round-up SIP growth on a Chart.js line graph.
- **5. Goal Progress Dashboard & "What if?" Slider:** Tracks saved amount vs. goal target with a progress bar and estimated completion date, plus an instant `₹0–₹2,000/month` top-up slider showing how many months earlier you can finish.
- **6. My Investments Tracker:** Manual portfolio tracker (One-time and Monthly SIP modes) stored in `localStorage` with:
  - Total invested, current value, and profit/loss in `₹` and `%`
  - Yearly growth rate (CAGR for lump sums, iterative bisection solver for Monthly SIPs) compared against a `7%` Fixed Deposit benchmark (*Better than FD* / *Lower than FD*)
  - Value-weighted portfolio risk meter (`1.0–5.0` across Debt/Liquid, Hybrid, Large Cap, Mid Cap, Small Cap)
  - Chart.js doughnut (allocation by fund type) and bar chart (invested vs. current value)
  - 1, 3, and 5-year SIP continuation projection and a one-click *Copy to Amount saved* goal bridge
  - Responsive desktop table that stacks cleanly into cards on mobile, plus a *Load sample data* option
- **7. Start Early Comparison:** Side-by-side compounding comparison (starting at age 19 vs. age 25 until age 45 at 12%) with Chart.js visualization.
- **8. Streaks & Badges:** Monthly investing streak counter persisted in `localStorage` with unlockable badges (*First Step*, *Consistent Investor*, *Wealth Builder*).
- **9. Learn Basics & Paytm Impact:** Bite-sized explainers for SIP, compounding, and risk, plus a summary of how goal-based habits grow platform adoption.
- **UX & Accessibility:** Single self-contained `index.html` file, Indian rupee number formatting (`en-IN`, e.g. `₹1,20,000`), Paytm-inspired light-blue/white design with dark mode toggle, sticky section-jump navigation menu, smooth scrolling, and mobile-friendly layouts.

---

## Real-World Data Integration

This prototype runs completely client-side using manual entry and `localStorage` for demonstration. A real production product would integrate with India's **Account Aggregator (AA)** framework to fetch live, user-consented mutual fund holdings, bank balances, and UPI transaction feeds automatically.

---

## Running Locally

Because everything lives in a single `index.html` file, you can open `index.html` directly in any modern browser or serve the repository root with any static file server.
