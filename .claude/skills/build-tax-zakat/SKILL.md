---
name: build-tax-zakat
description: For building Zakat tax calculations in a Saudi Arabian project finance model.
---

## Instructions

### Purpose

Build the Zakat tax calculation for a Saudi project finance model. Zakat is an Islamic levy (~2.5%) on the company's adjusted net worth (the "Zakat base"). It applies to the Saudi-owned share of equity and is assessed annually at fiscal year-end.

### Timeline

This calculation belongs on the **Tax sheet** using the **quarterly** (operations) timeline. Although Zakat is an annual assessment, it is calculated quarterly using fiscal year-end flags, with rolling 4-quarter sums to annualise quarterly profit figures.

---

## Concept Overview

The Zakat calculation follows this logical flow:

1. **Deductible non-current assets** - Identify balance sheet items that reduce the Zakat base
2. **Adjustments from liabilities** - Add excess current liabilities and capped non-current liabilities
3. **Net adjusted profit** - Annualise quarterly profit and add back disallowed expenses
4. **Equity balance** - Sum all equity components per Zakat regulations
5. **Zakat base** - Combine equity, retained earnings, liability adjustments, minus deductible assets
6. **Floor and cap** - Constrain the Zakat base between regulatory minimum and maximum
7. **Zakat due** - Apply the Zakat rate to the Saudi share of the applicable base

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

### Inputs (Input Sheet)

| Description | Example Name | Typical Value |
|-------------|-------------|---------------|
| Saudi capital share percentage | `saudi_share_pct` | 1.0 (100%) |
| Zakat rate (normal years) | `zakat_rate` | 0.025 (2.5%) |
| Zakat rate (last year, if different) | `zakat_rate_ly` | 0.025 |
| Include IFRIC 12 / concession assets toggle | `inc_ifric12_zkt` | 1 |
| Include WIP in Zakat base toggle | `inc_wip_zkt` | 1 |

### Timing Flags (Time Sheet)

| Description | Example Name |
|-------------|-------------|
| Construction period flag | `constr_flag` |
| Full operations period flag | `oper_flag` |
| Fiscal year-end flag | `fy_end_flag` |
| End of project period flag | `eopp_flag` |
| Non-last-period fiscal year-end flag | `nlp_end_flag` |
| Last-period fiscal year-end flag | `lp_end_flag` |

> The two year-end flags (`nlp_end_flag` and `lp_end_flag`) allow different Zakat rates for the final assessment period vs all others. If the model uses a uniform rate, a single `fy_end_flag` can be used instead.

### Balance Sheet Items (Financial Statements / D&A Sheet)

| Description | Example Name | Typical Location |
|-------------|-------------|------------------|
| Concession / IFRIC 12 financial asset balance | `ifric12_bal` | D&A or FS sheet |
| Financial lease receivable balance | `fin_lease_bal` | D&A or FS sheet |
| WIP balance | `wip_bal` | D&A or FS sheet |
| Total non-current assets | `total_nca` | Financial statements |
| Total current assets | `total_ca` | Financial statements |
| Total short-term liabilities | `total_st_liab` | Financial statements |
| Total assets | `total_assets` | Financial statements |

### Debt Balances (Debt / Debt IFRS Sheet)

| Description | Example Name |
|-------------|-------------|
| All non-current debt facility balances (senior tranches, standby, revolving, equity bridge, working capital, etc.) | `debt_bal_1`, `debt_bal_2`, ... |

> Sum all outstanding non-current debt facility balances. The specific facilities will vary by model.

### Equity Items (Equity Sheet)

| Description | Example Name |
|-------------|-------------|
| Sponsor share capital balance | `share_cap_bal` |
| Shareholder loan balance | `shl_bal` |
| Standby equity balance | `standby_eq_bal` |
| Legal reserves balance | `legal_res_bal` |
| Retained earnings balance | `ret_earn_bal` |

> Include all equity components as defined by the project's Zakat regulations. The specific items will vary by model.

### Profit (Financial Statements)

| Description | Example Name |
|-------------|-------------|
| Profit after tax (quarterly) | `pat` |

