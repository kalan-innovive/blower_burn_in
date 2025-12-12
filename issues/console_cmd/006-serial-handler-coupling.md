# Issue: Serial console handlers mix parsing, state mutation, and I/O

**Context**: Handlers like `consl_get_dev_info` and `consl_check_id` parse JSON, talk to the device, print responses, and mutate global `blowerinfo` in one function.

**Problem**: Tight coupling makes error handling brittle, complicates testing, and encourages duplicated logic across commands.

**Proposed resolution**:
- Extract pure functions for request validation and device I/O separate from console printing.
- Have handlers focus on orchestrating these helpers and formatting outputs.
- Add tests around the extracted helpers to lock in behavior.

**Acceptance criteria**:
- Parsing/validation, device communication, and console output are implemented in separate helper functions.
- Global state mutations are isolated and clearly documented.
- Tests cover the helper functions without requiring console interaction.
