# Grounding Audit

## Report
Mean BMI Across Income Groups: A Descriptive NHANES Report

## Claim 1: Cohort definition

- **Claim:** The analysis includes adults aged 20–80 with non-missing BMI and income group values.
- **Evidence:** The `define-cohort` code chunk and cohort definition and missingness table.
- **Verification:** The filtering code applies the specified age range and excludes records with missing BMI or income group values from the grouped analysis.
- **Status:** Supported.

## Claim 2: Differences in mean BMI

- **Claim:** Among the 50,851 records included in the grouped analysis, the low-income group had the highest mean BMI (29.4 kg/m²), while the high-income group had the lowest mean BMI (28.6 kg/m²). The observed difference was approximately 0.8 kg/m².
- **Evidence:** Table 1, Figure 1, the Interpretation section, and the `calculate-key-finding` code chunk.
- **Verification:** The table and figure are generated from the same grouped summary. The highest and lowest group means and their difference are calculated directly from the data using R. I inspected the rendered report to confirm that the numerical findings were displayed correctly.
- **Status:** Supported as a descriptive finding. No causal or statistical significance claims are made.

## Claim 3: Interpretation and generalizability

- **Claim:** The observed differences should not be interpreted as causal effects or nationally representative estimates.
- **Evidence:** The Methods and Limitations sections and the `tbl-income-summary` code chunk.
- **Verification:** The analysis calculates unweighted descriptive statistics without adjustment for confounding variables or incorporation of the complex NHANES survey design.
- **Status:** Supported.

## Revision and Reflection

The interpretation was restricted to descriptive differences within the classroom dataset. Causal language and claims about the national population were avoided because they are not supported by the analytical methods.

Numerical findings were generated using inline R code rather than manually entered values to reduce the risk of inconsistencies between the report text, table and figure.
