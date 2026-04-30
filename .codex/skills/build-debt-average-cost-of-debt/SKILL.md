---
name: build-debt-average-cost-of-debt
description: For calculating the effective average interest rate on debt in a financial model. 
---

## Instructions

### Purpose
Calculate the average cost of debt using Excel's XIRR function, handling cashflows that occur on different timelines (e.g., monthly drawdowns during construction, quarterly debt service during operations).

### Timeline
The XIRR calculation itself typically belongs on a **quarterly** sheet, but it references cashflows from multiple timelines.

---

## Critical: Seed Value Requirement

XIRR requires at least one negative and one positive cashflow to calculate. When the first cashflow might be zero (e.g., debt doesn't draw in period 1), you must add a small negative seed value to the first period of the model timeline.

### Required Input (create on InpC sheet)

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| Small negative value for IRR | Small negative value for IRR seed | number | -1e-9 |

### Seed Implementation

Add the seed value to the first period of the construction cashflow using the first column flag from the **quarterly timeline** (since the calculation is on the quarterly sheet):

```
/// @label Senior debt cashflows DC
/// @unit $ 000s
calc[n] sen_debt_cf_dc = -1*{{sen_dbdwn[n]}}+{{fin_costs[n]}}+{{firstcol_flag[n]}}*{{small_negative_value_for_irr}}
```

Where `firstcol_flag` is the first model column flag on the quarterly timeline.

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| Senior debt drawdowns | Construction financing sheet (monthly) |
| Financing costs (upfront fees + commitment fees + IDC) | Construction financing sheet (monthly) |
| Senior debt service (principal + interest) | Debt sheet (quarterly) |
| Period end dates for construction timeline | Time sheet (monthly) |
| Period end dates for operations timeline | Time sheet (quarterly) |
| First column flag (quarterly timeline) | Time sheet |

---

## Calculations

### Construction Cashflows (on quarterly sheet, referencing monthly inputs)

```
// QUARTERLY TIMELINE

# h_avg_dbt_cost: AVERAGE COST OF DEBT

  ## h_sen_cashflow_dc: Senior debt cashflows DC

    /// @label Senior debt cashflows DC
    /// @unit $ 000s
    calc[n] sen_debt_cf_dc = -1*{{sen_dbdwn[n]}}+{{fin_costs[n]}}+{{firstcol_flag[n]}}*{{small_negative_value_for_irr}}
```

### Debt Service (on operations timeline)

```
// QUARTERLY TIMELINE (Debt sheet)

/// @label Senior debt service
/// @unit $ 000s
calc[n] sr_debt = SUM(§{{sen_dep_rp[n]}}, {{sen_debt_int_exp_pos[n]}}§)
```

### XIRR Calculation (on operations timeline)

```
// QUARTERLY TIMELINE

  ## h_avg_cost_debt: Average cost of debt

    /// @label Average cost of debt
    /// @unit %
    calc avgcst_debt = XIRR(§{{sen_debt_cf_dc[:]}}, {{sr_debt[:]}}§,§{{mp_end_m[:]}}, {{mdl_prd_end[:]}}§)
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
- If construction is monthly (48 periods) and operations are quarterly (183 periods)
- The cashflow array will have 48 + 183 = 231 elements
- The dates array must also have 48 + 183 = 231 elements in the same order

---

## Sign Convention (CRITICAL)

XIRR is calculated from the **lender's perspective**, not the project's perspective:

| Cashflow Type | Project View | Lender View (for avg cost) |
|---------------|--------------|----------------------------|
| Debt drawdown | Positive (cash in) | **Negative** (cash out) |
| Financing costs (fees, IDC) | Negative (cash out) | **Positive** (cash in) |
| Principal repayment | Negative (cash out) | **Positive** (cash in) |
| Interest expense | Negative (cash out) | **Positive** (cash in) |

**Implementation:**
- Construction cashflow: `-1*{{drawdowns}} + {{financing_costs}}` (drawdowns negative, fees positive)
- Debt service: Use positive values for principal and interest (`{{principal_pos}} + {{interest_pos}}`)

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Seed value | Add small negative (-1e-9) to first period using quarterly first column flag |
| First column flag | Use flag from the timeline where the XIRR calc is defined (quarterly) |
| Sign convention | Drawdowns negative, all payments to lender positive (lender perspective) |
| Reference groups | Cashflows in one §...§, corresponding dates in another §...§ |
| Timeline matching | Order within groups must match: timeline1, timeline2 in both |

---

## Verification (MANDATORY)

**After pushing, verify these values:**

1. **Check the seed value is present:**
   - Grep `values.fullraw.jsonl` for the construction cashflow
   - First value should be the seed (e.g., -1e-9), NOT zero
   - If zero, the first column flag may be from wrong timeline or missing

2. **Check average cost of debt is reasonable:**
   - Grep `values.jsonl` for the result
   - Should be a decimal (e.g., 0.052 = 5.2%)
   - Should be close to the stated interest rate plus fees spread over loan life
   - If #NUM! or error, check seed value and sign convention

3. **Check sign convention:**
   - Construction cashflows: mostly negative (drawdowns > fees during construction)
   - Debt service: all positive (repayments to lender)
   - Sum of construction cashflows should be net negative (capital provided)
   - Sum of debt service should be positive (capital returned + interest)

4. **Check timeline alignment:**
   - Count periods in each timeline
   - Verify dates match expected period end dates

---

## Common Errors and Fixes

| Error | Likely Cause | Fix |
|-------|--------------|-----|
| #NUM! error | No sign change in cashflows | Add seed value, check signs |
| Cost = 0 or wrong | Missing seed value | Add seed to first period |
| Cost unexpectedly negative | Sign convention reversed | Flip signs on drawdowns or debt service |
| Cost much too high/low | Timeline mismatch | Verify dates correspond to correct cashflows |
| Missing cashflows | Reference group order wrong | Ensure timeline1 items first in both groups |

---

## Example: Average Cost of Debt

This example shows monthly construction cashflows combined with quarterly debt service:

**Monthly timeline (ConFin sheet) - source data:**
```
/// @label Senior debt drawdown DC
/// @unit $ 000s
calc[n] sen_dbdwn = {{proj_costs_fin[n]}}-{{actv_eqty[n]}}

/// @label Financing costs during construction
/// @unit $ 000s
calc[n] fin_costs = SUM(§{{sen_debt_upfr_fee[n]}}, {{sen_dc_comm_fee[n]}}, {{int_during_con[n]}}§)
```

**Quarterly timeline (Debt sheet):**
```
/// @label Senior debt service
/// @unit $ 000s
calc[n] sr_debt = SUM(§{{sen_dep_rp[n]}}, {{sen_debt_int_exp_pos[n]}}§)
```

**Quarterly timeline (Metrics sheet):**
```
/// @label Senior debt cashflows DC
/// @unit $ 000s
calc[n] sen_debt_cf_dc = -1*{{sen_dbdwn[n]}}+{{fin_costs[n]}}+{{firstcol_flag[n]}}*{{small_negative_value_for_irr}}

/// @label Average cost of debt
/// @unit %
calc avgcst_debt = XIRR(§{{sen_debt_cf_dc[:]}}, {{sr_debt[:]}}§,§{{mp_end_m[:]}}, {{mdl_prd_end[:]}}§)
```

Where:
- `sen_debt_cf_dc` = Construction cashflows (drawdowns negative, fees positive, with seed)
- `sr_debt` = Quarterly debt service (positive)
- `mp_end_m` = Monthly period end dates (from ConTime)
- `mdl_prd_end` = Quarterly period end dates (from Time)

**Construction cashflow components:**
- `sen_dbdwn` = Senior debt drawdowns (positive value, made negative with -1*)
- `fin_costs` = Financing costs: upfront fees + commitment fees + IDC (positive value)

**Debt service components:**
- `sen_dep_rp` = Senior debt principal repayment (positive value)
- `sen_debt_int_exp_pos` = Senior debt interest expense (positive value)