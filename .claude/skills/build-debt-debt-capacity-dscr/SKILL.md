---
name: build-debt-debt-capacity-dscr
description: For calculating debt capacity using the DSCR (Debt Service Coverage Ratio) method in a financial model.
---

## Instructions

### Purpose
Calculate the maximum senior debt that can be supported by available cash flows, given a minimum DSCR requirement. This determines how much debt can be raised based on the project's ability to service it.

### Timeline
This calculation belongs on the **debt/financing** sheet. It uses the model's hybrid or quarterly timeline — the loan life flag ensures only operating periods within the debt term are included.

---

## Concept Overview

1. **Determine the all-in discount rate** — reference rate + repayment period margin, converted to a periodic rate using actual days in each period
2. **Build a discount factor** — initialised to 1 at the end of construction, then progressively divided by `(1 + periodic rate)` so it shrinks over time
3. **Calculate debt service at the target DSCR** — CFADS ÷ target DSCR, filtered to the loan life only
4. **Present-value the debt service** — `SUMPRODUCT(discount_factor, debt_service)` gives debt capacity in a single step, with no intermediate PV row needed

> **Why the discount factor shrinks from 1**: By starting at 1 at COD and dividing forward, each period's factor already represents the present value weight. This allows a single `SUMPRODUCT` to compute the NPV without needing a separate PV-per-period calculation.

---

## Required Inputs

Create these on the InpC sheet under the senior debt / financing section:

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| Target DSCR | Target DSCR | x | 1.4 |
| Repayment period margin | Repayment period margin | % | 0.02 |
| Loan life | Loan life | years | 20 |

> **Adapt for your model**: The reference rate and day count basis should already exist as senior debt facility inputs. Reuse them — do not duplicate.

Example:
```
## h_debt_capacity_assumptions: Debt capacity assumptions

  /// @label Target DSCR
  /// @unit x
  input target_dscr = [1.4]

  /// @label Repayment period margin
  /// @unit %
  input rpmt_prd_margin = [0.02]

  /// @label Loan life
  /// @unit years
  input loan_life = [20]
```

---

## Required External References

Find or create these calculations in the existing model:

| Description | Typical Location | Notes |
|-------------|------------------|-------|
| Cashflow available for senior debt (CFADS) | Cash Flow Statement | Must be from the CF waterfall — not raw operating cashflow. This correctly nets out construction-period items |
| End of construction period flag | Time sheet | Fires once (=1) at the period where construction ends. This is the end-of-construction flag, not the first operating period flag |
| First operating period flag | Time sheet | Used for building the loan life flag |
| Days in period | Time sheet | Actual days in each model period |
| Day count basis | InpC | Typically 360 or 365 |
| Reference rate | InpC | Base interest rate for the senior debt facility |
| Construction end date | Time sheet | Date used to calculate loan life end |

### Loan life flag (Time sheet)

The loan life flag must be built on the Time sheet. Follow this pattern:

```
## h_senior_debt_ln_life_flag: Senior debt loan life flag

  /// @label End of senior debt loan life date
  /// @unit date
  calc ln_life_end_dt = EOMONTH({{constprd_end_dt}},({{loan_life}}*{{months_in_year}}))

  /// @label End of senior debt loan life flag
  /// @unit flag
  calc[n] ln_life_end_flag = IF({{end[n]}}={{ln_life_end_dt}},1,0)

  /// @label Senior debt loan life flag
  /// @unit flag
  calc[n] sen_debt_ln_life_flag = {{sen_debt_ln_life_flag[n-1]}}+{{first_op_prd_flag[n]}}-{{ln_life_end_flag[n-1]}}
```

> **Adapt for your model**: Use the model's existing construction end date and first operating period flag. Name the flag to indicate it is specific to the senior debt facility.

---

## Calculations

Place under the Senior Debt section on the financing/debt sheet:

