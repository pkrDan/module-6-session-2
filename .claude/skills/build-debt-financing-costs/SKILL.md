---
name: build-debt-financing-costs
description: For building senior debt financing costs in a project finance model — upfront fee, commitment fee, interest during construction, and the aggregated financing costs total — and capitalising them into project costs.
---

## Instructions

### Purpose
Build the financing-cost block on a senior debt facility. Financing costs are the fees and interest incurred *during construction* on the debt facility. Unlike repayment-period interest (which is expensed), financing costs are **capitalised** into the project's fixed asset base — they are a use of cash during construction and depreciate over the operating life.

The block has four pieces:

1. **Upfront fee** — one-off fee on commitment, paid at financial close
2. **Commitment fee** — periodic fee on undrawn commitment during construction
3. **Interest during construction (IDC)** — interest accruing on drawn debt during construction
4. **Financing costs total** — the sum of the three above (POS), and a sign-switched version for the financial statements

### Timeline
This block belongs on the **debt/financing** sheet under the senior debt section, after the debt balance corkscrew. It uses the construction-period portion of the model timeline and is filtered by construction-period and financial-close-date flags.

---

## Concept Overview

1. **Upfront fee** — fires once on the financial close date: commitment * upfront fee rate * fin-close flag
2. **Commitment fee** — accrues each period on the undrawn portion of the facility, day-counted, restricted to the construction period
3. **IDC** — accrues on the opening senior debt balance at the construction-period margin (a *different* rate from the repayment-period margin), day-counted, restricted to the construction period
4. **Capitalisation** — the three are summed (POS) and the total is added to the fixed asset base and project costs financed. The negative version flows through the construction-period cash flow waterfall

> **Why two different margins**: Most senior debt facilities price construction-period risk separately from operating-period risk. The construction margin is used for IDC and commitment fee; the repayment margin is used for repayment-period interest. They share the same reference rate.

> **Why capitalised, not expensed**: During construction the project has no revenue, so financing costs are added to the cost of the asset and recovered through depreciation (and tax shield) over the operating life. This matches IFRS / GAAP treatment for qualifying assets.

---

## Required Inputs

Add these to the senior debt section of InpC if they don't already exist:

| Input | Label | Unit | Typical value |
|-------|-------|------|---------------|
| Upfront fee rate | Upfront fee rate | % | 0.005–0.015 (0.5%–1.5% of commitment) |
| Commitment fee rate | Commitment fee rate | % | 0.0025–0.01 (0.25%–1.0% per annum on undrawn) |
| Construction-period margin | Construction period margin | % | 0.015–0.030 (above reference rate) |

Example Rhubarb on InpC:

```
  /// @label Upfront fee rate
  /// @unit %
  input upfront_fee_rt = [0.01]

  /// @label Commitment fee rate
  /// @unit %
  input commitment_fee_rt = [0.00875]

  /// @label Construction period margin
  /// @unit %
  input constprd_mrgn = [0.025]
```

> **Adapt for your model**: If any of these already exist (e.g. construction margin reused from debt capacity sizing), reuse the existing input — do not duplicate. The reference rate and commitment amount are also already-required inputs that should exist from earlier debt work.

---

## Required External References

Find these calculations in the existing model:

| Description | Typical Location | Notes |
|-------------|------------------|-------|
| Senior debt commitment | InpC | Total facility size in $ 000s |
| Reference rate | InpC | Base interest rate (e.g. SOFR, SAIBOR) |
| Senior debt balance BEG | Debt/financing sheet | Opening balance — used to accrue IDC. Must be the BEG line, not the closing balance |
| Days in period | Time sheet | Actual days in each model period |
| Day count basis | InpC | Typically 360 or 365 |
| Construction period flag | Time sheet | 1 during construction, 0 otherwise — restricts commitment fee and IDC |
| Financial close date flag | Time sheet | Single-period flag (1 in the financial close period only) — fires the upfront fee |

> **Adapt for your model**: If the model has multiple debt facilities, each facility needs its own financing-cost block referencing its own commitment, balance, margin and rates. The pattern is the same.

---

## Calculations

Place under the Senior Debt section on the financing/debt sheet, after the debt balance corkscrew and after repayment-period interest:

```
## h_upfront_fee: Upfront fee

  /// @label Upfront fee
  /// @unit $ 000s
  calc[n] upfront_fee = {{commitment}}*{{upfront_fee_rt}}*{{fin_close_dt_flag[n]}}

## h_commitment_fee: Commitment fee

  /// @label Senior debt undrawn commitment
  /// @unit $ 000s
  calc[n] undrawn = MAX({{commitment}}-{{debt_bal_beg[n]}},0)

  /// @label Commitment fee
  /// @unit $ 000s
  calc[n] commitment_fee = {{undrawn[n]}}*{{commitment_fee_rt}}*{{days_in_period[n]}}/{{day_count_basis}}*{{const_prd_flag[n]}}

## h_int_dur_const: Interest during construction

  /// @label All-in construction period interest rate
  /// @unit %
  calc all_intrt = {{reference_rate}}+{{constprd_mrgn}}

  /// @label Interest during construction
  /// @unit $ 000s
  calc[n] int_dur_const = {{debt_bal_beg[n]}}*{{all_intrt}}*{{days_in_period[n]}}/{{day_count_basis}}*{{const_prd_flag[n]}}

## h_financing_costs: Financing costs

  /// @label Financing costs POS
  /// @unit $ 000s
  calc[n] financing_costs_pos = {{upfront_fee[n]}}+{{commitment_fee[n]}}+{{int_dur_const[n]}}

  /// @label Financing costs
  /// @unit $ 000s
  calc[n] financing_costs = -1*{{financing_costs_pos[n]}}
```

