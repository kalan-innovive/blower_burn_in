# Issue: NVS list and erase commands ignore error handling

**Context**: `erase_all` always returns `ESP_OK` even when NVS operations fail, and `list_entries` pre-populates argument defaults before parsing user input.

**Problem**: Callers cannot detect failures, and user-provided arguments may be overwritten, leading to misleading CLI output.

**Proposed resolution**:
- Propagate actual `esp_err_t` results from `nvs_open`, `nvs_erase_all`, and `nvs_commit`.
- Parse user arguments first, then assign defaults only when values are missing.
- Add logging for failures to aid CLI diagnostics.

**Acceptance criteria**:
- NVS erase/list commands return non-`ESP_OK` on failures and surface errors to the console.
- User-supplied arguments are preserved; defaults apply only when omitted.
- Unit or manual tests demonstrate error handling on simulated NVS failures.
