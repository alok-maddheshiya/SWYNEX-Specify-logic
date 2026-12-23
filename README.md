# SWYNEX-Specify-logic (Task 01)

Simulated VLSI Design Internship project for **Swynex Technologies** — **Task 1: Specify logic** (synthetic practice data only; no real client or production inputs)[cite: 2, 3, 4].

## Repository Structure

- `inputs/practice-data.csv` — Original supplied practice dataset (16 rows, 6 fields; unmodified)[cite: 2, 4]
- `inputs/data-dictionary.csv` — Field definitions and synthetic value guidance[cite: 2]
- `outputs/truth-table.md` — Truth table, clock/reset assumptions, and logic specification[cite: 2, 4]
- `outputs/validation-results.csv` — Populated copy of `validation-template.csv` with expected/observed results and evidence[cite: 2, 3, 4]
- `evidence/` — Screenshots or test logs supporting validation cases[cite: 1, 3]
- `README.md` — Setup, methodology, assumptions, reproducibility, and limitations[cite: 3, 4]

## Logic & Assumptions

- **Clock:** Positive-edge triggered (`posedge clk`) assumed for controller modeling[cite: 2, 4].
- **Reset:** Active-high (`reset = 1` forces output to `0` and overrides `enable`)[cite: 2, 4].
- **Enable:** Active-high (`enable = 1` allows gating of inputs)[cite: 2, 4].
- **Derived Logic Rule:** `output = (!reset) && enable && input_a && input_b` (derived from `inputs/practice-data.csv`)[cite: 2, 4].
- **Data Handling:** `case_id` is preserved as text; missing or out-of-range values are not silently replaced[cite: 2].

## Workflow & Reproducibility

1. Review `inputs/data-dictionary.csv` and `inputs/practice-data.csv` without modifying the original files[cite: 2, 4].
2. Document assumptions and the 16-row truth table in `outputs/truth-table.md`[cite: 2, 4].
3. Run and record at least three validation cases (normal input, missing/empty input, constraint violation) in `outputs/validation-results.csv` with matching evidence in `evidence/`[cite: 2, 3, 4].
4. Verify links in an incognito browser window before submitting[cite: 1, 3].

## Limitations

- Uses fictional/synthetic practice records; does not represent RTL synthesis, timing closure, or physical FPGA verification (reserved for subsequent internship tasks)[cite: 1, 2, 4].
- Edge/violation handling is specified at the logical documentation level and requires RTL testbench enforcement in Task 3[cite: 1, 2, 4].

## Submission Hygiene

- Contains no passwords, API keys, credentials, or personal/confidential records[cite: 3, 4].
- All sample data is synthetic[cite: 2, 3, 4].