### Calculation details

- **Upfront fee**: One-off cash outflow at financial close. Use a single-period flag from the Time sheet, not the construction-period flag. The fee is on the **commitment**, not on actual drawings.
- **Undrawn commitment**: Use `MAX(...,0)` to protect against rounding making the difference go negative once the facility is fully drawn.
- **Commitment fee**: Day-counted at an annual rate on the undrawn portion. Stops when construction ends (or when fully drawn — the undrawn calc handles this naturally).
- **All-in construction rate**: Reference rate + construction-period margin. This is **a different rate** from the repayment-period rate — do not reuse the repayment margin here.
- **IDC**: Accrues on the opening (BEG) senior debt balance using the construction rate, day-counted, restricted to the construction period.
- **Financing costs POS**: Simple sum on the calculation sheet, per sign convention.
- **Financing costs (negative)**: Sign-switched version for financial statements.

> **Adapt for your model**: If any of these fees do not apply (e.g. no upfront fee on the facility), set the input rate to 0 rather than removing the calculation — keeps the structure consistent across facilities and avoids breaking downstream references.

---

## Financial Statement Integration

Financing costs are **capitalised** during construction, not expensed. They flow into multiple places:

### Sources & Uses

Each fee is listed individually as a use of cash during construction:

```
/// @label Total uses of cash
/// @unit $ 000s
calc[n] uses_of_cash = SUM(§{{epc_cost[n]}}, {{dev_cost[n]}}, {{upfront_fee[n]}}, {{commitment_fee[n]}}, {{int_dur_const[n]}}§)
```

> **Adapt for your model**: List the three components separately (not the aggregated total) so the S&U statement shows each fee transparently.

### Cash Flow Statement

Wire the **negative** total into the construction-period cash flow waterfall, alongside the senior debt drawdown:

```
/// @label Cash flow available for senior debt
/// @unit $ 000s
calc[n] cf_avail_senior_debt = {{op_cashflow[n]}}+SUM(§{{const_cst[n]}}, {{financing_costs[n]}}, {{senior_debt_drwdn[n]}}§)
```

> **Important**: Use the negative `financing_costs`, not the POS line. The POS line is for capitalisation; the negative line is for the cash flow.

### Balance Sheet — Fixed Asset Base

Capitalise the POS total into the fixed asset balance and the depreciable cost base:

```
/// @label Total capitalised financing cost
/// @unit $ 000s
calc capitalized_fin_cst_tot = SUM({{financing_costs_pos[:]}})

/// @label Fixed asset balance
/// @unit $ 000s
calc[n] fixed_ast_bal = {{fixed_ast_bal_beg[n]}}+{{capex[n]}}+{{financing_costs_pos[n]}}-{{depr[n]}}
```

The capitalised total typically becomes part of the depreciable base, which means depreciation (and the tax shield) recovers it over the operating period.

### Project Costs Financed

The POS total feeds into the total amount the senior debt is sized against:

```
/// @label Total financed
/// @unit $ 000s
calc[n] tot_financed = {{project_cost[n]}}+{{financing_costs_pos[n]}}-{{op_cashflow[n]}}
```

> **Adapt for your model**: The "total financed" base is what the leverage % is applied to in debt sizing. Including financing costs creates a circularity (debt size depends on IDC, IDC depends on debt drawn) — this is normal and resolved by the model solver.

### Equity IRR / Development Cost

The POS total is also typically added back to the equity IRR cashflow as part of total development cost:

```
/// @label Development cost cashflow
/// @unit $ 000s
calc[n] dev_cost_cf = -1*{{senior_debt_drwdn[n]}}+{{financing_costs_pos[n]}}+{{flag[n]}}*{{small_negative_irr_seed}}
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Timing — upfront fee | Single-period flag (financial close date), not construction-period flag |
| Timing — commitment fee & IDC | Construction-period flag only — must go to zero in the operating period |
| Margin — IDC and commitment fee | Use the **construction-period** margin, never the repayment-period margin |
| Balance source for IDC | Opening balance (BEG), not closing balance |
| Undrawn protection | `MAX(commitment - balance_beg, 0)` to handle rounding once fully drawn |
| Sign convention | Each component positive; aggregate POS positive; sign-switched negative for FS |
| Day counting | Annual rate / day count basis * days in period — consistent across IDC, commitment fee, and repayment-period interest |
| Capitalisation | Add the POS total to the fixed asset base; do not expense on the income statement |
| S&U presentation | List the three components individually, not the aggregated total |
| Cash flow placement | Negative total goes into construction-period cash flow waterfall, alongside drawdown |
| Label naming | Prefix with facility name (e.g. "Senior debt") if the model has multiple debt facilities |
| Rate naming | Use a distinct name for the all-in **construction** rate to avoid clashing with the all-in repayment rate |

---

## Verification

- Upfront fee should be non-zero in exactly **one period** (the financial close period) and zero everywhere else
- Upfront fee should equal `commitment * upfront fee rate` in that single period
- Commitment fee should be positive during construction and zero during operations
- Commitment fee should fall to zero (or near zero) once the facility is fully drawn, even if construction is ongoing
- IDC should be zero in the financial close period (no opening balance) and zero throughout the operating period
- IDC should rise as the senior debt balance grows during construction
- All three components should be positive (POS lines) during their respective active windows
- Financing costs total POS should equal the sum of the three components, period by period
- Financing costs (negative) should equal `-1 * POS`, period by period
- Capitalised financing costs total should equal the sum of POS over the construction period
- Fixed asset balance at the end of construction should include the capitalised financing costs
- Sources & Uses total should rise by the amount of financing costs incurred each period
- Higher commitment, fee rates, or construction margin should all increase the total capitalised financing costs