### Disallowed Expenses (Tax / Solver Sheet)

| Description | Example Name |
|-------------|-------------|
| Withholding tax or other disallowed expenses (quarterly) | `wht_expense` |

---

## Calculations

### Part 1: Deductible Non-Current Assets

Certain non-current assets are deductible from the Zakat base. Toggles allow the analyst to include or exclude specific asset categories.

```
// QUARTERLY TIMELINE

# h_zakat: ZAKAT

  /// @label Concession asset balance - Zakat base
  /// @unit SAR 000s
  calc[n] concession_zb = {{inc_ifric12_zkt}}*{{ifric12_bal[n]}}

  /// @label Financial lease receivable - Zakat base
  /// @unit SAR 000s
  calc[n] fin_lease_zb = {{inc_ifric12_zkt}}*{{fin_lease_bal[n]}}

  /// @label WIP balance - Zakat base
  /// @unit SAR 000s
  calc[n] wip_zb = {{inc_wip_zkt}}*{{wip_bal[n]}}

  /// @label Net book value of deductible non-current assets
  /// @unit SAR 000s
  calc[n] nbv_ded_nca = (SUM({{total_nca[n]}})-SUM({{concession_zb[n]}},{{fin_lease_zb[n]}},{{wip_zb[n]}})+SUM({{concession_zb[n]}},{{fin_lease_zb[n]}},{{wip_zb[n]}})*{{inc_ifric12_zkt}})*MAX({{constr_flag[n]}},{{oper_flag[n]}})*{{fy_end_flag[n]}}
```

#### How deductible NCAs work

The formula takes total non-current assets, removes the toggled items, then adds them back scaled by the inclusion flag. When `inc_ifric12_zkt = 1`, the net effect is that total NCAs are fully deductible. When `inc_ifric12_zkt = 0`, only the non-toggled portion is deductible. This is only active during construction/operations and at fiscal year-end.

> **Adapt for your model**: The specific deductible asset categories depend on the project structure. A model without IFRIC 12 concession accounting or financial leases would have fewer items here.

---

### Part 2: Current Liabilities Adjustment

If current liabilities exceed current assets, the excess is added to the Zakat base.

```
  ## h_cl_zakat: Current liabilities added to Zakat base

    /// @label Excess of CL over CA added to Zakat base
    /// @unit SAR 000s
    calc[n] excess_cl_ca = IF({{total_ca[n]}}<{{total_st_liab[n]}},{{total_st_liab[n]}}-{{total_ca[n]}},0)
```

---

### Part 3: Non-Current Liabilities Adjustment

Non-current liabilities (debt) are added to the Zakat base, but capped at the deductible NCA amount. This prevents adding more liabilities than there are deductible assets.

```
  ## h_ncl_zakat: Non-current liabilities added to Zakat base

    ### h_nca_not_ded: Non-current assets not deducted

      /// @label Non-current assets not deducted
      /// @unit SAR 000s
      calc[n] nca_not_ded = {{total_assets[n]}}*{{fy_end_flag[n]}}-{{nbv_ded_nca[n]}}

    ### h_ncl_total: Non-current liabilities balance

      /// @label Total non-current liabilities
      /// @unit SAR 000s
      calc[n] total_ncl = SUM({{debt_bal_1[n]}},{{debt_bal_2[n]}})*{{fy_end_flag[n]}}

      /// @label Non-current liabilities added to Zakat base
      /// @unit SAR 000s
      calc[n] ncl_zakat_add = MIN({{nbv_ded_nca[n]}},{{total_ncl[n]}})
```

> **Adapt for your model**: The `total_ncl` formula must sum ALL non-current debt facility balances. Use a `SUM(§...§)` group if there are more than two facilities.

---

### Part 4: Net Adjusted Profit

Annualise the quarterly profit after tax using a rolling 4-quarter sum, and add back any disallowed expenses (e.g. withholding tax on fees).

