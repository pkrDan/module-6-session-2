---
name: meta-build-skill
description: For creating a model-building skill from an existing financial model calculation.
---

## Purpose

Create a reusable skill that teaches how to build a specific calculation in **any** project finance model. The target model will have different variable names, structures, and available calculations - so the skill must explain the concept and pattern, not copy specific formulas.

---

## Process

1. **Study the source calculation** - read the `.rhub` section, identify all inputs (scalars + timeseries), intermediate calcs, and outputs
2. **Trace downstream usage** - grep all `.rhub` files for references to every output; categorise by financial statement (IS, CF, BS), tax, covenants, etc.
3. **Write the skill** using example variable names throughout - never use the source model's actual names

---

## Key Principles

- **Generic names**: Use descriptive names (`facility_commitment`, `base_rate`) not source-model names (`wcf_comm_amt_1`, `saibor_rate_q`)
- **Adapt notes**: Add `> **Adapt for your model**:` callouts wherever implementation varies (number of facilities, timeline, optional toggles)
- **Example Rhubarb**: Every calculation shown as a Rhubarb code block with `/// @label` and `/// @unit` metadata
- **Inputs documented**: Table of required InpC inputs with label, unit, and typical value, plus an example Rhubarb snippet
- **External references documented**: Table of calculations needed from other sheets, with description and typical location - the analyst must find the equivalent in their model
- **Downstream integration**: Explain where outputs feed into the model (income statement, cash flow waterfall, balance sheet, tax, covenants)
- **Verification**: Testable checks to confirm correct implementation

---

## Skill Structure

```
---
name: build-[category]-[feature]
description: For building [description] in a financial model.
---

## Instructions                    ← What it does, which sheet/timeline
## Concept Overview                ← Logical flow (skip for simple calcs)
## Required Inputs                 ← InpC inputs table + example snippet
## Required External References    ← Dependencies from other sheets
## Calculations                    ← Rhubarb code blocks with explanations
## Financial Statement Integration ← Where outputs connect downstream
## Key Requirements                ← Implementation rules table
## Verification                    ← Testable checks
```
