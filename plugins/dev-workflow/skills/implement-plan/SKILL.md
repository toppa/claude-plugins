---
name: implement-plan
description: >-
  The workflow that runs while a plan document is implemented — one step at a
  time, each closed by checks, a review by the user where the plan asks for one,
  an update to the plan, and a commit.
when_to_use: >-
  Use when you implement a plan document, when you pick up a plan that is part
  done, and when you finish a step and need to know what closes it. For writing
  the plan in the first place, use the `dev-workflow:write-plan` skill.
metadata:
  upstream_repo: none
  origin: >-
    A house convention. Written before this plugin, carried in a personal
    skills directory, and moved here on 2026-08-15 so it travels with the
    rest of the planning and commit workflow.
  synced: 2026-08-15
---

# Implementing a plan

Work the plan one step at a time. An agent does the work of each step, and the main session
closes the step. Finish the current step's completion workflow before you start the next step.

## Before the first step

- Where the plan carries a **Move pending** block, run the move first. The write-plan
  skill defines the move in its "In plan mode" section.
- Set the plan's Status line to `in progress`.
- **Find out whether the commits include the plan**, once, before the first step. Commit the
  plan where git tracks it. Do not commit it where it is outside the repo or where git
  ignores it. Otherwise, commit it where git tracks a dated plan in the same directory. In
  every other case, ask the user whether the project commits its plans, because a private
  plan in a shared repo is hard to take back. Where the user says no, suggest an exclusion
  such as `.git/info/exclude`.

## Approval mode

The plan's `**Approval mode:**` line sets the approval mode. The value is `each step`,
`before push`, or `draft PR`. A missing line means `each step`, so an omission never removes
a stop.

`draft PR` runs the plan to a draft PR whose checks pass, with a stop only where the user
must act. Under `draft PR`, read [draft-pr-mode.md](references/draft-pr-mode.md) before
the first step, and follow it.

A stop is a point where the run waits for the user. Each stop is one of three kinds:

- **Review stop.** The user checks work that stays on the user's machine. Examples are the
  code review by the user, the approval of a commit message, the fold of fixes before the
  push, and a stop in the plan that only asks the user to look.
- **Publish stop.** The user approves a write that other people see. Examples are the ticks
  on the issue, the note on the epic, the push, and the PR. A plan adds no publish stop,
  because the skills own each one.
- **Blocking stop.** The run cannot go on without the user. Examples are a decision that the
  plan marks, a real question that the run cannot settle alone, a problem that remains after
  two rounds of fixes, a permission block, and the first-run questions. An ambiguity in the
  plan and a departure from the plan that the main session cannot settle are real questions.

A stop that is both a blocking stop and a publish stop is a blocking stop. An example is the
revise draft for an unready issue, because the work cannot start, and the revise is a write
that others see. A finding from a check for drift that is not clearly drift is a review stop,
because the run can finish without the answer and name the finding in the final report.

Each mode does this with each kind:

| Kind | `each step` | `before push` | `draft PR` |
|---|---|---|---|
| Review stop | stop | skip | skip |
| Publish stop | ask during the run | ask during the run | make the draft PR, then put the rest into the one final question |
| Blocking stop | stop | stop | stop |

**The plan marks each stop with a label,** as a line under the step, in one of two forms:

- `**Review stop:** <what the user looks at>`
- `**Blocking stop:** <what the user decides, and what the run must have before the question>`

A stop in a plan is any text in a step that tells the run to wait for the user. A stop with
no label is a blocking stop, so an omission never removes a stop.

Where the user changes the mode during the run, edit the line in the plan. The mode then
survives a cleared context.

## Run each step in an agent

Each step runs in an agent with a fresh context. The main session then holds each agent's
report, and not all the work of every step, so its own context stays small. The main
session closes each step, because the close holds the stops for the user. An agent cannot
ask the user a question, and the user sees only its report.

1. **Start the agent that the step names.** The `**Agent:**` or `**Agents:**` line under the
   step's heading names it. Use that name, and do not choose again. Where the user asks for
   a step to run in the main session, do that step's work there, and skip the brief.
2. **Write the brief.** Give the agent these items:
   - The plan's path and the step's number. The agent reads the whole plan. Without the
     Context, an agent can bring back an alternative that the plan rejected.
   - The rule that the plan file is read-only for the agent.
   - The rule that the agent does not commit.
   - The brief rules from the project's CLAUDE.md, where it has some.
   - In a step with several agents, the report of the agent before.
   - The report that the agent returns, in the form below.
3. **Run several agents in order.** Where the line names several agents, start them in the
   order it gives. Each agent's brief carries the report of the agent before it. The step
   closes once, after the last agent. The last agent proves the outcome of the whole step.

The agent's report carries four items:

1. The files that it changed.
2. Each departure from the plan, with the reason.
3. What it measured to prove the outcome.
4. Each open question.

## Step completion workflow

The main session runs this after the step's last agent returns, for every step that produces
code to commit.

1. **Run the checks.** Run the tests and the linters over the changed files. The project's
   CLAUDE.md names the commands.
