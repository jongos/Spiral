# Detailed Project Reference

[Overview](README.md) | [Installation and updates](INSTALL.md) | [Validation evidence](validation/README.md)

## Spiral

Use the [skill instructions](skills/spiral-workflow-rehearsal/SKILL.md) to inspect a workflow specification. For a concrete example, compare the [findings-first report](WORKED-EXAMPLE.md) with the [fictional approval source included in the skill](skills/spiral-workflow-rehearsal/references/fictional-approval.md).

- [Conditional cases](skills/spiral-workflow-rehearsal/references/conditional-cases.md) cover version changes, shifts and timing conflicts.
- [Research foundations](skills/spiral-workflow-rehearsal/references/research.md) explain why the review separates shared state from individual knowledge.
- For rendered interface testing see [Longshot](https://github.com/jongos/Longshot). For interface creation see [Dazzler](https://github.com/jongos/Dazzler). Both are optional.

## Landing Page Source

[Preview source](docs/index.html) · [Design notes](docs/DESIGN.md). The responsive static page is published through GitHub Pages at https://jongos.github.io/Spiral/. To preview a local checkout with Python available, run `python -m http.server 8000 --bind 127.0.0.1 --directory docs` and open `http://127.0.0.1:8000`. No installation is needed for the site itself.

The page uses original vector illustrations and locally bundled Inter and League Gothic fonts, with their notices in `docs/fonts/`. GitHub Pages publishes the docs directory from main. Repository visibility remains unchanged.

[Desktop preview](docs/previews/desktop.jpg) · [Mobile preview](docs/previews/mobile.jpg) · [Validation scope](docs/VALIDATION.md)
