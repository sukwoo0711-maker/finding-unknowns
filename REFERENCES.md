# References

Annotated sources. Summaries reflect the cited works; treat quantitative figures as
context-specific.

## The taxonomy

- **Luft & Ingham, the Johari Window (1955).** A 2×2 of self-awareness with axes
  *known/unknown to self* × *known/unknown to others*. Note: this is **not** the same
  model as the knowns/unknowns matrix, and the popular claim that it is the origin of
  "unknown unknowns" is unsupported — the two share only a memorable four-box shape.
  https://en.wikipedia.org/wiki/Johari_window
- **"There are unknown unknowns" (background).** The knowns/unknowns phrasing (axes: *do
  you know it* × *do you know whether you know it*) reached wide use via NASA risk reports
  in the 1990s and a 2002 U.S. DoD briefing.
  https://en.wikipedia.org/wiki/There_are_unknown_unknowns · Talk on the conflation:
  https://en.wikipedia.org/wiki/Talk:Unknown_unknown
- **Korzybski, "the map is not the territory."** The framing that a description is never
  the reality it describes — the gap is where unknowns live.
  https://en.wikipedia.org/wiki/Map%E2%80%93territory_relation

## Surfacing the invisible quadrant

- **Klein, "Performing a Project Premortem," HBR (2007).** The pre-mortem method:
  declare the project already failed, then list why. Counters overconfidence and
  groupthink and surfaces privately-held doubts. https://hbr.org/2007/09/performing-a-project-premortem
- **Mitchell, Russo & Pennington (1989), "Back to the future: temporal perspective in the
  explanation of events."** Prospective hindsight (imagining an event already occurred)
  improved correct identification of reasons by ~30% in the original study — the cognitive
  basis for the pre-mortem. https://onlinelibrary.wiley.com/doi/abs/10.1002/bdm.3960020103

## The cost argument (direction solid, exact numbers disputed)

- **Boehm's cost-of-change curve.** The defensible claim is *qualitative*: defect-fix cost
  rises steeply the later a defect is found, and ambiguous/incomplete requirements are a
  top defect source. https://agilelaws.com/boehms-curve.html
- **Caveat — the precise multipliers are folklore.** The often-quoted $1/$10/$100/$1000
  ladder, the "50–200×", and the "IBM Systems Sciences Institute 60–100×" figures were
  traced by Laurent Bossavit (*The Leprechauns of Software Engineering*) and found largely
  unsupported — the "IBM SSI" study may not exist in citable form. Use the trend, not the
  numbers. https://gist.github.com/Morendil/ebfa32d10528af04e2ccb8995e3cb4a7 ·
  https://www.theregister.com/2021/07/22/bugs_expense_bs/

## LLM agents: ambiguity, clarification, and self-critique limits

- **"Understanding and Managing Underspecification in LLM tasks" (CMU, 2025).**
  Underspecified tasks increase the risk of agents misreading intent.
  https://www.cs.cmu.edu/~sherryw/assets/pubs/2025-underspec.pdf
- **"Ask or Assume? Uncertainty-Aware Clarification-Seeking in Coding Agents" (2026).**
  Ambiguity and missing information are dominant agent failure modes; when to ask vs.
  assume. https://arxiv.org/html/2603.26233
- **"Uncertainty-Aware Clarification in LLM Agents with Information Gain" (2026).**
  Expected Information Gain to choose the clarifying questions that most reduce goal
  uncertainty. https://arxiv.org/pdf/2606.03135
- **"Asking What Matters: Reward-Driven Clarification for SE Tasks" (2026).**
  https://arxiv.org/pdf/2604.14624
- **Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024).**
  Intrinsic self-critique without external feedback often fails to improve and can
  degrade — the basis for "you cannot introspect your own unknown unknowns."
  https://arxiv.org/abs/2310.01798

## Origin of this discipline

- **"Fable Field Guide: Finding Your Unknowns" (@trq212, shared on GeekNews).** The
  practitioner post that framed coding-agent work as closing the map/territory gap across
  the four unknown types; this repo grounds and extends that framing, and corrects its
  historical/quantitative claims where the literature disagrees.
  https://news.hada.io/topic?id=31107
