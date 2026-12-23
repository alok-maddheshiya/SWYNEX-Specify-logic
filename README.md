# SWYNEX-Specify-logic (Task 01)

Simulated VLSI Design Internship project for **Swynex Technologies** — **Task 1: Specify logic** (synthetic practice data only; no real client or production inputs).

## Repository Structure

- `Inputs/practice-data.csv` — Original supplied practice dataset (16 rows, 6 fields; unmodified)
- `Inputs/data-dictionary.csv` — Field definitions and synthetic value guidance
- `Outputs/truth-table.md` — Truth table, clock/reset assumptions, and logic specification
- `Outputs/validation-template.csv` — Populated validation results with expected/observed outputs and evidence paths
- `evidence/validation_log.txt` — Terminal validation output for normal, missing/empty, and constraint-violation checks
- `evidence/t01_normal_check.png` — Terminal screenshot evidence for the validation run
- `README.md` — Setup, methodology, assumptions, reproducibility, and limitations

## Logic & Assumptions

- **Clock:** Positive-edge triggered (`posedge clk`) assumed for controller modeling.
- **Reset:** Active-high (`reset = 1` forces output to `0` and overrides `enable`).
- **Enable:** Active-high (`enable = 1` allows gating of inputs).
- **Derived Logic Rule:** `output = (!reset) && enable && input_a && input_b` (derived from `Inputs/practice-data.csv`).
- **Data Handling:** `case_id` is preserved as text; missing or out-of-range values are not silently replaced.

## Workflow & Reproducibility

1. Review `Inputs/data-dictionary.csv` and `Inputs/practice-data.csv` without modifying the original files.
2. Document assumptions and the 16-row truth table in `Outputs/truth-table.md`.
3. Run and record at least three validation cases (normal input, missing/empty input, constraint violation) in `Outputs/validation-template.csv` with matching evidence in `evidence/`.
4. Verify repository and LinkedIn links in an incognito browser window before submitting.

## Limitations

- Uses fictional/synthetic practice records; does not represent RTL synthesis, timing closure, or physical FPGA verification (reserved for subsequent internship tasks).
- Edge/violation handling is specified at the logical documentation level and requires RTL testbench enforcement in Task 3.

## Submission Hygiene

- Contains no passwords, API keys, credentials, or personal/confidential records.
- All sample data is synthetic.
