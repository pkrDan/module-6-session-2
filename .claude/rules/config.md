# Configuration File

The `workspace/cellori.config.json` file contains workbook configuration that controls how sheets are processed and rendered.

## Structure

```json
{
  "workbook": { /* default settings for all sheets */ },
  "sheets": [ /* per-sheet configuration */ ]
}
```

## Workbook Settings

Default values applied to all sheets unless overridden:

- **Column positions** (1-based): `headerLevel1Column`, `headerLevel2Column`, `headerLevel3Column`, `labelColumn`, `unitsColumn`, `constantColumn`, `totalColumn`, `timeseriesStartColumn`
- **Row positions** (1-based): `startRow`, `modelPeriodEndRow`, `timelineLabelRow`
- **Link coloring**: `highlightLinks`, `linkColorImport`, `linkColorExport`
- **Header formatting**: `headerLevel1Uppercase`, `headerLevel1Bold`, etc.
- **Number formats**: `numberFormatPercent`, `numberFormatFactor`, `numberFormatDate`, `numberFormatNormal`

## Sheet Types

Each sheet in the `sheets` array has a `name` and `type`:

- `calculation` - Standard calculation sheet (default for unlisted sheets)
- `input-const` - Input sheet with constant values (requires `activeScenarioRange`, `inputTemplateNamedRange`)
- `input-series` - Input sheet with timeseries values
- `financial-statements` - Financial statement sheets
- `rollup` - Rollup/summary sheets (requires `targetSheet`, `modelPeriodStartRange`, etc.)
- `check` - Check/validation sheets
- `scratchpad` - Scratch/working sheets
- `ignored` - Excluded from all processing

## Sheet Overrides

Any workbook setting can be overridden per-sheet:

```json
{
  "name": "InpC",
  "type": "input-const",
  "startRow": 11,
  "highlightLinks": false,
  "activeScenarioRange": "ActiveScenario",
  "inputTemplateNamedRange": "InputRowTemplate"
}
```

## Macros

Add a top-level `"macros"` array to run VBA macros automatically after pull/push/sync:

```json
{
  "macros": ["Mastersolve"],
  "workbook": { ... },
  "sheets": [ ... ]
}

## Editing Config

1. Edit `workspace/cellori.config.json`
2. Push to apply changes (config is validated before saving)
3. Pull to see updated workspace

Config changes take effect immediately after push - no need to push sheet files separately.
