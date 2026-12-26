![Spiral](docs/readme-banner.svg)

# Spiral

Spiral helps product teams find gaps in workflows before building them. It traces what each person can see, do and wait for, then shows where a handoff can fail.

**An approval can be complete while the requester is still waiting.** [See how Spiral traces that gap](WORKED-EXAMPLE.md).

## Install Spiral

From the checkout root, use Python 3.9+ to copy the complete skill into your personal Codex directory. The command stops if the destination exists.

```sh
python -c "from pathlib import Path; import shutil; shutil.copytree('skills/spiral-workflow-rehearsal', Path.home()/'.agents/skills/spiral-workflow-rehearsal')"
```

Select Spiral in Codex. For PowerShell, project installs, discovery checks or an existing copy, follow the [installation and update guide](INSTALL.md).

## Rehearse a Workflow

Paste this fictional case into your agent.

```text
Use $spiral-workflow-rehearsal to review an equipment request.
The requester can read their own status. An assigned approver gets
an email and can approve. Approval updates the status. Admins can
reassign pending requests and inspect delivery failures.
The requester leaves after submitting. How do they learn the result?
Trace a missed notice and a late approval after reassignment.
Give the top finding first, then the evidence and acceptance checks.
```

[Read the worked report](WORKED-EXAMPLE.md) to see the finding, role-by-role timeline and proposed checks. For your own case, bring whatever permissions, rules, screens or messages you have. Spiral marks missing evidence and assumptions.

## Validation and limits

[Explore 17 synthetic cases and their reviews](validation/README.md). Rehearsal can reveal a missing rule. It cannot verify a running application or predict how people will behave.

## Further Reading

[Skill instructions](skills/spiral-workflow-rehearsal/SKILL.md) | [Project reference and research](REFERENCE.md) | [Roadmap](ROADMAP.md) | [Landing page](https://jongos.github.io/Spiral/) | [Preview notes](REFERENCE.md#landing-page-source)

## Part of the Hex Men Collection

[Hex Men](https://github.com/jongos/Hex-Men) is a directory of independent projects by Jon Gosier. Each project stands on its own; these are its members.

| Project | What It Does |
|---|---|
| [Hex Men](https://github.com/jongos/Hex-Men) | Directory of independent projects |
| [Dazzler](https://github.com/jongos/Dazzler) | Create and refine expressive visual interfaces |
| [Longshot](https://github.com/jongos/Longshot) | Independently test rendered UI tasks and provide replayable evidence |
| [Style Science](https://github.com/jongos/style-science) | Provide inspectable design reasoning, constraints and evidence |
| **Spiral** (this repository) | Rehearse role-limited asynchronous workflows before building |
| [Shatterstar](https://github.com/jongos/Shatterstar) | Propose reversible evidence-backed simplification while preserving important tasks |
| [Mojo](https://github.com/jongos/Mojo) | Remove repetition, needless nuance and overly cautious language from AI outputs |
| [Colossus](https://github.com/jongos/Colossus) | Audit developer workspaces and support explicitly approved cleanup |

## License

Created by Jon Gosier. Original work is Apache-2.0; bundled Inter and League Gothic font files retain their own licenses and notices (see `docs/fonts/`). See [LICENSE](LICENSE).
