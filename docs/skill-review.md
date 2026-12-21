# Reviewing a skill for weight

This review finds the procedures in a skill that a purpose can replace. A skill gains text with
almost every pass on it, because each finding asks for one more rule. The extra text costs
context each time the skill loads. It can also cause a fault, because a procedure orders the
wrong action in a case that its writer did not foresee.

The test is the first bullet of "House rules for skill content" in `CLAUDE.md`. This file says
how to apply it to a skill that already exists.

## Find the candidates

Read the whole skill, with its reference files. Question each passage that tells the agent how
to decide, and not what the decision is for. The usual forms are an ordered procedure, a list of
numbered states, a defined term, an exemption, a completion check, and a fixed format.

For each one, ask what an agent that knows only the purpose would do:

- **It decides correctly.** Reduce the passage to its purpose and a one-sentence reason.
- **It goes wrong, and the mistake shows.** Reduce the passage too, because the agent or the user
  corrects the mistake.
- **It goes wrong, and nothing shows.** Keep the passage, and make sure that it gives the reason.
- **The passage prevents no mistake that you can name.** Cut it.

A command, an API behavior, or another fact that the agent cannot work out alone is not a
procedure in this sense, so it stays. The skills of `rails-core` and `inertia-react` are mostly
such facts, so expect fewer candidates there.

## Find out why a passage exists

Look before you propose a change to a passage, because text that a test or a real failure put
there looks the same as text that a writer designed in advance. The reason can be in
`git log -p` of the file, in `docs/adr/`, or in the skill's section of
`docs/upstream-divergences/`. Text with a test or a failure behind it stays, unless a shorter
form still prevents that failure.

## Report before you edit

Give the maintainer a verdict for each candidate: keep, reduce, or cut. Include the mistake that
the passage prevents, and the new wording where the verdict is to reduce. The maintainer decides,
because a cut that removes a needed passage shows no sign of it later.

Use one reader, and not a set of review agents. A review agent tends to return many findings, and
each finding asks for more text.

## Check the result

Compare the new text with the old text first. A purpose can admit a case that the old procedure
excluded, and nobody listed that case as a change. For example, a shorter test for which
directories a skill can reuse also admitted the directories that the skill must delete.

Run one small blind test of a skill whose behavior could change: give an agent the new text and
a few realistic cases, with no word on what you changed. A full run of the skill costs much more
and tests little more of the edit.

The agent will also list the places where it had to guess. Act only on a guess that turned out
wrong, and look first for a purpose that covers it.
