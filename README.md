# NACC_NIFD

Harmonizes clinical data from the Frontotemporal Lobar Degeneration Neuroimaging Initiative (NIFD) to the National Alzheimer's Coordinating Center (NACC) Uniform Data Set (UDS) schema.

Putting NIFD on the NACC schema lets frontotemporal dementia (FTD) data be combined and analyzed alongside NACC cohorts.

## What it does

`nihd_nacc_harmonized.py` reads the NIFD clinical data export and writes a CSV of NACC-named variables:

- **Identifiers and visits:** converts the LONI ID to a NACC ID, splits the clinical link date into visit month, day, and year, and carries over the visit number.
- **Diagnosis:** maps the NIFD diagnosis codes (control, behavioral variant FTD, nonfluent PPA, semantic variant, other) onto the NACC FTD and primary progressive aphasia indicator variables, and derives the overall UDS diagnosis indicator.
- **Demographics:** birth month and year, sex, education, and race (recoded to NACC categories).
- **Clinical and cognitive measures:** CDR language, behavior, and sum-of-boxes scores, MMSE, memory (Rey and trial recall scores), Trail Making, digit span, animal fluency, Boston Naming, PPVT subscores, GDS, and neuropsychiatric measures (delusions, hallucinations, informant ratings).
- **Behavior and motor scales:** Revised Self-Monitoring Scale FTD items and UHDRS and UPDRS motor exams.

Each source column is mapped to a NACC variable with a comment, and a running list of mapped columns determines the output.

## Setup

The script was exported from Google Colab and uses `google.colab.files` to upload the input and download the result.

- Python with `pandas` and `numpy`
- The NIFD clinical data CSV (`NIFD_Clinical_Data_20200724_updated.xlsx - Sheet1.csv`), obtained through the NIFD/LONI data access process. **The data is not included in this repository.**

Outside Colab, replace the upload and download calls with a normal `pd.read_csv` and `df.to_csv`. Output: `NIHD_NACC_Harmonized_DATA.csv`.

## Notes

- Some NIFD variables map to more than one NACC variable. For example, the single Trail Making time feeds both Trail A and Trail B fields. Check these mappings against the NACC data dictionary before using them in an analysis.
- Participants without a diagnosis code default to zero for the diagnosis indicators.

## Tech

Python, pandas, NumPy, Google Colab.
