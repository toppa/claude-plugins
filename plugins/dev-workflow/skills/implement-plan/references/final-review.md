# The final review

The final review reads the whole branch once, after the last commit of the work and before
the push. It runs in every approval mode, because no review runs after the push. A plan runs
it in the implement-plan skill's "After the final step" section. An issue with no plan runs
it at step 7 of the implement-issue skill's "Workflow".

## Draft the PR text first, under `draft PR`

In the `draft PR` mode, no person reads the PR text before the push, so the review reads it.
Draft the PR title and body with the pr-descriptions skill before the review starts. Write
them to the **PR text file**. The file's name is the issue's key, or else the plan's file name
without `.md`, followed by `-pr-text.md`. Put it beside the review log, in the main worktree's
`tmp/` where git ignores that directory, or else in `~/tmp/`. Leave out the line that names
the issue, because the close of the issue decides its form after the review.

## Start two subagents at the same time

1. **The pr-review skill in local mode.** The subagent reads
   [the pr-review skill](../../pr-review/SKILL.md) by path, because only the user can invoke
   that skill. The brief names two things: the work, as the path of the branch's worktree, and
   the base, as the remote default branch that the branch started from, such as
   `origin/main`. pr-review takes the merge base of that base and the head, so the review
   covers every commit of the branch and each uncommitted edit. The brief also gives these
   items:
   - The review log, where one exists. The implement-plan skill's "Step completion workflow",
     step 2, names the file. pr-review reads each entry as existing discussion, so a finding
     that an early review declined or deferred comes back only with new evidence.
   - The issue that the work implements, where one exists.
   - Under `before push` and `draft PR`, the rule that the review checks each commit message
     of the branch against the commit-messages skill, because those modes commit with no
     approval of the message. Where the session writes in an output style, also give the path
     of the style's file, so that the review checks the text against it.
   - Under `draft PR`, the PR text file. The review checks it against the pr-descriptions
     skill, and against the output style where the brief gives one.
   - The rule that the subagent puts into its report each question that the skill stops for,
     because a subagent cannot ask the user.
2. **The drift checks that the project's CLAUDE.md names.** They read the whole diff of the
   branch, from the same merge base, with each untracked file. Give them the review log too,
   where one exists. A finding that the log records as declined or deferred comes back only
   with new evidence. Where CLAUDE.md names no drift check, start only the first subagent.

Each brief names the directory of the work, where the run works in a worktree. Each command
of the subagent starts with `cd <that directory> &&`, because a subagent's shell starts in the
main checkout.

The final review runs one round. Do not start it again after the fixes, because the reports
already name each problem and its fix. Route each fix, and run the checks again after it, as
the implement-plan skill's "Step completion workflow", step 2, says. Then read the diff of the
fixes against the findings that you acted on.

## One verdict for each finding

Give each finding of the two reports one verdict:

- **Wrong.** The code or the conversation disproves it. Name it to the user with its reason.
  Under `draft PR`, put it into the decision list with its reason, as
  [draft-pr-mode.md](draft-pr-mode.md) says.
- **Defect.** It has one correct fix. Make the fix.
- **Decision.** It belongs to the user. A Decision is a review stop, as the implement-plan
  skill's "Approval mode" section defines it. Under `before push`, name it in the final
  report. Under `draft PR`, it waits for the one final question in
  [finish-with-a-draft-pr.md](finish-with-a-draft-pr.md), with its options and, where you have
  one, a recommended option. In every other run, ask the user.

A finding from a drift check that is not clearly drift is a Decision. Do not record an
exemption for it, such as an entry in a check's list of exceptions, because an exemption hides
the finding from every later run. Ignore the report's advice to a reviewer of another person's
work, such as a verdict to approve.

## Fold each fix into its commit

Fold each fix into the commit that it belongs to. The bullet "Each fix folded into the commit
that it belongs to, and seen by the user before the push" in
[finish-with-a-draft-pr.md](finish-with-a-draft-pr.md) gives the fold and its review stop. A
fix to the PR text goes into the PR text file.

Fold a fix to a commit message with `git commit --fixup=reword:<sha>`, because a plain
`fixup!` commit keeps the old message. Where the code changes too, use
`git commit --fixup=amend:<sha>`. No reviewer reads a commit whose message or code changes
after the final review. So read the message of each such commit back in full, as the
commit-messages skill's "Read the body back as the reviewer" section says.
