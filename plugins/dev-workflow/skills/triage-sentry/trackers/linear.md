# Linear

Read this file where the profile says `tracker: linear`. It holds what `triage-sentry`
does in Linear, and how Sentry links one of its issues to a Linear issue. Each Linear tool
below carries the last part of its name only, as the write-issue skill's "The tracker's
tools" section says. The facts come from the tool schemas, and from the triage runs that
each measured case dates.

## What a run needs

**The Linear integration installed in Sentry.** The skill makes its links through that
integration. The interview checks for it, under "The integration" below.

## Config keys

This file owns the config keys below. `references/configuration.md` owns the other keys,
and it runs the interview that asks these questions.

| Key | What it means | The interview question |
| --- | --- | --- |
| `tracker.team` | The Linear team that gets each task from the rotation. It overrides the profile's `team`. | "Which Linear team gets a triage task?" Offer the team names from `list_teams`. |
| `tracker.status` | The issue status for a new task. It overrides the profile's `issue_status`. | "Which status does a new triage task start in?" Offer the status names that `list_issue_statuses` gives for the team. |
| `tracker.assignee` | The assignee of a new task, or `null` for nobody. | "Who gets each new triage task?" Recommend no assignee, because a triage task belongs to nobody until somebody picks it up. |
| `tracker.labels` | The labels that every task from this rotation carries. | Under "The labels" below. |
| `product_label`, in each entry of `projects` | The product label of the project. | Under "The labels" below. |

### The labels

Call `list_issue_labels` for the team from `tracker.team`. Take two answers from one list:

- The product label per project, from the Product group. Two projects often share one
  label, as a backend and a browser half of one application do.
- The labels that every task from this rotation carries, for `tracker.labels`. A team that
  tracks work by category has one, such as a bug label or a security label. **Ask for
  these, because the tracker may reject an issue that omits a required label.**

### The integration

Run this check after the questions above. Load `get_alert_options` as `SKILL.md`'s
section "Sentry cautions" says. Call it for the organization, with `section: "actions"` and
`actionTypes: ["sentry_app"]`. Look for a `sentryApp` whose `name` is `Linear`, and ask
nothing. Where the organization has no Linear app, stop the interview and tell the user,
because the skill links every task through that app.

## Build the tracker map

`SKILL.md`'s section "The tracker map" says when to build the map, what each row holds, and
how to match a queued issue against it.

List the issues with `list_issues`, filtered by every label in `tracker.labels`. Where
`tracker.labels` is empty, run one listing per product label of the projects in scope.
**Page until the response reports no further page, because a capped list misses in
silence.** Measured 2026-09-22: a label-filtered list returned 88 rows, while a
recency-ordered list of 250 missed two issues that mattered.
**Pass `includeArchived: true`, because `list_issues` drops an archived issue whatever its
status.** Measured 2026-10-15: an issue in To Do was archived on purpose, and it still
owned a live error. The map held 118 rows without the flag, and 119 with it.

Pass `fields` to `list_issues`, with `url`, `statusType`, `completedAt`, `canceledAt` and
`labels`. **`list_issues` cuts each description at about 500 characters, so a Sentry id after
the cut does not appear.** Read a row with no Sentry id as unproven, and not as untracked.
The reconciliation reads the attachments of the rows that it needs, under "Reconcile the
tracker with Sentry" below.

**An integration link shows as a `create_issue` entry with `provider: "Linear"` in
`get_issue_activity`.** Its `data.location` holds the Linear URL. That entry is the
reliable signal for a link. Run item 4 of `SKILL.md` already reads the activity. **Do
not read a missing External Issue Links section as "no link".** `get_issue_details` prints
that section only for a list that is not empty, and it hides a failed fetch.

