---
name: build-debt-equity-bridge-loan
description: For building an Equity Bridge Loan (EBL) facility on a construction-period monthly sheet in a financial model.
---

# Purpose

Build an Equity Bridge Loan (EBL) facility that provides short-term debt financing during construction in place of equity contributions. The EBL is drawn during construction to fund the equity portion of project costs, accrues interest (which may be paid or rolled up into the balance), charges upfront and commitment fees, levies letter-of-credit fees on the outstanding balance, includes an agent bank fee, and is repaid at the end of construction (PCOD). The calculation runs on a **monthly construction timeline** with quarterly timeline conversions for downstream use.

---

## Concept Overview

An Equity Bridge Loan bridges the gap between equity commitments and actual equity injection. Sponsors commit equity but defer payment by drawing on the EBL during construction; the EBL is then repaid from equity contributions at or around commercial operation date (COD).

The calculation follows this logical flow:

1. **Drawdown** - Draw EBL to cover equity-funded construction costs, capped at the committed amount
2. **Balance** - Track outstanding balance (BEG + draws + rolled-up amounts - repayment)
3. **Interest** - Floating rate interest on the drawn balance (hedged + unhedged split)
4. **Paid vs rolled up** - Interest and fees split between cash-paid and capitalised (rolled into balance)
5. **Upfront fee** - One-time fee at financial close
6. **Commitment fee** - Accrues on the undrawn balance during construction
7. **Agent bank fee** - Periodic fee to the agent bank during construction
8. **LC fee** - Letter of credit fee on the outstanding balance
9. **Repayment** - Full or partial repayment at end of construction
10. **Quarterly conversion** - Aggregate monthly figures for downstream quarterly sheets

### Key Characteristics

| Feature | Description |
|---------|-------------|
| Construction only | Active during the construction period, repaid at/around COD |
| Non-revolving | Drawn progressively, not re-drawn after repayment |
| Pro-rata or sequential | Drawdowns may follow pro-rata debt/equity funding or sequential (equity-first) logic |
| Hedged/unhedged split | Interest base rate is a blend of hedged (swap) and unhedged (forward curve) portions |
| Paid/rolled up split | A configurable portion of interest and fees is paid in cash; the remainder is capitalised into the balance |
| Monthly timeline | Calculations on the monthly construction sheet with quarterly roll-ups |

### Timeline

This calculation belongs on the **construction monthly sheet**. Quarterly timeline conversions are included for downstream use on quarterly sheets (Debt, Financial Statements, D&A).

---

## Required Inputs (create on InpC sheet)

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| `ebl_comm_amt` | EBL committed amount | $ 000s | 500,000 |
| `ebl_comm_amt_addon` | EBL additional committed amount (rolled-up fees) | $ 000s | 0 |
| `ebl_active` | EBL active flag (1 = on, 0 = off) | flag | 1 |
| `ebl_pct_repay_cod` | % of EBL repaid at COD | % | 1 |
| `ebl_int_fee_pct_paid` | % of interest and fees paid in cash (vs rolled up) | % | 0 |
| `ebl_prorata_funding` | Pro-rata funding flag (1 = pro-rata, 0 = sequential) | flag | 1 |
| `ebl_margin` | EBL margin | % p.a. | 0.02 |
| `ebl_margin_sensi` | EBL margin sensitivity | % p.a. | 0 |
| `ebl_dc_conv` | Day count convention | days | 360 |
| `ebl_pct_hedged` | % of EBL hedged during construction | % | 0.75 |
| `ebl_swap_margin` | EBL swap range mid-point margin | % p.a. | 0 |
| `ebl_swap_rate` | EBL effective swap rate | % p.a. | 0.04 |
| `ebl_pct_usd` | % of EBL denominated in USD (for blended rate) | % | 0.5 |
| `ebl_upfront_fee` | EBL upfront fee rate | % | 0.015 |
| `ebl_comm_fee_pct` | EBL commitment fee (as % of margin) | % | 0.5 |
| `ebl_agent_fee` | EBL agent bank fee (annual) | $ 000s | 120 |
| `ebl_agent_fee_pct_usd` | % of agent fee escalated by US PPI | % | 0.5 |
| `ebl_agent_fee_pct_local` | % of agent fee escalated by local CPI | % | 0.5 |
| `ebl_lc_fee` | EBL letter of credit fee rate | % p.a. | 0.005 |
| `ebl_lc_incl_cost` | Include EBL LC in construction costs (1 = yes) | flag | 1 |
| `debt_equity_ratio` | Target debt-to-total-funding ratio | ratio | 0.75 |

