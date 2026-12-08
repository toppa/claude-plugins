# 0027 — The plan marks each early review, and one final review runs before the push

## Context

ADR [0011](README.md) decided that the main session closes each step of a plan. Its close ran
the checks and sent the change to the reviewer that the project's CLAUDE.md named. So the
`dev-workflow:implement-plan` skill started a review at the close of every step, wherever the
project's CLAUDE.md routed a change to a reviewer.

A private Rails 8.1 application started two to four review agents at each commit of a plan: a
Ruby review, a frontend review, a drift review, and a glossary review. Its CLAUDE.md said "Send
each change to code to a new agent for review", so every step went to one reviewer or more.
Some of its plans also named the drift reviews as a step of their own. A draft PR then got one
more review after the push, from an agent with no conversation context. Each review agent paid
a large cost to orient itself before it read the change. Most of the findings of the early
reviews also appeared in the review at the end.

## Decision

1. **The skills own the timing of a review.** A project's CLAUDE.md says which drift checks
   run. It does not decide when a review runs.
2. **The plan marks each early review when it is written.** The `dev-workflow:write-plan`
   skill adds a line under a step: `**Early review:** code`, `**Early review:** docs`, or
   `**Early review:** code, docs`. The test for a mark is that later steps build on the step's
   output, so a fault in it costs rework in each later step. A new interface that later steps
   call gets `code`. A glossary term, a rule, or an ADR that later steps use gets `docs`. A
   step with no mark gets no review of its own. The user sees the marks when they approve the
   plan, so the cost is visible before the run. A plan that asks for no approval puts its marks
   in the run's decision list.
3. **One final review runs before the push.** It covers the whole branch, from the merge base
   to the head. It is two subagents in parallel: the `dev-workflow:pr-review` skill in local
   mode, and the drift checks that the project's CLAUDE.md names. It replaces the review at
   each step and the review after the push. An issue with no plan gets the final review only.
4. **`pr-review` gets a local mode.** It takes a base ref in place of a PR URL, and the working
   tree of the current worktree is the head. The diff is `git diff <base>`, plus each untracked
   file. It reads the drafted PR text from a file where one exists. The user can also run it by
   hand on their own work before the push.
5. **An early `code` review is `pr-review` in local mode, with the base `HEAD`.** The step
   closes before its commit, so the step's change is the uncommitted change. An early `docs`
   review runs the project's drift checks on the same diff.
6. **Each early review goes into a review log.** The file is named after the issue's key or
   the plan's file name, and it sits beside the run report of the `draft PR` mode, in a
   directory that git ignores. So a restarted run finds the log the same way. The log holds
   each finding as the review reported it, with its outcome: fixed, declined with the reason,
   or deferred with the place where it went. A commit message keeps only the fixes, so the log
   is the only record of a declined finding.
7. **The final review reads the review log as existing discussion.** `pr-review` then treats
   each logged finding as it treats a comment on a PR. A finding declined or deferred early
   comes back only where the later code gives it new evidence.

This decision narrows the decision of ADR 0011 on the reviewer. The close still runs the
checks, updates the plan and the standing documents, and commits. It starts a review agent only
where the step carries an `**Early review:**` line. The `**Agent:**` line still takes its name
from the routing in the project's CLAUDE.md. ADR 0011 is accepted, so its text stays as it is.
Where the two disagree, this ADR holds.

## The alternatives that lost

**A review at every step.** That was the design before this decision. It catches a fault one
step sooner. But most of its findings also appear in the final review, and every step pays the
orientation cost of two to four agents. The marks keep the early review where a fault compounds.

**The session decides at run time which step gets an early review.** The session sees one
step's diff, and not the later steps that build on it. The user also cannot see the cost before
the run.

**The timing in each project's CLAUDE.md.** Each project then writes the rule again. One
sentence such as "Send each change" turns the rule into a review at every step.

**The review after the push.** It runs at the same time as CI. But each fix needs a second push
and a second CI run, and a free CI plan runs out of minutes.

**The reports of the early reviews pasted into the brief of the final review.** That costs
context in the main session, and a cleared context loses them.

**The drift checks folded into `pr-review`, through criteria that the project names.** That
gives one orientation in place of two at the end. But the two reviews read different things.
`pr-review` reads each changed code file in full, and the drift checks read the standing
documents and the diff. One agent with both reaches its context limit sooner. An early `docs`
review also needs the drift checks alone. And a public skill then gets a second extension
point for one project.
