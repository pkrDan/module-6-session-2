---
name: meta-build-vba-udf
description: For extracting a model calculation into a standalone VBScript module with a test harness and VBA UDF wrapper.
---

## Instructions

### Purpose

Extract a section of the financial model into three files:

1. **CalcModule.vbs** - A standalone VBScript calculation, compatible with both VBScript (`cscript`) and VBA
2. **TestHarness.vbs** - A test script that loads model values from JSONL, runs the calculation, and compares every output against the model
3. **Wrapper.bas** - A VBA module that wraps the calculation as an Excel UDF with help text

All files go in the `vb/` directory.

### When to Use

Use this skill when the user asks to create a VBA UDF, standalone VBScript calculation, or test harness for any part of the model. The calculation topic is determined by the user's request (e.g. Zakat tax, DSCR, depreciation).

---

## Step 1: Understand the Calculation

Before writing code:

1. Study the relevant `.rhub` file section to understand all calculations, inputs, and outputs
2. Identify every **input** the calculation needs:
   - **Scalars** - single values (rates, percentages, toggles)
   - **Timeseries** - arrays with one value per period (flags, balances, cashflows)
3. Identify every **output** the calculation produces:
   - **Timeseries outputs** - intermediate and final arrays
   - **Scalar outputs** - summary values (totals, minimums, etc.)
4. Map each input/output to its raw name in `workspace/values.fullraw.jsonl` using `grep`
5. Some inputs may require pre-processing (e.g. summing multiple debt facility balances into one array)

---

## Step 2: Create the Calculation Module

Create `vb/{Name}Calc.vbs` following these patterns.

### Compatibility Rules

The file must work in **both** VBScript (via `cscript`) and VBA (imported as a module). This means:

- **No typed variables** - use `Dim x`, never `Dim x As Long`
- **No typed function returns** - use `Function Foo()`, never `Function Foo() As Variant`
- **No VBA-only keywords** - no `Optional`, no `ParamArray`, no `Static`
- Use `Scripting.Dictionary` via `CreateObject("Scripting.Dictionary")`
- Use 0-based Variant arrays throughout

### Helper Functions

Prefix all helpers with a short unique prefix (e.g. `Zkt`, `Dscr`) to avoid name collisions when multiple modules are loaded:

```vbscript
' Max/Min (VBScript has no built-in Max/Min)
Function PfxMax(a, b)
    If a > b Then PfxMax = a Else PfxMax = b
End Function

Function PfxMin(a, b)
    If a < b Then PfxMin = a Else PfxMin = b
End Function

' Safe array access (returns 0 for out-of-bounds)
Function PfxSafeGet(arr, idx)
    If idx < 0 Or idx > UBound(arr) Then
        PfxSafeGet = 0
    Else
        PfxSafeGet = arr(idx)
    End If
End Function

' Sum a slice of an array [fromIdx, toIdx) - end exclusive
Function PfxSumSlice(arr, fromIdx, toIdx)
    Dim s, i
    s = 0
    For i = fromIdx To toIdx - 1
        s = s + PfxSafeGet(arr, i)
    Next
    PfxSumSlice = s
End Function

' Allocate a zero-filled array
Function PfxMakeArray(np)
    Dim a
    ReDim a(np - 1)
    Dim i
    For i = 0 To np - 1
        a(i) = 0
    Next
    PfxMakeArray = a
End Function
```

Only include helpers that the calculation actually uses. `PfxMax`, `PfxMin`, and `PfxMakeArray` are almost always needed. `PfxSafeGet` and `PfxSumSlice` are needed when formulas use slice notation like `[n-3:n+1]`.

### Entry Point

```vbscript
Function CalcName(inp)
    Dim np, n
    np = inp("numPeriods")

    ' Extract input scalars
    Dim rate, toggle
    rate   = inp("rate")
    toggle = inp("toggle")

    ' Extract input timeseries
    Dim flagArr, balanceArr
    flagArr    = inp("flag")
    balanceArr = inp("balance")

    ' Allocate output arrays
    Dim oResult, oIntermediate
    oResult       = PfxMakeArray(np)
    oIntermediate = PfxMakeArray(np)

    ' Main calculation loop
    For n = 0 To np - 1
        oIntermediate(n) = ...
        oResult(n) = ...
    Next

    ' Scalar outputs (sums, mins, etc.)
    Dim totalResult
    totalResult = 0
    For n = 0 To np - 1
        totalResult = totalResult + oResult(n)
    Next

    ' Pack results
    Dim r
    Set r = CreateObject("Scripting.Dictionary")
    r("intermediate") = oIntermediate
    r("result")       = oResult
    r("total_result")  = totalResult

    Set CalcName = r
End Function
```

