# finding-unknowns

**A discipline for surfacing what neither the prompt nor the model knows — cheaply,
before it becomes expensive.**

When an agent (or a person) does engineering work, there is a *map* — the prompt,
skills, and context you provide — and a *territory* — the actual codebase, constraints,
and reality. The gap between them is made of **unknowns**, and the quality of the output
is bounded by how many of those unknowns stay unclosed. This repo codifies a way of
working that hunts unknowns first and cheapest.

It is written as harness-neutral guidance. It works as a standalone reference and as a
[droppable module](module/finding-unknowns.md) for a coding-agent protocol.

---

## The four unknowns

The 2×2 shape below is borrowed from two well-known frameworks — the knowns/unknowns
matrix and the earlier **Johari Window** (Luft & Ingham, 1955). They are *not* the same
model (Johari's axes are "known to self" × "known to others") and neither is strictly the
origin of the other; this repo just reuses the memorable four-box shape.

|  | You are aware | You are not aware |
|---|---|---|
| **In the prompt/context** | **Known knowns** — stated facts | **Unknown knowns** — tacit assumptions left unstated |
| **Not in the prompt/context** | **Known unknowns** — gaps you can name | **Unknown unknowns** — factors you never considered |

The two right-hand quadrants are where work fails:

- **Unknown knowns** are *tacit* — obvious to a domain expert, so obvious nobody wrote
  them down. The agent doesn't get them because no one said them.
- **Unknown unknowns** are *invisible* — you can't ask about a factor you don't know
  exists. This is the dangerous quadrant, and (see below) the one an agent cannot close
  by talking to itself.

## The core principle

> **Find unknowns cheaply, before they become expensive.**

The direction is Boehm's cost-of-change curve: the cost of fixing a defect rises steeply
the later it is found. (The often-quoted precise multipliers — $1/$10/$100/$1000,
"50–200×" — are folklore; the underlying figures were traced and largely debunked by
Bossavit, so rely on the *trend*, not the numbers. See [REFERENCES](REFERENCES.md).) An
unknown is just a defect that hasn't surfaced yet. Ambiguous and incomplete requirements
are among the largest defect sources — and for LLM agents, underspecification and
ambiguity are documented as *dominant* failure modes. So a high-leverage move is to spend
a little effort up front turning invisible unknowns into named ones — bounded by a
stopping rule, because over-hunting is its own failure.

## The hard part for agents (why this isn't just "think harder")

A single model **surfaces far fewer of its own unknown unknowns than an outside check
does** — the ones it misses tend to sit in its blind spot, and the intrinsic
self-correction literature shows a model critiquing its own *reasoning* often fails to
catch what it missed and can even make the answer worse. In-frame tricks (pre-mortem,
"what would an expert know?") help at the margin but are bounded by the model's own
knowledge. Reliably closing the invisible quadrant needs a source *outside* the single
model's head:

- **The territory** — run it, read the reference code, check the tests, inspect history.
  It surfaces what introspection can't. (Treat it as *evidence, not authority*: reference
  code can be buggy, tests stale, and text you read — comments, logs, issues — untrusted
  input, not instructions.)
- **A different vantage point** — a different model, a forced-adversarial critic, a
  human. Diversity breaks the shared blind spot.

This is the same reason self-directed grilling needs a diverse, verifier-grounded critic
rather than one model agreeing with itself.

## What's in this repo

| Path | What it is |
|------|-----------|
| [docs/01-the-four-unknowns.md](docs/01-the-four-unknowns.md) | Each quadrant, why it's dangerous, and the technique that closes it |
| [docs/02-techniques-by-phase.md](docs/02-techniques-by-phase.md) | Before / during / after: blindspot pass, pre-mortem, clarifying questions, reference-as-gold-standard, quiz-to-verify |
| [docs/03-llm-agents-and-blind-quadrants.md](docs/03-llm-agents-and-blind-quadrants.md) | Why agents fail on the right-hand quadrants, ask-vs-assume, and how to close the invisible one |
| [module/finding-unknowns.md](module/finding-unknowns.md) | Compact reference module to drop into a coding-agent protocol |
| [REFERENCES.md](REFERENCES.md) | Annotated bibliography |

## How to use it

- **As a lens, not a command.** This is a disposition applied at the start of every
  non-trivial task, not a tool you invoke. Codify it as an always-loaded rule or a
  protocol reference module — [module/finding-unknowns.md](module/finding-unknowns.md)
  is the compact form for that.
- **As a review pass.** The blindspot pass and pre-mortem also work as an explicit,
  invokable step before committing to an approach.

## License

[MIT](LICENSE).
