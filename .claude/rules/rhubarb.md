# Rhubarb Markup

Each `.rhub` file represents one Excel sheet.

## Naming

**Names must be unique across the entire project and are globally scoped** (all sheets). Prefix headers with `h_`.
You cannot create new items with the same name as an item you are deleting, use a different name.

## Editing

Existing items **may be invalid**. This means that you will get validation errors when editing them, and you must fix the errors even if they are not related to the changes you are making.
Common errors include:
- Hardcoded values in formulas; you must create inputs on the input sheets
- segmented formulas; you must convert them to a single formula or multiple calculations

It is not acceptable to ignore validation errors because they are not related to the changes you are making.

## Inputs

Numeric inputs are always absolute values. 50% should be represented as [0.5].

## Syntax

```
// Comment

# h_revenue: Revenue

  /// @label Unit price
  /// @unit $
  calc price = {{quantity}}*{{rate}}

  /// @label Revenue
  /// @unit $
  calc[n] revenue = {{price}}*{{volume[n]}}

  ## h_subsection: Subsection

    /// @label Discount rate
    /// @unit %
    input discount_rate = [5.5]
```

- **Headers** - Markdown-style with `#` (level 1-10). Format: `# name: Label`
- **calc** - Single value calculation
- **calc[n]** - Timeseries calculation (one value per period)
- **input** - Scalar input with value in `[...]`
- **input[n]** - Series input

## Metadata

Use `///` doc comments before items:
```
/// @label Human readable label
/// @unit USD
calc name = formula
```

All calculations must have an appropriate label and units

## Formula Syntax

Excel formulas with calculation names instead of cell references.
**Do not include whitespace in formulas** - write formulas without spaces.
```
calc total = {{price}}*{{quantity[n]}}
calc[n] sum = SUM(§{{cost1[n]}},{{cost2[n]}}§)
```

- `{{name}}` - reference a scalar
- `{{name[n]}}` - reference current period of a series

## Groups

Use `§...§` to combine multiple calculations into an array:
```
calc[n] selected = INDEX(§{{option1[n]}},{{option2[n]}}§,{{selector[n]}})
calc[n] sum_of_items = SUM(§{{item1[n]}},{{item2[n]}}§)
```

Groups create arrays from separate calculations. Items in a group must have the same dimensions.

Don't use groups for formulas that require multiple array inputs, for example:
calc[n] sum_product = SUMPRODUCT({{item1[n]}},{{item2[n]}})

is not a group, because SUMPRODUCT expects multiple array inputs.

## Slice Notation

Python-style slicing for series references (end exclusive):
```
{{values[:]}}     # all values
{{values[1:5]}}   # indices 1-4
{{values[n-1]}}   # previous period
{{values[1:n]}}   # from index 1 to current (exclusive)
{{values[n:]}}    # from current to end
```

## Segmented Series (Read-Only)

Some series have different formulas for different periods (legacy format includes SEG keyword which is also valid syntax):
```
calc[n] name = {
  [0] = initial formula
  [1:] = formula for rest
}
```

**IMPORTANT:** You cannot create or edit SEG formulas - validation will fail. To modify a segmented series, remove the SEG and replace with a single formula.

## Indentation

Indentation is purely visual and ignored by the parser. Use 2 spaces per header level for readability.
