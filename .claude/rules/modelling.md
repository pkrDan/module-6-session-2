# Modelling Best Practices

## Building Models

- Never hardcode values in formulas - create inputs first (InpC sheet), then reference
- Errors (#REF!, #DIV/0!) never acceptable - always include error handling
- Use lots of headers at appropriate levels based on existing sheet headers
- Keep each calculation small, doing just one thing
- If using a monthly calc on a quarterly sheet, first roll up the timeline
- Use sensible units based on number magnitude
- Create flags on Time sheet for timing logic, don't embed in formulas
- Try to reuse inputs where possible and prevent duplicates
- When moving inputs, always view the values first

## Label Specificity

Labels must identify which facility or entity they belong to when the calculation could exist for more than one. For example, use "Senior debt repayment period interest" not just "Repayment period interest" — the model may later add a shareholder loan or working capital facility with its own interest line.

This applies to:
- Debt facilities (senior debt, mezzanine, shareholder loans, bridge loans, WCF)
- Revenue streams (gate fees, grid sales, embedded benefits)
- Cost categories where multiple contracts exist

Exceptions: calculations that are inherently unique (e.g. "EBITDA", "Profit before tax", "Debt capacity") do not need a facility prefix.

## Sign Convention
- all calculations are positive on their calculation sheets
- always use a sign switch for negative cashflows for use on the financial statements, for example:

```
  ## h_om_cost: O&M cost

    /// @label O&M expense
    /// @unit $ 000s
    calc[n] om_exp_pos = {{annual_om}}/{{num_per}}*{{om_fctr[n]}}*{{op_period_flag[n]}}

  ## h_comm_fund_cost: Insurance costs  

    /// @label Insurance expense
    /// @unit $ 000s
    calc[n] ins_exp_pos = {{ann_ins_cost}}/{{num_per}}*{{ins_flag[n]}}

  ## h_total_op_costs: Total operating costs

    /// @label Total operating costs POS
    /// @unit $ 000s
    calc[n] total_op_costs = {{om_exp_pos[n]}}+{{ins_exp_pos[n]}}

    /// @label Total operating costs
    /// @unit $ 000s
    calc[n] total_op_costs_pos = -1*{{total_op_costs[n]}}
```
In this example, opex items are positive, then summed, and finally the total is inverted for use on the financial statements.

## Balances (Corkscrews)

When creating a balance, always use the corkscrew pattern:

1. Place the BEG item **directly before** the BAL item — no items between them
2. BEG formula must be a **clean pass-through**: `{{bal_name[n-1]}}` only, no other terms
3. BEG label must **end in "BEG"**

Simple balance:
```
  /// @label Debt balance BEG
  /// @unit $ 000s
  calc[n] debt_bal_beg = {{debt_bal[n-1]}}

  /// @label Debt balance
  /// @unit $ 000s
  calc[n] debt_bal = {{debt_bal_beg[n]}}+{{drawdowns[n]}}-{{repayments[n]}}
```

Balance with initial value (use a flag to set the starting balance in the first period):
```
  /// @label SHL balance BEG
  /// @unit $ 000s
  calc[n] shl_bal_beg = {{shl_bal[n-1]}}

  /// @label SHL balance
  /// @unit $ 000s
  calc[n] shl_bal = IF({{first_op_prd_flag[n]}}=1,{{shl_commitment}},{{shl_bal_beg[n]}}+{{shl_additions[n]}}-{{shl_repayments[n]}})
```

## Placeholders

When a formula contains `[Empty cells (...)]` references, these are human-made placeholders that are not valid Rhubarb syntax. To edit these formulas, replace the placeholders with proper placeholder calculations:

1. Create a new `calc[n]` (or `calc` for scalars) on the sheet where the real calculation will eventually live. Never put a placeholder on the financial statements.
2. Set the formula to `= 0`
3. The label **must** be in square brackets: `/// @label [Corporate tax]`
4. Place it under an appropriate header for where that calculation belongs
5. Update the formula that referenced the `[Empty cells (...)]` to reference the new placeholder name instead

```
  /// @label [Corporate tax]
  /// @unit $ 000s
  calc[n] corp_tax = 0
```

Then in the formula: `{{corp_tax[n]}}` instead of `{{[Empty cells (corporate tax placeholder)][n]}}`

## Model Structure

- Always consider the model timeline (comment at top of .rhub file), particularly when it changes between sheets
- Inputs → InpC tab
- Flags/counters → Time sheet ("Time" or "T&E")

## Moving Items Between Sheets

1. Create new item with unique name on target sheet
2. Update all precedents to point at new item
3. Delete old item

## Auditing

- Trace calculations back to raw inputs
- Flag segmented formulas (possible inconsistent formula error)
- Flag missing/incorrect units
- Hardcoded inputs (outside of input sheets) are tagged with `[Input cell]`

## Formulas

- INDEX: handle selector = 0 or > item count to avoid #REF!
- Always protect against #DIV/0! with error handling

## Calculations

- LLCR: filter out periods of near-zero debt (rounding errors)
- For minimum calcs (like min LLCR), filter out 0s using `MINIFS(rng, rng, ">0")`
- XIRR calcs must have a small negative cashflow in the first model period (not first construction period)

## Other Notes

- You cannot access the Outputs sheet - complete the rest of the task and explain this limitation
