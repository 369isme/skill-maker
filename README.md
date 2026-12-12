# Skill Workshop

Package a repeated agent routine as a skill: a trigger in
request language, ordered steps with approval gates, boundaries
blocking costly mistakes, trigger tests in both directions, and
evals scoring output quality across revisions.

## How to use

1. Install a folder as a skill, or paste `SKILL.md` into a chat.
2. Bring raw material: user words for a task, a good output
   example, a bad one, tools involved, human approval points.
3. Draft trigger, steps, and boundaries in workshop order.
4. Run trigger tests and a small eval set; record scores.
5. Run a workflow once on a real small task before shipping.

Example prompt: "Turn my clip-and-post routine into a skill.
Approval before posting is mandatory. Include trigger tests
and eval cases, and show scores before calling it finished."

## Main functions

- Decide if a routine earns a skill folder or stays a prompt.
- Write a sharp trigger description separating neighbor skills.
- Order steps: cheap checks first, costly actions last.
- Place approval gates and never-invent boundaries in flow.
- Keep `SKILL.md` thin; push bulk into reference files.
- Add original worked, near-miss, and failure examples.
- Test triggering in both directions, borderline case included.
- Build eval sets with rubrics, pressure cases, regression checks.
- Iterate one variable at a time; rerun tests after each edit.
- Ship with an honest report: tested, unproven, open gaps.

## Honest limits

- Evals need real runs; a workshop cannot score unrun cases.
- Trigger behavior varies by agent runtime; retest per runtime.
- A skill cannot grant tools or permissions a runtime lacks.
- Publishing to a repo or catalog needs separate user approval.

## Source and license

See `CREDITS.md` for inspiration credit. Package license: MIT,
see `LICENSE` in a repo root when present.