### Example InpC snippet

```
## h_ebl_inputs: Equity bridge loan inputs

  /// @label EBL committed amount
  /// @unit $ 000s
  input ebl_comm_amt = [500000]

  /// @label EBL additional committed amount (rolled-up fees)
  /// @unit $ 000s
  input ebl_comm_amt_addon = [0]

  /// @label EBL active flag
  /// @unit flag
  input ebl_active = [1]

  /// @label % of EBL repaid at COD
  /// @unit %
  input ebl_pct_repay_cod = [1]

  /// @label % of interest and fees paid in cash
  /// @unit %
  input ebl_int_fee_pct_paid = [0]

  /// @label Pro-rata funding flag
  /// @unit flag
  input ebl_prorata_funding = [1]

  /// @label EBL margin
  /// @unit % p.a.
  input ebl_margin = [0.02]

  /// @label EBL margin sensitivity
  /// @unit % p.a.
  input ebl_margin_sensi = [0]

  /// @label EBL day count convention
  /// @unit days
  input ebl_dc_conv = [360]

  /// @label % of EBL hedged during construction
  /// @unit %
  input ebl_pct_hedged = [0.75]

  /// @label EBL swap range mid-point margin
  /// @unit % p.a.
  input ebl_swap_margin = [0]

  /// @label EBL effective swap rate
  /// @unit % p.a.
  input ebl_swap_rate = [0.04]

  /// @label % of EBL denominated in USD
  /// @unit %
  input ebl_pct_usd = [0.5]

  /// @label EBL upfront fee rate
  /// @unit %
  input ebl_upfront_fee = [0.015]

  /// @label EBL commitment fee as % of margin
  /// @unit %
  input ebl_comm_fee_pct = [0.5]

  /// @label EBL agent bank fee (annual)
  /// @unit $ 000s
  input ebl_agent_fee = [120]

  /// @label % of agent fee escalated by US PPI
  /// @unit %
  input ebl_agent_fee_pct_usd = [0.5]

  /// @label % of agent fee escalated by local CPI
  /// @unit %
  input ebl_agent_fee_pct_local = [0.5]

  /// @label EBL letter of credit fee rate
  /// @unit % p.a.
  input ebl_lc_fee = [0.005]

  /// @label Include EBL LC in construction costs
  /// @unit flag
  input ebl_lc_incl_cost = [1]
```

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

### Funding Requirement (Construction Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Total funding requirement per period | `fund_req` | Total construction cost to be funded each period |
| Funding requirement after initial equity | `fund_req_post_init` | Fund req minus any initial share capital injected |
| Target debt-to-funding ratio | `debt_equity_ratio` | From inputs or solver; determines pro-rata split |

> **Adapt for your model**: The funding requirement drives EBL drawdowns. A simpler model may have a single `fund_req` series. A more complex model may subtract initial share capital first, then split between debt and equity portions.

### Timing Flags (Time Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Construction period flag (monthly) | `constr_flag_m` | 1 during construction months |
| Financial close date flag | `fc_date_flag` | 1 in the financial close period |
| Construction with FC overlap flag | `constr_fc_overlap` | 1 when construction and FC coincide in same period |
| Last construction period flag | `last_constr_m` | 1 in the final construction month |
| Post-financial-close actual flag | `ppf_actual` | 1 after financial close |
| PCOD scheduled flag | `pcod_sched_flag` | 1 in the scheduled PCOD period |
| Days in period (monthly) | `days_in_period_m` | Calendar days in each month |
| Days in construction period | `days_constr` | Days of construction activity per month |
| Months in year | `months_in_year` | 12 (constant) |
| Quarterly period counter | `qtr_pcnt` | Maps monthly periods to quarterly periods |
| Quarterly column counter | `col_cnt` | Column counter on the quarterly timeline |

### Base Rates (Inputs or Macro Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| USD forward rate curve (e.g. SOFR) | `usd_fwd_rate` | Monthly forward rates |
| Local forward rate curve (e.g. SAIBOR) | `local_fwd_rate` | Monthly forward rates |

