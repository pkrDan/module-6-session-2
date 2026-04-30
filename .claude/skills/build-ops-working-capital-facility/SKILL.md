---
name: build-ops-working-capital-facility
description: For building a Working Capital Facility (WCF) in a project finance model
---

# Purpose

Build a revolving Working Capital Facility (WCF) that provides short-term liquidity during operations. The WCF covers periodic working capital shortfalls (when cash outflows for working capital exceed inflows) and is repaid when working capital reverses. It also carries commitment fees on the undrawn balance, an upfront fee at first drawdown, interest on the drawn balance, and withholding tax on fees and interest.

---

## Concept Overview

A Working Capital Facility is a revolving credit line sized to cover the maximum expected working capital swing over the project life. The calculation follows this logical flow:

1. **Available balance** - How much of the committed facility is undrawn and available
2. **Target and drawdown** - When working capital movements require cash, draw from the facility
3. **Repayment** - When working capital reverses (cash comes back in), repay the facility
4. **Balance** - Track the outstanding drawn balance period by period
5. **Fees** - Commitment fee on undrawn balance, upfront fee at first draw
6. **Interest** - Floating rate interest on the drawn balance
7. **Withholding tax** - Gross-up on fees and interest if applicable

### Key Characteristics

| Feature | Description |
|---------|-------------|
| Revolving | Can be drawn and repaid multiple times |
| Operations only | Only active during the operating period (not construction) |
| Working capital driven | Drawdowns triggered by negative working capital movements |
| Quarterly/semi-annual | Operates on the model's payment frequency |
| Capped at commitment | Cannot draw more than the committed amount |

### Timeline

This calculation belongs on the **Debt sheet** using the **quarterly** (operations) timeline.

---

## Required Inputs (create on InpC sheet)

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| `wcf_comm_amt` | WCF committed amount | $ 000s | 50,000 |
| `wcf_dc_conv` | Day count convention | days | 360 |
| `wcf_comm_fee` | WCF commitment fee rate | % p.a. | 0.0042 |
| `wcf_upfront_fee` | WCF upfront fee rate | % | 0.012 |
| `wcf_margin` | WCF margin rate | % p.a. | 0.012 |
| `wht_rate_fees` | WHT rate on WCF fees | % | 0 |
| `wht_rate_int` | WHT rate on WCF interest | % | 0 |

### Example InpC snippet

```
## h_wcf_inputs: Working capital facility inputs

  /// @label WCF committed amount
  /// @unit $ 000s
  input wcf_comm_amt = [50000]

  /// @label WCF day count convention
  /// @unit days
  input wcf_dc_conv = [360]

  /// @label WCF commitment fee rate
  /// @unit % p.a.
  input wcf_comm_fee = [0.0042]

  /// @label WCF upfront fee rate
  /// @unit %
  input wcf_upfront_fee = [0.012]

  /// @label WCF margin rate
  /// @unit % p.a.
  input wcf_margin = [0.012]

  /// @label WHT rate on WCF fees
  /// @unit %
  input wht_rate_wcf_fees = [0]

  /// @label WHT rate on WCF interest
  /// @unit %
  input wht_rate_wcf_int = [0]
```

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

### Working Capital Movements (Operations Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Working capital increase/decrease | `wkc_incdec` | Net AR + AP movement per period |
| Working capital licence fees | `wk_cap_lic` | Licence fee working capital movement (if applicable) |
| Decrease/increase from handover reserve to WCF | `dec_inc_htf_wcf` | Handover/transfer reserve movement (if applicable) |

> **Adapt for your model**: The working capital movement inputs depend on the project structure. A simpler model may have only a single `wkc_incdec` input. A more complex model may split working capital into several components (receivables, payables, licence fees, reserve transfers). All components that affect WCF drawdown/repayment decisions must be included.

### Timing Flags (Time Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Construction period flag | `constr_flag` | 1 during construction |
| Operations period flag | `oper_flag` | 1 during operations |
| End of project period flag | `eopp_flag` | 1 in the final operating period |
| Semi vs quarterly flag | `semi_qtr_flag` | 1 in periods where payments are due |
| Post-financial-close actual flag | `ppf_actual` | 1 after financial close (excludes pre-FC periods) |
| Quarter end flag | `qtr_end_flag` | 1 at quarter-end periods |
| Days in period | `days_in_period` | Number of days in each period (e.g. 90-92) |
| Total debt term flag | `tot_debt_term_flag` | 1 during the full debt tenor |
| First operations period flag | `oppsp_sem_qtr` | 1 in the first operations period only |

