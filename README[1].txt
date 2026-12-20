SWYNEX VLSI DESIGN INTERNSHIP — TASK 01
Project: Simulated Digital Controller
Task: Specify Logic

DELIVERABLES
- truth_table.csv: all 16 binary input combinations.
- validation_completed.csv: three executed local validation checks.
- validation_log.txt: expected/observed results for those checks.
- task01_report.pdf: summary report.

LOGIC DERIVED FROM THE SUPPLIED PRACTICE DATA
Y = NOT(reset) AND enable AND input_a AND input_b
Boolean notation: Y = R' · E · A · B

RESET AND CLOCK ASSUMPTIONS
- The supplied records show output 0 whenever reset=1; reset is interpreted as active-high.
- The input files do not contain a clock field and do not specify sequential timing.
- Task 01 is therefore documented as a combinational truth-table specification.
- If a later task requires a clocked implementation, rising-edge clock and synchronous
  active-high reset are provisional assumptions only and must be confirmed.

VALIDATION
- T01: normal binary input; local logic check computes output 1.
- T02: missing input_b; local input validation rejects the record.
- T03: input_a=2; local binary-range validation rejects the record.
- The checks are reproducible local data/logic checks, not HDL simulation or timing analysis.

WORKFLOW
1. Preserve practice-data.csv as the original input.
2. Consult data-dictionary.csv.
3. Derive truth_table.csv from the supplied 16 rows.
4. Execute documented normal, missing-input and invalid-value checks.
5. Record expected and observed outcomes in validation_completed.csv and validation_log.txt.
6. Keep all generated outputs separate from original input files.

LIMITATIONS
The source files do not define clock period, clock edge, reset duration, reset deassertion,
or whether the output is registered. No hardware simulation is claimed.
