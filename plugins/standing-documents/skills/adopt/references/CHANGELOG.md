# Changelog of the standing-documents guide

Each entry names one version of `adopt-standing-documents.md`. It says what changed, and what
a project that adopted an earlier version does about it. The newest entry comes first. A
version below 1.0 is alpha.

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
