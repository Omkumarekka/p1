# Week 1: Indian Rainfall Data Cleaning (1901-2015)

Hi! This is my Week 1 assignment where I downloaded a free Indian rainfall dataset, cleaned it in Excel, and prepared a short 3-page report with before/after screenshots.

**Name:** Om Kumar Ekka 
**Dataset Source:** [data.gov.in](https://data.gov.in/resource/sub-divisional-monthly-rainfall-1901-2017) | [Kaggle - Rainfall in India](https://www.kaggle.com/datasets/rajanand/rainfall-in-india)  
**Google Sheet:** [Indian Rainfall 1901-2015 (Cleaned)](https://docs.google.com/spreadsheets/d/1urHDrZtikv96Sgsmv0SizkheNFCHNMgnhHkNvNrMLAY/edit?usp=drivesdk)  
**Tool Used:** Microsoft Excel / Google Sheets

## Before and After
| What I checked | Raw Data | Cleaned Data |
| --- | ---: | ---: |
| Rows | 4,116 | 4,116 |
| Columns | 19 | 21 |
| Duplicates | 0 | 0 |
| Blank cells | 134 (26 rows) | 0 |
| Name / spelling issues | 6 regions | 0 |
| Annual sum mismatches (>0.05 mm) | 2,401 | 0 |

## What I Did
- Saved an untouched copy of the original CSV in the `Raw_Data` tab before editing anything.
- Checked for duplicate rows and repeated region-year entries (found 0).
- Fixed typos, old names, and formatting (`MATATHWADA` -> `Marathwada`, `RAYALSEEMA` -> `Rayalaseema`, `ORISSA` -> `Odisha`, `NAGA MANI MIZO TRIPURA` -> `Nagaland, Manipur, Mizoram & Tripura`, and switched everything to Title Case).
- Filled the 70 blank monthly cells using each region's median rainfall for that month (so extreme storm years don't skew the value).
- Used `=ROUND(SUM(...),1)` Excel formulas for `Annual` and the 4 seasonal columns, which fixed all 64 missing totals and the small rounding differences.
- Added `Imputed_Months` and `Data_Quality` columns so anyone can filter to rows that had no blanks originally.
- Noted 24 years missing from the source file (Arunachal Pradesh: 18, Andaman & Nicobar Islands: 5, Lakshadweep: 1) without guessing fake values.

## Files Included
- `Indian_Rainfall_1901_2015_Cleaned.xlsx` - Main Excel file with 5 tabs (`Overview`, `Raw_Data`, `Cleaned_Data`, `Cleaning_Log`, `Summary_Stats`)
- `Week1_Indian_Rainfall_Report.docx` - 3-page Word report
- `Week1_Indian_Rainfall_Report.pdf` - Same report in PDF format
- `raw_rainfall_india_1901_2015.csv` - Original untouched CSV
- `cleaned_rainfall_india_1901_2015.csv` - Final cleaned CSV

## Quick Numbers From the Cleaned Data
- Average annual rainfall across all regions: **1,417.2 mm**
- Monsoon share (Jun-Sep): **75.2%** (Mar-May: 11.0%, Oct-Dec: 10.9%, Jan-Feb: 2.9%)
- Wettest year: **1961** (1,717.1 mm avg) | Driest year: **1972** (1,146.5 mm avg)
- Wettest region: **Arunachal Pradesh** (3,435.0 mm) | Driest region: **West Rajasthan** (292.7 mm)
