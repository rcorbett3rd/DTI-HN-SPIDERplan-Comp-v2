# DTI - HN SPIDERplan Scorecard

Streamlit prototype for single-plan and two-plan HN SPIDERplan comparison using DICOM RT Plan, RT Structure Set, and RT Dose exports.

## Current comparison features

- Upload Plan A and optional Plan B simultaneously.
- Side-by-side final scores and grades.
- Overlapping SPIDERplan radar scorecards.
- Separate overlapping Target Volume and OAR radar scorecards.
- Highlighted final metric tables: green = passed/achieved, yellow = marginal, red = failed.
- Sidebar plan-score summary.
- Sidebar Save as PDF workflow using a printable HTML report.

## Target-volume scoring updates

- Each TV is evaluated against its own assigned Rx dose.
- `PTV56`, `PTV63`, `PTV70`, `CTV56`, `CTV63`, `CTV70`, etc. infer their respective Rx dose from the structure name.
- GTVs default to the highest plan Rx unless manually overridden.
- Lower-dose TV V105/D0.03cc high-dose review is not scored on the base target because overlap from higher-dose regions can falsely penalize the plan.
- Lower-dose hotspot review is performed only on matching `*_eval` structures.
- Highest-dose PTV does not require an eval structure and is evaluated directly for V105/D0.03cc/global hotspot review.
- Dmin ≥80% Rx is treated as acceptable for the current HN prototype; Dmin <80% Rx fails.

## Local run

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Clinical disclaimer

This prototype is for research, development, and local plan-review support only. Validate all outputs against Eclipse/ARIA or your clinical TPS before any clinical use.

Legal disclaimer: This application is an R. A. Corbett III creation and property. R. A. Corbett III owns the rights to this application and related scorecard concept. Developed as a prototype while working with Varian, Siemens Healthineers.
