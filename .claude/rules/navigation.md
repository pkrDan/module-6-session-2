# Navigating Large Files

For `.rhub` files, never read the whole file. Use targeted reads:

## 1. Get Top-Level Sections

```bash
grep -n "^#" src/filename.rhub
```

Output shows section names with line numbers:
```
3:# h_mdl_run_scn: MODEL RUN SCENARIOS
128:# h_model_time_line: MODEL TIME LINE
247:# h_project_costs: PROJECT COSTS
```

## 2. Get Subsections Within a Section

Once you know a section's line range (e.g., h_project_costs is lines 247-738):

```bash
grep -n "^[[:space:]]*##" src/filename.rhub | awk -F: '$1 >= 247 && $1 < 738'
```

Output:
```
249:  ## h_epc_cost_sar: EPC costs - SAR
375:  ## h_epc_cost_usd: EPC costs - USD
501:  ## h_epc_cost_tot: EPC costs - Total
```

## 3. Read Specific Section

Use the Read tool with offset/limit based on line numbers from grep:

```
Read file from line 543 to 556 (h_contingency section)
```

## 4. Find a Specific Calculation

```bash
grep -n "calc name_pattern" src/filename.rhub
```

Then read a few lines around that match.
