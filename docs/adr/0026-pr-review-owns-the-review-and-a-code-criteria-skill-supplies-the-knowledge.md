# 0026 — `pr-review` owns the review, and a `-code-criteria` skill supplies the knowledge

## Context

A private Rails 8.1 application started several review agents for each change: a Ruby
review, a frontend review, and the drift reviews. On 2026-12-08, the `dev-workflow` skills
moved to one final review of the branch before the push, with the `dev-workflow:pr-review`
skill in local mode. That review must also apply the design knowledge of the language
plugins. `pr-review` had seven criteria and none for design. `rails-core` had
`review-ruby-code`, which held a review workflow of its own and the Ruby design knowledge.
`inertia-react` had no review skill. Its review rules sat inside the skills that build the
code.

Two facts of Claude Code shape the design. ADR [0001](README.md) records both.

1. A subagent inherits the whole skill index. So a review that runs in a subagent can find a
   skill of another plugin by its index entry.
2. A skill with `disable-model-invocation` stays out of the index, and no caller except the
   user reaches it.

## Decision

**`pr-review` owns the review process, and a language plugin supplies the knowledge.** A skill
whose name ends in `-code-criteria` is a criteria skill. It matches a diff where its
`description` or `when_to_use` names the language or the framework of a changed file.
`pr-review` loads each criteria skill that matches the diff. It adds an eighth criterion,
**design**, which the criteria skills fill. A criteria skill's security content and its
performance content apply under `pr-review`'s security and performance criteria. A file that
no criteria skill covers gets no design criterion.

**`pr-review` names no criteria skill.** A pointer from `dev-workflow` to another plugin
dangles where that plugin is absent. ADR [0011](README.md) rests on the same fact.

**A criteria skill is model-invocable.** A user-only criteria skill stays out of the index, so
it never loads in the review subagent.

The decision has two instances:

1. **`rails-core:review-ruby-code` became `rails-core:ruby-code-criteria`.** It lost its own
   review workflow: the scope, the tool runs, and the report. It kept the knowledge: the design
   rules (Sandi Metz's rules, SOLID, and the code smells), the Rails patterns, the security
   sinks, test quality, and the codebase patterns. Its `when_to_use` now covers a writer and
   a reviewer of Ruby. It stays in `rails-core` for four reasons:
   - The `rails` agent preloads it while it writes code, so the design rules stop a fault
     before a review sees it.
   - The `security-audit` and `brakeman` skills point at its security checklist, and the
     `rubycritic` skill points at two of its sections.
   - `pr-review`'s criteria have the same names as parts of its content, but the knowledge is
     not the same. Its ten security sinks each have a safe form and a search pattern.
     `pr-review`'s security criterion is one line.
   - It is synced from `el-feo/ai-context`. A file that stays in place keeps its sync record
     true.
2. **`inertia-react` got `inertia-react-code-criteria`.** It is an index, and not a copy. It
   names the rules that a review applies, and it points at the sections that own them in
   `inertia-rails-architecture`, `react-composition`, and `react-performance`. It adds one
   check of its own: the props contract between a controller action and its page. Its index
   entry names a Rails controller action that renders an Inertia page, so a diff that changes
   only the controller still gets the props contract check. No agent preloads it, because the
   `frontend` agent already invokes the skills that it points at.

## The alternatives that lost

**Move the design knowledge into `pr-review`, and delete `review-ruby-code`.** The `rails`
agent then loses the knowledge that it uses while it writes code. Three `rails-core` skills
lose the target of their pointers. And `dev-workflow`, which serves any language, then holds
Ruby knowledge.

**Give `pr-review` a list of criteria skills by language.** That ties a public, generic skill
to these plugins. Each new language then needs an edit to `pr-review`.

**Count any skill whose index entry says "review X" as a criteria skill.** Build skills such as
`inertia-react:inertia-rails-forms` say "build or review", so each of them loads in every
review that touches its subject. That cost is what the final review removes.

**Copy the `inertia-react` rules into the new skill.** A second copy drifts from the first.