**Page the search that `SKILL.md` runs before a task or a message, too. Pass
`includeArchived: true` to it, as to the map listing.** `list_issues`
with a `query` sorts by `updatedAt`, and not by match. So the issue that owns the work can
sit on any page.
Measured 2026-12-17: a search on a setting name returned the owning issue at row 48 of 50.
The first page of 10 rows did not hold it.

## After the issue exists

Do these two things after `write-issue` creates the issue, as `SKILL.md`'s section "The
tracker" says:

- **Where the issue is in `Triage`, read `triageIntel` from `get_issue`.** Linear
  returns that field only for an issue in `Triage`. A `relatedIssue` entry is a
  suggestion, and not a verdict. **Match it on the error class and the culprit, as "The
  tracker map" in `SKILL.md` says, before you call it a duplicate.** Where it matches, ask
  the user before the link. Measured 2026-09-30: `triageIntel` named REL-408 as the
  duplicate of REL-409. The map and the search before filing both missed it. **Compare
  the suspected causes of the two issues, and keep the better-evidenced one on the
  issue that survives.** Measured 2026-09-30: the evidence on REL-408 disproved the
  cause that REL-409 guessed.
- **Make the integration link**, under "The integration link" below.

## The integration link

The integration syncs state from Linear to Sentry through an integration link only. When
the Linear issue goes to Done, Sentry resolves each linked Sentry issue in the next
release. A Sentry URL in the Linear issue syncs nothing, and a Linear URL in a Sentry note
syncs nothing.

Make the link with `link_issue`. Load it as `SKILL.md`'s section "Sentry cautions" says.

**Do not call `link_issue` or `unlink_issue` in a subagent, because the permission
classifier of auto mode can block the link there.** A move needs both calls in one place.
A blocked link after an unlink leaves the Sentry issue with no link. Make each call in
the main session, after the user confirms the write. Measured 2026-10-21: the classifier
blocked `link_issue` in a subagent as an external system write, although the brief of the
subagent quoted the user's approval. The same call passed in the main session after the
user approved it there. `unlink_issue` passed once in a subagent. The blocked link that
followed left CHECKOUT-7 with no link.

Pass these arguments:

- `organizationSlug`: `organization_slug` from the config.
- `issueId`: the Sentry short id, such as `CHECKOUT-7`. `issueUrl` takes the Sentry issue
  URL instead.
- `externalIssueUrl`: the `url` of the Linear issue, from the `save_issue` response or
  from the tracker map. **Pass that `url` as Linear returns it, with the slug of the
  title. Do not build the URL from the identifier, because Sentry refuses a URL that
  ends at `/issue/<identifier>`.** Measured 2026-11-04: two such URLs failed with "The
  App link conflicted with the current association or callback URL". The same two
  calls returned `linked` with the slug added.

Leave out `appSlug`, because the tool infers it from a Linear URL.

Read `status` in the result:

| `status` | Meaning |
| --- | --- |
| `linked` | Sentry made the link. Linear then adds the Sentry attachment to the Linear issue by itself. |
| `already_linked` | The link already exists. So a retry is safe. |
| Any other | Read the issue's links, as below. |

Measured 2026-10-21 on CHECKOUT-7: the result held `"status":"linked"`, and its
`externalIssue` held `"provider":"linear"`. Linear then added the attachment. The
`externalIssueUrl` was the `url` from Linear, with the slug of the title in it.

**A Sentry issue holds one Linear link at most.** The tool description says that a
different App association must be unlinked first. So `link_issue` makes no link where the
Sentry issue links another Linear issue. No run has measured the result for that case.

**To read the issue's links, use `get_sentry_resource` and `get_issue_activity`.** The
first lists the links in its External Issue Links section. The second lists each link
event, under "Build the tracker map" above. Where the issue links another Linear issue, do
not retry, because the answer does not change. Where the other Linear issue is a Duplicate
of this one, move the link, under "Move a link" below. Otherwise report both Linear issues,
because a person decides which one owns the error.

