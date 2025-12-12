# Issue: Setup console command initialization masks errors

**Context**: `setup_console_cmds` aggregates return codes with bitwise OR and includes `serial_inno_cmd.h` twice.

**Problem**: Combining statuses can convert `ESP_OK` into a non-zero error and hides which registration failed. Duplicate include is noise.

**Proposed resolution**:
- Remove the duplicate include.
- Return the first non-`ESP_OK` status from setup rather than bitwise-OR aggregation.
- Add logging for the failing registration to aid debugging.

**Acceptance criteria**:
- `setup_console_cmds` returns `ESP_OK` only when all registrations succeed and propagates the first failure otherwise.
- No duplicate includes remain in the header list.
- Unit or integration logs make it clear which command failed to register.
