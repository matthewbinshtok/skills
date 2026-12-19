---
name: pragmatic-design
description: >-
  Use when designing or simplifying responsibilities, dependency boundaries, or control
  flow, or improving the readability of code, scripts, and developer documentation. Applies to
  implementation and maintainability reviews; routine lookups and mechanical edits do not need it.
---

# Pragmatic Design

Make the system easier for its consumer and next maintainer to understand. Respect the requested
scope and established behavioral contracts.

## Keep meaning at the boundary

Choose boundaries that reduce what consumers must understand or coordinate. Expose the concepts
and details needed for their task; keep unrelated implementation choices with their owner.

An abstraction can organize related data, own behavior, protect an invariant, or enable useful
composition. Keep it when that benefit outweighs the extra concepts, navigation, and maintenance
it introduces.

Validate untrusted inputs at entry points. Rely on established invariants downstream; preserve checks
for legitimate absence, changing state, and failure.

## Reduce reader load

Count indirections to follow and state to remember. Keep an operation visible in execution order, with
clear ownership of startup, waiting, and cleanup.

Use descriptive values and visual paragraphs. Short phase comments can expose ownership or non-obvious
transitions. Extract helpers that hide meaningful complexity; use local structure before adding navigation
solely to shorten a function. Shrink mutable scope and derive state where practical.

In documentation, lead with the reader's task and the relevant public contract. Keep caller-specific setup
with the caller. Prefer a focused example over a narrated implementation tour.

## Check the result

Identify the concrete confusion removed and verify any affected contract. Judge the result by the
reasoning it saves, rather than line count or the number of deleted layers.
