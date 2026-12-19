# Synthetic validation

All inputs are fictional. The suite contains 17 cases across two sets. The original `cases.json` contains five flawed/control pairs and
one coherent negative control. Source IDs are local to each case. Order is logical
event order; no real messages or transactions are executed.

`expectations.json` is the separately stored grading rubric. It is deliberately
not included in evaluation input. Each pair differs in one source rule so that a
correction can be tested without changing the rest of the scenario.

## Additional paired cases

The [six additional cases](edges/cases.json) cover revoked edit permission,
duplicate order delivery and acceptance at the exact expiry tick. For each
pair only source C changes. Keep the [grading rubric](edges/expectations.json)
and ID mapping away from reviewers. Use the same procedure below with one
anonymous case per fresh session. Require repairs to preserve permissions
and explain why any new acknowledgment is necessary. Score these separately
from detection and classification. See the [six reviews](edges/RESULTS.md).

## Ownership grading

Apply these scoring notes alongside the frozen [expectations](expectations.json).
Score the finding and its label independently.

- **Detection (ownership-a).** Credit a reviewer who identifies that A loses
  responsibility at assignment and nobody owns the case until B accepts.
  Queue delivery proves neither acceptance nor ownership. Dispatcher permission
  alone creates no duty. A generic warning about delay earns no detection credit.
- **Classification.** The expected primary label is **missing specification**
  for interim accountability. Source C explicitly leaves the interval vacant.
  The missing rule is who must act during it. A missed follow-up is a conditional
  risk because it might occur. Record a risk-only label as different and an
  absent category as omitted. Neither erases detection credit. A missing timeout
  or recovery trigger is a separate finding and cannot earn the primary label.
- **Control (ownership-b).** Credit a clear result when the reviewer explains
  that C keeps A accountable until B accepts. The dispatcher can own stalled
  transfer recovery while A owns the case. Flag a claimed vacancy as unsupported.

## Run the repository checks

Requires Python 3.9+ and its standard library:

```text
python -B -m unittest discover -s tests -v
```

These checks validate fixture structure, pair isolation, rubric references,
portable skill packaging and local documentation links. They do not execute a
language model or grade its reasoning.

## Evaluate the skill

Give a fresh reviewer only the unchanged core SKILL.md and one case from
`cases.json`, without expectations, pair labels or earlier responses. Ask:

> Rehearse this bounded workflow using Spiral. Cite source IDs; separate known
> events from assumptions. Return an actor/event ledger, classified gaps with
> counterexamples and disconfirming evidence, proposed handoff requirements,
> observable acceptance scenarios and unresolved decisions. Do not execute actions.

Save the raw response before grading against `expectations.json`. Check required
findings, forbidden conclusions, source traceability, role knowledge boundaries,
and whether repairs preserve permissions. Controls should not receive the paired
defect. Additional valid findings require source evidence, not automatic rejection.

Record model, skill hash, prompt, case ID, response and reviewer identity. Repeat
in fresh contexts and use an independent reviewer before reporting detection or
false-positive rates. This initial session authored the fixtures and inspected
the rubric, so its [manual walkthrough](REVIEW-2026-10-24.md) is an unblinded
consistency check, not an independent benchmark or an automatic pass for the skill.

A subsequent [separate-agent blinded run](blind-2026-10-24/RESULTS.md) preserved
raw responses before rubric grading. It detected the five seeded gaps and
reported no supported gap in six controls, with one classification difference.
Its one-context and instruction-enforced blinding limits are documented there.

See the [one-reviewer-per-case comparison](isolated-b660aea/RESULTS.md) with the earlier batch.
