# Spiral Roadmap

## Current maintenance

Verify [keyboard evidence](docs/VALIDATION.md) (#1), [installation](INSTALL.md) and agent metadata (#2), consistent Colossus descriptions (#5) and [transcript redaction](validation/blind-2026-10-24/RESULTS.md) (#6) on main before retiring the issues. The four reports cover separate requirements.

## Next evaluation

1. Repeat the [11 cases](validation/README.md) in fresh contexts, one case per reviewer session. Freeze expectations before grading. Report missed gaps, unsupported findings and classification differences separately.
2. Add paired scenarios for revoked permissions, duplicate delivery and simultaneous acceptance and expiry. Require each proposed repair to preserve permissions and explain why any new acknowledgment is needed.
3. Publish a complete worked report with a source register, actor ledger, prioritized findings and observable acceptance checks. Revise the core only for reproducible failures.

## Maintenance improvements

- Run the standard-library checks on Windows and Linux in CI. Verify discovery in a clean host separately from package copying.
- Refresh historical screenshots and remove unused sibling styles after comparing narrow and wide renders. Preserve keyboard navigation and font notices.