### Escalation Indices (Macro Sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| US PPI escalation index (monthly) | `ppi_index_m` | For agent fee USD escalation |
| Local CPI escalation index (monthly) | `cpi_index_m` | For agent fee local escalation |

### Other References

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Check tolerance | `ChkTol` | Small tolerance for check calculations |
| Year day count | `yr_day360` | 360 (for LC fee day-count) |

---

## Calculations

### Part 1: EBL LC Fees

Letter of credit fees accrue on the outstanding EBL balance during construction. These may be included in construction costs or excluded depending on a toggle.

```
// MONTHLY TIMELINE

# h_ebl: EQUITY BRIDGE LOAN

  ## h_ebl_lc: EBL letter of credit fees

    /// @label EBL LC fee - monthly
    /// @unit $ 000s
    calc[n] ebl_lc_mth = {{ebl_lc_fee}}/{{yr_day360}}*{{ebl_bal_beg[n]}}*{{days_constr[n]}}

    /// @label EBL LC fee included in construction costs
    /// @unit $ 000s
    calc[n] ebl_lc_cost = {{ebl_lc_mth[n]}}*{{ebl_lc_incl_cost}}

    /// @label EBL LC fee excluded from construction costs (for sponsor IRR) POS
    /// @unit $ 000s
    calc[n] ebl_lc_excl_pos = {{ebl_lc_mth[n]}}*(1-{{ebl_lc_incl_cost}})

    /// @label EBL LC fee excluded from construction costs (for sponsor IRR)
    /// @unit $ 000s
    calc[n] ebl_lc_excl = -1*{{ebl_lc_excl_pos[n]}}
```

#### How LC fees work

`LC fee rate / 360 * Outstanding balance * Construction days in period`. The LC fee is charged on the drawn balance, accruing daily during construction. A toggle (`ebl_lc_incl_cost`) determines whether the fee is capitalised into construction costs (and thus funded) or treated as a separate sponsor cost for IRR purposes.

> **Adapt for your model**: Some models do not have EBL LC fees. If not needed, omit this section entirely. If the model has separate LC fee rates per sponsor, each sponsor's LC fee is calculated separately using their own rate and ownership percentage.

---

### Part 2: Drawdown

The EBL is drawn to fund the equity portion of construction costs. Drawdowns can follow pro-rata (debt and equity drawn together) or sequential (equity drawn first) logic.

```
  ## h_ebl_drawdown: EBL drawdown

    /// @label EBL committed amount total
    /// @unit $ 000s
    calc ebl_comm_total = SUM(§{{ebl_comm_amt}}, {{ebl_comm_amt_addon}}§)

    /// @label Undrawn EBL balance
    /// @unit $ 000s
    calc[n] ebl_undrawn = {{ebl_comm_total}}-SUM({{ebl_draw[:n]}})

    /// @label Target debt drawdown
    /// @unit $ 000s
    calc[n] tgt_debt_draw = {{debt_equity_ratio}}*{{fund_req[n]}}

    /// @label Target equity drawdown
    /// @unit $ 000s
    calc[n] tgt_eq_draw = {{fund_req[n]}}-{{tgt_debt_draw[n]}}

    /// @label Target EBL drawdown (pro-rata)
    /// @unit $ 000s
    calc[n] tgt_ebl_prorata = {{tgt_eq_draw[n]}}-{{init_shrcap[n]}}

    /// @label EBL drawdown
    /// @unit $ 000s
    calc[n] ebl_draw = IF({{ebl_prorata_funding}}=1,MAX(0,MIN({{tgt_ebl_prorata[n]}},{{ebl_undrawn[n]}})),MAX(0,MIN({{fund_req_post_init[n]}},{{ebl_undrawn[n]}})))*{{ebl_active}}

    /// @label EBL drawdown (negative for cost of debt)
    /// @unit $ 000s
    calc[n] ebl_draw_neg = -1*{{ebl_draw[n]}}
```

#### How drawdowns work

1. **Pro-rata mode** (`ebl_prorata_funding = 1`): Each period's funding requirement is split into debt and equity portions using the target debt-equity ratio. The equity portion (minus any initial share capital) is drawn from the EBL, capped at the undrawn balance.
2. **Sequential mode** (`ebl_prorata_funding = 0`): The full funding requirement (after initial equity) is drawn from the EBL first, up to the available balance. Senior debt only draws after the EBL is fully drawn.

Both modes are gated by `ebl_active` (set to 0 to disable the EBL entirely).

