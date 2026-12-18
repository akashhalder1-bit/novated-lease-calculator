readme_content = """# Novated Lease Calculator Australia

A web-based financial comparison tool for Australians evaluating whether to take out a **novated lease**, finance a vehicle with a **car loan**, or **keep their current car**.

🔗 **Live Demo:** [purplepickle1.github.io/novated-lease-calculator](https://purplepickle1.github.io/novated-lease-calculator/)

---

## Overview

Choosing between a novated lease, a traditional car loan, and holding onto an existing vehicle involves more than comparing monthly payments. This calculator models **Australian income tax**, the **Medicare levy**, **Fringe Benefits Tax (FBT)**, **residual payments**, **resale values**, and the opportunity cost of **home loan offset accounts** over a 1–5 year comparison period.

---

## Features

- **Side-by-Side Scenario Comparison** — Compare **Novated Lease**, **Car Loan**, and **Keep Current Car** on both a *net economic cost* basis and an *ongoing monthly cash-flow* basis.
- **Salary & Tax Impact Breakdown** — Calculates take-home pay before and after packaging, estimated annual tax savings, effective fortnightly lease cost, pre-tax/post-tax split, and taxable salary after packaging.
- **FBT & Residual Modelling** — Supports **EV**, **Petrol**, **Diesel**, **Hybrid**, and **PHEV** vehicle types, handling:
  - Assumed FBT exemption for eligible EVs (with a reminder to confirm eligibility and reportable fringe benefit impacts).
  - 20% statutory FBT method and estimated Employee Contribution Method (ECM) for non-exempt vehicles.
  - Automatic or manual residual base (ex-GST) and residual payment calculations.
- **Flexible Running Costs** — Toggle whether running costs are bundled into your novated lease quote or entered separately (paid pre-tax or post-tax).
- **Home Loan Offset Impact** — Optional offset modelling (*Simple* or *Detailed*) to capture mortgage interest savings or costs from incremental cash-flow differences relative to keeping your current car.
- **Current Vehicle Baseline** — Compare against your existing car's market value, expected future resale value, and annual running costs (*Simple* or *Detailed*).
- **Detailed Cost Breakdown** — Interactive scenario switcher showing itemized deductions, tax savings, residual payments, future resale proceeds, and mortgage interest adjustments.

---

## Inputs Guide

| Section | Key Inputs |
| --- | --- |
| **Personal Finances** | Annual gross salary (`$`), lease and comparison period (`1–5 years`) |
| **New Vehicle** | Vehicle type (`EV`, `Petrol`, `Diesel`, `Hybrid`, `PHEV`), drive-away price (`$`), FBT base value (`$`), automatic or manual future resale value |
| **Novated Lease Quote** | Total quoted payroll deduction (`$`, combined pre-tax and post-tax), frequency (`Fortnightly` or `Monthly`) |
| **Running Costs** | Included in quote (`Yes`/`No`), automatic or manual residual base (ex-GST) and residual payment |
| **Home Loan Offset** | On/Off toggle, calculation method (`Simple` / `Detailed`), home loan interest rate (`%`) |
| **Car Loan** | Annual interest rate (`%`), cash deposit (`$`) — assumes monthly repayments with no balloon payment or extra loan fees |
| **Current Vehicle** | Current market value (`$`), expected future resale value (`$`), annual running costs (`Simple` / `Detailed`) |

> **Tip:** When entering your novated lease quote, enter the **combined pre-tax and post-tax payroll deduction** rather than the provider's estimated take-home-pay reduction.

---

## Calculation Assumptions

- **Income Tax & Medicare Levy:** Uses Australian resident progressive income tax rates for **2026–27** with a simplified fixed **2%** Medicare levy.
- **FBT Treatment:** Non-exempt vehicles use the **20% statutory FBT method** and estimated employee contributions (ECM). Eligible EVs are assumed to qualify for the FBT exemption.
- **Default Vehicle Values:**
  - FBT base value defaults to the drive-away price less **$3,000** in estimated on-road costs.
  - Residual calculation base defaults to drive-away price less **$3,000**, excluding **10% GST**.
- **Home Loan Offset:** Approximates interest monthly using constant interest rates and does not model full mortgage amortisation.
- **Car Loan & Current Car:** Assumes no balloon payment or additional loan fees on the car loan, and no outstanding finance on the current vehicle (sold at current market value if replaced).

---

## Limitations & Disclaimer

> **For indicative financial planning estimates only.** This tool is not financial, tax, or legal advice.

The model excludes:
- GST adjustments
- HELP / student loan repayments
- Reportable fringe benefit effects on income-tested obligations
- Tax offsets, Medicare levy reductions, and Medicare levy surcharge
- Financing fees not included in the quoted lease deduction
- Any unoffset employer FBT liability

Always confirm actual deductions, residual payments, EV FBT eligibility, and tax treatment with your lease provider or a qualified financial adviser before making a financial decision.

---

## License

Add your preferred license here (e.g., MIT).
"""

with open("README.md", "w", encoding="utf-8") as f:
    f.write(readme_content)

print("README.md created successfully.")
