# 02 · Techniques by Phase

Unknowns get more expensive the later they surface — the qualitative shape of Boehm's
cost-of-change curve (the widely-quoted precise multipliers are disputed folklore; see
[REFERENCES](../REFERENCES.md)). So the techniques are ordered by phase, and the budget
you spend on each should be largest at the front — but bounded (see *When to stop
hunting*).

## Before implementation — the cheapest place to find unknowns

**1. Blindspot pass.** In any unfamiliar domain, before planning, enumerate what an
expert would know that you might not: concurrency, security, memory/hardware limits,
locale/encoding, error and failure paths, backward compatibility, performance envelope.
The output is a list of *newly named* known unknowns — the invisible quadrant made
visible.

**2. Pre-mortem.** State "this change has already shipped and failed," then list why.
Prospective hindsight raises correct risk identification (~30% in the original study) and
surfaces risks people privately suspect. Do it *silently and independently first* if more
than one reviewer (or model) is involved, then merge — this avoids anchoring on the first
voice. **Then triage:** a pre-mortem also manufactures *false* risks (an LLM will happily
invent failure modes), so score each surfaced risk by plausibility × impact and discard
the low-plausibility long tail. The output is signal *plus* noise, not pure signal.

**3. Clarifying questions — but only the ones that pay.** Underspecification is a
dominant failure mode for coding agents, and asking beats assuming when the answer lives
in the user's head. But questions cost too, and *over-clarification* is its own failure —
an agent that asks forty questions is as useless as one that assumes. Make "expected
information gain" actionable with a simple test: **ask a question only if a plausible
answer would change what you build; if every answer leads to the same code, don't ask.**
Batch the survivors into one round. Never interrogate the user about what the territory
(code, tests, history) can answer for free.

**4. Reference code as the gold standard.** When the spec is silent, existing code is the
clearest available statement of the tacit rules. Read the neighbors before writing;
match convention unless you have a reason not to.

**5. A plan that concentrates on high-risk change.** Write a short implementation plan
that spends its detail where the change risk is highest, not uniformly. The plan is also
a cheap artifact to grill before any code exists.

## During implementation — capture the unknowns reality reveals

**6. Implementation notes.** As you work, record every place you *deviated* from the plan
and why. Deviations are unknowns that only became visible on contact with the territory;
writing them down keeps them from silently becoming unknown knowns for the next reader.

**7. Expect edge cases to force adjustment.** Treat the first surprising edge case not as
a nuisance but as evidence the map was incomplete — update the plan, don't just patch
around it.

## After implementation — verify the map now matches the territory

**8. Pitch / explainer artifact.** Produce a short "here's what changed and why" for
approval. Writing it forces you to notice gaps you glossed over.

**9. Quiz to verify understanding.** Before merging, have the implementer answer pointed
questions about the change ("what happens if input is empty?", "which spec clause forced
this?"). A confident wrong answer is an unknown you just caught at the last cheap moment
instead of the first expensive one.

## In production — the unknowns you cannot find earlier

Some unknown unknowns are *irreducibly post-hoc*: real load, real user inputs, emergent
integration effects. No amount of pre-mortem surfaces them, and a discipline that claims
front-loading closes the whole quadrant is overselling. Plan for them: cheap
observability, staged/canary rollout, and a feedback loop that captures what shipped and
surprised you — then feeds it back as a now-*known* unknown for next time.

## When to stop hunting

Unbounded unknown-hunting is analysis paralysis — the mirror image of underspecification,
and the more likely failure for a capable agent that will gladly generate forty
speculative risks. Stop when:

- the highest-value remaining unknown is cheaper to resolve by *doing* than by *asking*;
- the remaining unknowns are low-stakes, or only discoverable in production;
- you have spent your pre-work budget (cap it — don't spend more finding an unknown than
  it would cost if it bit you).

Closing every unknown is not the goal; closing the *expensive* ones cheaply is.

## Is the discipline working?

The discipline is falsifiable — so check it. Track the **hit rate**: of the unknowns you
surfaced before coding, how many actually mattered? And of post-merge defects, how many
were a type the pre-work should have caught? If pre-code hunting rarely changes the
outcome you are over-hunting; if the same pre-discoverable defects keep slipping through
you are under-hunting. A qualitative retro beats an unfalsifiable "this is high-leverage."

## The through-line

| Phase | Cheapest unknown-finding move | What it catches |
|-------|-------------------------------|-----------------|
| Before | blindspot pass, pre-mortem, clarify, reference code | unknown unknowns, unknown knowns |
| During | implementation notes, edge-case updates | unknowns the territory reveals |
| After | explainer, quiz-to-verify | unknowns that survived to the end |
| In production | observability, canary, feedback loop | unknowns undiscoverable earlier |

Spend the most at the front, bounded by the stopping rule: the earlier you find an
unknown the cheaper it is — but time spent hunting is not free either.
