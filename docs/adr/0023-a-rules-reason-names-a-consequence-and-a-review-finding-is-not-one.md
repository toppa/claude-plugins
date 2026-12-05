# 0023 — A rule's reason names a consequence, and a review finding is not one

## Context

ADR [0018](README.md) kept a short bar for a rule. Its decision 3 says that a rule enters a rule
file "only where the writer can name a real mistake that it prevents, with a one-sentence
reason. The agent judges whether the mistake is real." Guide 0.2.0 gave `GLOSSARY.md` a bar in
the same form.

A private Rails 8.1 application that follows the guide shows two problems with that bar:

- **The writer can name a possible mistake for almost any entry.** The writer is often the
  agent. So the bar admitted almost every rule and every word that a writer proposed.
- **The checks for drift produced the evidence for new rules.** The rules that settle what a
  reviewer of names flags became four conventions, such as whether a code comment counts as a
  name. The review findings at the end of one piece of work also became the next piece of work
  four times in a row: one pull request, and then three plans.

The guide also told the opening of the glossary to state its bar, and it did not tell the
openings of the rule files to state theirs. So the agent that added a rule never read the bar.

## Decision

**An entry enters only where the writer names a consequence that it prevents: a wrong action,
and what that action breaks.** Examples of what an action breaks are a bug, a wrong decision,
and lost work. The bar applies to a rule in either rule file, to a glossary entry, and to a
rejected word in the glossary. The entry's reason names the consequence, so a reviewer can test
the bar. The opening of each rule file and of the glossary states the bar, because the agent
that adds an entry reads the file first.

**A finding from a review is not a consequence on its own.** A reviewer can flag a word or a
form that breaks nothing.

**Each drift finding is fixed in the change that it reports on, or it is declined.** It becomes
new tracked work only where it passes the bar.

This decision narrows decision 3 of ADR 0018, and it changes nothing else in it. "A real
mistake" becomes a named consequence, and the sentence "The agent judges whether the mistake is
real" goes. ADR 0018 is accepted, so its text stays as it is. Where the two disagree, this ADR
holds.

## The alternatives that lost

**Keep "a real mistake" and the agent's judgment, as decision 3 of ADR 0018 says.** It lost
because the writer can name a possible mistake for almost any entry, so the bar limits nothing.

**Ask for a mistake that happened.** It lost because the checks for drift produce such
mistakes themselves. Each of the four conventions about names in the application above came
from a finding that did happen, so this test would have admitted all four.
