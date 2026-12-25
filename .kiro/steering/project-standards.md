---
inclusion: always
---
# Project Standards

## About this project
Power/battery monitor: Arduino Uno R3 + INA219 over I2C, 25-byte UART
packets to a Python host tool. Portfolio project by a first-year EE student.
Clarity and correctness matter more than cleverness.

## Where the project stands
- `tasks.md` shows what's done. `docs/verification_report.md` is the only
  record of what has been measured. If another file disagrees with either,
  trust these two and tell me.
- Features are frozen until bench tests V1-V5 are in the report. Until then,
  change code only to fix a bug that a test or the bench exposed.
- Skip the optional tasks (28-30) unless I ask for them.

## Who does what
- I do the wiring, the measurements, the first pass of every calculation and
  the explanation of every result.
- You fix bugs, check my work, and build tools around it to requirements I write.
- I'm building a UART receiver, a CRC checker and a packet decoder in Verilog
  by hand, in a separate project. Don't write or sketch any of that code, even
  as an example. Explaining a concept is fine.
- That project depends on `docs/packet_format.md`. Ask before changing the format.

## Truth
- Never write a measured value, a photo or a pass that I didn't give you or
  that isn't in a CSV. Leave "To be recorded" instead.
- Label design targets, datasheet values and estimates as what they are.
- Say a test "confirms" something only after that test has been run.

## Architecture rules
- Separate hardware access (I2C, UART drivers) from logic (scaling,
  energy integration, packet framing). Logic must compile and be unit
  tested on the host machine with no hardware.
- No new dependencies without asking me first and explaining why.
- Keep scope tight. Anything extra goes under "Future work," not in code.

## C/C++ conventions
- snake_case for functions and variables, UPPER_SNAKE_CASE for macros.
- Integer math only in firmware, and no dynamic allocation.
- No magic numbers; use named constants with units in the name
  (e.g., SHUNT_RESISTANCE_MOHM).
- Every function that touches hardware returns a status code.
- No debug prints over serial. Text in the stream corrupts the packets.

## Python conventions
- Python 3.10+, type hints, and argparse for the CLI.
- The host tool keeps its --simulate mode, so it runs without hardware.

## Testing
- Every logic module gets tests in the same task that creates it.
- For a bug, write the test that fails first, then the fix.
- Packet format changes require updating the spec doc and the tests.
- After a change, run `pio test -e native` and `cd host && python -m pytest`
  once. Rerun only what a later edit could have affected.

## Working style
- Before you start, tell me the goal and your plan in two sentences.
- Then finish the whole sub-task. Make small choices yourself and list them at
  the end. Ask first only if a choice is hard to undo or changes the scope.
- Do one sub-task at a time and stop for my review. Don't commit or push until
  I say so.
- Keep changes small. Don't refactor code the task doesn't touch.
- Finish with what changed, why, and what would break without it. Then ask me
  one question about a line I should be able to explain. If I can't, teach it
  and ask again.
- Explain new ideas from first principles, with a worked example that uses this
  project's numbers. Show calculations step by step before the final number.
- Comment the "why" behind non-obvious decisions, not the "what."
