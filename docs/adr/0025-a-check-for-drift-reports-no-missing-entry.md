# 0025 — A check for drift reports no missing entry

## Context

ADR [0018](README.md) lets each project choose how it checks for drift. Its decision 6 says that
the guide names four kinds of drift, and that the project chooses the means and the timing of its
checks. The guide specifies no script and no reviewer. So nothing in the guide stops a check from
reporting more than the four kinds.

A private Rails 8.1 application that follows the guide had a reviewer agent for names. The
reviewer also reported each gap: a concept in the diff that the glossary did not define. Its
definition said that the glossary was incomplete, and it told the reviewer to report each missing
entry. Each such report asked the person who rules on it for a new entry, at each review.

ADR [0023](README.md) already says that a finding from a review is not a consequence on its own.
A gap report is a finding of that kind, and it arrives at every review.

## Decision

**A check does not report a missing entry, because a missing entry is not drift.** Whether a new
concept earns an entry is the writer's decision under the bar, at the time of the change. A
check that reports missing entries makes the documents grow at each review.

The guide still specifies no script and no reviewer. This decision narrows decision 6 of ADR
0018, and it changes nothing else in it. ADR 0018 is accepted, so its text stays as it is. Where
the two disagree, this ADR holds.

## The alternatives that lost

**Let a check report missing entries, and let the person decline each one that fails the bar.**
It lost because each report costs a ruling, and a report presents the entry as owed. The writer
applies the bar at the time of the change, so a second test at the review repeats a decision
that the writer already made.

**Treat a missing entry as drift of kind 4, a standing document that the change made false.** A
document that does not mention a concept states nothing false about it. It lost because the
glossary holds only the words that pass the bar, so an absent word is the expected state.
