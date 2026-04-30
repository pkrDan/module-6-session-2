---
name: build-time-flags
description: For building timing flags in a financial model - single date flags and duration flags.
---

## Instructions

> **Important**: Flags belong on the Time sheet (or ConTime for monthly), not alongside calculations that use them. This centralizes timing logic and enables reuse.

This skill covers two flag patterns:
1. **Single Date Flags** - Fire once when a specific date occurs
2. **Duration Flags** - Stay "on" between two events

---

## Single Date Flag

Identifies the model period containing a target date.

### Formula
```
calc[n] target_date_flag = IF(AND({{period_end[n-1]}}<{{target_date}},{{period_end[n]}}>={{target_date}}),1,0)
```

Returns 1 only when previous period end < target date <= current period end.

### Next Period Flag
To flag the period **after** the target date:
```
calc[n] next_period_flag = {{target_date_flag[n-1]}}
```

### Common Uses
Financial close, COD, debt maturity, contract expiry

---

## Duration Flag

Creates an on/off flag between two events.

### Structure (3 components)

**1. End Date** (scalar)
```
calc end_date = EOMONTH({{start_date}},{{duration_years}}*{{months_in_year}})
```

**2. End Flag** (single date flag)
```
calc[n] end_flag = IF({{period_end[n]}}={{end_date}},1,0)
```

**3. Duration Flag** (cumulative toggle)
```
calc[n] duration_flag = {{duration_flag[n-1]}}+{{start_flag[n]}}-{{end_flag[n-1]}}
```

### How It Works
- `+ start_flag[n]` turns ON (start period included)
- `- end_flag[n-1]` turns OFF one period after end (end period included)

### Common Uses
Operating period, useful life, debt tenor, construction period, PPA term

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Header | Same as the final flag's label | `## h_debt_tenor: Debt tenor flag` |
| Label | Always ends with "flag" | `@label Debt tenor flag` |
| Unit | Always "flag" | `@unit flag` |

Example structure:
```
## h_debt_tenor: Debt tenor flag

  /// @label End of debt tenor date
  /// @unit date
  calc debt_tenor_end = EOMONTH({{fin_close_dt}},{{debt_tenor}}*{{months_in_year}})

  /// @label End of debt tenor flag
  /// @unit flag
  calc[n] debt_tenor_end_flag = IF({{period_end[n]}}={{debt_tenor_end}},1,0)

  /// @label Debt tenor flag
  /// @unit flag
  calc[n] debt_tenor_flag = {{debt_tenor_flag[n-1]}}+{{fc_flag[n]}}-{{debt_tenor_end_flag[n-1]}}
```

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| Location | Time sheet (quarterly) or ConTime (monthly) - never on calculation sheets |
| End dates | Use `EOMONTH` to align with period boundaries |
| Turn-off lag | Use `end_flag[n-1]` so end period is included |
| Reuse | Check existing flags before creating new ones |

## Verification
- Single date flags: sum should equal 1
- Duration flags: sum should equal number of active periods
