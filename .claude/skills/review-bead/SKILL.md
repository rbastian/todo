---
name: review-bead
description: Review existing beads before they are assigned to the coder, to check that each one gives the coder enough direction to pass review the first time. Use it in an interactive session after a spec has been broken into beads and before `bd update <id> --assignee=<coder>`, or when the person asks to review, refine or check a bead for readiness. It runs a cold read by a fresh agent, applies a checklist, fixes the bead and records the result. Do not use it to break a spec into beads or to implement a bead.
---

# Review a bead before assignment

A bead is ready when the coder can implement it without guessing. The coder sees only the bead, the code and `.loop/project.md`. It does not see the conversation in which the bead was written. Most review bounces come from things a bead did not say: a rule for all inputs that was tested with a few examples, or a kind of bad input the bead never mentioned.

The coder's name, engine and model are `coder.name`, `coder.engine` and `coder.model` in `.loop/loop.toml`. Read one with `uv run --quiet .loop/config.py get coder.name`. Below, `<coder>` is that name.

Review one bead at a time. Several beads can have their cold reads run in parallel.

## Step 1: Check that the bead can be reviewed

1. Read the bead in full: `bd show <id> --json`. The plain `bd show` wraps lines and truncates tables.
2. If the bead is `in_progress` or closed, stop and tell the person. A bead the coder has started is not changed by this skill.
3. If the bead is assigned to the coder and its blockers are closed, unassign it before you change it: `bd update <id> --if-assignee=<coder> --assignee=""`. Assign it again in step 6.
4. If the bead has no design or no acceptance criteria, it is a placeholder. It needs a design session with the person first, not this review. Say so and stop.

## Step 2: Cold read

Start the `cold-reader` agent (`.claude/agents/cold-reader.md`) and give it only the bead ID. It has not seen the conversation, and its brief is in its own file. Do not tell it what you think is wrong, and do not summarize the bead for it.

When `coder.engine` is `claude`, the agent runs on the coder's model, `coder.model`. When the coder runs on another engine (`codex`, `agy` or `fw`), the agent file has no model, so the cold read runs on a different model than the coder. The result note in step 6 must then say so.

If the `cold-reader` agent is not available in the session, start a fresh general agent, on `coder.model` when `coder.engine` is `claude`, and give it the brief from that file with the bead ID.

## Step 3: Checklist

Check the bead yourself against this list. The cold read finds what is unclear; the checklist finds what is absent.

- **Description** says why the bead exists and what it delivers, in terms the person would recognize.
- **Design** names the module, the functions and models with their signatures, and every field with its type. Each numeric field has a type and a range. This holds also where the bead leaves a model's shape to the coder: say that its numeric fields have bounded types.
- **Decisions** made by the person are in the bead, marked with their name and date. The coder is not asked to choose between designs.
- **Acceptance criteria** are numbered. Each one can be proved by a test or a command.
- **Rules for all inputs** are written as "for any ..." and say "prove it with a property test". A rule such as "bad input is rejected" is this kind of rule.
- **Bad-input families** are listed for each input the bead accepts, with the result for each: the error code, the field path and the exit code.
- **Errors** have stable codes and field paths. The bead says whether every problem is reported together or only the first.
- **Command-line behavior** gives the exit code for success, for unusable input and for a usage error, and says what goes to stdout and to stderr.
- **Determinism**: the bead names every source of randomness and its seed, or says there is none.
- **Out of scope** is stated, so that the coder does not build more and the reviewer does not ask for more.
- **Project rules** are not broken: read the principles in `.loop/project.md` that the bead touches.
- **Dependencies** are set with `bd dep add`, and the bead reuses what its dependencies built instead of describing it again differently.
- **Examples and documents** that the bead must add or update are named.
- **Existing tests that change** are named. When the bead changes behavior that tests pin today (a version number, an output layout, a renamed field), search the tests for it and list the tests in the bead, and ask the coder for one note that says which tests changed and why. The project rules let a test change only when the bead says so.

## Step 4: Sort the findings

Put each finding from steps 2 and 3 into one of three groups:

1. **Answered already.** A decision the person made, or a fact in the spec or the code, settles it. Write the answer into the bead.
2. **A design question.** Only the person can decide. Ask them. Do not answer it yourself. Before you offer a range or an option, read what the spec and the principles in `.loop/project.md` say about it.
3. **Not worth fixing.** Minor, or the coder's own choice. Leave it, and say so in the result note.

## Step 5: Fix the bead

Update the description, design and acceptance criteria with `bd update`. Use `--design-file` and `--body-file` for long text. Keep the bead as short as it can be: add what the coder needs, and do not restate the spec or the project rules.

If the review shows that the bead is two beads, tell the person and split it with them.

## Step 6: Record and hand over

1. Add a note: `bd note <id> "Readiness review <date>: cold read <n> findings, <k> fixed in the bead, <q> decided by <person>, <m> left as minor. <one line on anything the person should know>"`. If the cold read ran on a different model than the coder, add "Cold read on <model>, not the coder's model."
2. Tell the person what changed and what they decided.
3. When the person agrees that the bead is ready, assign it: `bd update <id> --assignee=<coder>`.

## What this skill does not do

- It does not break a spec or an epic into beads.
- It does not implement, claim or branch.
- It does not change `.loop/` prompts or scripts. If a finding points at a missing project rule, tell the person.
