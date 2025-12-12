# Issue: Sensor console command registered with misspelled alias

**Context**: The console previously registered both `sensor_read` and a misspelled `ensor_read` command using the same argument table.

**Problem**: The typo exposed an unintended command and reused shared argtable memory, risking unexpected parsing behavior.

**Proposed resolution**:
- Keep only the intended `sensor_read` registration with its own argument table.
- Ensure any future aliases use distinct argtables when required.

**Acceptance criteria**:
- Only `sensor_read` is registered by `register_sensor`.
- No shared argtable reuse across multiple commands unless explicitly intended.
- Console help output shows the correct sensor command name.
