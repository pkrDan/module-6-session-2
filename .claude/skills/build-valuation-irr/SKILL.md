---
name: build-valuation-irr
description: For calculating XIRR (Internal Rate of Return) with cashflows from multiple timelines in a financial model.
---

# build -- valuation -- irr

## Instructions

### Purpose
Calculate the internal rate of return (IRR) using Excel's XIRR function, handling cashflows that occur on different timelines (e.g., monthly investments during construction, quarterly returns during operations).

### Timeline
The XIRR calculation itself typically belongs on a **quarterly** sheet, but it references cashflows from multiple timelines.

---

## Critical: Seed Value Requirement

XIRR requires at least one negative and one positive cashflow to calculate. When the first cashflow might be zero (e.g., investment doesn't start in period 1), you must add a small negative seed value to the first period of the most granular timeline.

### Required Input (create on InpC sheet)

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| Small negative value for IRR | Small negative value for IRR seed | number | -1e-9 |

### Seed Implementation

Add the seed value to the first period of the investment cashflow using the first column flag from the most granular timeline:

```
/// @label Investment cashflow for IRR calc
/// @unit $ 000s
calc[n] invest_cf_irr = -1*{{investment[n]}}+{{first_col_flag[n]}}*{{small_negative_value_for_irr}}
```

Where `first_col_flag` is the first model column flag on the **same timeline** as the investment cashflow (e.g., `fcol_flg` for monthly, `firstcol_flag` for quarterly).

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| Investment cashflows (with seed) | Construction financing sheet |
| Return cashflows | Equity/distributions sheet |
| Period end dates for investment timeline | Time sheet (monthly or construction) |
| Period end dates for returns timeline | Time sheet (quarterly or operations) |
| First column flag (most granular timeline) | Time sheet |

---

## Calculations

### Investment Cashflow (on most granular timeline)

```
// MONTHLY TIMELINE (or whichever is most granular)

/// @label Investment cashflow for IRR calc
/// @unit $ 000s
calc[n] invest_cf_irr = -1*{{active_investment[n]}}+{{first_col_flag[n]}}*{{small_negative_value_for_irr}}
```

### Returns Cashflow (on operations timeline)

```
// QUARTERLY TIMELINE

/// @label Blended returns to equity
/// @unit $ 000s
calc[n] blended_returns = SUM(§{{dividends_pos[n]}}, {{share_redemption_pos[n]}}, {{shl_interest_paid[n]}}, {{shl_principal_paid[n]}}§)
```

### XIRR Calculation (on operations timeline)

```
// QUARTERLY TIMELINE

# h_equity_irr: EQUITY IRR

  /// @label Blended equity IRR
  /// @unit %
  calc equity_irr = XIRR(§{{invest_cf_irr[:]}}, {{blended_returns[:]}}§,§{{period_end_monthly[:]}}, {{period_end_quarterly[:]}}§)
```

---

## Reference Groups (§) Explained

The XIRR function requires parallel arrays of cashflows and dates. When cashflows occur on different timelines, use reference groups (§) to combine them:

```
XIRR(§{{cashflows_timeline1[:]}}, {{cashflows_timeline2[:]}}§,§{{dates_timeline1[:]}}, {{dates_timeline2[:]}}§)
```

**How it works:**
- First `§...§` creates an array of all cashflows from both timelines
- Second `§...§` creates a corresponding array of dates
- Excel's XIRR matches each cashflow to its date by position
- The order within each group must match: timeline1 cashflows with timeline1 dates, etc.

**Timeline alignment:**
- If investments are monthly (48 periods) and returns are quarterly (183 periods)
- The cashflow array will have 48 + 183 = 231 elements
- The dates array must also have 48 + 183 = 231 elements in the same order

---

## Sign Convention (CRITICAL)

XIRR is calculated from the **investor's perspective**, not the project's perspective:

| Cashflow Type | Project View | Investor View (for IRR) |
|---------------|--------------|-------------------------|
| Equity investment | Positive (cash in) | **Negative** (cash out) |
| Dividends paid | Negative (cash out) | **Positive** (cash in) |
| Share redemption | Negative (cash out) | **Positive** (cash in) |
| Shareholder loan interest paid | Negative (cash out) | **Positive** (cash in) |
| Shareholder loan principal repaid | Negative (cash out) | **Positive** (cash in) |

**Implementation:**
- Investment cashflow: Multiply by -1 (`-1*{{investment[n]}}`)
- Return cashflows: Prefer referencing the POS (positive) versions directly rather than multiplying by -1. Most models already have `_pos` versions of outflow calculations (e.g., `{{div_paid_pos[n]}}` instead of `-1*{{dividends_paid[n]}}`)

---

## Returns to Equity Components

**All components must be included in blended returns to equity.** Missing any component will understate the equity IRR.

| Component | Description | Typical Calc Name | Notes |
|-----------|-------------|-------------------|-------|
| **Dividends** | Cash distributions to shareholders | `div_paid_pos` | From retained earnings after debt service |
| **Share capital redemption** | Return of original share capital | `sh_cap_rdm_pos` | Usually at end of project life |
| **Shareholder loan interest** | Interest payments on SHL | `shl_int_exp_paid_pos` | Paid from CFADS after senior debt service |
| **Shareholder loan principal** | Repayment of SHL principal | `shl_prin_rep_pos` | Cash sweep after SHL interest |

### Why All Components Matter

Equity investors receive returns through multiple channels:
1. **Direct equity returns**: Dividends and share capital redemption
2. **Other-equity returns**: Shareholder loan interest and principal is typically owned by shareholders

Omitting shareholder loan proceeds will significantly understate the equity IRR.

### Implementation

```
/// @label Blended returns to equity
/// @unit $ 000s
calc[n] blnd_eq_rtrn = SUM(§{{div_paid_pos[n]}},{{sh_cap_rdm_pos[n]}},{{shl_int_exp_paid_pos[n]}},{{shl_prin_rep_pos[n]}}§)
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Seed value | Add small negative (-1e-9) to first period of most granular timeline |
| First column flag | Use flag from SAME timeline as the investment cashflow |
| Sign convention | Investments negative, returns positive (investor perspective) |
| Reference groups | Cashflows in one §...§, corresponding dates in another §...§ |
| Timeline matching | Order within groups must match: timeline1, timeline2 in both |

---

## Verification (MANDATORY)

**After pushing, verify these values:**

1. **Check the seed value is present:**
   - Grep `values.fullraw.jsonl` for the investment cashflow
   - First value should be the seed (e.g., -1e-9), NOT zero
   - If zero, the first column flag is from wrong timeline

2. **Check IRR result is reasonable:**
   - Grep `values.jsonl` for the IRR result
   - Should be a decimal (e.g., 0.111 = 11.1%)
   - If #NUM! or error, check seed value and sign convention

3. **Check sign convention:**
   - Investment cashflows should be negative (or zero)
   - Return cashflows should be positive (or zero)
   - Sum of all cashflows should be net positive for a profitable project

4. **Check timeline alignment:**
   - Count periods in each timeline
   - Verify dates match expected period end dates

---

## Common Errors and Fixes

| Error | Likely Cause | Fix |
|-------|--------------|-----|
| #NUM! error | No sign change in cashflows | Add seed value, check signs |
| IRR = 0 or wrong | First column flag from wrong timeline | Use flag from same timeline as investment |
| IRR unexpectedly negative | Sign convention reversed | Flip signs on investment or returns |
| IRR much too high/low | Timeline mismatch | Verify dates correspond to correct cashflows |
| Missing cashflows | Reference group order wrong | Ensure timeline1 items first in both groups |
| IRR too low | Missing return components | Include all equity returns: dividends, share redemption, SHL interest, and SHL principal |

---

## Example: Blended Equity IRR

This example shows monthly investments during construction combined with quarterly returns during operations:

**Monthly timeline (ConFin sheet):**
```
/// @label Equity investment profile for IRR calc
/// @unit $ 000s
calc[n] eqty_invest_irr = -1*{{actv_eqty[n]}}+{{fcol_flg[n]}}*{{small_negative_value_for_irr}}
```

Note: Use `fcol_flg` (monthly first column flag) since `eqty_invest_irr` is on the monthly timeline.

**Quarterly timeline (Metrics sheet):**
```
/// @label Blended returns to equity
/// @unit $ 000s
calc[n] blnd_rtrq = SUM(§{{div_paid_pos[n]}}, {{shrcp_redm_pos[n]}}, {{shl_int_paid[n]}}, {{shl_prepay_pos[n]}}§)

/// @label Blended equity IRR
/// @unit %
calc blnd_eq_irr = XIRR(§{{eqty_invest_irr[:]}}, {{blnd_rtrq[:]}}§,§{{mp_end_m[:]}}, {{mdl_prd_end[:]}}§)
```

Where:
- `eqty_invest_irr` = Monthly investment cashflows (negative, with seed)
- `blnd_rtrq` = Quarterly return cashflows (positive)
- `mp_end_m` = Monthly period end dates (from ConTime)
- `mdl_prd_end` = Quarterly period end dates (from Time)

**Returns to equity components:**
- `div_paid_pos` = Dividends paid (positive value)
- `shrcp_redm_pos` = Share capital redemption (positive value)
- `shl_int_paid` = Shareholder loan interest paid (positive value)
- `shl_prepay_pos` = Shareholder loan principal repaid (positive value)