**Where the link fails, tell the user to use "Link Linear issue" in the Sentry sidebar.**
Put the result of the call in the report.

### Move a link

Remove the old link first. Then make the new link. The order matters, because Sentry
refuses a second Linear link on one issue.

1. Call `unlink_issue` with the arguments of `link_issue`. Pass the URL of the old Linear
   issue as `externalIssueUrl`.
2. Read the issue's links. **`unlink_issue` returns `not_linked` both where it removed
   the link and where no link existed, so the result proves nothing.** Where the old
   Linear issue still shows in the links, the unlink failed. Report it, and stop.
3. Make the new link, under the steps above. A `linked` result also proves that the old
   link is gone.
4. Where the old Linear issue still shows the Sentry attachment, delete that attachment
   with `delete_attachment`. The Sentry unlink does not remove it.

Where step 3 fails, the Sentry issue has no link. So report the unlinked Sentry issue at
once, with the fallback above. Measured 2026-09-30 on STOREFRONT-3F, with the Sentry REST
unlink: Linear added no attachment to REL-408, the surviving issue. Measured 2026-10-07 on
three links moved from REL-157 to REL-405, with the Sentry REST unlink: Linear added the
attachments to REL-405, and the REST unlink left them on REL-157. The 2026-09-30 case was a
Duplicate, where Linear moves the attachment itself. Measured 2026-10-21: `unlink_issue`
also left the attachment on the old Linear issue.

### Archive a linked issue

**Archive a linked Sentry issue only while the `statusType` of its Linear issue is not
`started`.** Read the Linear status first. Where it is `started`, such as In Progress or In
Review, leave the Sentry issue unresolved, and record the decision with `add_issue_note`.
The Done of the Linear issue then resolves the Sentry issue in the next release. A Sentry
issue counts as linked while a Linear issue still holds its Sentry attachment, also after
an unlink, because the cancel of 2026-11-10 came after an unlink.

**To archive a linked Sentry issue so that the archive cannot change its Linear issue,
detach the two first, in this order:**

1. Delete the Sentry attachment from the Linear issue with `delete_attachment`. `get_issue`
   returns the attachment's id in `attachments`.
2. Call `unlink_issue`, and read the issue's links, as "Move a link" says.
3. Change the Linear status, where the decision changes it.
4. Archive the Sentry issue.

The Sentry issue is then no longer linked, so the archive cannot reach the Linear issue.
Measured 2026-12-07: a Done Linear issue stayed Done after this order.

Read the Linear status again after each archive of a linked issue. Where the status
changed, tell the user before the run ends. Name the Linear issue, its old status, and its
new status. Do not set the old status back before the user confirms, because the owner of
the issue decides its status.

The integration also syncs from Sentry to Linear. Measured 2026-11-10: a `forever` archive
moved the linked Linear issue from In Progress to Canceled within two seconds. A Sentry
unlink came first, and the Sentry attachment stayed on the Linear issue. Measured
2026-11-11: three `untilEscalating` archives, with no unlink before them, left their Linear
issues in Triage and Backlog. Which difference triggers the cancel, the status, the archive
mode or the unlink, is not known.

### A link reopens a closed issue

**A regression of a linked Sentry issue moves a Done Linear issue back to Triage**, where
the integration's setting to reopen on a regression is on. Measured 2026-12-01: a Done
issue moved to Triage one second after Sentry marked its linked issue as a regression. No
run has measured whether an escalation out of an `untilEscalating` archive does the same.
A reopen can restart the issue's SLA, so the reopen belongs to the user, under rule 4 of
"The tracker map" in `SKILL.md`.

