---
name: pr-review-queue
description: Work down the queue of PRs awaiting the user's review, one at a time.
disable-model-invocation: true
allowed-tools:
  - Bash(gh api:*)
  - Bash(gh pr view:*)
  - Bash(gh pr diff:*)
  - Bash(git:*)
  - Bash(test:*)
  - Read
  - Grep
  - Glob
  - WebFetch
  - AskUserQuestion
  - Skill
metadata:
  upstream_repo: none
  origin: >-
    Written in a personal skills directory, and moved here on 2026-10-25 with
    the `pr-review` skill, whose method it applies to each PR in the queue.
  synced: 2026-10-25
---

# Work down the PR review queue

## Step 1 — Build the queue, then wait for the go-ahead

```bash
gh api graphql -f query='
{
  viewer { login }
  search(query: "is:pr is:open draft:false review-requested:@me sort:created-asc", type: ISSUE, first: 50) {
    nodes {
      ... on PullRequest {
        number title url createdAt additions deletions changedFiles headRefOid
        repository { name }
        author { login }
        reviewRequests(first: 20) {
          nodes { requestedReviewer { __typename ... on User { login } ... on Team { slug } } }
        }
        latestOpinionatedReviews(first: 20) {
          nodes { state commit { oid } author { __typename login } }
        }
      }
    }
  }
}'
```

Use GraphQL, because the table needs `additions`, `deletions`, and `changedFiles`.
`gh search prs` returns none of the three. A draft PR stays out, because its author is
still at work on it. Include one only when the user names it.

### Sort each PR into one of two tables

Other people already cover some of these PRs. Those rows go in a second table, so the
first table holds only the PRs that need the user.

Set a PR aside when either condition holds:

- **It has 2 or more qualifying approvals, and a person gave at least 1 of them.** A node of
  `latestOpinionatedReviews` qualifies when its `state` is `APPROVED` and its `commit.oid`
  equals `headRefOid`. An `author.__typename` of `Bot` is a bot, and `User` is a person. This
  condition fails when any node has the state `CHANGES_REQUESTED`.
- **A team carried the request.** No node of `reviewRequests` is a `User` whose `login`
  equals `viewer.login`.

A bot approval counts as one of the two, because a repository can count it toward its
required approvals. Two bot approvals leave the PR in the first table, because no person
has approved it. Whether a bot's approval is enough for a PR is the user's call, so show who
approved and leave that judgment to them. A stale approval describes code that no longer
exists, so an approval below the head does not count. A request for changes cancels the approval
count, and not the team condition, because it does not make the request the user's own.

### Mark the `#` cell and the Reviews cell

Two marks go in the `#` cell after the number, in this order: `⚠️👥`.

| Mark | Meaning |
| --- | --- |
| ⚠️ | The repo has no local clone. |
| 👥 | A team carried the request. |

The Reviews cell holds one mark for each review, in this order: `🧑🤖❌`.

| Mark | Meaning |
| --- | --- |
| 🧑 | A qualifying approval from a person. |
| 🤖 | A qualifying approval from a bot. |
| ❌ | A request for changes, from a person or a bot. |

Both tables have the Reviews column. Leave the cell empty where a PR has none of the three.
Give every row as many cells as the header, because a longer row breaks the whole table.
Keep the number first in the `#` cell, so the column still sorts by eye. Under each table,
say in prose what each mark in it means.

### Number the rows, and confirm the clones

Number the first table from 1, oldest first. Continue the same run through the set-aside
table, oldest first. These numbers hold for the whole session, so "#7" names one PR every
time either of you says it.

Confirm each repo has a local clone, using the lookup in the `pr-review` skill's Step 1.
Run this for every row of both tables. Every review needs a local clone, so a missing
clone stops that PR. Keep its row, and mark it ⚠️.

```markdown
### Needs your review

| # | PR | Title | Age | Author | Files | ± | Reviews |
|---|----|-------|-----|--------|-------|---|---------|
| 1 | [example-shop#101](url) | chore(deps): bump example-logger 2.3→2.4 | 6d | dependabot | 2 | +4/-4 | 🤖🤖 |
| 2 | [example-shop#103](url) | feat(Wishlist): add a share link to saved lists | 4d | alice-example | 7 | +182/-11 | 🧑🧑❌ |
| 3 ⚠️ | [example-action#104](url) | chore: set the Node version for CI | 2d | alice-example | 1 | +3/-1 | |
```

```markdown
### Already covered

| # | PR | Title | Age | Author | Files | ± | Reviews |
|---|----|-------|-----|--------|-------|---|---------|
| 4 | [example-shop#102](url) | fix(Invoices): handle a missing tax rate | 5d | bob-example | 4 | +31/-6 | 🧑🤖 |
| 5 👥 | [example-auth#105](url) | feat(Sessions): list signed-in devices | 3d | carol-example | 11 | +264/-18 | |
```

Omit the set-aside table when nothing is set aside. Where every PR is set aside, say the
first table is empty, and print no empty table.

Then stop, and wait for the user to set the order. They may skip a row, move one to the front, or
name a set-aside PR that they still want. Keep the Step 1 numbers whatever order they pick.

## Step 2 — Work the queue, one PR at a time

The `dev-workflow:pr-review` skill's `SKILL.md` holds the review method, and that method
governs every PR in this queue. It sits in this plugin, at
`${CLAUDE_PLUGIN_ROOT}/skills/pr-review/SKILL.md`.

Take the PRs in the order the user set, one at a time:

1. Name the PR. Print its URL, so the user can open it and follow along.
2. Confirm that the PR still needs the user, with
   `gh pr view <url> --json state,mergedAt,reviewRequests`. The Step 1 table is a
   snapshot, and a PR can merge, close, or drop the request on the user after it. A
   merge does not clear the review request, so check `state` too. Where the state is not
   `OPEN`, or the request from the Step 1 table is gone, tell the user what changed. Ask
   before you review it.
3. Read all of the `pr-review` skill's `SKILL.md` in one Read call, with no offset and no
   limit. Read it again for every PR, because an earlier read can drop out of the
   context in a long queue.
4. Apply the method. Run the check from item 2 again before you print the report,
   because a PR can merge while its review runs. Print the report in chat.
5. Wait. The user asks their questions. The user posts their review, or asks you to
   post it.
6. Read their move to the next PR as the signal that this review is finished. Close the
   review down as the `pr-review` skill's Step 8 says.
7. Name the next PR with its file count and ±.

A submitted review clears GitHub's review request, so Step 1 rebuilds the queue from GitHub and a
restart loses nothing. Offer the user a fresh session at any pause, and offer it again whenever
the session runs long.
