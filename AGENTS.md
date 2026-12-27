# AGENTS.md

This repository holds starter templates of good defaults scoped to the kind of software being built:

- **User software** (apps, APIs, CLIs): write domain code only (anti-NIH). Use the template's
  installed stack rather than inventing custom parsers, validators, state managers, or
  mini-frameworks.
- **Developer software** (languages, parsers, compilers, verifiers, core libraries): where custom
  machinery *is* the domain, design from a first-principles mental model and validate via the
  scientific method (explicit invariants, falsifiable hypotheses, empirical/formal proof) before
  committing to an abstraction.

Across every template:
- Each template stands alone. Work in one template at a time and follow that template's own
  `AGENTS.md`, conventions, and checks — never copy patterns from a sibling template.
- Never get a pass by weakening a template's linter, type-checker, compiler config, or tests.
- Keep `bench/` task prompts free of implementation hints so benchmarks measure default steering.
