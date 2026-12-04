# Extraction Results With Corrected Study Info

This folder is a full copy of the model extraction results, in the same dataset folders and the same three formats as the original:

- `Excel File of Results Without Source` (95 files)
- `Excel File of Results Including Source` (95 files)
- `Results in JSON Format` (95 files)

Only the cells listed in `corrected_cells.csv` are different from the original. Each was checked against the article (page images for scanned papers) and set to what the article prints (or emptied when the article does not print a value). The same 252 corrections are made in all three formats (one of them has no place in the JSON file, see the notes); the files without a correction are the same as the original.

In the files with source, the `_source` cell next to a corrected value now starts with `[Corrected]` and says where the article prints the value.

The counts below are per format.

## Study_Characteristics: 20 cells in 12 files

- Filled from the article: text4-3 title, authors, year, journal; text4-10 title; text4-41 journal; text6-2 authors, year, journal; text6-8 country.
- Typos corrected: text4-10 authors (order and accents), text4-14 Dellva, text4-15 Frankenberg, text4-15 year 1973, text4-15 journal Acta, text4-23 Breier, text4-38 Akira / Uchida, text4-40 author line, text4-43 title Tranquillizing, text4-47 Soni.

Not changed: text3-1 journal and text4-16 year, because the article does not print them.

## Group_Baseline: 52 cells in 15 files

- Arm sizes: text4-2 (LAI analysed 25), text4-9 (Group A 17, male 5), text4-25 (all four arms: size, male, female were in the wrong arm), text4-43 (three arms about 210, not 250), text4-50 (haloperidol 14), text5-7 (199 and 201), text5-8 (placebo analysed 2550).
- Sex counts: text4-16, text4-50 (values were in the wrong arm or wrong).
- Age: text4-14 (two arms swapped), text4-35 (43.7 and 43.3 instead of 'mid-40s'), text4-40 (43.7), text4-50 (ages in the wrong arm), text6-4 (47), text6-7 (58), text6-12 (60.5 and 60.3), text7-1 (65.4 and 65.1).

## Atomic_Outcomes: 180 cells in 19 files

- text5-1 (66 cells): deaths, relative risks, confidence intervals and P values by cause now match Table 3; the women rows use 326 and 323 as the denominator.
- text4-28 (32 cells): denominators now match the n/N printed in Table 4 (number assessed for each outcome, not the arm size).
- text4-2 (21 cells): SAS and UKU change at week 48 in the long-acting injection group (-4.44 ± 4.44, -2.28 ± 3.37); SAS change in the oral group (-3.48 ± 4.84), and its mean difference 0.04 emptied because the article does not print one. Prolactin change in the 25 mg (N = 14, -14.4 ± 36.99) and 50 mg (11.51 ± 39.60) subgroups from Table 4; the P value 0.046 on these two rows emptied (it belongs to the whole-group comparison) and the 25 mg row time point set to week 48. The withdrawal count 5 in the 50 mg subgroup row (3 patients) is emptied: the 5 withdrawals are for the whole long-acting injection group and the article does not print them by dose. The relapse count 2 in the 50 mg subgroup row is emptied: the 2 relapses were in patients taking 25 mg. The withdrawal row of the 25 mg subgroup had the numbers of the whole group (5 of 25): the count is emptied and the denominator is 14 (Table 4, N = 14). Follow-up weeks of the whole-group relapse row: 48 instead of two numbers in one cell (24, 44).
- text5-15 (4 cells): denominators 61 and 62 for deaths.
- text4-43 (3 cells): low-dose group relapse row uses about 210 patients; the count 33 emptied because the article prints only 13 per cent.
- text4-18 (9 cells): flupenthixol tremor at week 14 is 7, not 1 (Table 4; the four time points are kept in one cell as 5, 7, 5, 5). The denominator of the four side-effect rows is 32 (Table 4, n = 32), not 16.
- text4-45 (7 cells): time to relapse row holds the printed 25% quantile 111 days (lower limit 26, upper limit not estimable); the hazard ratio 0.191 emptied because the article prints 5.23 (2.96, 9.25) for the reverse comparison. The row with 4 patients with prolactin-related TEAEs is for the run-in and stabilization phases (201 patients), so the denominator and the time point are changed from the double-blind phase (64 patients).
- text6-6 (2 cells): conventional group all-cause mortality, effect size 6 with type risk reduction (%), as printed in the abstract (6% lower, -10 to 20).
- text4-29 (1 cell): olanzapine discontinuation due to adverse event, P 0.26 (overall for the three groups) instead of 0.13 (olanzapine vs risperidone).
- text4-32 (4 cells): weight gain of at least 7% uses the printed safety population (104 and 102) as the denominator; 95 and 92 are not printed in the article.
- text4-13 (3 cells): quetiapine fasting glucose row now holds the change at the LOCF endpoint (-0.06 ± 1.08) that its P value 0.228 belongs to; the time point label is changed from baseline to the endpoint.
- text4-25 (17 cells): relapse rows use the arm sizes of Table 1 (Drug Alone 97, Placebo Alone 87, Placebo + MRT 95). The model output has fewer relapse rows than the gold standard, so the rows were matched by arm and time window. The relapse count 31 in the Drug Alone row is emptied because the article prints only relapse percentages, not the number of patients.
- text3-1 (1 cell): TLDF wound-related complications, P 0.042 (logistic regression, the same result as in the RALDF row) instead of 0.061 (univariate).
- text4-7 (3 cells): quetiapine relapse row, hazard ratio 0.41 (0.26 to 0.65) from the univariate analysis of all 178 patients instead of 0.37 (0.23 to 0.60) from the multivariate analysis of 160 patients (Table 3).
- text5-6 (2 cells): placebo cardiovascular events 5 patients, myocardial infarction 1 patient (the table also prints episodes: 6 and 2).
- text4-9 (Group A withdrawn 6), text4-15 (FD series 34 at 6 months), text7-1 (interquartile range 900.00,1200.00): 1 cell each; text4-35 (18 and 11 still in the study at 104 weeks): 2 cells.

`corrected_cells.csv` lists every changed cell with the old value, the new value and where it is printed in the article. The columns `file`, `sheet` and `cell` point to the Excel file without source; `cell_in_with_source_file` and `path_in_json` point to the same value in the other two formats.

Notes on the three formats:

- The corrections were placed by matching arm name, outcome name and time point, not by row number. For text5-1 the original file with source and the JSON file have one row fewer than the file without source, so the row numbers differ.
- text3-1: the original file with source has this P value empty and the original JSON file has no outcome rows, so the P value 0.042 is filled in the file with source and the JSON file is the same as the original.
- text4-15 journal: the original file without source had `Acts psychiat. scand. ...`; the original file with source and the JSON file had it empty. All three copies now have `Acta psychiat. scand. (1973), Suppl. 241, 101-118`.

All other sheets, rows and cells are the same as the original model output. The original files are unchanged in their own folders.
