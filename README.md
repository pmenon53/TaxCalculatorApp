# TaxClarity — Indian Income Tax Calculator (FY 2025-26)

**TaxClarity** is a modern, single-page web application designed for salaried individuals in India to estimate their income tax liability for the financial year **2025-26** (Assessment Year 2026-27). 

It provides an interactive, step-by-step wizard to input salary details, investments, and deductions, offering a real-time, side-by-side comparison between the **Old Tax Regime** and the **New Tax Regime** to help users make the most financially optimal choice.

---

## 🚀 Key Features

* **Interactive Multi-Step Wizard**: A clean 14-step conversational interface that makes tax calculations approachable for non-CAs, complete with a dot-based progress tracker.
* **Live Side-by-Side Comparison**: A sticky preview panel (on desktop) updates in real-time as you enter your details, showing exactly how much you stand to pay and save under each regime.
* **Comprehensive Income Support**: Handles monthly take-home salary, annual bonuses, FD interest, and savings account interest.
* **Smart HRA Exemption Calculator**: Auto-calculates exemptions under Section 10(13A) using the metro (50%) vs. non-metro (40%) rules, basic salary, and rent paid.
* **Old Regime Deductions Support**:
  * **Section 80C**: EPF, PPF, LIC, ELSS, Tuition fees, Home Loan Principal, and NSC (capped at ₹1,50,000).
  * **Section 80D**: Health Insurance premiums for self, family, and parents (with senior citizen threshold adjustments).
  * **Section 80CCD(1B)**: Personal NPS contribution (up to ₹50,000).
  * **Section 80CCD(2)**: Employer NPS contribution (up to 14% of Basic salary).
  * **Section 24(b)**: Home loan interest deduction (up to ₹2,00,000).
  * **Section 80TTA / 80TTB**: Savings and FD interest exemptions (up to ₹10,000 for below 60, ₹50,000 for senior citizens).
* **New Regime Budget 2025-26 Updates**:
  * Implements the updated FY 2025-26 tax slabs (basic exemption up to ₹4,00,000).
  * Standard deduction of ₹75,000.
  * Section 87A rebate for taxable income up to ₹12,00,000 (max rebate ₹60,000) along with **marginal relief** logic.
* **TDS & Refund Tracker**: Compares calculated tax liability against TDS deducted by employers or banks to show if a refund is due or if there is additional tax payable.
* **100% Privacy Focused**: Runs completely client-side in the browser. No cookies, no logins, no backend database — your financial data never leaves your device.

---

## 🛠️ Technology Stack

| Component | Choice |
| :--- | :--- |
| **Framework** | [React](https://react.dev/) (v18.3.1) |
| **Build System & Dev Server** | [Vite](https://vite.dev/) (v6.0.5) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) (v3.4.17) |
| **Typography** | Inter (Google Fonts) |
| **State Management** | React `useState` (Local state only) |

---

## 📂 Repository Structure

```
TaxCalculatorApp/
├── index.html                  # Main HTML Entry Point
├── package.json                # Project dependencies and scripts
├── postcss.config.js           # PostCSS setup for Tailwind CSS
├── tailwind.config.js          # Tailwind styling customizations
├── vite.config.js              # Vite build tool config
├── prd-tax-calculator.md       # Product Requirement Document (PRD) spec
└── src/
    ├── main.jsx                # React App Bootstrap
    ├── App.jsx                 # Wizard Step controller & Global State
    ├── index.css               # Global CSS styles & custom transitions
    ├── taxEngine.js            # Pure functions calculating HRA, Old & New regime tax, Rebates
    ├── constants.js            # Slabs, caps, and limit constants for FY 2025-26
    ├── utils.js                # String/number formatting utility functions
    ├── components/             # Reusable UI components
    │   ├── ProgressBar.jsx     # Step progression indicator
    │   ├── StepWrapper.jsx     # Main grid layout containing forms & Live Preview Panel
    │   ├── TaxPreviewPanel.jsx # Live calculation dashboard
    │   ├── CommonQuestions.jsx # Collapsible FAQ accordion
    │   ├── NumberInput.jsx     # Numeric inputs with dynamic green validation checkmarks
    │   └── ...
    └── results/                # Result-screen sections
        ├── SectionA_Verdict.jsx  # Recommends the optimal regime with exact savings
        ├── SectionB_TaxSummary.jsx # High-level summary of regimes
        └── ...
```

---

## 💻 How to Run the App Locally

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) (version 18 or higher) and `npm` installed.

### 1. Clone & Navigate
If you haven't already, download the project:
```bash
cd TaxCalculatorApp
```

### 2. Install Dependencies
Install all the project packages:
```bash
npm install
```

### 3. Run Development Server
Start the Vite local development server:
```bash
npm run dev
```
Once started, open your browser and navigate to the local URL (usually `http://localhost:5173`).

### 4. Build for Production
To generate the static HTML, CSS, and JS assets for production deployment:
```bash
npm run build
```
The output files will be written to the `dist/` directory.

### 5. Preview Production Build
To test the built production bundle locally:
```bash
npm run preview
```

---

## 📋 Tax Calculations Reference (`FY 2025-26`)

The math powering this calculator is housed in `src/taxEngine.js` and configured via `src/constants.js`. The slabs applied are:

### New Tax Regime Slabs (FY 2025-26)
* Up to ₹4,00,000: **Exempt (0%)**
* ₹4,00,001 to ₹8,00,000: **5%**
* ₹8,00,001 to ₹12,00,000: **10%**
* ₹12,00,001 to ₹16,00,000: **15%**
* ₹16,00,001 to ₹20,00,000: **20%**
* ₹20,00,001 to ₹24,00,000: **25%**
* Above ₹24,00,000: **30%**

### Old Tax Regime Slabs (Below 60 years)
* Up to ₹2,50,000: **Exempt (0%)**
* ₹2,50,001 to ₹5,00,000: **5%**
* ₹5,00,001 to ₹10,00,000: **20%**
* Above ₹10,00,000: **30%**

*(Slabs for Senior Citizens (60–79 years) and Super Senior Citizens (80+ years) are automatically selected based on the user's age group in the wizard).*
