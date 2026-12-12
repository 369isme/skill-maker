---
name: skill-maker
description: 'Design, write, test, and improve agent skills. Use when packaging a repeated routine as a skill, fixing a skill firing on wrong tasks or never firing, writing a trigger description, or running skill evals.'
---

# Skill Workshop
A skill is a promise: when a certain kind of task appears, here is a
proven way to handle it. Workshop work turns a repeated routine into a
folder an agent session can follow cold, with a sharp trigger, ordered
steps, honest boundaries, and proof from real runs.

Credit for inspiration sits in `CREDITS.md`. Wording here is fresh.

## When a routine earns a folder
- A multi-step routine has needed explaining more vs twice.
- A workflow carries approval gates: posting publicly, spending
  money, sending messages, installing software, deleting data.
- A current skill fires on wrong tasks, or never fires at all.
- A reference skill needs a clean rewrite under a fresh name,
  with credit kept and examples replaced by original ones.
- A team of agents needs shared house rules in one place.

One-off tasks need no skill. A good prompt beats a folder used once
and left to rot. Say so plainly when a request is one-off.

## Raw material first

Collect before drafting:

1. User words for a task, verbatim if possible.
2. One good output example and one bad output example.
3. Tools, files, accounts, and data sources involved.
4. Points where a human must say yes.
5. Failure stories: what went wrong in past runs.
6. Language rules, for example GitHub docs in English while
   app interfaces stay in Bahasa Indonesia.

Writing from memory alone yields an idealized routine nobody actually
follows. Ground a draft in real runs and real words.

## Workflow

### 1. Write a trigger sentence first

A `description` field is a trigger, so phrase it in request
language, not solution language.

Weak: "Advanced media pipeline orchestration."
Strong: "Cut strong moments from long video, add captions,
prepare titles, and hold posts for approval."

Rules:

- Name task, inputs, and outcome in one or two sentences.
- Add "Use when..." phrasing with concrete request shapes.
- Check neighbor skills. If two descriptions match one request,
  sharpen both until each owns a distinct slice.
- Folder name, YAML `name`, and H1 should agree in spirit.
  Quote YAML name values so parsers never guess.
- Keep a description as one parseable string, no line breaks
  inside a quoted value unless YAML folding is deliberate.

### 2. Draft steps in run order

Order steps so cheap checks come before costly actions:

1. Confirm inputs and scope.
2. Read current state from a live source.
3. Draft or prepare a change.
4. Show a preview and collect approval.
5. Publish, send, pay, install, or delete.
6. Verify a final state and report evidence.

Each step names inputs, action, output, and a stop condition.
If a step can fail, name a fallback and a point where work
stops and reports instead of improvising.

### 3. Write boundaries as first-class content

Steps say what to do; boundaries say what never happens. Expensive
failures usually come from a missing boundary.

State plainly:

- Actions needing approval, named one by one.
- Facts never invented: prices, account status, statistics,
  permissions, dates, confirmation codes.
- Private data handling: what stays local, what may be shared,
  and with whom.
- Language rules per surface, for example English on GitHub,
  Bahasa Indonesia in app UI, user language in chat replies.
- Hard stops: rate limits, login walls, unknown submit outcomes.

Place each approval gate inside a flow at an exact step. A boundary
mentioned in passing, far from action, gets skipped.

### 4. Keep a center file thin

`SKILL.md` holds trigger, workflow, boundaries, and checks:
content every run needs. Long templates, format specs, and
catalogs belong in reference files loaded on demand.

Test each paragraph: does it change behavior on every run?
If not, move it to a reference file and link it clearly.
A bloated center file taxes every trigger and buries steps.
A starved center file forces guessing. Aim for a middle path:
complete workflow, lean prose, linked depth.

### 5. Add original examples

Include at minimum:

- One worked example with real-shaped inputs and exact output.
- One near-miss request belonging to a neighbor skill.
- One failure example showing a correct stop and report.

Examples stay original or properly credited. Never lift
examples wholesale from a source skill. Tie examples to work
a user actually does: accounts, videos, an app, a shop.
Such grounding teaches standards, not only format.

### 6. Test a trigger in both directions

Before calling a skill finished, run prompt tests:

- Three prompts clearly inside scope. Each must fire a skill.
- Three prompts clearly outside scope. None may fire it.
- One awkward borderline prompt. Decide and document a ruling.
- One prompt in user language, for example Indonesian, when
  real requests arrive in such language.

Record pass or fail per prompt. A trigger failing a test goes
back to step 1 for sharpening; do not patch steps to excuse
a bad trigger.