```
  ## h_net_adj_prof: Net adjusted profit - Zakat

    /// @label Disallowed expenses
    /// @unit SAR 000s
    calc[n] disallow_exp = SUM({{wht_expense[n-3:n+1]}})*{{fy_end_flag[n]}}*-1

    /// @label Net adjusted profit - Zakat
    /// @unit SAR 000s
    calc[n] net_adj_prof = SUM({{pat[n-3:n+1]}})*IF(OR({{fy_end_flag[n]}}=1,{{eopp_flag[n]}}=1),1,0)
```

#### Rolling 4-quarter sums

The slice `[n-3:n+1]` captures the current quarter plus the three preceding quarters, giving a full fiscal year of data. This is essential because the model runs quarterly but Zakat is assessed annually.

The net adjusted profit is activated at fiscal year-end OR at end of project (to capture the final partial year).

---

### Part 5: Equity Balance

Sum all equity components as defined by the Zakat regulations.

```
  ## h_equity_zakat: Equity (as per Zakat regulations)

    /// @label Equity balance
    /// @unit SAR 000s
    calc[n] equity_zakat = SUM({{share_cap_bal[n]}},{{shl_bal[n]}},{{standby_eq_bal[n]}},{{legal_res_bal[n]}})
```

> **Adapt for your model**: Include all equity items required by the applicable Zakat regulations. This typically includes share capital, shareholder loans, standby equity, and legal reserves. Use a `SUM(§...§)` group for more than two items.

---

### Part 6: Zakat Base with Floor and Cap

The raw Zakat base is computed, then constrained between a regulatory minimum and maximum.

```
  ## h_zakat_base_sel: Zakat base selection

    ### h_zakat_base: Zakat base

      /// @label Zakat base
      /// @unit SAR 000s
      calc[n] zakat_base = MAX((SUM({{equity_zakat[n]}},{{ret_earn_bal[n]}},{{excess_cl_ca[n]}},{{ncl_zakat_add[n]}})-{{nbv_ded_nca[n]}}),0)*MAX({{constr_flag[n]}},{{oper_flag[n]}})*{{fy_end_flag[n]}}
```

The Zakat base is: `Equity + Retained Earnings + Liability Adjustments - Deductible NCAs`, floored at zero, active only during construction/operations at fiscal year-end.

#### Minimum Zakat base

The minimum depends on whether the company is in profit or loss:

```
    ### h_min_zakat_profit: Minimum Zakat base - Profit

      /// @label Activity result - Profit
      /// @unit SAR 000s
      calc[n] act_result_pft = MAX({{net_adj_prof[n]}},0)

      /// @label Non-current assets not deducted + Adjustments
      /// @unit SAR 000s
      calc[n] nca_adj = SUM({{nca_not_ded[n]}},{{disallow_exp[n]}})

      /// @label Minimum Zakat base - Profit
      /// @unit SAR 000s
      calc[n] min_zakat_pft = IF({{nca_adj[n]}}>{{act_result_pft[n]}},{{act_result_pft[n]}},{{nca_adj[n]}})

    ### h_min_zakat_loss: Minimum Zakat base - Loss

      /// @label Activity result - Loss
      /// @unit SAR 000s
      calc[n] act_result_loss = MIN({{net_adj_prof[n]}},0)

      /// @label Minimum Zakat base - Loss
      /// @unit SAR 000s
      calc[n] min_zakat_loss = IF(AND({{act_result_loss[n]}}<0,{{zakat_base[n]}}>0),{{zakat_base[n]}},0)

    ### h_min_zakat_base: Minimum Zakat base

      /// @label Minimum Zakat base
      /// @unit SAR 000s
      calc[n] min_zakat_base = IF({{net_adj_prof[n]}}>0,{{min_zakat_pft[n]}},{{min_zakat_loss[n]}})
```

**Profit scenario**: The minimum is the lesser of (non-current assets not deducted + adjustments) and (profit). This prevents the Zakat base from falling below a reasonable level relative to earnings.

**Loss scenario**: If the company is in loss but the Zakat base is positive, the full Zakat base applies as the minimum (no reduction allowed during losses).

#### Maximum Zakat base