### Base Rate (Debt Sheet or Inputs)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Base interest rate (e.g. SAIBOR, SOFR) | `base_rate` | Forward rate curve for operations |

---

## Calculations

### Part 1: Available Balance and Target

The available balance is the undrawn portion of the committed facility during operations. The target balance tracks cumulative working capital movements to size the facility.

```
// QUARTERLY TIMELINE

# h_wcf: WORKING CAPITAL FACILITY

  /// @label WCF available balance
  /// @unit $ 000s
  calc[n] wcf_avail_bal = ({{wcf_comm_amt}}-{{wcf_bal_beg[n]}})*{{oper_flag[n]}}

  /// @label WCF target balance including construction
  /// @unit $ 000s
  calc[n] wcf_targ_constr = ({{wcf_targ_constr[n-1]}}-SUM(§{{wkc_incdec[n]}},{{wk_cap_lic[n]}},{{dec_inc_htf_wcf[n]}}§))*MAX({{constr_flag[n]}},{{oper_flag[n]}})

  /// @label WCF maximum target balance
  /// @unit $ 000s
  calc wcf_max_targ = MAX({{wcf_targ_constr[:]}})
```

#### How the target balance works

The target balance accumulates the net working capital movements (sign-reversed) across both construction and operations. The `MAX` over all periods gives the peak working capital requirement, which is used to size the committed amount. The alert check on the InpC sheet compares `wcf_max_targ` against `wcf_comm_amt` to flag if the facility is undersized.

> **Note**: If the model has no construction-period working capital or only a single working capital movement input, simplify the SUM to include only the relevant items.

---

### Part 2: Drawdown

Drawdowns occur when working capital movements are negative (cash outflow) during operations, limited by the available facility balance.

```
  /// @label WCF target drawdown
  /// @unit $ 000s
  calc[n] wcf_draw = -1*MIN({{wkc_incdec[n]}}+{{dec_inc_htf_wcf[n]}}+{{wk_cap_lic[n]}},0)*{{oper_flag[n]}}*{{semi_qtr_flag[n]}}

  /// @label WCF operations period drawdown
  /// @unit $ 000s
  calc[n] wcf_op_period_draw = MIN({{wcf_avail_bal[n]}},{{wcf_draw[n]}})*(1-{{eopp_flag[n]}})

  /// @label WCF drawdown
  /// @unit $ 000s
  calc[n] wcf_drawdown = {{wcf_op_period_draw[n]}}*(1-{{constr_flag[n]}})
```

#### How drawdowns work

1. **Target drawdown** (`wcf_draw`): Takes the negative portion of the combined working capital movements (cash outflows), flips the sign to positive, active only during operations on payment dates
2. **Operations period drawdown** (`wcf_op_period_draw`): Caps the target drawdown at the available balance, and prevents drawdown in the final period (where the facility must be fully repaid)
3. **WCF drawdown** (`wcf_drawdown`): Excludes construction periods (drawdowns only happen during operations)

> **Adapt for your model**: If there is only one working capital input, the target drawdown simplifies to `-1*MIN({{wkc_incdec[n]}},0)*{{oper_flag[n]}}*{{semi_qtr_flag[n]}}`.

---

### Part 3: Repayment

Repayments occur when working capital movements are positive (cash inflows), limited by the outstanding balance. The full balance is repaid at end of project.

```
  /// @label WCF repayment POS
  /// @unit $ 000s
  calc[n] wcf_rep_pos = IF({{eopp_flag[n]}}=1,{{wcf_bal_beg[n]}},MIN({{wcf_bal_beg[n]}},MAX(SUM(§{{wkc_incdec[n]}},{{wk_cap_lic[n]}},{{dec_inc_htf_wcf[n]}}§),0))*{{ppf_actual[n]}})*{{semi_qtr_flag[n]}}*{{qtr_end_flag[n]}}

  /// @label WCF repayment
  /// @unit $ 000s
  calc[n] wcf_repayment = -1*{{wcf_rep_pos[n]}}
```

#### How repayment works

- **End of project**: If `eopp_flag = 1`, repay the entire beginning balance (bullet repayment at project end)
- **Normal periods**: Take the positive portion of the combined working capital movements (cash inflows), capped at the outstanding beginning balance. Only active after financial close (`ppf_actual`), at payment dates (`semi_qtr_flag`), and at quarter-end (`qtr_end_flag`)
- **Sign convention**: `wcf_rep_pos` is the positive amount; `wcf_repayment` flips it negative for cash flow reporting

---

### Part 4: Balance

The WCF balance tracks the outstanding drawn amount.

