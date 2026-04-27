# Source — Intuit Content Design System (synthesis)

**Captured:** 2026-04-27
**Origin:** https://contentdesign.intuit.com (extracted/paraphrased July 15, 2025 dump)
**Status:** Immutable reference. Cite this file from `wiki/` entities derived from it.

This file is a paraphrased structural map of Intuit's public content design guidelines. Verbatim long-form copy is intentionally avoided — only short illustrative do/don't pairs are kept where they are essential to anchor a rule. Use it as ground truth for cross-linking from `wiki/` entities.

---

## 1. Brand voices (3)

Intuit operates one content strategy across multiple brand characters.

### 1a. QuickBooks — "the proactive champion"
Three voice attributes:
- **Warm** — engaged, caring, empathetic-but-not-sappy, patient, approachable.
- **Confident** — self-assured (not full of themselves), energetic (not over the top), smart (not smarty-pants).
- **Genuine** — sincere, candid, straightforward (not blunt), no sugar-coating.

Tone is consistent (always those 3 attributes), but **emotional weight slides** based on context:
- Emotional surfaces: header, email subject line, body content.
- Mid: subhead, email preheader, help content.
- Functional: tooltip, CTA, toast, error, list, inline message.

Strategy principles:
- It's about them, not us.
- Speak their language (everyday words).
- Focus on the payoff (why, not just what).
- Keep it simple.
- Delight when it's right.

Example shifts: `Hi`/`Hey there` (not `Greetings`/`Dear`), `Thanks` (not `Salutations`), `Heads up` (not `Warning`), `You need to` (not `You're required to`).

### 1b. Mailchimp — "the expert absurdist"
- **Expert:** ingenuity, business acumen, precision execution.
- **Absurdist:** subverts the expected; radical, strange, compelling.
- **Together:** the vision and audacity to risk the new — paired with the capability to ship it.

Voice principles:
- Clear communicator (concise & direct, but not flat when emotion is needed).
- Empathetic persuader (been-a-small-business-too empathy).
- Confident expert (makes the difficult easy, not just look easy).
- Real person (clear human conversations beat sly humor in product).

### 1c. TurboTax — "your neighborhood tax visionary"
Down-to-earth, honestly insightful, contagiously confident — relentlessly in the customer's corner.

| Pillar | Spontaneous contexts | Structured contexts |
|---|---|---|
| Down to earth | Add humor; be current; ground in culture | Be friendly; simplify; call it what it is |
| Honestly insightful | Lead with empathy; have their back; say it straight | Translate jargon; quantify the benefit; offer proactive solutions |
| Contagiously confident | Have swagger; be at ease; tell audacious stories | Speak with authority; back up claims; give customers control |

Watch-outs: don't be try-hard with slang; don't be blunt or navel-gaze; don't be condescending or overuse exclamation marks.

---

## 2. Foundations

### 2a. Emotional design
- Put **customer benefits above business goals** (Customer Obsession value).
- **Watch your tone** — inspire / accommodate the customer's mood. Don't tell them how to feel ("You're going to love…").
- **Acknowledge difficulty:** "We know change can be hard. We're here for you" beats "Great news! Your payroll system is modernizing."
- **`Don't worry`** is OK in low-stakes contexts ("only you can see this"); avoid in serious ones (causes the worry it tries to suppress). If removing it leaves the meaning intact, remove it.
- **Beware superlatives** ("world-class", "best", "most-trusted"). Test: if the opposite ("low-quality") is something we'd never say, the positive form is hype too. Prefer "good" over "great". Back bold claims with cited data.
- **Microcopy matters** — a human-sounding 20-second snippet outperforms a `Learn more` link that sounds like a burden.
- **Personalize** — when signed in, show we know who they are.

### 2b. Content testing
- Any test, however small, teaches you something — if you prep first.
- Steps: know what you want to learn → go broad (compare 2+ different concepts, not micro-tweaks) → write a research plan (goal, target customer, hypothesis, script) → pick the right test type.
- Test types include: customer interviews, card sorting, A/B test, money test, highlighting test.
- **Money test** — a Figjam/Mural method to learn what resonates (benefits vs features).

### 2c. Writing small
Less is almost always more. Customers scan.

Five moves:
1. **Make it scannable.**
2. **Use less content** — fewer words, lighter cognitive load.
3. **Keep it simple** — complicated page = complicated product.
4. **Focus on what's useful.**
5. **Guide with structure** — hierarchy, bullets, visual space.

Cut every word, then add back only those carrying meaning.

Tactical:
- **Tighter headlines.** "Get expert help with Full Service" beats the long form by 11 words.
- **Front-load critical info.** Modals: the CTA may be doing the informational work — make it value-packed.
- **Progressive disclosure** — links, accordions, conditional fields, step-throughs. Inclusive design foundation: walls of text exclude neurodivergent users.
- **Break it up** with bullets.

### 2d. How we work
Small, diverse teams collaborating from the outset > one designer trying to solo it. The "Every One" comic shows what happens when content/visual/research are brought in late: friction, rework, missed customer signals. Bring everyone in at the brief, not at hand-off.

---

## 3. Marketing

### 3a. SEO — "we don't write for search engines, we write for people who use search engines"
- **Header hierarchy:** one H1 per page. Don't use headers for CTAs or body-sized copy. Match relevance to depth. Headers below H3 may not be crawled.
- **Title tags** (browser tab + SERP):
  - Format: `primary keyword – secondary keyword | brand` or `product – category | brand`.
  - Unique per page; ≤60 chars (truncates beyond ~70).
  - Don't ALL-CAPS. Don't lead with company name. Don't keyword-stuff.
