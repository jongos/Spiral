![Spiral](docs/readme-banner.svg)

# Spiral

**Before the Build. Between the People.**

Spiral helps product managers, designers and engineers find gaps in multi-person workflows before building. Rehearse handoffs, notifications, ownership and recovery one role at a time.

An agent can reproduce the look of an approval flow — the form, the button, the "Success" screen — and miss the one thing the requester needs: being told the decision. Spiral is part of [Hex Men](https://github.com/jongos/Hex-Men), seven tools that help agents reason about design, develop original solutions and explain their decisions. Its job on the team is the rehearsal: ask what changed, who needs to know, and what they should do next, before the build makes the gap expensive.

## The Problem

Some work passes between people: a request, an approval, a support case. Each person sees only part of the picture.

A plan can have a gap that nobody notices until the product is built. For example, a manager approves a request, but nothing tells the person who asked.

## What This Does About It

Spiral is a skill: a folder of instructions you add to an AI agent. Before you build, it walks through the process one person at a time. For each person it tracks what they can see, what they can do and what they are waiting for.

You get a timeline linked back to your documents, a list of what each handoff needs (a handoff is when work passes to the next person), and test scenarios. Spiral keeps what your documents say apart from what it had to assume.

**Example.** In the project’s made-up example, the plan never says the person who asked gets told after approval. Spiral flags that gap. It calls it a gap in the documents, not a bug in a real app.

## Put It to Work

- **Approvals:** who knows a decision is complete, and which version was approved?
- **Support handoffs:** who owns the request while a specialist or next shift takes over?
- **Collaborative work:** what changed while someone was away, and what needs their attention?
- **Delayed or out-of-order events:** which state is current, who can resolve a conflict, and how does work resume?

Spiral tracks what each role can see and do. You receive a source-linked event timeline, handoff requirements and acceptance scenarios that distinguish facts from assumptions.

## Rehearse a Workflow

From the checkout root, install into your personal Codex skills directory with Python 3.9+. This command stops if the destination exists.

```sh
python -c "from pathlib import Path; import shutil; shutil.copytree('skills/spiral-workflow-rehearsal', Path.home()/'.agents/skills/spiral-workflow-rehearsal')"
```

Try `Use $spiral-workflow-rehearsal to check who owns a support case before a specialist accepts it.`

Install [spiral-workflow-rehearsal](skills/spiral-workflow-rehearsal/SKILL.md) in an agent that supports skills. Bring roles, permissions, workflow rules, mockups or notification templates—whichever exist.

[Installation and updates](INSTALL.md) · [Validation fixtures and results](validation/README.md)

```text
Use $spiral-workflow-rehearsal to rehearse this approval workflow.
Track what requester, approver and admin can see, do and wait for.
Include a late approval and a failed notification.
```

[Follow the fictional approval example](skills/spiral-workflow-rehearsal/references/fictional-approval.md) · [Research foundations](skills/spiral-workflow-rehearsal/references/research.md)

## In the Hex Men Family

Hex Men works to one manifesto: **teach the principles, encourage originality, show the work.** Spiral applies it to workflows — principles over patterns (who needs to know, who owns the next step), an original structure fitted to your roles rather than a copied approval template, and a source-linked timeline you can challenge line by line. Facts stay apart from assumptions; missing evidence stays labelled missing.

In the Hex Men Danger Room scenario — an approval flow with a disappearing ending — Spiral goes first: rehearse the handoff while the workflow is still a sketch. Once you can click through it, send Longshot to check the result.

| Choose a task | Project | What you get |
|---|---|---|
| Design a site, app, report or deck | [Dazzler](https://github.com/jongos/Dazzler) | Shape typography, color, layout and imagery around the task and your brand. |
| Test a working interface | [Longshot](https://github.com/jongos/Longshot) | Follow visible cues, check the result and capture steps to reproduce obstacles. |
| Check a design requirement | [Style Science](https://github.com/jongos/style-science) | See what passes, fails or remains unknown. |
| **Rehearse a handoff** | **Spiral** (this repository) | Trace what each person can see and do when a decision arrives late or a notification fails. |
| Simplify a product or plan | [Shatterstar](https://github.com/jongos/Shatterstar) | Compare simpler options and protect recovery paths. |
| Edit copy or agent updates | [Mojo](https://github.com/jongos/Mojo) | Cut repetition while keeping facts and conditions that affect a decision. |
| Investigate disk usage | [Colossus](https://github.com/jongos/Colossus) | Survey workspace metadata; cleanup only after explicit approval. |

[Assemble your team](https://github.com/jongos/Hex-Men#assemble-your-team) — the **review** bundle installs Spiral with Longshot and Shatterstar.

## Further Reading

[Roadmap](ROADMAP.md)

[Detailed project reference](REFERENCE.md) · [Landing page](https://jongos.github.io/Spiral/) · [Page preview notes](REFERENCE.md#landing-page-source)

## License

Spiral is a playful nod to the X-Men character of the same name. Created by Jon Gosier as part of Hex Men; independent project, no official Marvel affiliation or endorsement. Original work is Apache-2.0; bundled Inter and League Gothic font files retain their own licenses and notices (see `docs/fonts/`). See [LICENSE](LICENSE).
