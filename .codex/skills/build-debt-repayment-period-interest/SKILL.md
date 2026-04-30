---
name: build-debt-repayment-period-interest
description: For calculating repayment period interest on senior debt and wiring it into the income statement and cash flow waterfall.
---

## Instructions

### Purpose
Calculate the interest charged on senior debt during the repayment (operating) period. This is distinct from interest during construction (IDC), which is capitalised into project costs. Repayment period interest is an expense on the income statement and a debt service cash outflow below CFADS in the cash flow waterfall.

### Timeline
This calculation belongs on the **debt/financing** sheet under the senior debt section. It uses the model's hybrid or quarterly timeline and is filtered by the loan life / repayment period flag.

---

## Concept Overview

1. **All-in repayment period rate** — reference rate + repayment period margin (should already exist from debt capacity calculation)
2. **Interest calculation** — opening debt balance * all-in rate * days in period / day count basis, filtered to the repayment period only
3. **Sign switch** — interest is calculated as a positive value, then inverted for the financial statements
4. **Integration** — the negative interest feeds into Profit before tax on the income statement, and into the cash flow waterfall *below* CFADS (not inside it)

> **Why below CFADS**: Repayment period interest is a **debt service** item. CFADS represents cash available *to service* debt. Including interest inside CFADS would distort the DSCR calculation by netting debt service against the cash meant to cover it.

---

## Required Inputs

No new InpC inputs are needed. This calculation reuses existing senior debt assumptions:

| Input | Label | Unit | Notes |
|-------|-------|------|-------|
| Reference rate | Reference rate | % | Already exists as a senior debt facility input |
| Repayment period margin | Repayment period margin | % | Already exists from debt capacity assumptions |
| Day count basis | Day count basis | days | Already exists as a senior debt facility input |

> **Adapt for your model**: If the model does not yet have a debt capacity calculation, the repayment period margin and reference rate may need to be created. Check the existing senior debt facility inputs first.

---

## Required External References

Find these calculations in the existing model:

| Description | Typical Location | Notes |
|-------------|------------------|-------|
| All-in repayment period interest rate | Debt/financing sheet | Reference rate + repayment period margin. Should already exist from the debt capacity calculation |
| Senior debt balance BEG | Debt/financing sheet | Opening balance of the senior debt facility for each period |
| Days in period | Time sheet | Actual days in each model period |
| Day count basis | InpC | Typically 360 or 365 |
| Repayment period flag | Time sheet | Running flag that is 1 during the senior debt loan life. This is the same flag used in the debt capacity calculation — reuse it |

> **Adapt for your model**: If the model has multiple debt facilities, each facility needs its own interest calculation referencing its own balance and margin. The pattern is the same for each.

---

## Calculations

Place under the Senior Debt section on the financing/debt sheet, after the debt balance and before financing costs:

```
## h_rpmt_prd_int: Repayment period interest

  /// @label Senior debt repayment period interest POS
  /// @unit $ 000s
  calc[n] rpmt_prd_int_pos = {{debt_bal_beg[n]}}*{{all_in_rpmt_rt}}/{{day_count_basis}}*{{days_in_period[n]}}*{{rpmt_prd_flag[n]}}

  /// @label Senior debt repayment period interest
  /// @unit $ 000s
  calc[n] sen_debt_rpmt_prd_int = -1*{{rpmt_prd_int_pos[n]}}
```

### Calculation details

- **Interest POS**: The opening balance multiplied by the all-in rate, day-counted for the period, and filtered to the repayment period only. This is positive on the calculation sheet per sign convention.
- **Interest (negative)**: The sign-switched version for use on the financial statements. Negative because it is an expense / cash outflow.
- **Repayment period flag**: Use the loan life flag from the Time sheet, not the general operating period flag. Interest should only accrue while the loan is outstanding.
- **Labels**: Prefix with "Senior debt" to distinguish from other facilities (e.g. shareholder loans, working capital facilities).

---

## Financial Statement Integration

### Income Statement

Wire the negative interest into **Profit before tax**, alongside EBIT. Use a SUM group to preserve placeholder slots for future interest items (e.g. shareholder loan interest):

```
/// @label Profit before tax
/// @unit $ 000s
calc[n] pft_before_tax = {{ebit[n]}}+SUM(§{{sen_debt_rpmt_prd_int[n]}}, {{[Empty cells][n]}}§)
```

> **Adapt for your model**: If there are already items between EBIT and Profit before tax, add the interest reference into the existing SUM group rather than replacing it.

### Cash Flow Statement

Wire the negative interest into the cash flow waterfall **below CFADS**. It is a debt service item and belongs in the line that feeds from CFADS into the next level of the waterfall (typically "Cash flow available for DSRA" or "Cash flow after debt service"):

```
/// @label Cash flow available for DSRA
/// @unit $ 000s
calc[n] cf_avail_dsra = {{cfads[n]}}+SUM(§{{sen_debt_rpmt_prd_int[n]}}, {{[Empty cells][n]}}§)
```

> **Important**: Do NOT wire interest into CFADS itself. CFADS is cash available *before* debt service. Interest is part of debt service and must sit below CFADS in the waterfall. Placing it inside CFADS would distort the DSCR.

### Balance Sheet

No direct balance sheet impact beyond the cash balance movement (which flows through automatically via net cash flow).

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Timing flag | Use the repayment period / loan life flag, not the general operating period flag. Interest stops when the loan matures |
| Sign convention | Calculate positive on the Fin sheet, sign-switch to negative for financial statements |
| CF waterfall placement | Below CFADS, not inside it. Interest is debt service, not operating cash flow |
| IS placement | Between EBIT and Profit before tax |
| Rate source | Reuse the all-in repayment period rate from the debt capacity calculation — do not duplicate |
| Balance source | Use the opening balance (BEG), not the closing balance. Interest accrues on the balance at the start of the period |
| Day counting | Annual rate / day count basis * days in period — consistent with IDC and other interest calculations |
| Label naming | Prefix with the facility name (e.g. "Senior debt") to support multi-facility models |
| SUM groups on FS | Keep SUM groups with placeholder slots for future items rather than simple addition |

---

## Verification

- Interest should be zero in all construction periods and post-loan-life periods
- Interest should be positive (POS line) during the repayment period
- Interest should equal: opening balance * (reference rate + repayment margin) / day count basis * days in period, in each repayment period
- The sign-switched line should be negative during the repayment period
- Profit before tax should be lower than EBIT by the interest amount during operations
- CFADS should be unchanged (interest is below CFADS, not inside it)
- Cash flow available for DSRA should equal CFADS minus the interest (plus any other debt service items)
- Higher reference rate or margin results in higher interest expense
