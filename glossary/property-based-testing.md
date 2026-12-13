---
type: GlossaryEntry
date: 2026-12-13
tags: [ glossary, testing ]
aliases: ["PBT", "property based testing"]
---

# Property-based testing

A testing technique that verifies general behavioral properties by generating many inputs rather than encoding only concrete example values.
Seeded generation makes runs repeatable, while shrinking can reduce a failing input to a minimal counterexample.

Property-based tests are useful for invariants, round trips, state transitions, and numeric or structural edge cases that are easy to miss in example-based tests.
The technique is generally easier to apply to a small deterministic code slice than [[deterministic-simulation-testing|deterministic simulation testing]], which may require isolating broader external dependencies.

## References

- [[property-based-testing-a-practical-introduction]]
