# Rhubarb Project

Financial model in Rhubarb markup format.

## Structure

- `src/*.rhub` - Source files (one per Excel sheet)
- `workspace/values.jsonl` - Summarized values
- `workspace/values.full.jsonl` - Full timeseries

## Workflow

Always use skills where there is a relevant skill available.

1. Edit `.rhub` files in `src/`
2. Validate to check syntax
3. Push to apply changes
4. Grep updated values to verify correctness

IMPORTANT: always give your responses in terms of model labels and header labels not variable names and line numbers so they are easy to understand for a reader who is just using the spreadsheet