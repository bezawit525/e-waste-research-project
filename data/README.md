# Data

This folder contains the survey data, cleaned anonymized dataset, and variable codebook for the study **"Awareness, Disposal Practices, and Readiness for Digital E-Waste Solutions among University Students in Addis Ababa, Ethiopia."**

## Files in This Folder

| File | Description |
| --- | --- |
| [`raw_survey_responses.csv`](raw_survey_responses.csv) | Anonymous Google Forms export containing all 110 submitted responses (no names, emails, student IDs, or timestamps were collected). |
| [`cleaned_anonymized_data.csv`](cleaned_anonymized_data.csv) | Final cleaned, anonymized dataset (`N = 107` valid undergraduate students in Addis Ababa) with standardized institution names, binary e-waste recognition indicators, and composite TAM/awareness scores. |
| [`data_dictionary.xlsx`](data_dictionary.xlsx) | Two-sheet Excel workbook documenting every variable name, original survey question, coding scheme, allowed values, and the complete data-cleaning log. |
| `README.md` | Overview of data collection, screening, exclusions, and anonymization procedures. |

## Collection Timeline & Screening Summary

- **December 5–7, 2026:** Pilot-tested the Google Forms survey with 5 AAU undergraduate students and revised questionnaire organization and items (pilot responses were kept separate and excluded from the main dataset; see `../pilot-study/`).
- **December 8–12, 2026:** Distributed the finalized Google Form through university student channels in Addis Ababa, collecting **110 raw responses** (exceeding the target of approximately 100 responses).
- **December 12, 2026:** Screened and cleaned the dataset:
  - **1 record excluded** (raw row 8): Respondent answered `No` to the eligibility and informed consent confirmation; all subsequent fields were blank.
  - **2 records excluded** (raw rows 43 and 49): Respondents reported enrollment at *Bahir Dar University*, which is outside the Addis Ababa study population.
  - **107 valid, complete records retained (`N = 107`)**: Zero missing values across all 26 analytical variables; all Likert-scale items verified within the `1–5` range.

## Anonymization & Standardization

- No personal identifiers (names, student IDs, emails, phone numbers, or timestamps) were collected.
- The consent screening column was removed from `cleaned_anonymized_data.csv` and sequential anonymous identifiers (`R001`–`R107`) were assigned.
- Free-text university/college entries (e.g., `AAU`, `CNCS`, `4 kilo`, `FBE`, `CoBE`, `CTBE`, `CELS`, `School of built environment`) were standardized into `Institution` and `Institution_Group` for clean reporting.
