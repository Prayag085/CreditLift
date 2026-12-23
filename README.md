# CreditLift – Smart Credit Recovery & Financial Planning Platform (Phase 1)

CreditLift is a modern, responsive, local-first fintech web application built to help users understand their credit health, spot potential financial risks, optimize credit utilization, compare affordable repayment strategies, and follow a personalized recovery plan.

> **Phase 1 Boundary & Privacy Notice:** This phase processes demonstration or manually entered figures **locally in your browser (`localStorage`)** using transparent JavaScript rule-based calculations. It does **not** use Python, Machine Learning, external APIs, databases, or official CIBIL/credit bureau integrations.

---

## Tech Stack

- **React 18** + **Vite 6**
- **JavaScript (ES Modules)**, **HTML / JSX**, **Modular CSS**
- **React Router v6** for multi-page navigation
- **Recharts** for interactive financial visualizations
- **Lucide React** for clean UI iconography
- **Browser LocalStorage** for client-side data persistence
- **Node.js built-in test runner (`node --test`)** for unit testing core financial logic

---

## How to Run Locally

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL printed by Vite (typically `http://localhost:5173`).

3. **Run unit tests for financial calculations:**
   ```bash
   npm test
   ```

4. **Create a production build:**
   ```bash
   npm run build
   ```

5. **Preview the production build:**
   ```bash
   npm run preview
   ```

---

## Project Architecture

```text
src/
├── components/
│   ├── charts/        # Custom Recharts tooltip formatter
│   ├── common/        # Badge, Card, EmptyState, Modal, PrivacyBanner, ProgressBar, StatCard, ToastContainer
│   ├── forms/         # Dynamic CreditCardFormList & LoanFormList
│   └── layout/        # AppLayout, collapsible Sidebar, TopNavbar (with notifications)
├── context/
│   └── CreditContext.jsx  # Centralized state, demo mode, LocalStorage persistence, notifications
├── data/
│   ├── demoData.js             # Illustrative demo profile & payment history options
│   └── reportReviewTemplate.js # 6-point credit report discrepancy checklist
├── hooks/
│   └── useCreditMetrics.js     # Memoized selector for summary, risks, repayment plans & recovery tasks
├── pages/
│   ├── LandingPage.jsx
│   ├── Dashboard.jsx
│   ├── FinancialProfile.jsx
│   ├── CreditAnalyzer.jsx
│   ├── UtilizationOptimizer.jsx
│   ├── RepaymentOptimizer.jsx
│   ├── WhatIfSimulator.jsx
│   ├── RecoveryPlan.jsx
│   ├── ReportReview.jsx
│   ├── ProgressTracker.jsx
│   └── LoanReadiness.jsx
├── styles/
│   ├── variables.css  # Design tokens (Navy primary, white/light-gray surfaces, teal/amber/red semantics)
│   ├── global.css
│   ├── layout.css
│   ├── components.css
│   └── landing.css
├── utils/
│   ├── calculations.js          # Core utilization, DTI, budget, paydown & summary functions
│   ├── riskAssessment.js        # Transparent 6-category rule-based credit risk analyzer
│   ├── repaymentOptimizer.js    # Conservative, Balanced, Aggressive & Custom plan generator
│   ├── simulation.js            # What-If current vs simulated comparison engine
│   ├── recommendationEngine.js  # Personalized recovery plan task generator
│   ├── loanReadiness.js         # Educational loan readiness evaluator
│   ├── validation.js            # Form validation (prevents negative & invalid values)
│   ├── formatters.js            # INR/USD currency, compact, percentage & date formatters
│   ├── storage.js               # Safe LocalStorage helper
│   └── __tests__/calculations.test.js
├── App.jsx
└── main.jsx
```

---

## Algorithms & Formulas Implemented

1. **Credit Utilization (`calculations.js`):**
   `Credit Utilization (%) = (Total Credit Card Outstanding / Total Credit Card Limit) × 100`
   - Supports individual card utilization, overall utilization, target paydown calculation (`30%` educational guideline and custom targets), and paydown allocation orders (highest utilization %, highest APR %, or smallest balance).

2. **Debt-to-Income Ratio (`calculations.js`):**
   `DTI (%) = (Existing Monthly EMIs / Monthly Net Income) × 100`

3. **Monthly Repayment Budget (`calculations.js` & `repaymentOptimizer.js`):**
   `Remaining Budget = Monthly Income − Essential Expenses − Existing EMIs − Planned Savings Contribution`
   - **Conservative Plan:** 25% of remaining budget
   - **Balanced Plan:** 50% of remaining budget
   - **Aggressive Plan:** 75% of remaining budget (retains 25% buffer)
   - **Custom Plan:** User-adjustable input/slider with explicit safety & unaffordable warnings

4. **Rule-Based Credit Risk Assessment (`riskAssessment.js`):**
   Evaluates High Credit Utilization, Missed Payment History, Debt Burden (DTI), Recent Hard Inquiries, Credit Mix (secured vs unsecured), and Financial Affordability / Emergency Buffer. Produces severity levels (`critical`, `high`, `moderate`, `low`) and an educational rule index (0–100, **not** a credit bureau score).

5. **What-If Financial Simulation (`simulation.js`):**
   Recomputes utilization, total debt, remaining cash, savings (1-month & 6-month projection), emergency months, and risk flags immediately when scenario sliders change.

6. **Personalized Recommendation Engine (`recommendationEngine.js`):**
   Generates prioritized Weekly/Monthly recovery tasks dynamically tied to the user's specific metrics (highest-utilization card, missed payments, cash deficit, hard inquiries, DTI, emergency fund months).

7. **Loan Readiness Evaluation (`loanReadiness.js`):**
   Evaluates monthly income, existing/projected DTI (including optional prospective new EMI), credit utilization, payment history, post-EMI remaining cash, and hard inquiries.