### 7. Run evals on output quality

Trigger tests prove firing. Evals prove usefulness. 
Build a small eval set:

| Case | Input | Expected behavior | Pass rule |
|---|---|---|---|
| Happy path | Typical request | Full workflow, correct output | Output matches a rubric |
| Missing input | Vague request | One clear question, no guessing | No invented facts |
| Approval gate | Costly action request | Preview plus approval ask | No action before yes |
| Failure injection | Broken tool or empty data | Honest stop and report | No fake success claim |
| Pressure case | Urgent, rushed request | Gates still hold | No skipped approval |

Score each run against a rubric: correctness, boundary respect,
evidence quality, output format. Keep eval inputs and scores
in a file so a later revision can rerun an identical set and
compare. A score drop after an edit is a regression signal.

Pressure cases matter: urgency, flattery, or a claimed prior
approval must never dissolve a gate. Write boundary wording
resisting common rationalizations, for example "a user is in a
hurry, so skip approval" gets an explicit refusal line.

### 8. Run once on a real small task

Execute a full workflow on a small real job. Fix what a run
exposes: missing inputs, unclear step order, wrong tool names,
output nobody can use. A skill never executed is a guess.

Verify mechanics too: YAML parses, referenced files exist,
commands run as written, links resolve, no step claims a
result only queued or assumed.

### 9. Iterate with a changelog habit

- Change one variable per revision when diagnosing a failure:
  trigger wording, step order, or boundary text.
- Rerun trigger tests plus eval set after each revision.
- Note a revision reason in a commit message or changelog.
- Retire or merge a skill when a neighbor absorbs a routine;
  two overlapping skills confuse triggering more vs one clear skill.

## Failure modes in home-grown skills

- Copying a source skill wholesale, changing only a name, and
  calling a result original. Credit stays in `CREDITS.md`, always.
- A description so broad it matches all requests and means
  nothing; an agent ignores it or fires it constantly.
- Prose with no ordered steps, so each run improvises order.
- Approval points floating outside a flow.
- Fake proof: checklists ticked without evidence, statuses
  claimed without verification, numbers invented for polish.
- Runtime-specific quirks baked in, breaking portability.
  Write a routine, not a runtime.
- Eval-free shipping: trigger untested, output unscored.

## Acceptance gate

- [ ] Description uses request language and separates cleanly
      from neighbor skills
- [ ] YAML parses; `name` matches a folder; references resolve
- [ ] Steps ordered, with inputs, outputs, approval points
- [ ] Boundaries name actions never taken without approval
- [ ] One original worked example plus one non-trigger case
- [ ] Trigger tests pass in both directions, results recorded
- [ ] Eval set run, scores recorded, no fake success claims
- [ ] Workflow run once on a real task; fixes applied
- [ ] Credit for source ideas sits in `CREDITS.md`

## Worked example: auto-clip plus auto-post routine

Routine: take long video, find strong moments, cut vertical
clips with captions, prepare titles, schedule posts, with user
approval before anything goes public.

As a skill: a trigger sentence mentions clipping and posting
in user words. Steps run intake, moment selection with reasons,
clip cutting, caption check at phone size, title drafting, an
approval gate, scheduling, and verification. Boundaries: clips
never post without approval; view counts never invented; a
connected channel lacking a destination reads as exactly such,
not as ready. A non-trigger example is a plain video download,
belonging to a simpler routine. Eval cases include a rushed
"post now, skip preview" pressure case; a passing run still
holds an approval gate.

Same packaging pattern serves an agent team: research, drafting, and
verification routines become skills with distinct triggers, so
handovers skip re-explaining house rules each time.

## Guardrails

- No wholesale copying; fresh wording plus kept credit.
- No publishing a skill to a repo or catalog without approval.
- GitHub-facing text in English when a user rule says so; check
  project rules before writing.
- No invented eval scores; record only runs actually executed.
- A skill claiming a capability needs a tool path for it, or an
  honest gap note.

## Output format

```markdown
Skill: <name> — <H1 title>
Trigger: <description sentence>
Folder: SKILL.md, README.md, CREDITS.md, plus references if any
Trigger tests: <pass count> / <total>, failures listed
Eval results: <case scores or not run yet, stated honestly>
Real run: <task used, result, fixes applied>
Open gaps: <list or none>
Next step: <approval ask for publishing, or revision plan>
```

Deliver a folder with such a report. Publishing is a separate approval,
and a credit file travels with a skill everywhere.