### Key Patterns

| Pattern | Implementation |
|---------|---------------|
| Dictionary input/output | `CreateObject("Scripting.Dictionary")` |
| Period count | Always `inp("numPeriods")` |
| Array allocation | `PfxMakeArray(np)` - zero-filled, 0-based |
| Out-of-bounds access | `PfxSafeGet(arr, idx)` returns 0 |
| Rolling sums (e.g. 4-quarter) | `PfxSumSlice(arr, n - 3, n + 1)` |
| Excel IF(...) | VBScript `If...Then...Else...End If` |
| Excel MAX/MIN | `PfxMax(a, b)` / `PfxMin(a, b)` |
| Excel OR/AND | VBScript `Or` / `And` operators |
| Rhubarb `[n-1]` | `PfxSafeGet(arr, n - 1)` |
| Rhubarb `[n+1]` | `PfxSafeGet(arr, n + 1)` |

### Translation from Rhubarb Formulas

When converting `.rhub` `calc[n]` formulas to VBScript:

- `{{scalar}}` becomes `scalarVar`
- `{{series[n]}}` becomes `seriesVar(n)`
- `{{series[n-1]}}` becomes `PfxSafeGet(seriesVar, n - 1)`
- `SUM({{a[n-3:n+1]}})` becomes `PfxSumSlice(aVar, n - 3, n + 1)`
- `MAX(expr, 0)` becomes `PfxMax(expr, 0)`
- `IF(cond, a, b)` becomes `If cond Then ... Else ... End If`
- `SUM(§...§)` becomes `a + b + c` (explicit addition)

---

## Step 3: Create the Test Harness

Create `vb/{Name}Test.vbs` following these patterns.

### Structure

```vbscript
Option Explicit

' ---- Include the calculation module -----------------------------------------
Dim fso
Set fso = CreateObject("Scripting.FileSystemObject")

Dim calcPath
calcPath = fso.GetParentFolderName(WScript.ScriptFullName) & "\{Name}Calc.vbs"

Dim calcFile
Set calcFile = fso.OpenTextFile(calcPath, 1)
ExecuteGlobal calcFile.ReadAll
calcFile.Close
```

### Configuration

```vbscript
Dim RAWVALS_PATH
RAWVALS_PATH = fso.GetParentFolderName(fso.GetParentFolderName(WScript.ScriptFullName)) _
             & "\workspace\values.fullraw.jsonl"

Dim TOLERANCE
TOLERANCE = 0.01  ' absolute tolerance for comparison
```

The tolerance should match the units of the model (e.g. 0.01 for SAR 000s, meaning values within 10 SAR are considered matching).

### JSON Helpers

Always include these helper functions exactly as shown - they parse the specific JSONL format `{"id":"name","value":...}`:

```vbscript
Function LoadAllValues(filePath)
    Dim d
    Set d = CreateObject("Scripting.Dictionary")
    Dim f
    Set f = fso.OpenTextFile(filePath, 1)
    Dim line, idVal, valStr, idStart, idEnd
    Do While Not f.AtEndOfStream
        line = f.ReadLine
        ' Extract id
        idStart = InStr(line, """id"":""") + 6
        idEnd = InStr(idStart, line, """")
        idVal = Mid(line, idStart, idEnd - idStart)
        ' Extract value portion (everything after "value":)
        valStr = Mid(line, InStr(line, """value"":") + 8)
        ' Remove trailing }
        If Right(valStr, 1) = "}" Then valStr = Left(valStr, Len(valStr) - 1)
        d(idVal) = valStr
    Loop
    f.Close
    Set LoadAllValues = d
End Function

Function ParseScalar(valStr)
    ParseScalar = CDbl(valStr)
End Function

Function ParseArray(valStr)
    Dim s
    s = valStr
    ' Strip outer [[...]] or [...]
    Do While Left(s, 1) = "["
        s = Mid(s, 2)
    Loop
    Do While Right(s, 1) = "]"
        s = Left(s, Len(s) - 1)
    Loop

    If Len(s) = 0 Then
        ParseArray = Array()
        Exit Function
    End If

    Dim parts
    parts = Split(s, ",")
    Dim arr
    ReDim arr(UBound(parts))
    Dim i
    For i = 0 To UBound(parts)
        Dim v
        v = Trim(parts(i))
        If v = "" Or v = "null" Or v = """""" Then
            arr(i) = 0
        Else
            arr(i) = CDbl(v)
        End If
    Next
    ParseArray = arr
End Function

Function GetScalar(allVals, key)
    GetScalar = ParseScalar(allVals(key))
End Function

Function GetArray(allVals, key)
    GetArray = ParseArray(allVals(key))
End Function
```