```
## h_debt_capacity: Debt capacity

  /// @label All-in repayment period interest rate
  /// @unit %
  calc all_in_rpmt_rt = {{reference_rate}}+{{rpmt_prd_margin}}

  /// @label Period senior debt discount rate
  /// @unit rate
  calc[n] prd_disc_rt = {{all_in_rpmt_rt}}/{{day_count_basis}}*{{days_in_period[n]}}

  /// @label Senior debt discount factor
  /// @unit factor
  calc[n] disc_fct = IF({{endcon_flag[n]}}=1,1,{{disc_fct[n-1]}}/(1+{{prd_disc_rt[n]}}))

  /// @label Senior debt service at target ratio
  /// @unit $ 000s
  calc[n] svc_target_rt = {{cfads[n]}}/{{target_dscr}}*{{sen_debt_ln_life_flag[n]}}

  /// @label Debt capacity
  /// @unit $ 000s
  calc debt_capacity = SUMPRODUCT({{disc_fct[:]}},{{svc_target_rt[:]}})
```

### Calculation details

- **Period discount rate**: The annual all-in rate is converted to a periodic rate using `rate / day_count_basis * days_in_period`. This is a pure rate, not a growth factor — the `1 +` is applied only inside the discount factor formula.
- **Discount factor**: Initialised to 1 at the end-of-construction flag. Each subsequent period divides by `(1 + periodic rate)`, so the factor decreases over time. Outside the construction/operations window the factor is 0 (inherited from the self-reference starting at 0).
- **Debt service at target ratio**: CFADS divided by the target DSCR, filtered to the loan life only. Periods outside the loan life produce 0.
- **Debt capacity**: `SUMPRODUCT` multiplies each period's discount factor by the debt service and sums the result — equivalent to a discounted cash flow NPV but done in one step.

---

## Financial Statement Integration

The debt capacity output is primarily used for **sizing**:

- Compare against the senior debt commitment to assess headroom
- Feed into a gearing switch if the model supports DSCR-based sizing (see below)
- Does not directly appear on IS, CF, or BS — it is a sizing metric

### Gearing Switch Integration (optional)

If the model has an existing gearing calculation, add a switch to choose between input gearing and DSCR-derived gearing:

```
/// @label Senior debt gearing (DSCR method)
/// @unit %
calc sen_deg_dscr = {{debt_capacity}}/{{tot_proj_costs}}

/// @label Senior debt gearing
/// @unit %
calc sen_deg = INDEX(§{{sen_gearing_input}},{{sen_deg_dscr}}§,{{sizing_method_switch}})
```

Required input for the switch:

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| Sizing method switch | Senior debt sizing method | 1 = input gearing, 2 = DSCR method | 1 |

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| CFADS source | Use cashflow available for senior debt from the CF waterfall — not raw EBITDA or operating cashflow |
| Loan life flag | Build on Time sheet using end date + running flag pattern. Name it to indicate senior debt specificity |
| Periodic rate | Annual rate divided by day count basis, multiplied by days in period — a pure rate, not a factor |
| Discount factor initialisation | Set to 1 at end of construction using `IF(endcon_flag=1,1,...)` — not at first operating period |
| Discount factor roll-forward | `previous_factor / (1 + periodic_rate)` — factor shrinks over time |
| Debt service filtering | Multiply by loan life flag to include only debt term periods |
| Debt capacity aggregation | `SUMPRODUCT(discount_factor, debt_service)` — no intermediate PV row needed |
| Margin naming | Call it "Repayment period margin" to distinguish from construction period margin |

---

## Verification

- Debt capacity should be positive if CFADS exceeds zero during the loan life
- Debt service at target ratio should equal CFADS ÷ target DSCR in each loan life period, and 0 outside
- Discount factor should equal 1 at the end-of-construction period and decrease thereafter
- Discount factor should be 0 in all periods before end of construction
- Higher target DSCR results in lower debt capacity
- Higher repayment period margin results in lower debt capacity (heavier discounting)
- Loan life flag should sum to the number of operating periods within the loan life (e.g. 80 for 20 years quarterly)