```
    ### h_max_zakat_base: Maximum Zakat base

      /// @label Maximum Zakat base
      /// @unit SAR 000s
      calc[n] max_zakat_base = MAX(0,SUM({{equity_zakat[n]}},{{ret_earn_bal[n]}}))*MAX({{constr_flag[n]}},{{oper_flag[n]}})*{{fy_end_flag[n]}}
```

The maximum is equity plus retained earnings (without liability adjustments). This caps the Zakat base at the pure equity position.

#### Applicable Zakat base (clamped)

```
    ### h_zakat_applicable: Zakat base - Applicable

      /// @label Zakat base applicable
      /// @unit SAR 000s
      calc[n] zakat_base_app = IF({{zakat_base[n]}}<{{min_zakat_base[n]}},{{min_zakat_base[n]}},IF({{zakat_base[n]}}>{{max_zakat_base[n]}},{{max_zakat_base[n]}},{{zakat_base[n]}}))
```

This clamps the Zakat base: `MAX(min, MIN(base, max))` expressed as nested IFs.

---

### Part 7: Zakat Due

Apply the Zakat rate to the Saudi-owned share of the applicable base.

```
      /// @label Zakat base - Saudi share
      /// @unit SAR 000s
      calc[n] zakat_saudi = {{saudi_share_pct}}*{{zakat_base_app[n]}}

      /// @label Zakat due calculated
      /// @unit SAR 000s
      calc[n] zakat_due_calc = ({{zakat_rate}}*{{nlp_end_flag[n]}}+{{zakat_rate_ly}}*{{lp_end_flag[n]}})*{{zakat_saudi[n]}}

      /// @label Total Zakat due
      /// @unit SAR 000s
      calc total_zakat_due = SUM({{zakat_due_calc[:]}})
```

The rate expression `zakat_rate * nlp_end_flag + zakat_rate_ly * lp_end_flag` selects the normal rate for all fiscal year-ends except the last, where a different rate may apply (e.g. for a shorter final period). If the model uses a single rate, simplify to `{{zakat_rate}}*{{fy_end_flag[n]}}*{{zakat_saudi[n]}}`.

---

## Where the Output is Used

The key output `zakat_due_calc` feeds into the **Tax Due and Paid** section of the Tax sheet:

| Downstream Usage | How It Connects |
|-----------------|-----------------|
| **Tax due** | Zakat due is combined with CIT (corporate income tax on foreign share) to form total tax due: `tax_due = cit_foreign_share + zakat_due` |
| **Zakat liability paid** | Zakat is paid annually at fiscal year-end settlement, using a rolling 4-quarter sum of Zakat due |
| **Tax liability balance** | Tax due minus tax paid drives the balance sheet tax liability |
| **Income statement** | Total tax due (including Zakat) flows to the income statement as a deduction from profit before tax to arrive at profit after tax |

> **Circularity**: Zakat depends on profit after tax, but profit after tax depends on tax due (which includes Zakat). This creates a circular reference that is typically resolved via the model's solver/iteration mechanism. The Zakat calculation itself does not need to handle this - it is resolved at the model level.

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Fiscal year-end only | Multiply by `fy_end_flag` to restrict to annual assessment periods |
| Active period only | Multiply by `MAX(constr_flag, oper_flag)` to exclude pre-financial-close periods |
| Quarterly to annual | Use `[n-3:n+1]` slices for rolling 4-quarter sums (profit, expenses) |
| Floor at zero | Use `MAX(..., 0)` on the Zakat base to prevent negative values |
| Floor and cap | Clamp between minimum and maximum Zakat base |
| Saudi share only | Multiply by Saudi ownership percentage before applying rate |
| No hardcoded values | All rates, percentages, and toggles must be inputs on the input sheet |

## Verification

- `zakat_due_calc` should only have non-zero values at fiscal year-end periods
- `zakat_base` should be zero before financial close
- `min_zakat_base` should never exceed `max_zakat_base`
- `zakat_base_app` should always be between `min_zakat_base` and `max_zakat_base`
- `total_zakat_due` should be a reasonable percentage (~2.5%) of the average Zakat base over the project life
- If `saudi_share_pct` is 100%, `zakat_saudi` equals `zakat_base_app`
