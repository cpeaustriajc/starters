# AGENTS.md

This repository holds starter templates of good defaults that steer coding agents to write domain
code only (Not-Invented-Here): use each template's installed stack rather than inventing custom
tooling, parsers, validators, state managers, or mini-frameworks.

- Each template stands alone. Work in one template at a time and follow that template's own
  `AGENTS.md`, conventions, and verification command — never copy patterns from a sibling template.
- Never get a pass by weakening a template's linter, type-checker, compiler config, or tests.
- Keep `bench/` task prompts free of implementation hints so benchmarks measure default steering.
