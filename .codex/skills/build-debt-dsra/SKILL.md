---
name: build-debt-dsra
description: For building a Debt Service Reserve Account (DSRA) in a financial model.
---

# Purpose
Build a DSRA that maintains a target balance based on forward-looking debt service, with pre-funding at COD (Commercial Operation Date) and automatic deposits/withdrawals during operations.

---

## Required Inputs (create on InpC sheet)

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| `dsra6m_pct` | DSRA 6m look forward % | % | 1 (100%) |
| `dsra12m_pct` | DSRA 12m look forward % | % | 0.5 (50%) |
| `dsra_bal_req` | DSRA balance requirement | 1 = 100% 6m, 2 = 50% 12 month | 1 |
| `cf_dsra_bal` | Cash pre-fund DSRA balance? | 1 = yes, 0 = no | 1 |

### Example InpC snippet

```
## h_dsra_inputs: DSRA inputs

  /// @label DSRA 6m look forward %
  /// @unit %
  input dsra6m_pct_inp = [1]

  /// @label DSRA 12m look forward %
  /// @unit %
  input dsra12m_pct_inp = [0.5]

  /// @label DSRA balance requirement
  /// @unit 1 = 100% 6m, 2 = 50% 12 month
  input dsra_bal_req_inp = [1]

  /// @label Cash pre-fund DSRA balance?
  /// @unit 1 = yes, 0 = no
  input cf_dsra_bal_inp = [1]
```

---

## Required External References

> **Note**: Variable names throughout this skill (including inputs and external references) are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| Senior debt service (P+I) | Debt sheet |
| End of construction flag | Time sheet |
| Reserve beginning balance | Cashflow sheet |
| Cash flow available for DSRA | Cashflow sheet |

Important: The first operating period flag and the end of construction flag are not the same. DRSA pre-funding cashflow needs to use the end of construction period flag.


---

## Calculations

```
// QUARTERLY TIMELINE
  ## h_dsra_req: DSRA requirement

    /// @label 6m look forward DSRA balance
    /// @unit $ 000s
    calc[n] dsra6m_bal = SUM({{sr_debt[n+1:n+3]}})*{{dsra6m_pct_inp}}

    /// @label 12m look forward DSRA balance
    /// @unit $ 000s
    calc[n] dsra12m_bal = SUM({{sr_debt[n+1:n+5]}})*{{dsra12m_pct_inp}}

    /// @label DSRA target balance
    /// @unit $ 000s
    calc[n] dsra_target = INDEX(§{{dsra6m_bal[n]}},{{dsra12m_bal[n]}}§,{{dsra_bal_req_inp}})

  ## h_dsra_pfund: DSRA pre-funding amount

    /// @label DSRA pre-funding requirement
    /// @unit $ 000s
    calc dsra_prefund = SUMPRODUCT({{dsra_target[:]}},{{endcon_flag[:]}})*{{cf_dsra_bal_inp}}

    /// @label DSRA pre-funding cashflow
    /// @unit $ 000s
    calc[n] dsra_prefund_cf = -1*{{dsra_prefund}}*{{endcon_flag[n]}}

    /// @label DSRA deposit / (DSRA release)
    /// @unit $ 000s
    calc[n] dsra_dep_rel = {{dsra_target[n]}}-{{dsra_bal_beg[n]}}

    /// @label DSRA deposit requirement
    /// @unit $ 000s
    calc[n] dsra_dep_req = MAX({{dsra_dep_rel[n]}},0)

    /// @label DSRA release
    /// @unit $ 000s
    calc[n] dsra_release = MIN({{dsra_dep_rel[n]}},0)*-1

  ## h_agg_cash_dsra: Aggregate cash available for DSRA

    /// @label Cash available for deposits / (DS service shortfall)
    /// @unit $ 000s
    calc[n] cash_dep_dsra = SUM(§{{rbeg[n]}},{{cf_avail_dsra[n]}}§)

    /// @label Cash available for deposits
    /// @unit $ 000s
    calc[n] cash_dep = MAX({{cash_dep_dsra[n]}},0)

    /// @label DS service shortfall
    /// @unit $ 000s
    calc[n] dsra_srv_short = MIN({{cash_dep_dsra[n]}},0)*-1

  ## h_dsra_deposits: DSRA deposits

    /// @label DSRA deposit POS
    /// @unit $ 000s
    calc[n] dsra_dep_pos = MIN({{cash_dep[n]}},{{dsra_dep_req[n]}})

    /// @label DSRA deposit
    /// @unit $ 000s
    calc[n] dsra_deposit = -1*{{dsra_dep_pos[n]}}

  ## h_dsra_with: DSRA withdrawals

    /// @label DSRA withdrawals
    /// @unit $ 000s
    calc[n] dsra_wd = MAX({{dsra_release[n]}},{{dsra_srv_short[n]}})

  ## h_dsra_balance: DSRA balance

    /// @label DSRA balance BEG
    /// @unit $ 000s
    calc[n] dsra_bal_beg = {{dsra_balance[n-1]}}

    /// @label DSRA balance
    /// @unit $ 000s
    calc[n] dsra_balance = IF({{endcon_flag[n]}}=1,{{dsra_prefund}},{{dsra_bal_beg[n]}}+{{dsra_dep_pos[n]}}-{{dsra_wd[n]}})
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Look-forward periods | 6m = 2 quarters (`[n+1:n+3]`), 12m = 4 quarters (`[n+1:n+5]`) |
| Pre-funding | Uses `SUMPRODUCT` with `endcon_flag` to capture target at construction end |
| Sign convention | Deposits are negative (cash outflow), withdrawals are positive |
| Balance initialization | Uses `IF` on `endcon_flag` to set initial balance |

## ConFin Sheet Integration

The DSRA pre-funding must be added to project costs on the ConFin sheet (monthly timeline) so it is financed during construction.

### Required Changes to ConFin

1. Add the DSRA pre-funding calculation at the end of the ConFin sheet under a level 2 header. Multiply the DSRA pre-funding scalar by the last construction period flag (monthly) to place the cost at COD.

2. Include the DSRA pre-funding in the project costs to be financed calculation.

### Example ConFin snippet

```
  ## h_dsra_prefund_req: DSRA pre-funding requirement

    /// @label DSRA pre-funding at COD
    /// @unit $ 000s
    calc[n] dsra_prefund_cod = {{dsra_prefund}}*{{lcpt_flag_m[n]}}
