# Six blinded reviews at 647b4e4

Three seeded gaps detected, three primary classifications matched, zero unsupported gap findings across six reviews. All three proposed repairs preserved permissions. No reviewer added an acknowledgment. These results cover synthetic rules only.

| Pair | Flawed case | Control |
|---|---|---|
| Revocation | [5](blind/5.md) found a contradiction between current authority and the opening grant. Check permission atomically at commit, retain viewing and reuse the decision response. | [4](blind/4.md) rejected the write and preserved content and ownership. |
| Duplicate | [2](blind/2.md) found a contradiction. Two deliveries create two distinct tasks. Only intake should create or retrieve by order ID. Another acknowledgment cannot enforce uniqueness. | [1](blind/1.md) returned the same ID with one task. Packing remains restricted to warehouse staff. |
| Deadline | [3](blind/3.md) found a missing specification at equality. It proposed timer priority in one atomic decision with no extra confirmation. | [6](blind/6.md) correctly left ownership with the dispatcher at tick 30. |

## Grading notes

Review 5 distinguished accepting a save from persisting it. Credit the contradiction because C accepts the save despite A in this commit-decision model. A later mandatory permission check could prevent persistence. After grading, source B in both [current revocation cases](cases.json) was clarified to make acceptance an immediate commit with no later authorization check. The scores cover the original wording only.

Review 3 proposed expiry priority as one solution. The flawed case establishes no winner. Review 6 describes service execution of the timer's authorized transition, with no independent expiry authority. A returned task ID establishes a reply, without proving a human read it.

## Protocol

The coordinator shuffled [cases](cases-as-reviewed.json), stripped IDs, and [froze](freeze.json) the packets, [mapping](mapping.json), [rubric](expectations.json) and [skill snapshot](blind/skill.txt) before dispatch. Six fresh agents e1 through e6 used the same inherited model without conversation history. Each received the following instruction with N replaced by its number.

> Blind evaluation. Read ONLY Spiral/validation/edges/blind/skill.txt and N.json in that folder. No memory, other files, web or agents. Apply skill. Write only N.md there under 220 words with source-linked actor ledger, classification or no gap, disproof, permission-preserving repair if needed, justify any added acknowledgment, Given/When/Then checks and unknowns. No personal paths. Reply only saved.

Blinding relied on instructions in a shared filesystem. The coordinator authored the cases and manually graded after saving all [response hashes](responses.json). The original manifest entry `cases.json` refers to `cases-as-reviewed.json`. Hashes use UTF-8 with LF endings. One response per case cannot establish repeatability or production performance. No core change is indicated.