- **URLs:** short, lowercase, hyphen-separated, contain a target keyword, no underscores, no dates, no codes. Readable for humans = readable for crawlers.
- **Meta descriptions:** 60–160 chars; unique; written for click-through (search engines may still pull a page snippet instead).

### 3b. Blog posts
- Short concise sentences/paragraphs. 6th-grade flow.
- First-person stories should sound like the person, not the brand.
- Hook with point of view + personal story (not facts/hypotheses).
- Em dashes (—) for thought separation, not en dashes or hyphens.
- Sweet spot: **800–1,500 words** (4–6 min read).
- Write about: ideas not easily Googleable; tech/design explorations with a hook.
- Don't: push products, recap events, write generic explainers.

### 3c. App stores
Communicate value + function while hitting App Search Optimization keywords. Stay on One Intuit brand.
- **iOS title:** truncates at 23 chars; Google Play at 30. If you must exceed, lead with the key info/keyword.
- **iOS subtitle:** sentence case, no jargon, active and benefits-first, includes a keyword.
- **App description intro:** first 170 chars are everything (visible before the "more" tap).
- **Features:** 5–7 in bold; framed as benefits with active verbs; ≤5 short bullets each; sparing emoji (never replace words).
- Tip: explain *why a feature matters*, not just what it is.

---

## 4. Talking to customers — Celebrations
- Celebrate when **the customer accomplished something**, not when we did.
- Worthy moments: reached a goal (savings, debt-payoff), major milestone (anniversary, finished taxes, secured loan), promised payoff delivered (first payroll run, refund deposited).
- Use sparingly — over-celebration becomes condescending ("Hurray! You made a credit card payment!").
- Distinguish:
  - **Celebration** — "You paid off your loan!" / "You crushed it! Paid down $6,420 in credit card debt." / "You might have a refund!"
  - **Success message** (neutral acknowledgment) — "Turned on mileage tracking" / "Sent an invoice" / "Created a budget."
- Check for blind spots: a tax break tied to a terminally-ill loved one is not a moment to high-five.
- Avoid celebrating sign-in, sending a 57th invoice, completing step 2, submitting an application — these are routine.

---

## 5. Accessibility & inclusion — Readability
- Target reading level: **5th–8th grade** (10–14 years old).
- Average US adult reads at 7th–8th grade; 16.4% of adults in England have very poor literacy.
- Shorter sentences + shorter words = better scan, better translation, better mobile.
- People skip 8–9 letter words more than 3–5 letter words. Use `use`, not `utilize`.
- Familiar words > jargon, except where audience needs the technical term (e.g., accountants).
- Use Flesch-Kincaid + Gunning Fog as guides, not gospel. Context first.
- **Simpler tenses** (past/present/future) parse faster, translate easier: `to save` > `to be saving`.

---

## 6. Style & usage — Punctuation highlights
- **Ampersands:** not in body or most headers. OK in nav/tweets/charts to save space, in proper nouns, partnerships.
- **Apostrophes:** form contractions, possessives, rare plurals. Joint possession = single apostrophe (Jack and Jill's pitch).
- **Contractions:** write like we talk (`Let's`, `They're`). Avoid regional contractions (`y'all`, `ain't`).
- **Possessives that read awkwardly** — rewrite: `your business's growth` → `the growth of your business`.
- **Asterisks:** slow web readers. Avoid where possible. Place at end of sentence, never middle. 1 asterisk for promo, 2 for product info; consult legal.
- **Brackets:** never use `>` for UI paths — write the path with `select`. Use `[ ]` for editorial inserts inside quotes.
- **Colons:** introduce a list when intro is a complete sentence; OK to introduce examples.

---

## 7. Word list — selected entries
- **401(k)** — exact format, not 401K/401k.
- **a.m./p.m.** — use AM/PM, no periods.
- **above/below** — avoid; directional cues aren't accessible. Reference exact step or element name instead.
- **accept** — confusing in QuickBooks holding-bin model; prefer `add`.
- **access** — both verb and noun. Don't combine with `re-` or `de-`. Make the action explicit.
- **account** — lowercase (exception: `Intuit Account`).
- **accountant** — lowercase, even when targeting them.
- **accounts payable / receivable (AP/AR)** — spell out on first use; lead with explanation, then term.
- **ACH** — US-only; prefer `bank transfer (ACH)` for conversational copy. Don't use ACH outside US.
- **active/inactive** — for services/subscriptions; `make active/inactive` for objects.
- **sign in / sign-in** — verb is two words, noun/adj is hyphenated. `Sign in to`, not `Sign into`. Never `log in`/`sign on`.
- **sign up / sign-up** — same rule. Use `sign up` for activation CTAs; `create an account` as alt action on sign-in pages.
- **simple/simply** — avoid. Simplicity is subjective. If it really is simple, it's self-evident.
- **since vs because** — `since` = time. Use `because` for cause-and-effect. Never `due to the fact that`.
- **single sign-in** — Intuit Account is the unified sign-in. Use `user ID` and `password`, not `login`/`sign-in credentials`.
- **Social Security number / SSN** — spell out and capitalize; SSN only when space-constrained; never `Social`.
- **sold down the river** — don't use; rooted in slavery, also unclear. Say `betrayed`.
- **sorry** — apologize only when we failed something promised. Not as filler.

---

## 8. What this source does NOT cover (gaps in extraction)
- Conversation & AI guidelines (page existed, content insufficient in extraction).
- Product & UI page (insufficient).
- Anti-racist language full reference (only `sold down the river` extracted as example).
- Word list beyond the entries above (truncated).
- Foundations main page intro (insufficient).

If any of those are needed later, re-extract from contentdesign.intuit.com directly.