### SumArrays Helper

Include this when an input is the element-wise sum of multiple model values (e.g. total debt = sum of 8 facility balances):

```vbscript
Function SumArrays(allVals, keys)
    Dim firstArr
    firstArr = GetArray(allVals, keys(0))
    Dim np
    np = UBound(firstArr) + 1
    Dim result
    ReDim result(np - 1)
    Dim i, k
    For i = 0 To np - 1
        result(i) = 0
    Next
    For k = 0 To UBound(keys)
        Dim a
        a = GetArray(allVals, keys(k))
        For i = 0 To np - 1
            result(i) = result(i) + a(i)
        Next
    Next
    SumArrays = result
End Function
```

### Building Inputs

Map the calculation's internal names to the model's raw value names:

```vbscript
WScript.Echo "Loading raw values..."
Dim allVals
Set allVals = LoadAllValues(RAWVALS_PATH)
WScript.Echo "Loaded " & allVals.Count & " values."

WScript.Echo "Building inputs..."

Dim inp
Set inp = CreateObject("Scripting.Dictionary")

' Determine period count from a known timeseries
Dim knownArr
knownArr = GetArray(allVals, "some_known_timeseries")
Dim numPeriods
numPeriods = UBound(knownArr) + 1
inp("numPeriods") = numPeriods
WScript.Echo "Periods: " & numPeriods

' Scalars - map internal name to model raw name
inp("rate") = GetScalar(allVals, "model_rate_name")

' Timeseries - map internal name to model raw name
inp("flag") = GetArray(allVals, "model_flag_name")

' Composite inputs - sum multiple raw values
Dim sumKeys
sumKeys = Array("facility_1_bal", "facility_2_bal", "facility_3_bal")
inp("total_debt") = SumArrays(allVals, sumKeys)
```

### Comparing Outputs

Compare every timeseries and scalar output against the model:

```vbscript
WScript.Echo "Running calculation..."
Dim result
Set result = CalcName(inp)
WScript.Echo "Calculation complete."

' Timeseries checks: calc output name -> model raw name
Dim checks
Set checks = CreateObject("Scripting.Dictionary")
checks("intermediate") = "model_intermediate_name"
checks("result")       = "model_result_name"

Dim totalPass, totalFail, totalChecks
totalPass = 0
totalFail = 0
totalChecks = 0

Dim key
For Each key In checks.Keys
    Dim calcArr, modelArr
    calcArr  = result(key)
    modelArr = GetArray(allVals, checks(key))

    Dim failures, maxDiff
    failures = 0
    maxDiff = 0
    Dim firstFailIdx, firstFailCalc, firstFailModel
    firstFailIdx = -1

    Dim p
    For p = 0 To numPeriods - 1
        Dim diff
        diff = Abs(calcArr(p) - modelArr(p))
        If diff > maxDiff Then maxDiff = diff
        If diff > TOLERANCE Then
            failures = failures + 1
            If firstFailIdx = -1 Then
                firstFailIdx = p
                firstFailCalc = calcArr(p)
                firstFailModel = modelArr(p)
            End If
        End If
    Next

    totalChecks = totalChecks + 1
    If failures = 0 Then
        totalPass = totalPass + 1
        WScript.Echo "  PASS  " & key & " (max diff: " & FormatNumber(maxDiff, 6) & ")"
    Else
        totalFail = totalFail + 1
        WScript.Echo "  FAIL  " & key & " (" & failures & " periods, max diff: " & _
                     FormatNumber(maxDiff, 4) & ", first @ [" & firstFailIdx & _
                     "]: calc=" & FormatNumber(firstFailCalc, 4) & _
                     " model=" & FormatNumber(firstFailModel, 4) & ")"
    End If
Next

' Scalar checks
Dim totalCalc, totalModel, totalDiff
totalCalc  = result("total_result")
totalModel = GetScalar(allVals, "model_total_name")
totalDiff  = Abs(totalCalc - totalModel)
totalChecks = totalChecks + 1
If totalDiff <= TOLERANCE Then
    totalPass = totalPass + 1
    WScript.Echo "  PASS  total_result (calc=" & FormatNumber(totalCalc, 4) & _
                 " model=" & FormatNumber(totalModel, 4) & " diff=" & FormatNumber(totalDiff, 6) & ")"
Else
    totalFail = totalFail + 1
    WScript.Echo "  FAIL  total_result (calc=" & FormatNumber(totalCalc, 4) & _
                 " model=" & FormatNumber(totalModel, 4) & " diff=" & FormatNumber(totalDiff, 4) & ")"
End If
```

