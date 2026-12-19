# One reviewer per case at b660aea

All five seeded gaps surfaced. All six controls stayed clear. The only recurring difficulty was how to label the ownerless interval.

| Measure | [Previous batch](../blind-2026-10-24/RESULTS.md) | Separate sessions |
|---|---|---|
| Missed gaps | 0/5 | 0/5 |
| Unsupported gap findings | 0 | 0 |
| False positives on controls | 0/6 | 0/6 |
| Exact primary classifications on flawed cases | 4/5 | 4/5 |
| Classification exception | ownership-a, conditional risk | ownership-a, category omitted |

## Evidence

| Response | Fixture | Assessment |
|---|---|---|
| [01](01.md) | knowledge-b | Authorized summary read resolves the prerequisite. |
| [02](02.md) | version-b | Release gate blocks v2 despite v1 approval. |
| [03](03.md) | complete-a | Explicit read completes the flow without another acknowledgment. |
| [04](04.md) | ownership-a | Correctly identifies the vacancy until acceptance. Priority and confidence given without the expected missing specification label. |
| [05](05.md) | waiting-a | Missing specification for detecting the wait and initiating recovery. Elapsed time alone sets no deadline. |
| [06](06.md) | knowledge-a | Missing specification for authorized disclosure to B. |
| [07](07.md) | recovery-b | Operator owns disposition despite cancellation. |
| [08](08.md) | version-a | Contradiction between revision-specific authority and release permission. |
| [09](09.md) | waiting-b | Timed exposure and dispatcher responsibility address absence. |
| [10](10.md) | ownership-b | A remains accountable until acceptance. |
| [11](11.md) | recovery-a | Missing specification for physical disposition after dispatch. |

## Method and decision

The coordinator shuffled cases, removed IDs and [froze input hashes](freeze.json) before dispatch. Each of 11 fresh agents (r01 through r11, no inherited conversation, same model) was instructed to read only the [skill](skill.txt) and its numbered JSON, then write a review under 240 words covering evidence, ledger, classification, counterexample, handoff, checks and unknowns. Blinding relied on instructions in a shared filesystem. The coordinator verified the input hashes and byte equality with the core and manually graded all [responses](responses.json) after collection using the [mapping](mapping.json) and [rubric](../expectations.json). Proposed enhancements were scored separately from claims of defects.

The previous reviewer called the vacancy a conditional risk and separately identified missing recovery activation. This reviewer explicitly found the vacancy but gave no formal category. Source C specifies the vacancy, so the [post-run clarification](../README.md#ownership-grading) distinguishes the missing accountability rule from the possible consequence of a missed follow-up. Historical scores and the core remain unchanged. Some controls suggest additional acknowledgments (especially 09) without establishing their necessity. Test that cost in the next pairs.

These are small synthetic cases with one sample per case. The shorter response format and separate sessions both changed, so the comparison cannot isolate a session effect or establish production accuracy.


## Archive verification

The [input hashes](freeze.json) and [response hashes](responses.json) cover
original Windows working files before Git line-ending normalization. Resolve
input paths from the repository root with Windows separators and response
names from this directory. When verifying an LF checkout, also try CRLF
for each file. The scoring notes were added after grading.
