---
name: pragmatic-go
description: >-
  Use when writing, implementing, fixing, or refactoring Go code. Apply explicit dependency wiring,
  cohesive components, justified abstractions, linear control flow, clear lifecycle ownership, and
  behavior-focused tests.
---

# Pragmatic Go

## Workflow

1. Read repository instructions, nearby code, `go.mod`, and tests. Establish the required behavior,
   dependency construction, and lifecycle ownership.
2. Implement the scoped change using the standard below. Preserve observable behavior when refactoring;
   cover meaningful gaps in existing tests.
3. Check that added abstractions earn their place. Run `gofmt`, required checks, and relevant tests;
   use race-enabled tests for synchronization or goroutine lifecycle changes. Report behavior and
   verification.

## Standard

Make an operation easy to follow from entry point to result. Respect repository contracts and
conventions; change a design to solve a concrete problem in scope.

- **Make ownership visible.** Wire dependencies in `main` or `run` with constructors and struct
  literals. Read environment variables there and pass each package only the settings it needs, not
  the whole environment. Organize packages by capability and files by concern. Keep related policy,
  caching, and bookkeeping behind a cohesive API. Make it clear who starts background work, cancels
  it, waits, and closes resources.

- **Make abstractions earn their place.** Use concrete types by default. A boundary should simplify
  callers, own an invariant, isolate external I/O, or support a needed substitution or failure test.
  One implementation can be enough. Keep interfaces small and consumer-owned; cleanup methods belong
  with the cleanup owner. Prefer standard interfaces or functions when they fit.

- **Remove empty layers.** Let implementations satisfy consumer interfaces directly; align contracts
  you own. Retain adapters for meaningful conversion or external constraints. Use decorators for
  independently composable behavior. Share operations and invariants, not similar syntax; modest
  repetition is fine. Use generics for concrete reuse.

- **Keep one name for one concept.** Preserve established names across packages and languages unless
  a new name clarifies the meaning. Reuse the type rather than mirroring its fields and testing the
  copy. Introduce a separate representation when a boundary or invariant requires it.

- **Keep the operation visible.** When the first failure wins, check preconditions in order with
  successive `if` guards. Reserve `switch` for mutually exclusive cases. Use descriptive values,
  early error returns, blank lines, and short phase comments to expose execution and ownership.
  Prefer local clarity before extracting readability-only helpers; extract meaningful complexity.
  Expand lifecycle goroutines so starting work and waiting are distinct.

- **Preserve contracts.** Wrap errors with `%w` when adding context; present transport errors at the
  transport boundary. Explain non-obvious precedence, absence, freshness, and operational tradeoffs.
  Keep inferable execution flow in code rather than repeating it in documentation. Prefer the standard
  library; dependencies need a concrete correctness, maintenance, or measured performance benefit.

- **Comment only what the code cannot say.** Keep a comment when a reader would get something wrong
  without it, at the line where they would get it wrong. Leave out what the signature or the next few
  lines show, consequences that happen in another component, rules a caller cannot break, and the
  reasoning behind the change, which belongs in the PR description.

- **Make concurrency locally understandable.** Keep synchronization with the state it protects.
  Honor caller cancellation and deadlines.

- **Test the promised behavior.** Check observable results, failures, and invariants with useful
  got/want messages. Keep correctness checks and failure decisions in the test function; helpers may
  arrange resources or return observations/diffs. Setup helpers may abort when setup fails. Use small
  boundary fakes, standard test servers, and focused fixtures; reuse suitable test doubles and preserve
  distinct regressions. Synchronize deterministically or use `testing/synctest` where available. Check
  call counts when they prove a contract, such as avoiding reads on cache hits.

- **Make cases easy to compare.** Prefer table-driven tests when cases share setup, invocation, and
  checks. Split them when the test needs branches to exercise different behaviors. Put bulky fixtures
  such as JSON or YAML in `testdata/`. Keep the inputs that explain each case visible in the test.

See [Google's test-helper guidance](https://google.github.io/styleguide/go/best-practices#test-functions)
for the distinction between setup and assertion helpers.