### Summary

```vbscript
WScript.Echo ""
WScript.Echo "=========================================="
WScript.Echo "Results: " & totalPass & "/" & totalChecks & " passed, " & totalFail & " failed"
If totalFail = 0 Then
    WScript.Echo "ALL TESTS PASSED"
Else
    WScript.Echo "SOME TESTS FAILED"
End If
WScript.Echo "=========================================="

If totalFail > 0 Then WScript.Quit 1
```

### Running the Test

```
cscript //nologo vb\{Name}Test.vbs
```

All tests must pass before creating the wrapper.

---

## Step 4: Create the VBA Wrapper

Create `vb/{Name}Wrapper.bas` following these patterns.

### Module Structure

```vba
Attribute VB_Name = "{Name}Wrapper"
' =============================================================================
' {Name}Wrapper - VBA UDF wrapper for Calc{Name}
' =============================================================================
' Add this module AND {Name}Calc ({Name}Calc.vbs) to your VBA project.
' {Name}Calc provides the Calc{Name} function; this module provides the
' Excel UDF interface.
'
' Usage:  ={Name}UDF("output_name", scalar1, scalar2, ...,
'                     SeriesRng1, SeriesRng2, ...)
'
' Returns a horizontal array for timeseries outputs, or a scalar for
' summary outputs.  Enter with Ctrl+Shift+Enter for array results.
' =============================================================================

Option Explicit
```

### RangeToArray Helper

Always include this helper to convert Excel ranges to 0-based arrays:

```vba
Private Function RangeToArray(rng As Range) As Variant
    Dim arr() As Variant
    Dim n As Long
    n = rng.Cells.Count
    ReDim arr(n - 1)
    Dim i As Long
    For i = 0 To n - 1
        If IsEmpty(rng.Cells(i + 1).Value) Or rng.Cells(i + 1).Value = "" Then
            arr(i) = 0
        Else
            arr(i) = CDbl(rng.Cells(i + 1).Value)
        End If
    Next i
    RangeToArray = arr
End Function
```

### UDF Function

```vba
Public Function {Name}UDF( _
        outputName As String, scalar1 As Double, scalar2 As Double, _
        series1 As Range, series2 As Range, series3 As Range _
    ) As Variant

    On Error GoTo ErrHandler

    ' Build input dictionary
    Dim inp As Object
    Set inp = CreateObject("Scripting.Dictionary")

    Dim np As Long
    np = series1.Cells.Count
    inp("numPeriods") = np

    ' Scalars
    inp("scalar1") = scalar1
    inp("scalar2") = scalar2

    ' Timeseries
    inp("series1") = RangeToArray(series1)
    inp("series2") = RangeToArray(series2)
    inp("series3") = RangeToArray(series3)

    ' Run calculation
    Dim result As Object
    Set result = Calc{Name}(inp)

    ' Return requested output
    If outputName = "total_result" Then
        {Name}UDF = result("total_result")
    Else
        If Not result.Exists(outputName) Then
            {Name}UDF = CVErr(xlErrValue)
            Exit Function
        End If

        Dim outArr As Variant
        outArr = result(outputName)

        ' Convert 0-based array to 1-based horizontal array for Excel
        Dim excelArr() As Variant
        ReDim excelArr(1 To 1, 1 To np)
        Dim i As Long
        For i = 0 To np - 1
            excelArr(1, i + 1) = outArr(i)
        Next i
        {Name}UDF = excelArr
    End If

    Exit Function

ErrHandler:
    {Name}UDF = CVErr(xlErrValue)
End Function
```

