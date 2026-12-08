# Finish with a draft PR

This file ends the work at a draft PR whose checks pass, and whose description agrees with
CI. It runs at the end of a plan with no issue where the user agrees, at the close of an
issue, and where the user asks for it. In the `draft PR` mode, it runs after the final step
with no offer first, and "In the `draft PR` mode" below adds its rules.

- **A draft PR, written with the pr-descriptions skill.** Where an issue's close runs this
  file, the close gives the line that names the issue.
- **Every check finished and passed.** A local pass does not prove a CI pass, because the CI
  environment can differ. Directly after a push, CI can list no checks yet, and an empty list
  is not a pass. Where no check registers within 5 minutes, report that the PR has no CI. Each
  wait has a ceiling of 30 minutes, unless the project's CLAUDE.md or CLAUDE.local.md sets
  another value. Rerun a job that is still pending at the ceiling once, and then report it.
  **5 minutes and 30 minutes are house heuristics with no external source.**
- **No code change for a failure that the diff did not cause,** such as a check that also
  fails on the base branch, or a job that touches no changed code. Rerun it once, because a
  flaky test can cause it. Then report it with the evidence. Where you cannot tell, treat the
  failure as the diff's, because the other guess can leave a defect in the PR.
- **Each fix folded into the commit that it belongs to, and seen by the user before the
  push.** A `fixup!` commit has no message to approve, so without this stop a fix reaches the
  PR unseen. This stop is a review stop, as the implement-plan skill's "Approval mode" section
  defines it. So where the approval mode is `before push` or `draft PR`, skip the stop, because
  the user chose there not to review code. Where the session's permissions block the force-push,
  stop, and give the user the force-push command to run with `!`. Do not push the `fixup!`
  commits instead, because a squash before the merge then costs a second force-push, and a
  CI check can fail on a `fixup!` commit. Where a failure remains after two rounds of fixes,
  stop and ask the user. **Two is a house heuristic with no external source.**
- **A description that agrees with CI.** You wrote it before CI ran, so correct each claim
  that CI disproves, such as a count of passing examples.
- **A report** of the PR's URL, the state of each check, and each item that a bullet above
  says to report. Where an issue's close runs this file, the close's "Report" step holds
  these items, so that the user gets one report.

## In the `draft PR` mode

[draft-pr-mode.md](draft-pr-mode.md) defines the mode, the decision list, and the report
file.

- **The PR text that the final review checked.** Open the PR with the title and body of the
  PR text file that [final-review.md](final-review.md) drafted. Where an issue's close runs
  this file, add the line that names the issue.
- **The report above is the final report.** It also holds the decision list, and the verdict
  of each finding of the final review. Copy it into the report file, because the user can
  review in a later session. Where an issue's close runs this file, the close adds its own
  items to this report.
- **One final question, so that the user answers once.** The question lists each Decision of
  the final review with its options and its recommended option, and it ends: "Approve the
  batch, with my recommendation on each Decision? Name any item to change." Where a Decision
  has no recommendation, its item says so, and the work that depends on it waits for the
  user's answer. Where an issue's close runs this file, the close adds its writes to this
  question.
  After the approval, carry out the approved option of each Decision before any other write.
  Where the option changes code, fold the fix into the commit that it belongs to. Push the
  fold, and wait for CI on the new head.
