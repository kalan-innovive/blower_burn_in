# Issue: Serial offset parsing uses inconsistent defaults and flags

**Context**: `set_offset_args` defaults `offset_json` to 2222, overwrites it with raw pressure readings, and reports timeouts unless the driver returns exactly `1`.

**Problem**: Missing arguments are indistinguishable from read failures, and status flags differ from other setters, confusing consumers of the CLI responses.

**Proposed resolution**:
- Define clear defaults for optional fields and only override them when user input is absent.
- Align success/timeout flag semantics with other serial setters.
- Document expected request/response shapes to avoid ambiguity.

**Acceptance criteria**:
- CLI responses distinguish between missing arguments and read/communication failures.
- Return/flag semantics match other serial setters for consistency.
- Tests or manual runs show predictable output across successful, missing-argument, and timeout scenarios.
