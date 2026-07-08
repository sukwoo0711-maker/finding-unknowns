# 01 · The Four Unknowns

The map is not the territory (Korzybski). The prompt, the skill, and the context you
give an agent are a *map*; the codebase, the constraints, and reality are the
*territory*. Every place the map is missing or wrong is an **unknown**, and each
unknown is a defect waiting to surface. This document names the four kinds and pairs
each with the technique that closes it.

The 2×2 *shape* is borrowed from two frameworks that are often conflated but are not the
same model: the **knowns/unknowns matrix** (axes: *do you know it* × *do you know whether
you know it*; popularized via NASA risk reports and a 2002 Rumsfeld briefing) and the
earlier **Johari Window** (Luft & Ingham, 1955; axes: *known to self* × *known to
others*). This repo reuses the memorable four-box shape; it does not claim the two are
identical or that one originates the other.

## Known knowns — stated facts

What is explicitly in the prompt/context. These are cheap and safe; they are not where
work fails. The only risk is assuming there are *more* of them than there are — treating
an inferred fact as a stated one.

**Discipline:** separate what was *said* from what you *inferred*. Mark inferences as
assumptions (they may be unknown knowns in disguise).

## Known unknowns — named gaps

Gaps you can point at: "I don't know which timeout applies," "the auth flow isn't
specified." Because they are named, they are the *easy* unknowns — you can ask, look, or
test.

**Discipline:** resolve by the cheapest sufficient means. Ask a clarifying question when
the answer lives in the user's head; read the code/tests/history when it lives in the
territory. Do not guess a known unknown into a silent assumption.

## Unknown knowns — tacit assumptions

Knowledge that exists but went unstated — usually because it is *so obvious to a domain
expert that nobody writes it down*. In requirements terms this is tacit knowledge; it is
one of the biggest sources of defects precisely because it is never communicated. The
agent doesn't violate it on purpose; it just never heard it.

Examples: "obviously this runs on the target board, not the host," "obviously we never
block the ISR," "obviously prices are in cents."

**Discipline — make the tacit explicit:**
- **Reference code as the gold standard.** Existing code encodes the tacit rules; when
  the spec is silent, the neighboring code is the clearest statement of "how we do it
  here." Prefer matching it over inventing.
- **Restate assumptions back to the owner — then cross-check.** "I'm assuming X, Y, Z —
  correct?" surfaces the unstated-obvious before it becomes a wrong build. Confirm it
  *and* check it against current code/tests: the owner's "obvious" can be stale (e.g.
  "prices are in cents" — until last quarter's migration to a currency table).
- **Diff against convention.** Compare your plan to established project patterns; a
  deviation is either an improvement or a tacit rule you're about to break.

## Unknown unknowns — invisible factors

Factors you never considered, so you cannot even ask about them. This is the dangerous
quadrant. You cannot close it by thinking harder about your current frame, because it is
*outside* the frame.

**Discipline — two in-frame reframing tricks, then two out-of-frame moves.** The first
two help but are bounded by what the single reasoner already knows; only the last two
reach genuinely outside the frame.

In-frame (raise the odds; do not rely on them alone):
- **Pre-mortem (prospective hindsight).** Assume the work has *already failed* and ask
  why. This grammatical shift is a documented cognitive lever — reported to improve
  identification of reasons for an outcome by ~30% in the original study
  (Mitchell/Russo/Pennington 1989; Klein, HBR 2007) — and it surfaces risks people
  privately suspect. It also *manufactures false risks*, so triage the output by
  plausibility × impact (see [02-techniques-by-phase.md](02-techniques-by-phase.md)).
- **Blindspot pass in unfamiliar domains.** Ask "what would an expert in this domain know
  that I don't?" and enumerate categories (concurrency, security, hardware limits,
  locale, failure modes) before implementing.

Out-of-frame (the moves that actually reach the quadrant):
- **Touch the territory early.** A probe, a prototype, or the real logs turn invisible
  reality into visible facts faster than reasoning does.
- **A different vantage point.** A different model, a forced-adversarial critic, or a
  human breaks the shared blind spot in a way introspection cannot (see
  [03-llm-agents-and-blind-quadrants.md](03-llm-agents-and-blind-quadrants.md)).

## The movement you want

Every technique here does one thing: **move an unknown up and to the left** — invisible
→ named → resolved — while it is still cheap to fix.

```
unknown unknown ──(pre-mortem, outside view, probe)──▶ known unknown
known unknown   ──(ask, read code, run test)─────────▶ known known
unknown known   ──(reference code, restate assumptions)▶ known known
```
