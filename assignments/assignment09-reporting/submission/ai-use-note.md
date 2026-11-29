# AI Use Note

## AI Tool Used

ChatGPT

## Purpose of AI Assistance

AI assistance was used to:

- Interpret the Assignment 9 requirements and Week 10 reporting materials.
- Adapt the provided Quarto report template.
- Identify and correct relative data paths.
- Develop R code for cohort definition, missingness assessment and descriptive statistics.
- Improve the presentation of tables, figures and numerical interpretations.
- Draft limitations, plain-language explanations, grounding audit, and M3 update note.

## Human Verification

I rendered both the original starter report and the adapted report in GitHub Codespaces. I inspected the rendered HTML report and confirmed that:

- The title and subtitle appeared correctly.
- The cohort and missingness table was displayed.
- The BMI summary table contained three income groups.
- The figure displayed three bars with numerical labels.
- Inline R calculations produced numerical results in the interpretation.
- Table and figure cross-references resolved correctly.
- The CDC citation and bibliography were displayed.
- The limitations and next steps were included.

I also independently recalculated the cohort counts, missingness, group sample sizes, mean BMI and standard deviations using a separate Rscript command. The verification confirmed that 57,137 records met the age eligibility criteria, 6,286 records were excluded due to missing BMI or income group values, and 50,851 records were included in the grouped analysis. The group-level BMI results matched the rendered report.

## Risk Mitigation

To reduce the risk of unsupported AI-generated claims, numerical findings were calculated directly from the dataset using R rather than manually entered. The table and figure were generated from the same grouped summary.

The interpretation was restricted to unweighted descriptive findings. Causal claims, claims of statistical significance and nationally representative conclusions were avoided.

## Reflection

AI assistance supported the development and organization of the report, while rendering and visual inspection were used to verify the final output. This process reinforced the importance of grounding scientific communication in reproducible analytical evidence rather than relying solely on AI-generated text.
