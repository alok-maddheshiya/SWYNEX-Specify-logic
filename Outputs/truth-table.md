# Truth Table — Specify Logic (Task 01)

## Clock & Reset Assumptions
- **Clock:** Positive-edge triggered (`posedge clk`) assumed for sequential/controller modeling (simulated practice case).
- **Reset:** Active-high (`reset = 1` forces output to `0` and overrides `enable`).
- **Enable:** Active-high (`enable = 1` allows gating of inputs).
- **Logic Rule:** `output = (!reset) && enable && input_a && input_b`
- **Data Hygiene:** Derived from the 16 synthetic rows in `inputs/practice-data.csv`. `case_id` is preserved as text; missing values are not silently replaced.

## Truth Table

| case_id | reset | enable | input_a | input_b | expected_output | notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| T01 | 0 | 0 | 0 | 0 | 0 | Disabled (`enable=0`) |
| T02 | 0 | 0 | 0 | 1 | 0 | Disabled (`enable=0`) |
| T03 | 0 | 0 | 1 | 0 | 0 | Disabled (`enable=0`) |
| T04 | 0 | 0 | 1 | 1 | 0 | Disabled (`enable=0`) |
| T05 | 0 | 1 | 0 | 0 | 0 | Enabled, inputs not both 1 |
| T06 | 0 | 1 | 0 | 1 | 0 | Enabled, inputs not both 1 |
| T07 | 0 | 1 | 1 | 0 | 0 | Enabled, inputs not both 1 |
| T08 | 0 | 1 | 1 | 1 | 1 | Active pass condition |
| T09 | 1 | 0 | 0 | 0 | 0 | Reset active (overrides enable) |
| T10 | 1 | 0 | 0 | 1 | 0 | Reset active |
| T11 | 1 | 0 | 1 | 0 | 0 | Reset active |
| T12 | 1 | 0 | 1 | 1 | 0 | Reset active |
| T13 | 1 | 1 | 0 | 0 | 0 | Reset active (overrides enable) |
| T14 | 1 | 1 | 0 | 1 | 0 | Reset active |
| T15 | 1 | 1 | 1 | 0 | 0 | Reset active |
| T16 | 1 | 1 | 1 | 1 | 0 | Reset active (blocks `11` case) |
