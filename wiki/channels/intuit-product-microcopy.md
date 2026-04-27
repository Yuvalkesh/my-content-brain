---
type: channel
name: intuit-product-microcopy
surface: in-product
status: active
voice: [intuit-quickbooks, intuit-mailchimp, intuit-turbotax]
based_on: sources/synthesis/intuit-content-design-system.md
---

# Surface: Intuit Product Microcopy

In-product copy across QuickBooks, Mailchimp, and TurboTax. Headers, body, tooltips, CTAs, toasts, errors, inline messages, list items.

**Format constraints:**
- Voice attributes are *consistent*; tone shifts based on the surface's emotional weight.
- Emotional weight ladder (high → low):
  - Header → email subject → body → subhead → email preheader → help → error → bullet/list → inline → tooltip → CTA → toast.
- Headers and CTAs do most of the informational work. Modals are dismissed quickly — the CTA must carry value.
- Front-load critical info — first 4 words of a header should reveal the gist.
- Less is more. Cut every word, then add back only those carrying meaning.
- Use [[progressive-disclosure]] for long forms (links, accordions, conditional fields, step-throughs).

**Audience expectation:**
- Customers scan, they don't read.
- They are mid-task — value over decoration.
- They are smart — superlatives and hype break trust.

**Cadence:**
- Audit on each flow redesign.
- Routine review for tone drift quarterly.

**Tone-by-surface guidance:**
- More emotional: header, email subject line, body content.
- Mid: subhead, email preheader, help content.
- More functional: tooltip, CTA, toast, error, list, inline.

**Backlinks:**
[[intuit-quickbooks]] [[intuit-mailchimp]] [[intuit-turbotax]]
[[writing-small-cut-words]] [[progressive-disclosure]] [[prioritize-key-info]]
[[emotional-vs-functional-tone]] [[microcopy-discovery]] [[celebrations-vs-success]]
[[no-superlatives]] [[never-tell-customers-how-to-feel]] [[avoid-dont-worry-when-stakes-high]]

**Source:** [intuit-content-design-system.md §1, §2a, §2c, §4](../../sources/synthesis/intuit-content-design-system.md)
