---
name: system-design
description: Choose the best system-design solution by commissioning an independent architectural audit instead of defending your own proposal. Spawns parallel Plan agents that critique each candidate approach against the actual code and a "least code" constraint, plus a parallel cross-check, then synthesises a verdict. Use when picking an architecture, comparing implementation approaches, or stress-testing a design before building.
---

# System design

Once you have proposed an approach, you tend to defend it, and defending finds reasons it works rather than the approach that is best for this codebase. So act as the convener: have independent agents audit the candidates against the real code, then follow their evidence.

Use it when the candidates are materially different and the wrong call is expensive to undo (a new pattern, a new model, a cross-cutting change), or when you notice yourself defending a design that is being pushed back on. Skip it when there is one obvious way.

## 1. Frame the decision

Write four things briefly, because every agent audits exactly this frame:

- **The problem**: what the solution must do, in the requester's words, and what is out of scope.
- **Hard constraints**: the existing patterns it must fit, the data model, tenancy, compatibility, performance.
- **Two to four candidates** that are genuinely different. Include the boring one, which often wins, and your own preference if you have one. If you can think of only one, read more code first.
- **The code it lives among**: the files, models and conventions involved. If you do not know them yet, run an `Explore` pass first and give its map to every agent.

**Least code** applies to every candidate: the winner solves the problem with the least new code and new surface area while meeting the constraints and the project's quality bar. A design that adds a pattern the codebase does not have has to earn it against one that reuses an existing pattern. This is a bias against speculative structure, not code golf.

## 2. Audit in parallel

In one message, spawn read-only `Plan` agents with the same frame:

- **Two or three auditors**, each with a different lens:
  - least code and reuse;
  - fit with the existing architecture;
  - risk and longevity.

  Each reads the named files, scores every candidate, names the trade-offs and ends with a ranked recommendation. Tell each it has no stake in any candidate.
- **One cross-check** that tries to refute the candidate you lean towards (or the boring one if you have no lean). It looks for where it fails, the cheaper option it misses, the code it duplicates, and the constraint it breaks.

## 3. Decide from the evidence

- Weigh the reasons, not the votes. A dissent that cites a concrete code fact beats agreement built on impressions.
- If the cross-check lands a real hit on your preference, switch. If it misses, say why.
- When auditors disagree, open the file in question and settle it there.
- When candidates are close, the smaller surface wins. Graft a good idea from a losing candidate into the winner when it fits.

## 4. Report, then stop

- The recommended design and the case for it, citing files and patterns.
- One line per rejected candidate, naming the deciding factor.
- What the cross-check found and how the recommendation answers it.
- What new surface the design adds and what it reuses.
- Risks that carry into implementation.

Then wait for the user's decision. This skill chooses a design; it does not build it.