**Where a regression has reopened a Done issue, read the event that caused it before you
propose anything.** The activity feed of the Sentry issue shows that reopen as a
`set_resolved_in_release` by Linear, followed by a `set_regression`. Where the event ran
through code that the fix changed, on a release that holds the fix, the fix may have
failed, so offer a comment for the owner of the Linear issue. Otherwise propose to set the
Linear issue back to Done, and to detach and archive the Sentry issue under "Archive a
linked issue". Measured 2026-12-07: a fix changed account recovery, and the linked Sentry
issue grouped a report on sign-in that the fix did not touch. One failed sign-in reopened
the Linear issue, and the maintainer restored Done without a question to the owner.

Link a Sentry issue to a closed Linear issue only where the Linear issue's tracker map row
names that Sentry issue, as the first Done row of the table under "Reconcile the tracker
with Sentry" does. There a regression means that the fix failed, and the reopen is the
signal the link exists for. A match on the error class and the culprit alone allows no
link, because rule 4 of "The tracker map" in `SKILL.md` covers that case.

## Reconcile the tracker with Sentry

The integration syncs a Linear Done to a Sentry resolved, and no other Linear status. So
each run compares the two systems. It fixes a mismatch that has one correct answer, and
it reports a mismatch that needs a person.

**The set covers the Sentry issues of the projects in scope only, because the team of each
other project fixes its own mismatches.** Take two kinds of tracker map row:

- A row that carries the product label of a project in scope.
- A row of another product whose description names a short id of a project in scope. A
  short id starts with the slug of its project in upper case, such as `CHECKOUT-7` for
  `checkout`. Measured 2026-12-08 on four projects.

Measured 2026-12-08: the label in `tracker.labels` covered the whole tracker workspace. A
set that took every row with a Sentry id held 182 rows of other products. Those rows cost
most of 149 `search_issues` calls and 119 `get_issue_activity` calls. One of them named an
issue of a project in scope, by its short id. None of their numeric ids belonged to a
project in scope.

Of those rows, keep two groups:

- Every open row.
- Every row closed in the last 30 days: Done, Canceled or Duplicate.

**Read the attachments of each row in the set that carries a product label in scope.** Call
`get_issue` with `fields: ["attachments"]`. An integration link adds an attachment whose URL
ends in `/issues/<numeric id>/`, so add each such id to the row. The description cut hides
most links, and the attachment holds them. Measured 2026-12-07: of the 39 rows in the set
with a product label in scope, 5 named a Sentry id in the listed description. One open row
named none, and only its attachment showed the link that moved it from Done back to
Triage. So expect about 40 calls. One of the 39 rows belonged to another team, so the read
follows the product label, and not `tracker.team`. A row of another product keeps only the
short ids of projects in scope from its description.

After this read, drop each row that still names no Sentry id, because the run has no Sentry
issue to compare it with.

**The window replaces a "since the last run" date, because the skill keeps no local
state.** A closed row gets a mismatch only at the time it closes. A regression reopens
the Linear issue, so the open group covers it. So the window must cover the longest gap
between two runs. A mismatch that closes outside the window is lost for good.

**Read the Sentry side.** Three reads cover the set:

1. **The status, in one call per project in scope and per id form.** `search_issues` takes
   short ids as `issue:[<id>,<id>,...]`, and numeric ids as `issue.id:[<id>,<id>,...]`. Pass
   `projectSlugOrId`, `period: "90d"` and `limit: 100`. **Name the project in each call,
   because a call with no project skips some projects of the organization and reports no
   error.** Measured 2026-12-08: with no project, a short id and a numeric id of another
   team's project each returned nothing. With its project, the short id returned its issue.
   A short id names its project, so send it in the call of that project only. A numeric id
   does not name its project, so send the whole numeric list in the call of each project.
   Each call returns the issues of its own project, with the status and the short id of
   each. Use the short id in reads 2 and 3. Measured 2026-09-29: three short ids in one
   call returned all three, in about 1.5 KB. Measured 2026-12-07: one `issue:` list that
   mixed both forms returned a 400 error, and one `issue.id:` list returned all 21 of its
   issues.

   **A short id that Sentry cannot resolve, such as the id of a merged or a deleted issue,
   fails the whole `issue:` list with a 400 error.** A numeric list skips such an id and
   returns the others. Where a short-id list fails, split it until the bad id stands alone.
   Read that id as a missing id, as the next paragraph says. Measured 2026-12-08: a live id
   beside an unknown id returned a 400 error, and one run spent about 25 searches to find
   merged and deleted ids this way.

   An issue quiet for more than 90 days does not appear. Read each missing id with
   `get_sentry_resource`, with `resourceType: "issue"` and the id in either form as
   `resourceId`. Where the result names a project outside the scope, drop the id. Measured
   2026-12-07: a numeric id there returned its issue.
