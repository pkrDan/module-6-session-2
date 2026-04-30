# Viewing Values

Workbook outputs from the last pull, indexed by calculation name (unique).

## Format

JSONL - one record per line:
```
{"id":"revenue","value":{"first":1000,"last":1500,"min":800,"max":1600}}
{"id":"costs","value":250000}
```

## Usage

DO NOT read values files directly - they are large.

Grep by calculation name:
```
grep "revenue" workspace/values.jsonl         # summarized
grep "revenue" workspace/values.full.jsonl    # full timeseries
grep "revenue" workspace/values.fullraw.jsonl # raw unformatted Excel values
```

Always grep `values.jsonl` first. Only use `values.full.jsonl` if you need the complete timeseries.

Only use `values.fullraw.jsonl` if formatting may be hiding information (e.g. dates appearing as serial numbers) or when verifying values programmatically.

# Item Locations

`workspace/locations.jsonl` maps each item to its Excel cell reference and any link locations.

## Format

JSONL - one record per line:
```
{"id":"revenue","primary":"'Income Statement'!F10:AZ10","links":["'Summary'!F5:AZ5"]}
{"id":"costs","primary":"'Income Statement'!F12:AZ12","links":[]}
```

- `primary`: the cell range where the item lives in its source sheet.
- `links`: cell ranges of Link items that reference this item (on other sheets).

## Usage

Grep by calculation name:
```
grep "revenue" workspace/locations.jsonl
```