> **Adapt for your model**: The pro-rata vs sequential logic depends on the project's funding waterfall. Some models have additional logic for standby equity or development cost carve-outs that affect the equity portion available to the EBL.

---

### Part 3: Balance

The EBL balance tracks the outstanding amount including capitalised (rolled-up) interest and fees.

```
  ## h_ebl_balance: EBL balance

    /// @label EBL balance BEG
    /// @unit $ 000s
    calc[n] ebl_bal_beg = {{ebl_balance[n-1]}}

    /// @label EBL balance
    /// @unit $ 000s
    calc[n] ebl_balance = {{ebl_bal_beg[n]}}+SUM(§{{ebl_draw[n]}},{{ebl_int_rolled[n]}},{{ebl_upf_rolled[n]}},{{ebl_cmf_rolled[n]}}§)-{{ebl_repay[n]}}

    /// @label EBL balance at end of construction
    /// @unit $ 000s
    calc ebl_bal_end_constr = SUMPRODUCT({{ebl_balance[:]}},{{last_constr_m[:]}})
```

#### How the balance works

Standard roll-forward: `BEG + Drawdowns + Rolled-up interest + Rolled-up upfront fee + Rolled-up commitment fee - Repayment = END`. Items that are paid in cash do not affect the balance; only the rolled-up (capitalised) portions increase it.

The end-of-construction balance is extracted using `SUMPRODUCT` with the last-construction-period flag for use in gearing calculations.

---

### Part 4: Interest

Interest is calculated using a blended base rate that combines hedged (swap) and unhedged (forward curve) portions, plus a margin.

```
  ## h_ebl_interest: EBL interest

    /// @label EBL effective swap rate
    /// @unit %
    calc ebl_eff_swap = ({{ebl_pct_usd}}*{{ebl_swap_rate}})+(1-{{ebl_pct_usd}})*{{ebl_swap_rate_local}}

    /// @label EBL effective forward curve
    /// @unit % p.a.
    calc[n] ebl_eff_fwd = ({{ebl_pct_usd}}*{{usd_fwd_rate[n]}})+(1-{{ebl_pct_usd}})*{{local_fwd_rate[n]}}

    /// @label EBL availability period base rate
    /// @unit % p.a.
    calc[n] ebl_base_rate = IF(OR({{constr_flag_m[n]}}=1,{{fc_date_flag[n]}}=1),({{ebl_pct_hedged}}*({{ebl_swap_margin}}+{{ebl_eff_swap}}))+((1-{{ebl_pct_hedged}})*({{ebl_eff_fwd[n]}})),0)

    /// @label EBL margin post sensitivity
    /// @unit % p.a.
    calc ebl_margin_total = SUM(§{{ebl_margin_sensi}},{{ebl_margin}}§)

    /// @label EBL period interest rate
    /// @unit %
    calc[n] ebl_period_rate = ({{ebl_margin_total}}+{{ebl_base_rate[n]}})/{{ebl_dc_conv}}*{{days_in_period_m[n]}}*OR({{constr_flag_m[n]}}=1,{{fc_date_flag[n]}}=1)

    /// @label EBL interest
    /// @unit $ 000s
    calc[n] ebl_interest = IF(OR({{constr_fc_overlap[n]}}=1,{{fc_date_flag[n]}}=1),{{ebl_bal_beg[n]}}+{{ebl_draw[n]}},{{ebl_bal_beg[n]}})*{{ebl_period_rate[n]}}*{{ppf_actual[n]}}

    /// @label EBL interest - paid
    /// @unit $ 000s
    calc[n] ebl_int_paid = (1-{{ebl_int_fee_pct_paid}})*{{ebl_interest[n]}}

    /// @label EBL interest - rolled up
    /// @unit $ 000s
    calc[n] ebl_int_rolled = {{ebl_interest[n]}}-{{ebl_int_paid[n]}}
```

#### How interest works

1. **Blended swap rate**: Weighted average of USD swap rate and local swap rate based on the currency split (`ebl_pct_usd`).
2. **Blended forward curve**: Same weighting applied to the USD and local forward rate curves.
3. **Base rate**: During construction, a blend of hedged portion (swap margin + swap rate) and unhedged portion (forward curve). Zero outside construction.
4. **Period rate**: `(Margin + Base rate) / Day count * Days in period`, active during construction.
5. **Interest amount**: Period rate applied to the balance. In periods where construction and financial close overlap, interest is charged on BEG + drawdown (full period exposure). Otherwise, just BEG balance.
6. **Paid vs rolled**: The `ebl_int_fee_pct_paid` input determines the cash-paid fraction. If 0, all interest is rolled up (capitalised). If 1, all interest is paid in cash.

