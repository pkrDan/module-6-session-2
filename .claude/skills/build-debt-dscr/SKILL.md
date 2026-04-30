---
name: build-debt-dscr
description: For calculating the historic Debt Service Coverage Ratio (DSCR) and associated metrics.
---

## Instructions

### Purpose
Calculate the historic DSCR (cash flow available for debt service divided by debt service) along with minimum and average metrics over the debt term.

### Timeline
This calculation belongs on a **quarterly** sheet (operations timeline).

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| Senior debt flag (1 during debt term) | Time sheet |
| Cash flow available for senior debt service | Cashflow sheet |
| Senior debt service (P+I) | Debt sheet |

---

## Calculations

```
// QUARTERLY TIMELINE

# h_dscr: DEBT SERVICE COVER RATIO

  /// @label 3 month historic DSCR
  /// @unit ratio
  calc[n] dscr_3m_hist = IF({{sen_debt_flag[n]}}=1,{{cf_avail_sen[n]}}/{{sr_debt[n]}},"na")

  /// @label Minimum historic 3 month DSCR
  /// @unit ratio
  calc min_dscr_3m = MIN({{dscr_3m_hist[:]}})

  /// @label Average historic 3 month DSCR
  /// @unit ratio
  calc avg_dscr_3m = AVERAGE({{dscr_3m_hist[:]}})
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Debt term filtering | Use `IF` with debt flag to return "na" outside debt term |
| Division protection | The debt flag naturally excludes periods with zero debt service |
| Min/Average calcs | Excel's MIN/AVERAGE ignore text values ("na") automatically, no need to filter by >0 in this case |

## Verification

- DSCR should be "na" before first debt service and after final repayment
- Minimum DSCR should be the lowest ratio during the debt term
- Average DSCR should reflect mean coverage over the debt term
- Typical project finance requires minimum DSCR > 1.2x