```
  ## h_wcf_balance: WCF balance

    /// @label WCF balance BEG
    /// @unit $ 000s
    calc[n] wcf_bal_beg = {{wcf_balance[n-1]}}

    /// @label WCF balance
    /// @unit $ 000s
    calc[n] wcf_balance = SUM(§{{wcf_bal_beg[n]}},{{wcf_drawdown[n]}}§)-{{wcf_rep_pos[n]}}
```

#### How the balance works

Standard roll-forward: `Beginning balance + Drawdowns - Repayments = Ending balance`. The beginning balance for each period is the previous period's ending balance, with period 0 starting at zero (no `[n-1]` reference exists, so `wcf_balance[-1]` returns 0).

---

### Part 5: Commitment Fee

The commitment fee accrues on the undrawn portion of the facility.

```
  ## h_wcf_comm_fee: WCF commitment fee

    /// @label WCF undrawn balance BEG
    /// @unit $ 000s
    calc[n] wcf_und_beg = ({{wcf_comm_amt}}-{{wcf_bal_beg[n]}})*{{tot_debt_term_flag[n]}}

    /// @label WCF commitment fee POS
    /// @unit $ 000s
    calc[n] wcf_cmp_fee_pos = {{wcf_comm_fee}}*{{days_in_period[n]}}/{{wcf_dc_conv}}*{{wcf_und_beg[n]}}*{{ppf_actual[n]}}*{{semi_qtr_flag[n]}}

    /// @label WCF commitment fee
    /// @unit $ 000s
    calc[n] wcf_cmp_fee = -1*{{wcf_cmp_fee_pos[n]}}
```

#### How the commitment fee works

`Rate * Days / Day count convention * Undrawn balance * Timing flags`. The undrawn balance is `Committed amount - Beginning balance`, active during the total debt term. The fee only accrues after financial close and on payment dates.

---

### Part 6: Upfront Fee

The upfront fee is charged once, at the first drawdown (first operations period).

```
  ## h_wcf_upfront_fee: WCF upfront fee

    /// @label WCF upfront fee POS
    /// @unit $ 000s
    calc[n] wcf_upf_pos = {{wcf_upfront_fee}}*{{wcf_comm_amt}}*{{oppsp_sem_qtr[n]}}

    /// @label WCF upfront fee
    /// @unit $ 000s
    calc[n] wcf_upfront_fee_cf = -1*{{wcf_upf_pos[n]}}
```

#### How the upfront fee works

`Rate * Committed amount * First operations period flag`. The `oppsp_sem_qtr` flag fires once in the first operations period, charging the full upfront fee as a one-time cost.

---

### Part 7: Interest

Interest accrues on the drawn balance at the margin plus the floating base rate.

```
  ## h_wcf_interest: WCF interest

    /// @label WCF interest accrued and paid POS
    /// @unit $ 000s
    calc[n] wcf_int_pos = ({{wcf_margin}}+{{base_rate[n]}})/{{wcf_dc_conv}}*{{days_in_period[n]}}*{{wcf_bal_beg[n]}}*{{ppf_actual[n]}}*{{semi_qtr_flag[n]}}

    /// @label WCF interest accrued and paid
    /// @unit $ 000s
    calc[n] wcf_int_acr_pay = -1*{{wcf_int_pos[n]}}
```

#### How interest works

`(Margin + Base rate) / Day count convention * Days in period * Drawn balance * Timing flags`. Interest is calculated on the beginning-of-period drawn balance, using the actual/360 (or similar) day count convention. It is only charged after financial close and on payment dates.

---

### Part 8: Withholding Tax

If the lender is subject to withholding tax, fees and interest must be grossed up.

```
  ## h_wcf_wht: WCF withholding tax

    /// @label WHT on WCF fees
    /// @unit $ 000s
    calc[n] wcf_tax_fees = SUM(§{{wcf_cmp_fee_pos[n]}},{{wcf_upf_pos[n]}}§)*(1/(1-{{wht_rate_wcf_fees}})-1)

    /// @label WHT on WCF interest
    /// @unit $ 000s
    calc[n] wcf_tax_int = {{wcf_int_pos[n]}}*(1/(1-{{wht_rate_wcf_int}})-1)

    /// @label WHT on WCF interest and fees POS
    /// @unit $ 000s
    calc[n] wcf_tax_int_fees_pos = SUM(§{{wcf_tax_fees[n]}},{{wcf_tax_int[n]}}§)

    /// @label WHT on WCF interest and fees
    /// @unit $ 000s
    calc[n] wcf_tax_int_fees = -1*{{wcf_tax_int_fees_pos[n]}}
```

#### How withholding tax works

