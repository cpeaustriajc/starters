---
name: template-bar
description: Author, review, or audit starter templates in this repository against the cross-stack clean-code bar, Not-Invented-Here principle, and required mechanical enforcement gates.
---

# Starter Template Quality Bar

Every starter template in this repository — regardless of language or stack — must meet this bar
and enforce as much of it mechanically as its ecosystem allows.

## Core principle (dependent on template scope)

Every template enforces discipline on *what* deserves custom code so agents never invent accidental
plumbing just to appease a task:

- **User software** (web apps, APIs, CLIs, business-domain templates): **anti-NIH — write domain
  code only.** Never invent custom parsers, validators, state managers, form helpers, date
  utilities, or mini-frameworks when the template's installed stack already provides them. Ad-hoc
  abstractions carry hidden second-order effects (timezone bugs, split contracts, bundle bloat) and
  drift from the stack's guarantees.
- **Developer software** (parsers, languages, compilers, formal verifiers, model checkers, core
  libraries): **first-principles mental model & scientific method.** When custom machinery *is* the
  domain, do not patch together ad-hoc heuristics or copy-paste wrappers. Define the minimal mental
  model and invariants from first principles, state falsifiable hypotheses (correctness, complexity,
  failure modes), and validate them with formal checks, mutation tests, or empirical benchmarks
  before keeping the design. Keep peripheral plumbing (CLI parsing, test runners, build/lint
  tooling) off-the-shelf.

## Required mechanical gates (composable checks + pre-commit)

Every template must enforce these via linter, type-checker, compiler, dead-code analyzer, and
tests rather than prose — and prove each gate fails on a known-bad change:

1. **Flat control flow**: nesting depth at most 2, no nested ternaries, early returns/guard clauses.
2. **Explicit, immutable state**: bind once (`const`), readonly types/parameters, no mutated
   arguments.
3. **Narrow module interfaces & layer isolation**: enforce module boundaries mechanically so callers
   cannot reach past a module into its storage, driver, or UI primitive internals.
4. **No dead code or unused dependencies**: fail on unused files, unused exports, and unused
   packages.
5. **No comments**: rename or restructure until code needs none.
6. **No vague names**: reject placeholder identifiers (`info`, `handle`, `util`, `manager`, `helper`).
7. **Domain-schema alignment**: verify storage/wire schemas agree with domain types at compile time
   or via automated contract tests.

## Irreducible judgment calls (what automated gates cannot catch)

1. **Names state intent in the domain's words.** Name what the code means to its user, not the
   mechanism behind it. Booleans read as yes-or-no questions (`is`, `has`, `can`, or `?`).
2. **One word per concept.** Across all files, one idea has one name, and one name has one meaning.
   A plural name is always a list of the type its singular names.
3. **One job per function, at one level of abstraction.** Say what a function does in one sentence
   without "and". Do not mix domain steps with formatting, storage, or transport detail. Extract a
   helper only when the new name says more than the body it replaces.
4. **Top-down reading order.** A file opens with its main export. Helpers follow in the order the
   main code calls them, unless the language requires another order.
5. **Simple beats clever.** No abstraction, parameter, option, or layer with one caller. Duplication
   is cheaper than a wrong abstraction; share code only when both uses change for the same reason.
6. **Single source of truth.** Each domain rule, schema, or contract lives in one place. Keep
   literal text and numbers inline until reused.
7. **Data models the domain.** Use dedicated or branded types for IDs, statuses, and dates — make
   invalid states unrepresentable by the compiler or schema.
8. **Validate at the edge; fail loudly with cause.** Parse untrusted input once where it enters.
   Never swallow an error: preserve its cause, log it, and surface a typed failure to the caller.
9. **Same job, same shape.** Two files doing the same kind of work look alike so a reader learns
   the pattern once.

## Template authoring rules

- Keep each template's `AGENTS.md` minimal, harness-neutral (no harness-specific filenames or skill
  pointers), and focused on orientation + non-obvious stack boundaries.
- Structure verification in levels scaled to change risk: **L1** static/dead-code analysis, **L2**
  unit/contract/migration checks (pre-commit bar), **L3** empirical E2E against isolated state, and
  **L4** chaos/fault-injection, adversarial/invariant checks, and mutation proofs (`prove-gates`).
- Never weaken a linter, type-checker, compiler config, or test to pass a gate.
- After updating a template submodule pointer, run `bench/check-pins.sh` so benchmark Dockerfiles
  match the pinned commit.
