# Coffee and Cognitive Function

Is daily coffee intake linked to thinking and memory? An analysis in R and Quarto.

> **Note:** This project uses a **simulated dataset** for learning purposes. The findings do not apply to real people.

**[Read the full analysis, explained in plain English](analysis.qmd)**

## The data

303 rows and 10 columns: participant ID, age, sex, education, coffee cups per day, sleep hours, smoking, BMI, reaction time and MoCA score (a test of thinking and memory scored from 0 to 30, where higher is better).

## What we did

1. **Cleaned the data:** removed 3 duplicate rows, made spellings consistent and set impossible or implausible values to missing.
2. **Explored it:** summary tables and plots.
3. **Compared coffee groups:** ANOVA with Tukey tests.
4. **Modelled the relationship:** linear and quadratic regression, adjusting for age, education, sleep, sex and smoking.

The analysis uses the 222 of 300 participants with complete information.

## Main findings

| Model | R² | AIC |
|---|---|---|
| Coffee only | 0.03 | 1060 |
| Adjusted, straight line | 0.49 | 930 |
| Adjusted, curved | 0.57 | 895 |

- Coffee and MoCA score show an **inverted U-shaped** relationship.
- The highest predicted score is at about **3 cups a day**.
- Older age goes with lower scores, and more sleep with higher scores.

## Limitations

- These are associations, not proof that coffee causes any change.
- About a quarter of participants were excluded because of missing information.
- The curve depends on excluding one record of 25 cups a day.
- Few participants drank more than 7 cups a day.

## Files

| File | Description |
|---|---|
| `analysis.qmd` | Source code and explanations |
| `analysis.md` | Rendered report |
| `analysis_files/` | Plots used in the report |
| `data/coffee_cognition.csv` | Raw data |
| `data/coffee_clean.rds` | Cleaned data |

## How to run it

1. Install R and RStudio (with Quarto).
2. Install the packages:

   ```r
   install.packages(c("tidyverse", "broom", "janitor", "parameters", "rmarkdown"))
   ```

3. Open `analysis.qmd` and click **Render**.

## Author

Fedelis Amenga-etego, Data World Academy
