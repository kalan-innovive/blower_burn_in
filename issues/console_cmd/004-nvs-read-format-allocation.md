# Issue: NVS read helpers use incorrect formats and unchecked allocations

**Context**: `get_value_from_nvs` prints signed integers with `%u` and allocates buffers for strings/blobs without checking for allocation success.

**Problem**: Negative values are displayed incorrectly, and failed allocations could lead to null dereferences.

**Proposed resolution**:
- Use format specifiers that match the data types (e.g., `%d` for `int16_t`).
- Check `malloc` return values before use and handle failures gracefully in the console output.

**Acceptance criteria**:
- All NVS read outputs use correct format strings for their data types.
- Buffer allocations are guarded by null checks with user-visible error messages when allocation fails.
- Tests or manual runs confirm no crashes when allocations are forced to fail.