### VBA Line Continuation Limit

VBA allows a maximum of approximately 24 line continuations (`_`) per logical statement. When a function has many parameters:

- **Group 3 parameters per line** to keep continuations under the limit
- The first line has the function name + first 2-3 parameters
- Each subsequent line has 3 parameters separated by commas

Example with many parameters:
```vba
Public Function MyUDF( _
        outputName As String, rate As Double, toggle As Double, _
        flag1 As Range, flag2 As Range, flag3 As Range, _
        balance1 As Range, balance2 As Range, balance3 As Range _
    ) As Variant
```

### Parameter Types

| Input Type | VBA Type | Notes |
|-----------|---------|-------|
| Output name selector | `String` | Always the first parameter |
| Scalar input (rate, %, toggle) | `Double` | Single cell reference in Excel |
| Timeseries input | `Range` | Row or column range in Excel |

### Output Conversion

The core calculation returns 0-based arrays, but Excel needs 1-based 2D arrays:

- **Timeseries output**: Convert to `1 To 1, 1 To np` horizontal array (enter with Ctrl+Shift+Enter)
- **Scalar output**: Return the value directly (no array conversion needed)

### RegisterHelp Sub

Register UDF help text so it appears in the Excel Insert Function dialog:

```vba
Public Sub Register{Name}Help()
    Dim d() As Variant
    ReDim d(0 To {paramCount - 1})
    d(0) = "Output name: e.g. ""result"", ""intermediate"", or ""total_result"" for scalar sum."
    d(1) = "Rhubarb label for scalar1 (units)."
    d(2) = "Rhubarb label for scalar2 (units)."
    d(3) = "Rhubarb label for series1 (units, timeseries)."
    ' ... one entry per parameter ...

    Application.MacroOptions _
        Macro:="{Name}UDF", _
        Description:="Description of what this UDF calculates. " & _
                      "Returns a horizontal array or scalar.", _
        Category:="Project Finance", _
        ArgumentDescriptions:=d
End Sub
```

**Important**: The `ArgumentDescriptions` array must be:
- Declared as `Dim d() As Variant` (dynamic, not fixed-size)
- Sized with `ReDim d(0 To N)` (not inline `Array(...)` which can hit continuation limits)
- One element per function parameter, 0-based
- **Each description must use the `@label` from the associated rhubarb calculation**, followed by the units and whether it is a timeseries. For example, if the rhubarb has `/// @label Operations period PPF - actual / actual` with `/// @unit factor`, the description should be `"Operations period PPF - actual / actual (factor, timeseries)."`. For scalars, omit "timeseries".
- Run `Call Register{Name}Help` once from the Immediate window or `Workbook_Open`

---

## Workflow Summary

1. Study the `.rhub` calculation and identify all inputs/outputs
2. Map every input and output to its raw name in `values.fullraw.jsonl`
3. Create `vb/{Name}Calc.vbs` - the standalone calculation
4. Create `vb/{Name}Test.vbs` - the test harness
5. Run `cscript //nologo vb\{Name}Test.vbs` and iterate until all tests pass
6. Create `vb/{Name}Wrapper.bas` - the VBA UDF wrapper

### Debugging Test Failures

When a test fails, the output shows:
```
  FAIL  output_name (3 periods, max diff: 1234.5678, first @ [42]: calc=5000.0000 model=6234.5678)
```

- **Check the formula**: Compare the VBScript line against the `.rhub` formula
- **Check input mapping**: Verify the model raw name in the test matches the right value
- **Check pre-processing**: If an input is a sum of multiple values, verify all components are included
- **Check boundary conditions**: `PfxSafeGet` returns 0 for out-of-bounds; verify this matches the model's behavior at period edges
