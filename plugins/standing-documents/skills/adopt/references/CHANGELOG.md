# Changelog of the standing-documents guide

Each entry names one version of `adopt-standing-documents.md`. It says what changed, and what
a project that adopted an earlier version does about it. The newest entry comes first. A
version below 1.0 is alpha.

## 0.4.0

**What changed:** The bars admit fewer entries, and the map holds less. Before, the writer could
name a possible wrong action for almost any entry. So the standing documents grew, and the map
grew fastest, although the agent loads the map whole for every task. Eight things change:

- Each bar asks for a wrong action that a capable reader, without the entry, would plausibly
  take, and what that action breaks. A capable reader knows the map, and knows the file that
  the wrong action edits or runs. Plain craft that a capable reader already has fails the bar, even
  where it is good craft. So the guide's example "Keep methods short" now fails the
  bar. A practice that holds in all of a team's projects can pass, where a capable reader would
  plausibly break it.
- A kept rule holds three things: the rule, the wrong action, and what that action breaks.
  Each other sentence goes, unless a capable reader who has those three things would still go
  wrong without it. An entry says that a test can hold it only where a test can hold the whole
  rule.
- The deletion duty uses the new bar. Where a change edits an entry, and nobody can name a
  plausible wrong action and what it breaks, the change deletes the entry.
- A personal instructions file is never a home. Where a project document and a personal file
  disagree, the project document governs, and the map states this order.
- Two homes hold less. `README.md` says how to install and run the project only where a capable
  reader cannot get that from the code. A glossary entry says what a thing is, and states no
  rule about the thing.
- The map test: a sentence stays in the map only where a task needs it before the agent knows
  which other file to read. A procedure that runs at one point in the work lives with what runs
  it, and the map names it in one line. The map's target is about 1,000 words, as a house
  heuristic. The starting priority notes lose the note that sorts a rule between the two rule
  files, because the table of homes already sorts it.
- A check does not report a missing entry. A missing entry is not drift. A check that reports
  missing entries makes the documents grow at each review.
- A finding becomes new tracked work only where the writer names what it breaks if nobody acts
  on it: a fault in the product, or a wrong action that a capable reader would plausibly take
  and what that action breaks. Without the first case, a check that finds a real bug cannot file it.

**Action:**

1. Change the bar and the deletion duty in the opening of each rule file and of the glossary.
   Add the shape of a kept rule to the opening of each rule file. Example, for a rule file: "A
   rule enters this file only where the writer can name a wrong action that a capable reader,
   without the rule, would plausibly take, and what that action breaks. A finding from a review
   is not a consequence on its own. An entry holds the rule and its consequence, and it keeps
   another sentence only where a capable reader who has both would still go wrong without it.
   Where a change edits a rule, and nobody can name a plausible wrong action and what it breaks,
   the change deletes the rule. Where the consequence exists but the rule does not name it, the
   change adds it to the reason."
2. Add the line of order to the map. Example: "Where this project's documents and your personal
   instructions disagree, this project's documents govern."
3. A check for drift can report missing entries, such as the words that the glossary does not
   define. Remove that part of the check.
4. Where the map or a check limits new tracked work to a finding that names a wrong action, let
   a finding that names a fault in the product pass too.
5. Make one pass over each standing document. Give each entry one verdict: keep, simplify, or
   delete. In a file that has no entries, such as `README.md` or `OPERATIONS.md`, give each
   paragraph a verdict, and apply the bar to it as to an entry. Apply the map test to the map.
   The pass adds no entry, and it opens no tracked work. Fix each finding in the pass, or decline
   it. Step 4 of 0.3.0 held for that version only.

## 0.3.1

**What changed:** The duty to delete an entry that fails the bar names its two cases. Where a
change edits an entry, and nobody can name its consequence, the change deletes the entry. Where
the consequence exists but the entry's reason does not name it, the change adds it to the
reason. Before, "an entry that fails the bar" had two readings. Under one of them, a change
deleted a valid rule only because its reason did not name the consequence.

