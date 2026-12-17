# MAU-RCT-Extraction

Code, inputs, outputs and gold-standard records for a GPT-4.1 data-extraction system for meta-analysis based on a Minimal Atomic Unit (MAU) representation.

## Contents

| Path | Content |
|-|-|
| `main.py`, `mau_rct_extraction/` | MAU extraction pipeline |
| `extraction_without_mau_fulltext.py` | Non-MAU extraction script that reads the full text of a report |
| `Breast Cancer Meta-Dataset/`, `Large-Scale Psychiatry Meta-Dataset/`, `Cardiovascular Meta-Dataset/`, `Diabetes Meta-Dataset/`, `Orthopedic Rehabilitation Meta-Dataset/` | Independent validation set: 87 reports (5, 43, 19, 11 and 9) |
| `Minimal Atomic Unit Comparative Analysis Dataset/` | The three reports used for prompt development, with MAU and non-MAU outputs |
| `Independent Extraction/` | The two extractors' original files before adjudication (`Reviewer 1`, `Reviewer 2`) |
| `Configurable Extraction Experiment Dataset/` | Outputs of five reports re-extracted with all seven configuration parameters specified |
| `Preprocessing Fidelity Audit/` | Audit of the PDF-to-text conversion in ten reports (two per domain): tier-1 gold-standard values checked against the source PDFs, and the origin of error cells (Additional file 1, Supplementary Table S14) |

Each dataset folder contains:

| Subfolder | Content |
|-|-|
| `Original PDF and Processed TXT` | Converted text of each report, used as model input. Source PDFs are not redistributed for copyright reasons. |
| `Results in JSON Format` | Model output for each report |
| `Excel File of Results Including Source` | The three extraction tables with a source-text column for every field |
| `Excel File of Results Without Source` | The three extraction tables without source columns |
| `Gold Standard` | Adjudicated gold-standard records |

Files ending in `_without_MAU` are non-MAU outputs. They exist for the three development reports and for 20 validation reports (four per domain) that were re-extracted with the non-MAU script on full-text input.

## Cell-level evaluation

In `Excel File of Results Without Source`, the MAU workbooks of all 87 validation reports and the non-MAU workbooks of the 20 compared reports are colour-marked cell by cell as correct, incorrect, missing or hallucinated, with the meaning of each colour and the number of cells of each kind on the last sheet (`Legend`). Gold-standard rows with no counterpart in the model output are added below the model rows, with their values taken from the gold standard and marked as missing. Uncoloured cells are empty in both the gold standard and the model output and were not scored. In the non-MAU workbooks, a `Row note` column gives the gold-standard row matched to each model row, and cells of model outcome rows with no gold-standard counterpart whose outcome was outside the specified scope have a separate colour; these are the cells removed in analysis 2. The counts on the `Legend` sheets add up to the totals reported in the article and in Additional file 1, Supplementary Table S7.

## Model, parameters and dates

- Extraction model: GPT-4.1 through the OpenAI API. The exact version string served by the API at the time of each run was not recorded.
- Temperature: 0, set in the request in `mau_rct_extraction/runtime.py` (and in `extraction_without_mau_fulltext.py`). Temperature is not written to the output files.
- Each JSON output records the model name (`model_used`), the configuration used for that report (`meta_analysis_parameters`) and the run date (`extraction_summary.extraction_date`).
- Validation runs: 26 December 2025 to 4 March 2026.
- Non-MAU full-text runs on 20 validation reports and the five-report configuration experiment: December 2026.

## Preprocessing

Source PDFs were converted to plain text with Doubao, and the converted output was checked for missing or inconsistent content with DeepSeek-V3. No conversion code is included in this repository, and the service versions used were not recorded. The converted text files are provided so that extraction can be repeated from the same inputs.

## Running the pipeline

```
pip install -r requirements.txt
```

Set `OPENAI_API_KEY` (and, if needed, `OPENAI_BASE_URL` and `OPENAI_MODEL`; see `.env.example`), then run:

```
python main.py
```

The program asks for seven optional configuration parameters (intervention arm, comparator arm, outcome domain, outcome type, primary time point, comparison type, study design) and for the text file of the report. Parameters left empty are unrestricted.

## Changes during revision

- The gold-standard records were re-checked and corrected.
- One report that had been entered twice (`text4-52`, a duplicate of `text4-51`) was removed. The validation set contains 87 reports.
- The two extractors' pre-adjudication files, the 20-report non-MAU full-text outputs, the configuration experiment and the preprocessing fidelity audit were added.
- Cell-level evaluation marks were added to the MAU workbooks of all 87 validation reports.
- The effect-size type is no longer inferred from the magnitude of the value. If the model returns an effect-size value without a type, the type is left empty for manual checking. Outputs in this repository were generated before this change and were not regenerated.

## License

MIT. Third-party publication rights continue to apply to source material.
