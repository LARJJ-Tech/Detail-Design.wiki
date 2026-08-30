## General Rules

- Use **camelCase** within each section of a file name and for variable names.
- Use **PascalCase** for folder names.
- Separate sections with an underscore (`_`).
- **DO NOT** use spaces in folder or file names.
- Capital letters are allowed, but **DO NOT** use all caps.
- Keep names short, descriptive, and consistent.
- Avoid special characters such as `@`, `#`, `$`, `%`, `&`, `*`, `(`, `)`, etc.
- Use only letters, numbers, underscores (`_`), and periods (`.`) where appropriate.
- Microsoft Suite Files will be kept on SharePoint.

## Git Configuration Recognize Case Changes
In the `Detail-Design` repository browse to `.git/` and open `config` with Notepad++ or equivalent program. 

Line seven should read `ignorecase = true`. Change this to **`false`**

## Folder Naming Convention

- Folder names should clearly describe their contents and follow a logical hierarchy.
- Use **PascalCase** for folder names.
- **DO NOT** use spaces in folder names.

### Example:
```
GasTurbine / CompressorAnalysis
```

## Document Naming Convention

- Document names must use **camelCase** for each section, separated by underscores.
- Use meaningful, searchable descriptions.*

`component_description`

### Examples:
```
hpc_firstStagePerformance.docx
lpc_efficiencySummary.xlsx
gasTurbine_performanceReport.pdf
```

## Variable Naming Convention

- Use **camelCase** for all variable names.
- Variable names should clearly describe their purpose.
- Avoid abbreviations unless they are widely understood (e.g., `rpm`, `temp`, `id`).
- Do not use spaces or special characters.
- Avoid single-letter variable names except for short loop indices.

### Good Examples

```
massFlowRate
compressorEfficiency
inletTemperature
pressureRatio
stageCount
```

### Bad Examples

```
x
temp1
COMPRESSOR_TEMP
pressure-ratio
mass flow
```

---

# Quick Reference

| Item | Convention | Example |
|------|------------|---------|
| Folder | `PascalCase / PascalCase` | `GasTurbine / CompressorAnalysis` |
| Document | `camelCase_camelCase` | `hpc_firstStagePerformance.docx` |
| Variable | `camelCase` | `compressorEfficiency` |


---