**Action:** Where the opening of a file states the duty of 0.3.0, change it to name both cases.
Example, for a rule file: "Where a change edits a rule, and nobody can name its consequence, the
change deletes the rule. Where the consequence exists but the reason does not name it, the change
adds it to the reason."

## 0.3.0

**What changed:** Each bar asks for a named consequence: a wrong action, and what that action
breaks. A finding from a review is not a consequence on its own. Five things follow from this:

- The opening of each rule file states the bar of "Rules". Before, the opening stated the
  file's scope, which is only what no automated test can hold, and it did not state the bar.
  So the agent that added a rule never read the bar.
- The glossary's bar asks for a consequence that the entry prevents: a reader's mistake, and
  what that mistake breaks.
- Where a change edits an entry or a rejected word that fails the bar, the change deletes it.
  The opening of each file states this duty, because a later task reads the opening and not
  this changelog.
- A rejected word, such as a word on an `_Avoid_` line, passes the same bar as an entry.
  Before, nothing limited the list of rejected words, and each one adds work to find and fix
  its uses.
- "Drift" says that each finding is fixed in the change, or declined. A finding becomes new
  tracked work only where it passes the bar. Before, the checks at the end of one piece of work
  could produce the next piece of work, with no end.

**Action:**

1. Add the bar to the opening of each rule file. Example: "A rule enters this file only where
   the writer can name the consequence that it prevents: a wrong action, and what that action
   breaks. A finding from a review is not a consequence on its own. Where a change edits an
   entry that fails this bar, the change deletes the entry."
2. Change the bar in the glossary's opening, and cover the rejected words. Example: "A word
   enters this file only where the writer can name a consequence that its entry prevents: a
   reader's mistake, and what that mistake breaks. A word goes on an `_Avoid_` line only where
   the writer can name a consequence when the project uses that word. Where a change edits an
   entry or a rejected word that fails this bar, the change deletes it."
3. Add the rule for drift findings to the documentation duties in the map. Example: "Fix each
   drift finding in the change, or decline it. A finding becomes new tracked work only where
   it names a consequence."
4. Do not sweep the documents for this version.

## 0.2.2

**What changed:** The priority note that sends each definition to `GLOSSARY.md` names its
exception. The map defines each word of the standing-documents guide that it uses, such as home
and drift, because the agent reads the map before any other home. The section on `GLOSSARY.md`
in "The homes" points at the exception. Before, a reviewer that read the note literally reported
each of these definitions in the map as content in the wrong home.

**Action:** Add the exception to the note in the map. Example: "The words of the
standing-documents guide, such as home and drift, are the exception. The map defines each one
that it uses." Where the glossary holds a word of the guide that the map uses, move its
definition to the map, and delete the glossary entry.

## 0.2.1

**What changed:** The row of `GLOSSARY.md` in the table of homes names the bar of 0.2.0. It now
says that the glossary answers what a word means, and which word earns an entry.

**Action:** Change the glossary's row in the map's table in the same way. Example: "What a word
means in this project, and which word earns an entry."

## 0.2.0

**What changed:** "The homes" gives `GLOSSARY.md` a bar. A word enters the glossary only where
the writer can name a real mistake that a reader makes without its entry. A word that the
project uses in its common sense stays out. The glossary's opening states the bar.

**Action:** Add the bar to the opening of the glossary. Example: "A word enters this file only
where the writer can name a real mistake that a reader makes without its entry. A word that this
project uses in its common sense gets no entry." Where a later change edits an entry that fails
the bar, the change deletes the entry.

## 0.1.0

**What changed:** This is the first numbered version. The guide now has a version line under
its title. The map holds a fifth thing, the version line, and "Adoption" says how to upgrade.

**Action:** A project that adopted the guide before 0.1.0 adds the version line to its map.
Example: "This project follows the standing-documents guide 0.1.0, at
`https://github.com/toppa/claude-plugins/tree/main/plugins/standing-documents/skills/adopt/references`."