```

Include in project costs:

```
  /// @label Project costs to be financed - CALC
  /// @unit $ 000s
  calc[n] proj_cst_fin_1 = SUM(§{{con_cost_m[n]}},{{fin_costs_cons[n]}},{{dsra_prefund_cod[n]}}§)
```

### S&U Sheet Integration

Also add the DSRA pre-funding at COD (`dsra_prefund_cod`) directly to the Uses of cash calculation on the S&U sheet, so it appears in the sources and uses summary, and the sources & uses balances out.

### Key Notes

- Use the last construction period flag (monthly) to place pre-funding at COD
- The DSRA pre-funding scalar from the DSRA sheet (quarterly) is referenced on the monthly ConFin sheet
- This ensures the DSRA pre-funding is included in sources and uses during construction

---

## Financial Statements Integration (Quarterly)

The DSRA calculations integrate into the quarterly cash flow waterfall and balance sheet.

### Cash Flow Waterfall Structure

The cash flow statement is a sequential waterfall. Each level deducts the relevant payments from the level above:

```
Operating cashflow (OCF)
  = Revenue receipts + Operating costs

Cashflow available for senior debt (CFADS)
  = OCF + Construction costs + Financing costs + Senior debt draws
    + Equity draws + DSRA pre-funding + SHL draws
  (All construction/financing flows that occur before debt service)

Cash flow available for DSRA            ← THIS FEEDS THE DSRA SHEET
  = CFADS + Senior debt interest + Senior debt principal repayment
  (What remains after paying senior debt service)

Cashflow available for shareholder loan
  = CF available for DSRA + DSRA deposits + DSRA withdrawals
  (What remains after DSRA reserve movements)

Cashflow available for share capital redemption
  = CF available for SHL + SHL interest + SHL prepayment

Cash flow available for dividends
  = CF available for share capital redemption + Share capital redemption

Net cash flow
  = CF available for dividends + Dividends paid
```

### Critical Link: Cash Flow Available for DSRA → DSRA Sheet

The "Cash flow available for DSRA" calculation on the FS sheet is the input to the DSRA sheet's deposit/withdrawal logic. On the DSRA sheet, it is combined with the reserve beginning balance to determine whether there is cash available to top up the DSRA (positive = deposit possible) or a debt service shortfall (negative = withdrawal from DSRA needed).

The DSRA sheet then outputs deposits and withdrawals, which flow back to the FS sheet to calculate "Cashflow available for shareholder loan".

### Where DSRA Items Sit in the Waterfall

| Item | Position in Waterfall | Reason |
|------|----------------------|--------|
| DSRA pre-funding cashflow | Inside CFADS (before senior debt service) | Pre-funding is a construction cost, financed alongside other project costs |
| Cash flow available for DSRA | After senior debt service | What's left after paying lenders determines DSRA capacity |
| DSRA deposits / withdrawals | Between DSRA and shareholder loan | Reserve movements occur after debt service but before subordinated payments |

### FS Sheet Requirements

1. **DSRA pre-funding cashflow** — Create a timeseries that places the pre-funding at end-of-construction. Include this in CFADS, since it is a use of funds that reduces cash before debt service.

2. **Cash flow available for DSRA** — This must exist on the FS sheet as CFADS minus senior debt service (interest + principal). It is the critical handoff to the DSRA sheet.

3. **Cashflow available for shareholder loan** — This equals "Cash flow available for DSRA" plus DSRA deposits and withdrawals (from the DSRA sheet).

### Balance Sheet

Add the DSRA balance to total assets.

### Key Notes

- Pre-funding is negative (cash outflow) and placed at end-of-construction using the end-of-construction flag
- Deposits are negative (cash into reserve), withdrawals are positive (cash out of reserve)
- The pre-funding sits in CFADS because it is financed during construction alongside other project costs
- "Cash flow available for DSRA" is the critical handoff between the FS sheet and the DSRA sheet — it must exist on the FS sheet for the DSRA logic to work
- Ongoing DSRA movements sit between debt service and shareholder distributions in the waterfall
- The waterfall is strictly sequential: each level can only use what the level above leaves available

---

## Verification

- DSRA balance should equal target balance in most periods
- Pre-fund amount should match first operational period target
- Withdrawals should only occur when cash flow is insufficient for debt service
- Total project costs should include the DSRA pre-funding amount