The gross-up formula `amount * (1/(1-rate) - 1)` converts a net payment into the additional tax amount that must be paid on top. When `wht_rate = 0`, the expression equals 0 (no tax). When `wht_rate = 0.05` (5%), the multiplier is `1/(1-0.05) - 1 = 0.0526`, meaning ~5.26% extra on top of the net amount.

> **Division by zero protection**: If `wht_rate = 1` (100%, meaning all payments are tax), the formula `1/(1-1)` would divide by zero. In practice this never occurs, but the VBScript implementation guards against it with an explicit check. In Rhubarb, this edge case does not need explicit handling unless the model allows a rate of exactly 1.

---

## Financial Statement Integration

The WCF produces outputs that flow into multiple downstream areas of the model.

### Income Statement

WCF costs appear as financing expenses:

| Item | Sign | Where |
|------|------|-------|
| Commitment fee (`wcf_cmp_fee`) | Negative | Interest/financing costs |
| Upfront fee (`wcf_upfront_fee_cf`) | Negative | Interest/financing costs |
| Interest (`wcf_int_acr_pay`) | Negative | Interest/financing costs |
| Withholding tax (`wcf_tax_int_fees`) | Negative | WHT expense or financing costs |

These reduce profit before tax. The sign-flipped `_pos` versions are used where positive values are needed (e.g. tax base calculations).

### Cash Flow Statement

WCF items appear in the cash flow waterfall:

| Item | Position in Waterfall | Sign |
|------|----------------------|------|
| WCF drawdown (`wcf_drawdown`) | Financing activities | Positive (cash in) |
| WCF repayment (`wcf_repayment`) | Financing activities | Negative (cash out) |
| Commitment fee (`wcf_cmp_fee`) | Financing costs | Negative |
| Upfront fee (`wcf_upfront_fee_cf`) | Financing costs | Negative |
| Interest (`wcf_int_acr_pay`) | Financing costs | Negative |
| WHT (`wcf_tax_int_fees`) | Financing costs | Negative |

In some models, all WCF cash flows are grouped together in the waterfall. In others, the drawdown/repayment flows separately from the fee/interest flows.

### Balance Sheet

| Item | Balance Sheet Line | Notes |
|------|-------------------|-------|
| WCF balance (`wcf_balance`) | Long-term debt / Total non-current liabilities | Add to the sum of all debt facility balances |

The WCF balance is included alongside senior debt tranches, standby facilities, and other debt when computing total long-term debt.

### Tax Calculations

| Item | Usage |
|------|-------|
| Fees POS (`wcf_cmp_fee_pos + wcf_upf_pos`) | Included in total fees for WHT tax base calculation |
| WCF balance (`wcf_balance`) | Included in total NCL for Zakat base calculation |

### Sizing Check

| Item | Usage |
|------|-------|
| Maximum target (`wcf_max_targ`) | Compared against `wcf_comm_amt` to flag if facility is undersized |

```
// On the InpC sheet, alongside the WCF committed amount input:
calc wcf_size_alert = IF({{wcf_comm_amt}}<{{wcf_max_targ}},1,0)
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Operations only | Drawdowns and repayments gated by `oper_flag` |
| Capped at commitment | `MIN(available_balance, target_drawdown)` |
| Full repayment at project end | `IF(eopp_flag=1, beginning_balance, ...)` |
| Sign convention | `_pos` versions are positive; final outputs multiply by -1 |
| Revolving balance | `bal_beg + drawdown - repayment = balance` |
| Commitment fee on undrawn | `rate * days / dc_conv * (commitment - balance)` |
| Upfront fee once | `rate * commitment * first_operations_flag` |
| Interest on drawn | `(margin + base_rate) / dc_conv * days * balance` |
| WHT gross-up | `amount * (1/(1-rate) - 1)` |
| Payment timing | Fees and interest gated by `semi_qtr_flag` and `ppf_actual` |
| Day count convention | All rate calculations use `days_in_period / dc_conv` |
| Recursive balance | `wcf_balance[n-1]` feeds into `wcf_bal_beg[n]` |

---

## Verification

- WCF drawdowns should only occur during operations when working capital is negative
- WCF repayments should only occur when working capital reverses to positive
- WCF balance should never exceed the committed amount
- WCF balance should be zero before operations begin and zero at end of project
- `wcf_max_targ` should be less than or equal to `wcf_comm_amt` (otherwise alert fires)
- Commitment fee should be higher when the balance is low (more undrawn = higher fee)
- Interest should be higher when the balance is high (more drawn = more interest)
- Upfront fee should appear exactly once, in the first operations period
- If WHT rates are zero, all tax outputs should be zero
- Total drawdowns minus total repayments over the project life should equal zero (facility fully repaid)
