---
type: GlossaryEntry
date: 2026-12-13
tags: [ glossary, testing ]
aliases: ["DST", "deterministic simulation test"]
---

# Deterministic simulation testing

A testing approach that runs a system through controlled, repeatable simulations of behavior, time, faults, concurrency, and external dependencies.
Determinism allows a failure to be reproduced and debugged consistently across test runs.

Adopting deterministic simulation testing can require substantial refactoring to isolate external dependencies and make system components directly testable.
For smaller code slices in a legacy system, [[property-based-testing|property-based testing]] can provide many of the benefits of generated edge-case testing with less preparation.

## References

- [[property-based-testing-a-practical-introduction]]