> **Adapt for your model**: The hedging structure varies. Some models use a fixed hedge percentage input; others read the hedge profile from a Swap sheet (varying by period). If hedge percentages vary by period, replace `{{ebl_pct_hedged}}` with a timeseries reference `{{ebl_hedge_pct[n]}}`. If the EBL is entirely floating (no hedge), the base rate simplifies to just the forward curve.

---

### Part 5: Upfront Fee

A one-time fee charged at financial close on the total committed amount.

```
  ## h_ebl_upfront: EBL upfront fee

    /// @label EBL upfront fee
    /// @unit $ 000s
    calc[n] ebl_upf = {{ebl_upfront_fee}}*SUM(§{{ebl_comm_amt}},{{ebl_comm_amt_addon}}§)*{{fc_date_flag[n]}}*{{ebl_active}}

    /// @label EBL upfront fee - paid
    /// @unit $ 000s
    calc[n] ebl_upf_paid = (1-{{ebl_int_fee_pct_paid}})*{{ebl_upf[n]}}

    /// @label EBL upfront fee - rolled up
    /// @unit $ 000s
    calc[n] ebl_upf_rolled = {{ebl_upf[n]}}-{{ebl_upf_paid[n]}}
```

#### How the upfront fee works

`Rate * Committed amount * FC date flag`. Fires once at financial close. The paid/rolled split follows the same ratio as interest.

---

### Part 6: Commitment Fee

The commitment fee accrues on the undrawn portion of the facility during construction.

```
  ## h_ebl_comm_fee: EBL commitment fee

    /// @label EBL undrawn balance
    /// @unit $ 000s
    calc[n] ebl_cmf_undrawn = (SUM(§{{ebl_comm_amt}},{{ebl_comm_amt_addon}}§)-IF({{constr_fc_overlap[n]}}=1,SUM(§{{ebl_bal_beg[n]}},{{ebl_draw[n]}}§),{{ebl_bal_beg[n]}}))*{{ebl_active}}

    /// @label EBL commitment fee
    /// @unit $ 000s
    calc[n] ebl_cmf = {{ebl_cmf_undrawn[n]}}*{{ppf_actual[n]}}*{{ebl_margin}}*{{ebl_comm_fee_pct}}/{{ebl_dc_conv}}*{{days_in_period_m[n]}}*(SUM({{pcod_sched_flag[:n]}})=0)

    /// @label EBL commitment fee - paid
    /// @unit $ 000s
    calc[n] ebl_cmf_paid = (1-{{ebl_int_fee_pct_paid}})*{{ebl_cmf[n]}}

    /// @label EBL commitment fee - rolled up
    /// @unit $ 000s
    calc[n] ebl_cmf_rolled = {{ebl_cmf[n]}}-{{ebl_cmf_paid[n]}}
```

#### How the commitment fee works

