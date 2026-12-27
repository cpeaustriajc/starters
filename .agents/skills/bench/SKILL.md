---
name: bench
description: Run, validate, and report Harbor feature benchmarks under bench/, including pin checks, nop grader verification, proxied Docker runs, and README report generation.
---

# Running Benchmarks (`bench/`)

Feature tasks in `bench/tasks/` grade only the final repository state and running app in the
container — never harness transcripts. Keep `instruction.md` files free of implementation hints.

## Workflow

1. **Check submodule pins** after any template bump:
   ```sh
   bench/check-pins.sh
   ```
2. **Prove the grader fails on the untouched template** before counting any agent run (expect
   `verify: 1`, `e2e: 0`, `reward: 0`):
   ```sh
   harbor run -p bench/tasks/due-dates -a nop -o bench/jobs --job-name nop-untouched
   ```
3. **Run an agent** (direct Docker):
   ```sh
   harbor run -p bench/tasks/due-dates -a <agent> -o bench/jobs --job-name <name>
   ```
   On hosts behind a local HTTPS proxy (such as cloud sessions), use the wrapper instead so Docker
   builds with `--network host` and trusts interception CAs:
   ```sh
   bench/overlays/agent-proxy-run.sh bench/tasks/due-dates -a <agent> -o bench/jobs --job-name <name>
   ```
4. **Update the README results table and chart**:
   ```sh
   uv run bench/report.py
   ```

## Constraints

- Oxlint's JS-plugin path reserves 4 GiB of virtual memory per thread; containers need enough host
  RAM or swap (15 GiB RAM works with `vm.overcommit_memory = 0`).
- `bench/jobs/` is untracked. Inspect `verifier/{verify.log,e2e.log,e2e.png,reward.json}` for
  per-trial diagnostics.
