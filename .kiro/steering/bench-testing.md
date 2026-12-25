---
inclusion: auto
name: bench-testing
description: Rules for wiring, flashing, measuring and troubleshooting the real circuit, and for writing docs/verification_report.md. Use for tasks 27 and 31, tests V1-V5, multimeter readings and CSV logs.
---
# Bench Testing

The steps and pass limits are in the "Verification Plan" section of
`.kiro/specs/power-monitor/design.md`. These rules cover how we work through it.

## Order
1. The Uno alone (task 27) must pass before the sensor is wired.
2. Before V1, record the meter model and its accuracy for each range, the
   INA219 grade, the shunt marking, and a photo of the setup.
3. Then V1 to V5 in order.

## Safety limits
- Source voltage stays between 0 and 6 V. Never use the 9 V battery.
- Disconnect USB and the source before moving a wire. There are two planned
  exceptions: the V3 meter swap (set the meter to mA first) and the V5 fault tests.
- In the V5 stuck-bus test, touch SDA to GND only, never to 5V.
- To measure current, put the meter in series with the red lead in the mA jack.
  Move the lead back to the V jack straight afterwards.
- Before V2 points c, d and e, check V^2 / R <= 125 mW for every resistor, using
  measured values.

## Results
- For V1 to V3, use only CSV rows where `status_flags` is 0. Error rows are
  logged as zeros and would pull an average down.
- I calculate each error first. Then you recompute it from the CSV and we
  compare. If we disagree, show both calculations step by step.
- I write the explanation of each result. You review it and point out what's
  wrong or missing.
- Record a failed point as a failure and explain it with the error budget. Never
  change code, constants or tolerances, or drop a point, to make a test pass.
- Retest only for a stated reason, and keep the first result in the report.
- `.gitignore` skips `power_log_*.csv`. Copy each CSV used as evidence to
  `docs/data/` with a clear name, such as `v4_link.csv`, so others can check it.

## Troubleshooting
- Suspect the wiring before the firmware. Check in this order: power, ground,
  continuity to each sensor pin, idle SDA and SCL voltage, `status_flags`, code.
- Give me one check at a time, with the reading to expect. Wait for my result.
- Keep a "Faults found" list in the report: symptom, real cause, how I found it.

## When V1-V5 are all recorded
Update the README: what was built, what was measured, which tests failed, and
that an AI agent wrote the code to my spec and I reviewed it.
