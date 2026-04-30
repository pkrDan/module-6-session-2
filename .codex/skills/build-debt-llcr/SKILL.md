---
name: build-debt-llcr
description: For calculating the Loan Life Coverage Ratio (LLCR) using a rolling PV of remaining CFADS in a financial model.
---

# build -- llcr

## Instructions

### Purpose
Calculate the rolling LLCR (present value of remaining cash flows available for debt service divided by outstanding debt balance) along with a minimum metric over the debt term.

### Timeline
This calculation belongs on a **quarterly** sheet (operations timeline).

---

## LLCR Date Flag

The LLCR uses a date flag that is **shifted one period forward** relative to the senior debt flag:

```
calc[n] llcr_dateflag = {{sen_debt_flag[n+1]}}
```

### Why the shift?

The PV of CFADS calculation works **backwards** from the end of the debt term (see below). At the final debt period `[n]`, the PV calculation references `[n+1]` which is zero (debt has ended). This means the PV at the last debt period only contains that single period's CFADS - it hasn't accumulated the recursive chain. The LLCR ratio at this final period is therefore not meaningful.

By using `sen_debt_flag[n+1]`, the LLCR date flag:
- **Starts one period earlier** than the debt flag (the period before first debt service)
- **Ends one period earlier** than the debt flag (excludes the final debt period)

This ensures the LLCR is only calculated where the PV has accumulated a meaningful forward-looking sum of discounted cashflows.

The flag belongs on the **Time sheet** alongside other timing flags.

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| LLCR date flag (sen_debt_flag shifted forward one period) | Time sheet |
| CFADS restricted to debt term (CFADS * sen_debt_flag) | Debt/Cashflow sheet |
| Senior debt interest rate per period | Debt sheet |
| Senior debt balance (outstanding) | Debt sheet |

---

## Calculations

```
// QUARTERLY TIMELINE

# h_llcr: LLCR

  /// @label Rolling PV of CFADS over debt term
  /// @unit $ 000s
  calc[n] pv_cfads = ({{cfads_term[n+1]}}+{{pv_cfads[n+1]}})/(1+{{sen_debt_int_rate[n+1]}})

  /// @label Rolling LLCR ratio
  /// @unit ratio
  calc[n] roll_llcr = IF({{llcr_dateflag[n]}}=1,{{pv_cfads[n]}}/{{sen_debt_bal[n]}},"na")

  /// @label Minimum LLCR
  /// @unit ratio
  calc minimum_llcr = MINIFS({{roll_llcr[:]}},{{roll_llcr[:]}},">0")
```

---

## How the PV of CFADS Works

The PV calculation is a **backward-recursive** formula that builds up from the end of the debt term:

1. At the last period, `pv_cfads[n+1]` is 0 (no future cashflows), so PV = `cfads_term[n+1] / (1 + rate[n+1])`
2. Each earlier period adds the next period's CFADS to the accumulated PV, then discounts the total back one period
3. This produces a rolling present value of all remaining CFADS from each point forward to the end of the debt term

The discount rate used is the senior debt interest rate, reflecting the cost of senior debt.

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Debt term filtering | Use `IF` with LLCR date flag to return "na" outside valid range |
| Forward-shifted flag | `llcr_dateflag = sen_debt_flag[n+1]` excludes last debt period |
| CFADS restricted to term | Use `cfads_term` (CFADS * sen_debt_flag) not raw CFADS |
| Minimum calc | Use `MINIFS` to exclude zero/text values |
| Backward recursion | PV formula references `[n+1]` to accumulate from end of term |

## Verification

- LLCR should be "na" outside the LLCR date flag period
- PV of CFADS should decrease toward the end of the debt term (fewer future cashflows)
- LLCR should generally be higher than DSCR (it captures all remaining cashflows, not just one period)
- Minimum LLCR is a key covenant metric; typical project finance requires > 1.1x
