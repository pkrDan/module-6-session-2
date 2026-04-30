---
name: build-relocate-inputs
description: For relocating hardcoded inputs (tagged with [Input cell]) from calculation sheets to the appropriate input sheet.
---

## Instructions

Relocate hardcoded inputs (tagged `[Input cell]`) from calculation sheets to InpC. Update all dependents to reference the new input directly, then delete the old calc. No daisy chains.

---

## Step 1: Collect Inputs

```bash
grep -rn "\[Input cell\]" src/
```

Record the file, line number, and calculation name for each match.

---

## Step 2: Find Values

```bash
grep -E "(name1|name2|name3)" workspace/values.fullraw.jsonl
```

Use `values.fullraw.jsonl` (raw/unformatted) so percentages appear as decimals, etc. The value is the `value` field.

---

## Step 3: Create Inputs on InpC

Find appropriate placement using the InpC header structure. Create with a **unique name** (different from the old calc name):

```
/// @label [Same label as old calc]
/// @unit [Same unit as old calc]
input new_name = [value]
```

Values are always absolute. Percentages in decimal form (e.g., `[0.05]` for 5%).

---

## Step 4: Update References

1. Find all dependents: `grep -rn "{{old_name}}" src/`
2. Replace `{{old_name}}` with `{{new_input_name}}` in all dependents
3. Delete the old calculation entirely (including `///` metadata)

> **Critical**: Do NOT replace the old calc's formula with a reference to the new input. This creates a daisy chain. Update dependents directly, then delete.

---

## Verification

After pushing:
- Confirm `[Input cell]` tags removed from processed locations
- `grep "new_input_name" workspace/values.jsonl` - correct values
- `grep "dependent_calc" workspace/values.jsonl` - unchanged results
