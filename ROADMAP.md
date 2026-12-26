# Spiral Roadmap

## Completed maintenance

Closed issues covering [keyboard evidence](docs/VALIDATION.md) (#1), [installation](INSTALL.md) and agent metadata (#2), consistent Colossus descriptions (#5) and [transcript redaction](validation/blind-2026-10-24/RESULTS.md) (#6) on main.

## Completed evaluation

[Eleven separate blinded reviews](validation/isolated-b660aea/RESULTS.md) found all five gaps with six clean controls. The [ownership rubric](validation/README.md#ownership-grading) now scores detection separately from classification. Both reviewers detected the vacancy. Neither supplied the expected primary label.

[Six additional blinded reviews](validation/edges/RESULTS.md) detected all three gaps and cleared all three controls. Proposed repairs preserved permissions without extra acknowledgments. Both revocation fixtures now specify that accepting a save immediately commits the edit. The archived reviews predate this clarification.

## Documentation and worked report

- Phase 1 consolidated [setup](INSTALL.md), [navigation](README.md) and [validation evidence](validation/README.md). The landing page links to the full suite.
- Phase 2 added a [findings-first equipment approval report](WORKED-EXAMPLE.md) outside the installed skill. Its acceptance checks are proposals.

## Next evaluation

Compare the current report format with the findings-first format on the same 17 current cases, including the clarified revocation pair. Use separate fresh sessions and blind grading. Record missed gaps, unsupported findings, classification, source coverage, permissions and recovery. Ask readers to locate the main risk and verify it against the ledger. Keep the current format if evidence becomes harder to find or any critical task regresses. Review results before any core change.

## Maintenance improvements

- Run the standard-library checks on Windows and Linux in CI. Verify discovery in a clean host separately from package copying.
- Refresh historical screenshots and remove unused sibling styles after comparing narrow and wide renders. Preserve keyboard navigation and font notices.
