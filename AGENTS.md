# AGENTS.md

This repository holds starter templates of good defaults. Every template must meet the bar below,
regardless of language or stack.

## Core principle: domain code only (Not-Invented-Here)

Write domain code only. Never invent custom parsers, validators, state managers, form helpers,
date utilities, or mini-frameworks when the template's installed stack already provides them.
Ad-hoc abstractions carry hidden second-order effects (timezone bugs, split contracts, bundle bloat)
and drift from the stack's guarantees.

## Irreducible clean-code bar

Mechanical checks (nesting depth, immutability, banned names, no comments, layer imports, types,
format) live in each template's linter, compiler, and test gates. These judgment calls cover what
automated checks cannot:

1. **Names state intent in the domain's words.** Name what the code means to its user, not the
   mechanism behind it. Booleans read as yes-or-no questions (`is`, `has`, `can`, or `?`).
2. **One word per concept.** Across all files, one idea has one name, and one name has one meaning.
   A plural name is always a list of the type its singular names.
3. **One job per function, at one level of abstraction.** Say what a function does in one sentence
   without "and". Do not mix domain steps with formatting, storage, or transport detail. Extract a
   helper only when the new name says more than the body it replaces.
4. **Top-down reading order.** A file opens with its main export. Helpers follow in the order the
   main code calls them, unless the language requires another order.
5. **Single source of truth.** Each domain rule, schema, or contract lives in one place. Keep
   literal text and numbers inline until reused. Duplication is cheaper than a wrong abstraction;
   share code only when both uses change for the same reason.
6. **Data models the domain.** Use dedicated or branded types for IDs, statuses, and dates — never
   bare strings or numbers when an invalid state can be made unrepresentable.
7. **Validate at the edge; fail loudly with cause.** Parse untrusted input once where it enters.
   Never swallow an error: preserve its cause, log it, and surface a typed failure to the caller.
8. **Same job, same shape.** Two files doing the same kind of work look alike so a reader learns
   the pattern once.

## Applying the bar

- Each template stands alone and owns a concise, stack-specific `AGENTS.md` documenting only how
  its frameworks are used and irreducible conventions not caught by its gates.
- Work in one template at a time; take patterns and commands from that template, never a sibling.
- To pass a gate, change the code. Never weaken a linter, type-checker, or compiler config to
  silence an error.
- Keep `bench/` task prompts free of implementation hints so benchmarks measure default steering.
