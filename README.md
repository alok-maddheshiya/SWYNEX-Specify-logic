# SWYNEX-Specify-logic (Task 01)

Simulated VLSI Design Internship project for **Swynex Technologies** — **Task 1: Specify logic** (synthetic practice data only; no real client or production inputs).

## Repository Structure

- `inputs/practice-data.csv` — Original supplied practice dataset (16 rows, 6 fields; unmodified)
- `inputs/data-dictionary.csv` — Field definitions and synthetic value guidance
- `outputs/truth-table.md` — Truth table, clock/reset assumptions, and logic specification
- `outputs/validation-results.csv` — Populated copy of `validation-template.csv` with expected/observed results and evidence
- `evidence/` — Screenshots or test logs supporting validation cases
- `README.md` — Setup, methodology, assumptions, reproducibility, and limitations

## Logic & Assumptions

- **Clock:** Positive-edge triggered (`posedge clk`) assumed for controller modeling.
- **Reset:** Active-high (`reset = 1` forces output to `0` and overrides `enable`).
- **Enable:** Active-high (`enable = 1` allows gating of inputs).
- **Derived Logic Rule:** `output = (!reset) && enable && input_a && input_b` (derived from `inputs/practice-data.csv`).
- **Data Handling:** `case_id` is preserved as text; missing or out-of-range values are not silently replaced.

## Workflow & Reproducibility

1. Review `inputs/data-dictionary.csv` and `inputs/practice-data.csv` without modifying the original files.
2. Document assumptions and the 16-row truth table in `outputs/truth-table.md`.
3. Run and record at least three validation cases (normal input, missing/empty input, constraint violation) in `outputs/validation-results.csv` with matching evidence in `evidence/`.
4. Verify links in an incognito browser window before submitting.

## Limitations

- Uses fictional/synthetic practice records; does not represent RTL synthesis, timing closure, or physical FPGA verification (reserved for subsequent internship tasks).
- Edge/violation handling is specified at the logical documentation level and requires RTL testbench enforcement in Task 3.

## Submission Hygiene

- Contains no passwords, API keys, credentials, or personal/confidential records.
- All sample data is synthetic.