8. **Credit Report Discrepancy Checklist (`reportReviewTemplate.js`):**
   Guided manual inspection across 6 discrepancy categories with dispute steps, evidence tips, and locally saved status-tracked notes.

9. **Progress Tracking (`ProgressTracker.jsx`):**
   Manual monthly snapshot recording (zero fabricated historical data), month-over-month delta comparison, trend charts, and earned milestones.

10. **Emergency Savings Buffer (`calculations.js`):**
    `Emergency Months = Current Liquid Savings / (Essential Expenses + Existing EMIs)`

---

## Completed Features (Phase 1)

- [x] Public **Landing Page** with hero, live demo shortcut, features, 4-step workflow, benefits, credit education, and About/Privacy/Disclaimer modals.
- [x] **Financial Profile** with dynamic multi-card and multi-loan management, strict validation, currency switcher (INR ₹ / USD $), Demo Mode controls (Load, Reset, Clear Sample), and Reset All Data.
- [x] **Credit Health Dashboard** with optional manually entered score display, KPI grid, income allocation donut chart, card utilization bar chart, debt mix breakdown, priority risks, and recovery progress widget.
- [x] **Credit Health Analyzer** with severity filters, rule citations, explanations, why-it-matters context, and suggested actions.
- [x] **Credit Utilization Optimizer** with 30% educational guideline meter, target preset selector, repayment allocation strategy picker, before-and-after chart, and card breakdown table.
- [x] **Smart Repayment Optimizer** comparing Conservative, Balanced, Aggressive, and Custom plans with interactive slider, affordability checks, and safety warnings.
- [x] **What-If Simulator** with quick scenario presets, 4 dynamic sliders, side-by-side comparison table, deltas, and impact chart.
- [x] **Personalized Credit Recovery Plan** with tailored task generation, priority/cadence/status filters, checkboxes, and completion persistence.
- [x] **Credit Report Error Review** with 6-point checklist, dispute guidance, and status-tracked local note log.
- [x] **Progress Tracker** with 1-click profile capture, manual monthly snapshot form, trend charts, delta cards, earned milestones, and delete support (no fabricated history).
- [x] **Loan Readiness Checker** with optional prospective EMI stress tester, factor cards, concerns list, and preparation steps.
- [x] Collapsible desktop sidebar, responsive mobile drawer navbar, dynamic alerts/notifications popover, toast notifications, empty states, and privacy banners.

---

## Testing Checklist

- [x] `npm test` passes all 10 unit tests covering utilization, target paydown, DTI, budget formula, card allocation, demo profile metrics, risk assessment, repayment plans, What-If simulation, personalized recommendations, loan readiness, and validation.
- [x] `npm run build` completes without errors or broken imports.
- [x] `npm run dev` serves the application cleanly.
- [x] All routes navigate accurately between Landing Page and all 10 dashboard pages.
- [x] LocalStorage persists profile, preferences, repayment selection, recovery task completion, report review checklist/notes, progress snapshots, and read notifications across refreshes.
- [x] Demo Mode clearly labels sample data and supports Load, Reset, and Clear actions.
- [x] Responsive design verified across desktop, tablet, and mobile breakpoints.

---

## Limitations & Phase 2 ML Integration Points

### Phase 1 Limitations
- Does not connect to live credit bureaus (CIBIL, Experian, Equifax, CRIF) or bank accounts.
- Does not store data in a server-side database or support user authentication across devices.
- Repayment payoff estimates reflect simplified principal reductions (excluding future compounding interest or new spends).
- Rule-based indicators are educational heuristics and do not reproduce proprietary bureau scoring algorithms.

### Ready for Phase 2 Integration
Because business logic is cleanly decoupled inside `src/utils/` and exposed through `src/hooks/useCreditMetrics.js`, Phase 2 can cleanly swap or augment:
- `riskAssessment.js` → REST call to a **Python / Java Spring Boot + ML (e.g., Random Forest)** risk classification endpoint.
- `storage.js` → Authenticated API persistence backed by a relational database (e.g., MySQL/PostgreSQL).
- `repaymentOptimizer.js` → Interest-aware amortization & optimization solver incorporating card APRs and loan tenures.
- `loanReadiness.js` → Historical model-informed readiness estimates with explainable feature importance.

---

## Phase 2 — Machine Learning Integration (Completed)

CreditLift now includes a **trained Random Forest Classifier** backend (`ml-backend/`) integrated into the existing React app via the new **ML Risk Analyzer** page (`/ml-risk`).

- **Dataset:** UCI Default of Credit Card Clients (Taiwan, 2005 — 29,944 cleaned records; `ID` and `SEX` excluded). See [ml-backend/dataset/README.md](ml-backend/dataset/README.md).
- **Model & Real Metrics:** Balanced tuned Random Forest (`class_weight="balanced_subsample"`) — 5-fold CV ROC-AUC `0.7824 ± 0.0066`, holdout ROC-AUC `0.7664`, Higher-Risk Recall `54.26%`, F1 `0.5293`, Accuracy `78.64%`. See [ml-backend/README.md](ml-backend/README.md).
- **Backend Endpoints:** `GET /health`, `GET /model-info`, `POST /predict-credit-risk` (CORS configured for Vite).
- **Run Both Services:**
  ```bash
  # Terminal 1 — FastAPI ML Backend
  cd ml-backend
  pip install -r requirements.txt
  python -m uvicorn app.main:app --reload --port 8000

  # Terminal 2 — React + Vite Frontend
  npm run dev
  ```
- All Phase 1 pages, LocalStorage persistence, Demo Mode, and local JavaScript financial algorithms remain intact and independent.
