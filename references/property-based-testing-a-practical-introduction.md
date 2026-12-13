---
type: Reference
date: 2026-12-13
tags: [ website, reference, testing, typescript ]
url: https://lewiscampbell.tech/blog/250805.html
---

# Property-Based Testing: A Practical Introduction

Lewis Campbell argues that [[property-based-testing|property-based testing]] is a practical stepping stone toward [[deterministic-simulation-testing|deterministic simulation testing]] and a major improvement over example-based unit tests.
A shopping-cart example shows [[property-based-testing|PBT]] generated cases exposing negative prices and positive-infinity quantities, then evolving validation from conditional checks to a Superstruct schema.
The post concludes that [[property-based-testing|PBT]] can cover difficult edge cases, express requirements as invariants, improve confidence, and turn production bugs into reusable properties.

Useful highlights:

- DST can require extensive refactoring of external dependencies, while PBT is easier to apply to small deterministic slices of legacy code.
- PBT uses seeded random inputs and assertions to verify properties instead of single concrete examples.
- A typed shopping-cart example is broken by negative prices and infinity quantities despite static type checking and example tests.
- Validation evolves from explicit checks to a schema requiring non-negative prices and positive integer quantities.
- PBT is less maintainable-costly than a large list of guessed edge cases and can turn future production bugs into generalized properties.

The example first defines `arbItem` with Fast-Check and asserts that a generated cart total never falls below zero.
Generated edge cases find a negative price and later `Number.POSITIVE_INFINITY`; this demonstrates that static typing and manually selected examples leave value constraints and numeric boundaries unchecked.

The post's final Superstruct schema expresses those constraints directly:

```ts
const ItemSchema = ss.object({
  id: ss.string(),
  name: ss.string(),
  price: ss.refine(ss.number(), "non-negative", n => n >= 0),
  quantity: ss.refine(ss.integer(), "positive", n => n > 0),
})
```

## References

<https://lewiscampbell.tech/blog/250805.html>
