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

## Recognize Case Changes
Windows and MacOS are case-insensitive by default. If you make an error in the naming convention, follow the following steps:

### 1. Go to the GitHub repository on the website, i.e., `https://github.com/LARJJ-Tech/Detail-Design`

### 2. Change the `.com` to `.dev`, i.e., `https://github.dev/LARJJ-Tech/Detail-Design`. This opens the repository in VS Code.

### 3. Click `Restricted Mode` on the bottom left of the screen:
<img width="2559" height="1362" alt="image" src="https://github.com/user-attachments/assets/fc17736e-9eed-4d81-afd6-38a6f34e3aa8" />

### 4. Click Trust
<img width="2043" height="1051" alt="image" src="https://github.com/user-attachments/assets/79752c21-08d4-477b-8259-342cbfb91f38" />

### 5. Click the branch at the bottom left to change or create a branch
<img width="2557" height="1363" alt="image" src="https://github.com/user-attachments/assets/c23b1d4a-4c42-4985-843f-1c865155cd62" />

### 6. Browse to the file that needs a name change in the explorer, then press `F2`.

### 7. Commit changes by clicking the branch icon in the middle-left of the screen. It should show a notification indicator.
<img width="2558" height="1357" alt="image" src="https://github.com/user-attachments/assets/2bef1244-d95d-4f90-9f44-012af1c01323" />

### 8. Enter a message and select `Commit` or `Commit & Push`
<img width="2558" height="1365" alt="image" src="https://github.com/user-attachments/assets/7086d20a-d114-4162-82c1-4718b1262393" />
