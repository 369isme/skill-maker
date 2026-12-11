---
name: 'skill-maker'
description: 'Package a repeated agent routine into a skill with a sharp trigger, ordered steps, honest boundaries, and trigger tests'
---

# Skill Maker — Turning a Routine You Repeat into a Skill That Fires on Time

A skill is a promise: when this kind of task appears, here is the
proven way to do it. This skill is for writing that promise down so
another agent session — or another AI entirely — can keep it without
being re-taught from zero.

The wording here is an original rewrite for Muse work. The source it
learned from is credited in `CREDITS.md`.

## A skill earns its folder when work repeats

- The same multi-step routine has been explained more than twice.
- A workflow has approval gates that must never be skipped, such as
  posting publicly, spending money, or installing software.
- An existing skill fires on the wrong tasks, or never fires at all.
- A reference skill is being cleanly rewritten under a new name, with
  credit kept and examples replaced by original ones.
- One-off tasks do not need skills. A good prompt beats a folder that
  will be used once and then rot.

Gather the raw material first: the user's own words for the task,
examples of good and bad output, the tools involved, and the points
where a human must say yes. Writing from memory alone produces a
skill that describes an idealised routine nobody actually follows.

## Start from the sentence that should trigger it

The description field is the trigger, so write it in the language of
the request, not the language of the solution. "Clip the best moments
from a long video and prepare them for posting" fires; "advanced
media pipeline orchestration" does not. Name the task, the inputs,
and the outcome in one or two sentences, and keep neighbouring skills
in mind: if two descriptions could match the same request, sharpen
both until they separate cleanly.

The folder name, the YAML `name`, and the H1 should agree. Quote the
YAML name so parsers never guess at it, and keep the description a
single parseable string.

## Boundaries are part of the instructions

Steps tell an agent what to do; boundaries tell it what never to do,
and the second list prevents the expensive failures. State plainly:
what needs approval before it happens, what must never be invented
(prices, account status, statistics, permissions), what stays private,
and which language rules apply where — for this user's work, GitHub
documentation in English while app interfaces stay in Bahasa
Indonesia. A boundary written once in the skill saves a correction in
every future session.

Order the steps so cheap checks come before expensive actions:
confirm inputs, draft, get approval, then publish, send, pay, or
install. If a step can fail, say what the fallback is and when to
stop and report instead of improvising.

## Keep the centre thin, push bulk to references

`SKILL.md` holds the trigger, the ordered workflow, the boundaries,
and the checks — the part every run needs. Long templates, format
specs, and catalogues belong in reference files that load only when
the task reaches for them. A bloated centre file taxes every trigger
and buries the steps that matter; a starved one forces the agent to
guess. When in doubt, ask whether a paragraph changes behaviour on
every run. If not, it is reference material.

## Examples teach faster than adjectives

Include at least one worked example with real-shaped inputs and the
exact output expected, plus one near-miss that should not trigger the
skill. Examples must be original or properly credited — never lifted
wholesale from the source skill. Tie the example to work the user
actually does; an example about their accounts, videos, or app teaches
the agent their standards, not just the format.

## Test the trigger both ways

Before calling a skill finished, run it against prompts: three that
should fire it, three that should not, and one awkward borderline
case. Check that the YAML frontmatter parses, every referenced file
exists, and no step claims a result that was only queued or assumed.
Then run the workflow once on a small real task and fix what the run
exposes; a skill that has never been executed is a hypothesis.

## Failure modes in home-grown skills

- Copying another skill wholesale and changing only the name, then
  calling it original. Credit is kept in `CREDITS.md`, always.
- A description so broad it matches everything and therefore means
  nothing; the agent either ignores it or fires it constantly.
- Prose with no ordered steps, so each run improvises a new order.
- Approval points mentioned in passing but never placed in the flow.
- Fake proof: checklists ticked without evidence, statuses claimed
  without verification, numbers invented to sound complete.
- A skill written for one agent's quirks that breaks in another;
  write the routine, not the runtime.

## Acceptance gate before it joins the set

- [ ] Description names the task in request language and separates
      cleanly from neighbouring skills
- [ ] YAML parses, `name` matches the folder, references resolve
- [ ] Steps are ordered, with inputs, outputs, and approval points
- [ ] Boundaries state what never happens without approval
- [ ] One original worked example and one non-trigger case included
- [ ] Trigger tested both ways and the workflow run once for real
- [ ] Credit for any source idea sits in `CREDITS.md`

## Worked example: packaging the auto-clip and auto-post routine

The routine: take a long video, find the strongest moments, cut
vertical clips with captions, prepare titles, and schedule posts —
with the user approving before anything goes public. As a skill, the
trigger sentence mentions clipping and posting in the user's words.
The steps run intake, moment selection with reasons, clip cutting,
caption check at phone size, title drafting, then an approval gate
before scheduling. Boundaries state that clips are never posted
without approval, view counts are never invented, and a channel that
is connected but has no destination set up is reported as exactly
that, not as ready. The non-trigger example is a request to merely
download a video, which belongs to a different, simpler routine. The
same packaging pattern serves an agent team: each agent's repeated
job — research, drafting, verification — becomes a skill with its
own trigger, so the orchestrator can hand work over without
re-explaining the house rules every time.

## Shipping a skill without overselling it

Deliver the folder with a short report: what triggers it, what was
tested, and what remains unproven. Publishing to a repository or a
skill catalogue is a separate approval, in English for GitHub, and
the credit file travels with the skill wherever it goes.
