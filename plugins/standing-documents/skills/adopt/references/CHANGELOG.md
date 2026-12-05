# Changelog of the standing-documents guide

Each entry names one version of `adopt-standing-documents.md`. It says what changed, and what
a project that adopted an earlier version does about it. The newest entry comes first. A
version below 1.0 is alpha.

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
