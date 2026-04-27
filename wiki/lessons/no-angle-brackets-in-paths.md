---
type: lesson
name: no-angle-brackets-in-paths
applies_to: [intuit-help-articles, intuit-product-microcopy]
severity: hard
source_event: sources/synthesis/intuit-content-design-system.md
last_violated: null
---

# No angle brackets for UI paths

**Rule:** Don't use `>` to separate UI navigation steps. Write the path with `select` instead. Nobody talks in arrows.

**Why:** Arrows aren't conversational, screen readers don't announce them helpfully, and they look like code. The full sentence is clearer.

**How to apply:**
- Avoid: "Select Taxes > Payroll Tax."
- Use: "Go to Taxes, then select Payroll Tax."
- For deeper paths: chain with commas + `then`.

**Related:** Use `[ ]` (square brackets) for editorial inserts inside quotes (clarifying pronouns, indicating capitalisation changes, censoring, parentheticals-within-parentheticals). Angle brackets `< >` are essentially never used in product copy.

**Backlinks:** [[intuit-help-articles]] [[conversational-voice]]
