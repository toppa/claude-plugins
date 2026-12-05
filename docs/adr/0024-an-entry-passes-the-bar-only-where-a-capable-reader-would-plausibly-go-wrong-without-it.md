# 0024 — An entry passes the bar only where a capable reader would plausibly go wrong without it

## Context

ADR [0023](README.md) set the bar for an entry: the writer names a consequence that the entry
prevents, which is a wrong action and what that action breaks. The bar does not say who takes the
wrong action, or how likely the action is. So plain craft passes it. The guide's own example,
"Keep methods short", passed, because its reason named a change that breaks the code.

A private Rails 8.1 application that follows the guide measured its six standing documents:

- On 30 October they held 11,177 words. On 4 December they held 12,961, which is 16% more.
- In the same weeks, its `CLAUDE.md` grew from 727 to 1,608 words. The agent loads that file
  whole for every task.
- Its conventions file doubled, mostly with a copy of the comment craft from one contributor's
  personal instructions.

Most of that growth predates guide 0.3.0, which carried the bar of ADR 0023. But that bar admits
plain craft too, as its own example shows.

## Decision

**An entry enters only where the writer can name a wrong action that a capable reader, without
the entry, would plausibly take, and what that action breaks.** The bar applies to a rule in
either rule file, to a glossary entry, and to a rejected word in the glossary. Plain craft that a
capable reader already has fails the bar, even where it is good craft. A capable reader knows the
map, and knows the file that the wrong action edits or runs. A practice that holds in all of
a team's projects can pass, where a capable reader would plausibly break it.

**The deletion duty uses the same bar.** Where a change edits an entry, and nobody can name a
plausible wrong action and what it breaks, the change deletes the entry.

**A drift finding becomes new tracked work only where the writer names what it breaks if nobody
acts on it: a fault in the product, or a wrong action that a capable reader would plausibly
take and what that action breaks.** With the capable-reader bar alone, a check that finds a real
bug in the product could not file it.

This decision narrows the bar of ADR 0023 for an entry, and it replaces the bar that ADR 0023
sets for new tracked work. It changes nothing else in ADR 0023. ADR 0023 is accepted, so its text
stays as it is. Where the two disagree, this ADR holds.

## The alternatives that lost

**Keep the bar of ADR 0023.** It lost because it admits plain craft. A capable reader already
follows such an entry, so the entry costs each reader its words and prevents nothing.

**A word budget for each standing document.** A budget limits the size of a document, and it does
not ask whether one entry earns its place. So a writer meets it by compressing sentences, and a
reader then understands each entry less well. It lost. The map gets a target of about 1,000
words, as a house heuristic, because the agent loads the map whole for every task. The target
makes growth visible, and it never asks a writer to compress a sentence.
