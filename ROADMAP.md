# Spiral Roadmap

## Completed maintenance

Closed issues covering [keyboard evidence](docs/VALIDATION.md) (#1), [installation](INSTALL.md) and agent metadata (#2), consistent Colossus descriptions (#5) and [transcript redaction](validation/blind-2026-10-24/RESULTS.md) (#6) on main.

## Completed evaluation

[Eleven separate blinded reviews](validation/isolated-b660aea/RESULTS.md) found all five gaps with six clean controls. The [ownership rubric](validation/README.md#ownership-grading) now scores detection separately from classification. Both reviewers detected the vacancy. Neither supplied the expected primary label.

[Six additional blinded reviews](validation/edges/RESULTS.md) detected all three gaps and cleared all three controls. Proposed repairs preserved permissions without extra acknowledgments. Both revocation fixtures now specify that accepting a save immediately commits the edit. The archived reviews predate this clarification.

## Next evaluation

1. Publish a complete worked report with a source register, actor ledger, prioritized findings and observable acceptance checks. Revise the core only for reproducible failures.

## Maintenance improvements

- Run the standard-library checks on Windows and Linux in CI. Verify discovery in a clean host separately from package copying.
- Refresh historical screenshots and remove unused sibling styles after comparing narrow and wide renders. Preserve keyboard navigation and font notices.