2. **Ask for a review.** Where the step carries an `**Early review:**` line, run each review
   that it names, and act on each report before you ask the user:
   - `code` starts a subagent that runs the pr-review skill in local mode, with the base
     `HEAD`. The step's commit comes at step 5, so the step's change is still the uncommitted
     change. The subagent reads [the pr-review skill](../pr-review/SKILL.md) by path, because
     only the user can invoke that skill. Where the run works in a worktree, the brief names
     that directory, because a subagent's shell starts in the main checkout.
   - `docs` starts a subagent that runs the drift checks that the project's CLAUDE.md names,
     on the same diff, in the same directory. Where CLAUDE.md names no drift check, skip it.

   Where the line names both, start the two subagents at the same time. Where the step
   carries no line, start no review agent. The final review in "After the final step" covers
   that step, with the rest of the branch, before the push.

   Ask the user to review the code. Name where the code departed from the plan. Wait for them
   to confirm that the review is finished and the code is approved. Until they confirm, leave
   the plan unchanged and draft no commit message. The review by the user is a review stop,
   so under `before push`, skip it. Go on to step 3 after the checks pass and you act on each
   early review.

   The main session makes a fix that adds little to its context, such as a fix whose exact
   text a review wrote, or a change of a few lines of prose. A new agent of the kind that
   wrote the file makes a larger fix, with a brief, because the main session's context must
   stay small for the rest of the run. Do not send a fix back to the agent that wrote the
   file, because its context is large by the time the fix comes. A step that ran in the main
   session at the user's request is the exception, and the main session makes its fixes.

   Run the checks again after each fix. Do not send the fixes to a second review by default,
   because a second review reads the whole change again. The first review already named each
   problem and its fix. Read the diff of the fixes against the findings you acted on instead.
   Send the fixes to a new early review of the same kind only where a fix is large. A new or
   rewritten method is a large fix. Also send them where a fix changes behavior that the first
   review did not see. Where a problem remains after two rounds of fixes, make a blocking stop,
   and ask the user. **Two is a house heuristic with no external source.**

   **Write each early review into the review log** after you act on it. A commit message
   keeps only the fixes, so the log is the only record of a declined finding. The final review
   reads the log, and a finding declined or deferred here comes back only with new evidence.
   The file's name is the issue's key, or else the plan's file name without `.md`, followed by
   `-review-log.md`. Put it in the main worktree's `tmp/` where git ignores that directory,
   or else in `~/tmp/`. That is the place of the `draft PR` run report, so a restarted run
   finds the log the same way. Write one section for each early review: its kind, `code` or
   `docs`, the step, the base, and each finding as the review reported it. Give each finding
   its outcome:
   - Fixed in `<sha>`. The fix goes into this step's commit, so add that SHA after step 5.
   - Declined, with the reason.
   - Deferred, with the place where it went.
3. **Update the plan document.** Mark the step ✅. Where the implementation departed from
   the plan, edit the step to match what you built. Edit every later step the departure
   changes. The plan holds no historical record.
4. **Update the standing documents.** Where the step settled a term, a rule, or a
   decision, edit the document that owns it — the glossary, the rules file, an ADR. The
   write-plan skill's "Standing documents outrank the plan" section names them. The
   closing pass below is the backstop, and not the first opportunity.
5. **Commit.** Draft the message with the commit-messages skill, which also covers the
   approval the message needs before `git commit` runs. That approval is a review stop, so
   under `before push`, run `git commit` without it. On this one rule, this skill overrides
   the commit-messages skill. Include every standing document this step changed in the
   commit. Include the plan where "Before the first step" found that the commits include it.

## After the final step

Under `draft PR`, run these bullets in the order they appear.

- Read the project's CLAUDE.md and README.md, and every standing document CLAUDE.md names.
  Update whatever this work made stale.
- **Find what cites the plan, before you trim it.** A plan is where the reasoning gets written
  while the work runs, so other documents end up pointing at it for detail none of them copied.
  Send that detail to a document that owns it, then repoint each pointer. Search two ways: for
  the plan's path, and for the words the project uses to name a plan in prose. A pointer that
  reads "the known gap from the plan" carries no path, and a search for the filename will not
  find it.
- Keep the plan file. Trim it to its Context and a short record per step. The Context is
  the handoff to the plan that follows it, and it is what earns the file its keep.
- **Run the checks for drift that the project's CLAUDE.md names.** Fix each finding that is
  drift. Route the fix of each finding as step 2 of the "Step completion workflow" says. Ask
  the user about each finding that is not clearly drift. Where CLAUDE.md names no check, skip
  this bullet.

  A finding that is not clearly drift is a review stop. Under `before push`, fix each finding
  that is clearly drift. Name every other finding in the final report. Do not record an
  exemption, such as an entry in a check's list of exceptions, because an exemption hides the
  finding from every later run.
- **Commit the edits that the bullets above made,** before the close and the PR, because the
  PR holds only committed work. Where the commits include the plan, set its Status line to
  `done` first. Draft the message with the commit-messages skill. Under `before push`, commit
  without the approval of the message.
- **Close the issue, where the plan carries an `**Issue:**` line.** Load the implement-issue
  skill. Run its "Close the issue" section for the issue that the line names. The close stops
  for one approval of its ticks. That approval is a publish stop, so it holds under
  `before push` too. Under `draft PR`, run the close that the implement-issue skill's "The
  `draft PR` mode" section gives instead.
- **Where the plan carries no `**Issue:**` line, offer to finish with a draft PR** in your
  last message to the user. Where the user agrees, read
  [finish-with-a-draft-pr.md](references/finish-with-a-draft-pr.md) and follow it. Ask
  first, because a push and a PR are writes that others see, so the offer is a publish stop.
  Under `draft PR`, follow it with no offer.
- Set the plan's Status line to `done`, where the commit above did not set it. Under
  `before push`, a finding in the final report does not hold it back.
- **Under `before push`, end with a report to the user.** Under `draft PR`, these items go into
  the final report of `finish-with-a-draft-pr.md`, so that the user gets one report. The
  report names three things:
  1. Each review stop that the plan marks, and that the run skipped.
  2. What the user can still review. Each commit of the run is open to review, because no
     step stopped for a code review.
  3. Each finding from a check for drift that the run did not fix.