`Undrawn balance * Margin * Commitment fee % / Day count * Days * Timing flags`. The undrawn balance accounts for the FC overlap period (where both BEG balance and current drawdown reduce available commitment). The fee stops accruing once PCOD is scheduled (`SUM(pcod_sched_flag[:n]) = 0` ensures it's pre-PCOD only).

> **Adapt for your model**: The commitment fee is often expressed as a percentage of the margin (e.g. 50% of the 2% margin = 1% commitment fee rate). Some models use an absolute commitment fee rate instead. Adjust accordingly.

---

### Part 7: Agent Bank Fee

A periodic fee paid to the facility agent during construction, escalated by inflation indices.

```
  ## h_ebl_agent_fee: EBL agent bank fee

    /// @label EBL agent fee - base (monthly)
    /// @unit $ 000s
    calc[n] ebl_agent_base = ({{ebl_agent_fee}}/{{months_in_year}})*{{ppf_actual[n]}}

    /// @label EBL agent bank fee during construction
    /// @unit $ 000s
    calc[n] ebl_agent_fee_constr = {{ebl_agent_base[n]}}*{{ebl_agent_fee_pct_usd}}*{{ppi_index_m[n]}}+{{ebl_agent_base[n]}}*{{ebl_agent_fee_pct_local}}*{{cpi_index_m[n]}}+{{ebl_agent_base[n]}}*(1-SUM(§{{ebl_agent_fee_pct_usd}},{{ebl_agent_fee_pct_local}}§))
```

#### How the agent fee works

The annual agent fee is divided by 12 for a monthly amount, then escalated in three components:
- USD portion: escalated by US PPI index
- Local portion: escalated by local CPI index
- Residual: unescalated

> **Adapt for your model**: Simpler models may have no agent fee or a flat unescalated fee. If no escalation is needed, simplify to `(annual_fee / 12) * construction_flag`.

---

### Part 8: Totals - Interest and Fees Paid

Aggregate all paid components for cash flow reporting.

```
  ## h_ebl_total_paid: EBL interest and fees - paid

    /// @label EBL interest and fees paid POS
    /// @unit $ 000s
    calc[n] ebl_int_fees_paid_pos = SUM(§{{ebl_int_paid[n]}},{{ebl_upf_paid[n]}},{{ebl_cmf_paid[n]}},{{ebl_agent_fee_constr[n]}}§)

    /// @label EBL interest and fees paid
    /// @unit $ 000s
    calc[n] ebl_int_fees_paid = -1*{{ebl_int_fees_paid_pos[n]}}
```

---

### Part 9: Totals - Interest and Fees Rolled Up

Aggregate all capitalised components for the balance roll-forward.

```
  ## h_ebl_total_rolled: EBL interest and fees - rolled up

    /// @label EBL interest and fees rolled up
    /// @unit $ 000s
    calc[n] ebl_int_fees_rolled = SUM(§{{ebl_int_rolled[n]}},{{ebl_upf_rolled[n]}},{{ebl_cmf_rolled[n]}}§)

    /// @label EBL interest and fees rolled up - total
    /// @unit $ 000s
    calc ebl_rolled_total = SUM({{ebl_int_fees_rolled[:]}})
```

---

### Part 10: Repayment

The EBL is repaid at the end of construction. A toggle controls whether full or partial repayment occurs at PCOD.

```
  ## h_ebl_repayment: EBL repayment

    /// @label EBL repayment POS
    /// @unit $ 000s
    calc[n] ebl_repay = {{ebl_pct_repay_cod}}*{{ebl_bal_beg[n]}}*{{last_constr_m[n]}}

    /// @label EBL repayment
    /// @unit $ 000s
    calc[n] ebl_repay_neg = -1*{{ebl_repay[n]}}
```

#### How repayment works

`% repaid at COD * BEG balance * Last construction period flag`. If `ebl_pct_repay_cod = 1`, the entire balance is repaid at the end of construction. If less than 100%, the residual balance is converted to a shareholder loan or equity at COD.

> **Adapt for your model**: Some models allow partial EBL repayment with the remainder refinanced into a holdco-level EBL. The repayment amount then triggers a holdco EBL drawdown on a separate HoldCo sheet.

---

### Part 11: Quarterly Timeline Conversions

Monthly EBL figures must be aggregated to the quarterly timeline for use on downstream sheets.

```
  ## h_ebl_qtr: EBL quarterly timeline conversion

    /// @label EBL drawdown (quarterly)
    /// @unit $ 000s
    calc[n] ebl_draw_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_draw[:]}})

    /// @label EBL drawdown negative (quarterly)
    /// @unit $ 000s
    calc[n] ebl_draw_neg_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_draw_neg[:]}})

    /// @label EBL interest and fees paid POS (quarterly)
    /// @unit $ 000s
    calc[n] ebl_paid_pos_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_int_fees_paid_pos[:]}})

    /// @label EBL interest and fees paid (quarterly)
    /// @unit $ 000s
    calc[n] ebl_paid_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_int_fees_paid[:]}})

    /// @label EBL interest and fees rolled up (quarterly)
    /// @unit $ 000s
    calc[n] ebl_rolled_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_int_fees_rolled[:]}})

    /// @label EBL repayment POS (quarterly)
    /// @unit $ 000s
    calc[n] ebl_repay_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_repay[:]}})

    /// @label EBL LC fee (quarterly)
    /// @unit $ 000s
    calc[n] ebl_lc_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_lc_cost[:]}})
```

---

### Part 12: Funding Requirement for Senior Debt

The EBL drawdown reduces the amount that must be funded by senior debt.

```
  ## h_ebl_senior_debt_funding: Senior debt funding requirement

    /// @label Funding requirement for senior debt
    /// @unit $ 000s
    calc[n] sen_debt_fund_req = IF({{ebl_active}}=1,{{fund_req_post_init[n]}}-{{ebl_draw[n]}},{{fund_req_post_init[n]}}-{{eq_draw_post_init[n]}})
```

#### How this works

When the EBL is active, the senior debt funds the total requirement minus EBL draws. When the EBL is inactive, the senior debt funds the total requirement minus direct equity draws. This calculation feeds directly into the senior debt drawdown schedule.

---

### Part 13: EBL Finance Cost (for capitalisation)

Summarise EBL finance costs for the D&A / capitalised finance cost calculations.

```
  ## h_ebl_fin_cost: EBL finance cost

    /// @label EBL finance costs
    /// @unit $ 000s
    calc[n] ebl_fin_cost = SUM(§{{ebl_cmf[n]}},{{ebl_upf[n]}}§)

    /// @label EBL finance costs (quarterly)
    /// @unit $ 000s
    calc[n] ebl_fin_cost_qtr = SUMIF({{qtr_pcnt[:]}},{{col_cnt[n]}},{{ebl_fin_cost[:]}})
```

---

### Part 14: Financial Expenses Including EBL

Total financial expenses during construction including EBL components, used for gearing and capex analysis.

```
  ## h_ebl_fin_exp: Financial expenses including EBL during construction

    /// @label Financial expenses incl. EBL during construction
    /// @unit $ 000s
    calc[n] finexp_incl_ebl = SUM(§{{fin_exp_senior_debt[n]}},{{ebl_int_paid[n]}},{{ebl_cmf_paid[n]}},{{ebl_upf_paid[n]}},{{ebl_agent_fee_constr[n]}}§)
```

---

### Part 15: Gearing

The EBL balance at end of construction feeds into the gearing calculation.

```
  ## h_ebl_gearing: Gearing

    /// @label EBL balance for gearing
    /// @unit $ 000s
    calc ebl_for_gearing = IF(OR({{ebl_active}}=0,{{ebl_pct_repay_cod}}=1),{{shl_bal_end_constr}},{{ebl_bal_end_constr}}-{{ebl_comm_amt_addon}})

    /// @label Gearing at end of construction
    /// @unit ratio
    calc gearing_end_constr = SUM(§{{sen_debt_conv_amt}},{{stby_debt_draw}}§)/SUM(§{{sen_debt_conv_amt}},{{stby_debt_draw}},{{shrcap_bal_end_constr}},{{stby_eq_draw}},{{ebl_for_gearing}}§)
```

#### How gearing works

If the EBL is fully repaid at COD (`ebl_pct_repay_cod = 1`), the gearing denominator uses the shareholder loan balance instead (since the EBL was refinanced into equity). If the EBL is only partially repaid, the residual EBL balance (minus add-on commitment for rolled fees) counts as quasi-equity in the denominator.

> **Adapt for your model**: Gearing calculations vary significantly. The key point is that the EBL residual balance (if any) must be included in the equity side of the gearing ratio, since the EBL is an equity substitute.

---

## Financial Statement Integration

The EBL produces outputs that flow into multiple downstream areas.

### Cash Flow Waterfall (Financial Statements Sheet)

| Item | Sign | Position |
|------|------|----------|
| EBL drawdown (`ebl_draw_qtr`) | Positive | Sources of funds / Financing activities |
| EBL interest and fees paid (`ebl_paid_qtr`) | Negative | Financing costs |
| EBL repayment (`ebl_repay_qtr`, sign-flipped) | Negative | Uses of funds / Financing activities |

### Sources and Uses of Funds

| Item | Position |
|------|----------|
| EBL drawdown | Sources of funds |
| EBL repayment | Uses of funds |
| EBL interest paid | Uses of funds |
| EBL upfront fee paid | Uses of funds |
| EBL commitment fee paid | Uses of funds |
| EBL agent bank fee | Uses of funds |
| EBL LC fee (if included in costs) | Construction costs |

### Capitalised Finance Costs (D&A Sheet)

| Item | Usage |
|------|-------|
| EBL interest and fees paid POS (`ebl_paid_pos_qtr`) | Added to capitalised finance costs during construction |
| EBL interest and fees rolled up (`ebl_rolled_qtr`) | Added to capitalised finance costs during construction |

These flow into the WIP (work-in-progress) asset balance and ultimately into the depreciable asset base. Through D&A, they also enter the tax calculation as part of interest and fees deductions against taxable profit.

### Debt Sheet (Quarterly)

| Item | Usage |
|------|-------|
| EBL drawdown (quarterly) | EBL balance profile |
| EBL interest and fees rolled up (quarterly) | EBL balance additions |
| EBL repayment (quarterly) | EBL balance reductions |
| EBL drawdown negative | Average cost of EBL (XIRR) input |
| EBL interest and fees paid POS | Average cost of EBL (XIRR) input |
| EBL LC fee (monthly) | Average cost of EBL (XIRR) input |
| EBL repayment | Average cost of EBL (XIRR) input |

### Balance Sheet

| Item | Line |
|------|------|
| EBL balance (from Debt sheet quarterly profile) | Non-current liabilities (during construction) |

### Gearing

| Item | Usage |
|------|-------|
| EBL balance at end construction | Equity side of gearing ratio (if not fully repaid) |
| SHL balance (if EBL fully repaid) | Replaces EBL in gearing ratio |

### Senior Debt Sizing

| Item | Usage |
|------|-------|
| Senior debt funding requirement | Drives senior debt drawdown schedule |
| Senior debt funding requirement | Feeds standby equity/debt sizing |

### Swap / Hedging

| Item | Usage |
|------|-------|
| EBL BEG/END balance | Provides notional profile for EBL interest rate hedges |

### Solver / Circular Resolution

| Item | Usage |
|------|-------|
| EBL rolled-up total | Check value for solver convergence (rolled interest is circular with balance) |

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Construction only | All calculations gated by construction period flags |
| Capped at commitment | `MIN(target_drawdown, undrawn_balance)` |
| Pro-rata vs sequential | Toggle switches between two drawdown logics |
| Hedged/unhedged blend | Base rate = weighted average of swap rate and forward curve |
| Paid/rolled split | `(1 - pct_paid) * amount` for paid; remainder is rolled up |
| Balance roll-forward | `BEG + draws + rolled-up items - repayment = END` |
| Repayment at COD | `pct_repay * BEG balance * last_construction_flag` |
| Sign convention | `_pos` versions are positive; final outputs multiply by -1 |
| LC fee on balance | `LC rate / 360 * balance * construction days` |
| Commitment fee on undrawn | `undrawn * margin * comm_fee_pct / dc_conv * days` |
| Upfront fee once | `rate * commitment * FC_date_flag` |
| Agent fee escalated | Split by USD/local/residual escalation percentages |
| Quarterly conversion | `SUMIF(qtr_pcnt, col_cnt, monthly_series)` for all outputs |
| FC overlap handling | Interest and undrawn balance use `BEG + draw` when FC overlaps construction |
| Recursive balance | `ebl_balance[n-1]` feeds `ebl_bal_beg[n]` (circular with rolled interest) |
| Active toggle | `ebl_active` flag disables entire facility when set to 0 |

---

## Verification

- EBL drawdowns should only occur during construction periods
- EBL balance should never exceed the committed amount (including add-on)
- EBL balance should be zero before financial close
- If `ebl_pct_repay_cod = 1`, EBL balance should be zero after the last construction period
- If `ebl_int_fee_pct_paid = 0` (all rolled up), total paid amounts should be zero and all interest/fees should appear in the rolled-up totals
- If `ebl_int_fee_pct_paid = 1` (all paid), total rolled-up amounts should be zero
- Total drawdowns plus total rolled-up amounts minus total repayments should equal the final EBL balance (zero if fully repaid)
- EBL interest should be higher when the balance is higher (later in construction)
- Commitment fee should be higher early in construction (when more is undrawn) and decrease as draws occur
- Upfront fee should appear exactly once, in the financial close period
- Agent bank fee should appear monthly during construction only
- LC fee should be zero when the balance is zero
- The funding requirement for senior debt should equal total funding minus EBL draws (when EBL is active)
- Gearing calculation should include the EBL residual balance on the equity side (if not fully repaid at COD)
- Quarterly conversion totals should match the sum of the corresponding monthly series
- The solver should converge on the rolled-up interest total (circular reference through balance)
