---
name: inertia-react-code-criteria
description: Criteria for a review of Inertia and React code — an index of the rules in three inertia-react skills that a review applies, and a check of the props contract between a controller action and its page.
when_to_use: >-
  Use when you review React components, TypeScript `.tsx` pages, or a Rails controller
  action that renders an Inertia page with `render inertia:`. To write that code, use the
  inertia-react skills that this one points at.
metadata:
  upstream_repo: none
  origin: >-
    Written here, so that a review of Inertia and React code loads its criteria without
    the skills that build the code. It names the rules that three skills of this plugin
    own, and it adds the props contract check.
  synced: 2026-12-08
  verified_against: inertia_rails 3.22.0
  verification_method: >-
    The third point of the props contract rests on `lib/inertia_rails/props_resolver.rb`,
    line 231, which leaves each deferred prop and each optional prop out of the first
    render.
---

# Inertia and React Code Criteria

These criteria hold for a review of Inertia and React code: a page component, a React
component, and a Rails controller action that renders an Inertia page. Each rule in the
first section belongs to another skill of this plugin, which holds its reason and its
examples. This skill names the rules, and it adds one check of its own: the props contract.

## The rules that a review applies

Invoke a skill below only where the diff touches its subject. Then apply the section that
this list names.

- **Where data and state live.** The `inertia-react:inertia-rails-architecture` skill, its
  "Rules (by impact)" section. Apply it to each page component and to each controller action
  that renders one. A broken rule is a design finding, except rule 2. Rule 2 gates access in
  the controller, so a broken rule 2 is a security finding.
- **A component's API and its state.** The `inertia-react:react-composition` skill, its
  "1. Component Architecture" and "2. State Management" sections. Apply them to each React
  component. A broken rule is a design finding.
- **A component's imports and its promises.** The `inertia-react:react-performance` skill,
  its "1. Bundle Size Optimization" and "5. Eliminating Waterfalls" sections. Read the rule
  file of a rule only where the diff matches that rule. A broken rule is a performance
  finding.

## The props contract

The props contract is the agreement between a controller action and the page that it
renders: the prop keys, and the type behind each key. Check it for each changed controller
action that calls `render inertia:`, and for each changed page component. Read the other
side too, even where the diff leaves it unchanged, because a break shows only when both
sides are read.

1. **Each key that the page's `Props` type names arrives.** It comes from the action's
   `render inertia:` hash, or from `inertia_share`. Its type agrees with the value that the
   action sends, such as the columns of an `as_json(only: [...])` call. TypeScript cannot see
   the Ruby side, so a missing key or a wrong type compiles, and the page fails only at run
   time. A break is a correctness finding.
2. **Each key that the action sends is a key that the page reads.** Every prop reaches the
   browser: the initial page object is part of the HTML document, and a deferred prop arrives
   in a JSON response. So a user can read each prop. A key that the page never reads is a
   performance finding. Where that key carries data that this user may not see, such as
   another user's email or a password digest, it is a security finding.
3. **A key that `InertiaRails.defer` or `InertiaRails.optional` wraps is optional in the
   `Props` type.** The type marks it `key?:`, or its type includes `undefined`. The first
   render leaves both kinds of prop out. A page that reads such a key as always present
   fails on the first render. A break is a correctness finding.