2. **The link, per issue.** Read `get_issue_activity`. A `create_issue` entry with
   `provider: "Linear"` is a link, and its `data.location` holds the Linear URL. The
   read is about 3 KB for an issue with a few notes.
3. **The last event, per Done row that Sentry did not resolve.** `search_issues` gives
   the last seen time as relative text, such as "9 hours ago", and that cannot settle
   the order of two times. So call `search_issues` with the project of the issue as
   `projectSlugOrId`, and with `query: "issue:<id> lastSeen:>2026-09-22T20:26:31"`, the
   close time in UTC. One result means an event came after the close time. No result means
   none did.

A link belongs to a Linear issue when its URL holds `/issue/<identifier>/`.
**Match the identifier, and not the whole URL, because Linear changes the slug when the
title changes.**

**A move to another team changes the identifier, and the Sentry link keeps the old one.**
So a link whose identifier matches no row is not yet a link to a different issue. Call
`get_issue` with the identifier from the link. Linear returns the moved issue under its new
identifier. Where that identifier is the row's own, the pair is in step. Measured
2026-11-02: four Sentry issues linked the old identifier of one moved issue, and the
reconciliation reported each of them as a link to a different issue.

For each Duplicate in the set, call `get_issue` with `includeRelations: true`. Its
`duplicateOf` names the surviving issue. `list_issues` does not return it.

**Classify each row.** The Linear close time is `completedAt` for Done, and
`canceledAt` for Canceled and Duplicate. Read 3 above compares it with the last event.
An archived Sentry issue has the status `ignored`.

| Linear | Sentry | The run does this |
| --- | --- | --- |
| Open | No link to this Linear issue | Makes the link, under "The integration link" |
| In Triage | The latest status entry is a `set_regression`, after a `set_resolved_in_release` by Linear | Reads the event, under "A link reopens a closed issue" |
| Canceled | `unresolved` | Archives at `untilEscalating`, with a `reason` that names the Linear issue |
| Done | Not `resolved`, and last seen before the close time | Makes the link where it is absent, then resolves the issue, with a `reason` that names the Linear issue |
| Done | Last seen after the close time | Reports both times. The fix may not work |
| Duplicate | Links the Duplicate | Moves the link to the surviving issue, under "Move a link" |
| Duplicate | No link | Makes the link to the surviving issue |
| Duplicate | Links a third Linear issue | Reports the three Linear issues. A person decides which one owns the error |

**Linear moves a Duplicate's attachment to the surviving issue, and Sentry keeps its
link to the Duplicate.** Measured 2026-09-30: after REL-409 became a Duplicate of REL-408,
REL-409 held no attachment, and STOREFRONT-3F still linked REL-409 only. So read the Sentry
side to classify a Duplicate, and never the Linear attachments.

A row that matches no line of the table is in step, and the run reports only its count.

**The last seen time covers every environment.** A staging event after the close time
therefore reports a Done row rather than resolves it. That is the safe direction, so
read the event before you call the fix broken.

**Report the reconciliation in run item 7 of `SKILL.md`**, as its own table beside the
queue. List each proposed fix and each reported mismatch, with both URLs. Give the count
per table row, the count of rows in step, and the cost: the count of Sentry ids read, and
the count of calls per tool.
