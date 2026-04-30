---
name: build-ops-working-capital
description: For building working capital calculations (accounts receivable and accounts payable) in a financial model.
---

## Instructions

### Purpose
Calculate working capital adjustments for revenue (accounts receivable) and costs (accounts payable), converting accrual-based P&L items to cash basis.

### Timeline
This calculation belongs on a **quarterly** sheet (operations timeline).

---

## Required External References

> **Note**: Variable names throughout this skill are examples. The analyst must identify the appropriate existing calculations or create new ones with suitable names for the specific model.

Find or create these calculations in the existing model:

| Description | Typical Location |
|-------------|------------------|
| Days in period | Time sheet |
| Revenue (accrual basis) | Operations/Revenue sheet |
| Operating costs POS (accrual basis, positive value) | Operations/Costs sheet |
| AR days input | InpC sheet |
| AP days input | InpC sheet |

---

## Calculations

```
// QUARTERLY TIMELINE

# h_working_capital_1: WORKING CAPITAL

  ## h_ar: Accounts receivable

    /// @label Forecast accounts receivable balance
    /// @unit $ 000s
    calc[n] arf_bal = {{ar_days_2}}/{{days_in_period[n]}}*{{ele_gen_rev[n]}}

    /// @label Cash received from invoices
    /// @unit $ 000s
    calc[n] cas_rcv = {{arb_bal_beg[n]}}+{{ele_gen_rev[n]}}-{{arf_bal[n]}}

    /// @label Accounts receivable balance BEG
    /// @unit $ 000s
    calc[n] arb_bal_beg = {{arb_bal[n-1]}}

    /// @label Accounts receivable balance
    /// @unit $ 000s
    calc[n] arb_bal = {{arb_bal_beg[n]}}+{{ele_gen_rev[n]}}-{{cas_rcv[n]}}

  ## h_ap: Accounts payable

    /// @label Forecast accounts payable balance
    /// @unit $ 000s
    calc[n] ap_fcast = {{ap_days_2}}/{{days_in_period[n]}}*{{om_exp_pos[n]}}

    /// @label Cash paid for operating costs POS
    /// @unit $ 000s
    calc[n] op_costs_p = {{ap_bal_beg[n]}}+{{om_exp_pos[n]}}-{{ap_fcast[n]}}

    /// @label Cash paid for operating costs
    /// @unit $ 000s
    calc[n] op_costs = -1*{{op_costs_p[n]}}

    /// @label Accounts payable balance BEG
    /// @unit $ 000s
    calc[n] ap_bal_beg = {{ap_bal[n-1]}}

    /// @label Accounts payable balance
    /// @unit $ 000s
    calc[n] ap_bal = {{ap_bal_beg[n]}}+{{om_exp_pos[n]}}-{{op_costs_p[n]}}
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Forecast balance formula | `days / days_in_period * accrual_amount` |
| Cash received/paid | `beginning_balance + accrual_amount - forecast_balance` |
| Balance roll-forward | `beginning_balance + accrual_amount - cash_amount` |
| Sign convention | Costs use POS (positive) values internally, then flip sign for cash outflow |

## How It Works

### Accounts Receivable (Revenue)
1. **Forecast balance** - Target AR based on collection days (e.g., 30 days of revenue)
2. **Cash received** - Plug to move from beginning balance + new revenue to forecast balance
3. **Ending balance** - Roll-forward that equals forecast balance

### Accounts Payable (Costs)
1. **Forecast balance** - Target AP based on payment days (e.g., 30 days of costs)
2. **Cash paid** - Plug to move from beginning balance + new costs to forecast balance
3. **Ending balance** - Roll-forward that equals forecast balance

## Financial Statement Integration

After creating the working capital calculations, the items must flow through to all three financial statements:

### Income Statement (P&L)

The income statement uses **accrual basis** accounting:

- Revenue (accrual) flows to the income statement
- Operating costs (accrual) flow to the income statement

Ensure the revenue and cost items used in the working capital calculations are the same items that appear on the income statement.

### Cash Flow Statement

The cash flow statement uses **cash basis** accounting:

- Cash received (from AR calculation) flows to operating cash flow
- Cash paid (from AP calculation) flows to operating cash flow

```
// Operating cash flow uses cash basis amounts
calc[n] ocf = {{cash_received[n]}}+{{cash_paid[n]}}
```

### Balance Sheet

The balance sheet includes the working capital balances:

- **Total assets**: Add the AR balance to current assets
- **Total liabilities**: Add the AP balance to current liabilities

```
// Total assets - include AR balance
calc[n] total_assets = {{cash[n]}}+{{fixed_assets[n]}}+{{ar_balance[n]}}

// Total liabilities - include AP balance
calc[n] total_liabilities = SUM(§{{debt[n]}},{{equity[n]}},{{retained_earnings[n]}},{{ap_balance[n]}}§)
```

> **Important**: Reference the AR and AP balances directly in the totals. Do not create intermediate pass-through calculations as this creates unnecessary daisy chains.

---

## Verification

- AR/AP balances should equal their respective forecast balances each period
- Cash received should lag revenue by approximately AR days
- Cash paid should lag costs by approximately AP days
- Sum of all cash received should equal sum of all revenue (over full model life)
- Sum of all cash paid should equal sum of all costs (over full model life)

> **Critical**: After updating the balance sheet, always verify the balance sheet check shows zero errors. The balance sheet must balance with the new working capital accounts included. Grep for the balance sheet check and difference calculations in values.jsonl and confirm they are 0 throughout the model.
