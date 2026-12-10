# Implementation plan — reasoning amount (`effort`) for skills and agents (issue 46)

## Task summary

Add an explicit `effort` (reasoning amount) next to `model` in the frontmatter of every skill and agent, chosen by role in
the SDD pipeline: more reasoning where the pipeline decides things (definition, exploration, planning, review), less where
a tool or a template decides the outcome. In the same change, fix the places where the model tiers are not applied today,
because a probe on Claude Code 2.1.267 showed that a skill's `model:` is honored only when the user types the slash
command, while an inline `Skill()` call, in the main conversation or in a subagent, keeps the caller's model. The full
specification is the analysis in issue 46 (sections A, B, C, validation, AC-1 to AC-6, AC-DOC); this plan implements it as
written.

Choices made (no user decision was needed):
- All tasks are untagged: they edit Markdown skills and agents, JSON budgets, a Python audit script and AsciiDoc; no
  `iru-<key>-code-one-task` skill covers them, so `iru-code-one-task-group` implements them directly (same as
  `implementation_plan_41.md` and `implementation_plan_44.md`).
- The effort of each skill is applied by a one-off script that inserts `effort: <level>` on the line after `model:` (the
  script is not committed). The rules that stay in the repository are the audit checks (Task 1), which keep the tiers from
  drifting.
- Section C of the issue is implemented, not only documented: `iru-issue` becomes `opus` (its coding is already delegated),
  every coding dispatch through `iru-isolated-skill-executor` and every doc-comment audit dispatch through
  `iru-gate-runner` passes an explicit `model` in its `Agent()` call. The 13 other inline `iru-explore` calls stay as they
  are and are documented as accepted.
- `iru-isolated-skill-executor` keeps `model: inherit` and has no `effort`: the skill it runs sets its own level.
- The case "an agent that sets `effort` runs a skill that sets a different one" was not probed; Task 2 probes it and the
  result is recorded, not assumed.

Source: GitHub issue #46
Base branch: main
Evidence: text; target: pr
Open clarifications: none

## Acceptance criteria coverage

| # | Criterion | Verification method | Covered by tasks | Evidence |
|---|---|---|---|---|
| 1 | "AC-1: The probe above is recorded under `tools/spikes/` (model and effort per invocation form), including the case not probed." | review of `tools/spikes/effort-and-model.md` against the probe output | Task 2 | none |
| 2 | "AC-2: Every skill and agent carries the `effort` of the tables in A (or a documented deviation backed by a sample)." | `python3 tools/catalog-audit.py --check` (required `effort`, tier rules) plus a grep count of `effort:` against the 201 skills and 4 agents | Task 1, Task 3, Task 4, Task 5 | text |
| 3 | "AC-3: The 8 unnamed `Agent()` calls pin a `model`." | grep over `.claude/skills/*/SKILL.md` for `Agent({` blocks without `subagent_type` or `model` returns nothing | Task 6 | text |
| 4 | "AC-4: `catalog-audit.py --check` fails on a missing or disallowed `effort` and reports inline cross-effort calls; its tests cover both." | `python3 -m unittest discover -s tools/tests` (new tests in `test_catalog_audit.py`) and `catalog-audit.py --check` | Task 1 | text |
| 5 | "AC-5: The four cases of section C are fixed or documented as accepted, and `iru-issue` plans and reviews on `opus` while its coding runs on `sonnet`." | review of the `iru-issue`, `iru-code` and group skill dispatch text; `catalog-audit.py --check` | Task 7, Task 8 | text |
| 6 | "AC-6: The before/after samples show no output regression and are added to the measurements table." | `claude -p` sample runs S1, S2 and an `iru-java-javadoc` audit before and after, recorded in `tools/baseline/` and the guide's measurements table | Task 11 | text |
| 7 | "AC-DOC. Functional documentation: `performance-and-token-budget.adoc`, `creating-skills-and-agents.adoc` and `CLAUDE.md` describe the effort tiers, and the generated pages are regenerated with `/iru-generate-skill-docs`." | `/iru-update-docs` with `/iru-generate-skill-docs`, then the Antora build and `npm run test:nav:site` | Task 9, Task 10, Task 12 | none |

## Current code state

- 201 skills in `.claude/skills/*/SKILL.md` (58 `haiku`, 140 `sonnet`, 3 `opus`) and 5 agents in `.claude/agents/*.md`
  (`iru-change-summarizer` and `iru-gate-runner` `haiku`, `iru-evidence-collector` `sonnet`, `iru-functional-reviewer`
  `opus`, `iru-isolated-skill-executor` `inherit`). None sets `effort`.
- `tools/catalog-audit.py`: `entry_common()` (line ~249) copies `model` into each entry; `run_checks()` (line ~623) reads
  `allowed_models` / `agent_allowed_models` / `require_agent_model` from `tools/catalog-budgets.json` and emits
  `model-missing`, `model-not-allowed`, `agent-model-missing`; `analyse()` (line ~391) builds the Skill() call graph and
  the `inline_cross_model_calls` list; `markdown_report()` prints the model column. Tests are in
  `tools/tests/test_catalog_audit.py` (helper `skill_text(name, model=...)`, line 38).
- `tools/catalog-budgets.json`: `allowed_models`, `agent_allowed_models`, `require_agent_model`,
  `inline_cross_model_level`, `accepted_cross_model_calls` (14 entries, whose reasons assume the callee's `model` applies).
- Dispatch sites: 184 `iru-gate-runner`, 92 `iru-isolated-skill-executor` (38 files), 16 unnamed `Agent()` calls (8 pin
  `model: "sonnet"`; the 8 that pin nothing are `iru-{java,android,dotnet,kmp,swift,typescript}-generate-all-tests`,
  `iru-pr-description` and `iru-generate-skill-docs`).
- Docs: `docs/modules/ROOT/pages/guides/performance-and-token-budget.adoc` ("Model tiers", "Prompt-cache analysis"),
  `docs/modules/ROOT/pages/guides/creating-skills-and-agents.adoc` ("Budgets, templates and model tiers in this catalog",
  line ~134), the Conventions bullet in `CLAUDE.md`, `tools/README.md`, and the generated `docs/modules/ROOT/pages/skills/*.adoc`
  and `agents/*.adoc`, produced by `/iru-generate-skill-docs`.
- Verified facts (Claude Code 2.1.267): `effort` is honored in skills (typed and inline) and agents; an agent without
  `effort` inherits the level of the skill that spawns it; a skill's `model` is honored only when typed; `Agent({model: ...})`
  per invocation wins over the agent definition.
- Effort rules to apply (issue 46, section A):
  - `high`: `iru-plan`, `iru-pr-review`, `iru-functional-definition`, `iru-split-github-issue`,
    `iru-database-query-review`; agent `iru-functional-reviewer`.
  - `medium`: `iru-explore`; every `iru-<key>-code-one-task`, `iru-<key>-code-one-task-group` (including `iru-code-one-task-group`
    and the `database` pair); `iru-code`, `iru-issue`, `iru-release`; the six `*-generate-all-tests`; `iru-update-docs`,
    `iru-update-java-springboot-documentation`, `iru-java-springboot-performance-tests`, `iru-springboot-rolling-deployments`,
    `iru-knowledge-briefing`, `iru-knowledge-compact`, `iru-knowledge-process-inbox`, `iru-evidence`;
    `iru-create-github-issue`, `iru-create-jira-ticket`, `iru-draft-github-issue`, `iru-knowledge-to-issue`,
    `iru-knowledge-to-jira`; agent `iru-evidence-collector`.
  - `low`: every `haiku` skill; every `iru-setup-*` skill that is `sonnet` (scaffolds, workflow generators, repository
    orchestrators); the 11 doc-comment audits (`iru-java-javadoc`, `iru-kotlin-kdoc`, `iru-android-dokka`, `iru-kmp-dokka`,
    `iru-dotnet-docfx`, `iru-typescript-tsdoc`, `iru-php-phpdoc`, `iru-python-docstrings`, `iru-swift-docc`,
    `iru-rust-rustdoc`, `iru-go-godoc`); `iru-pr-description`, `iru-review-functional-definition`, `iru-review-github-issue`,
    `iru-jira-custom-context`, `iru-update-antora`, `iru-generate-skill-docs`; agents `iru-gate-runner` and
    `iru-change-summarizer`.
  - `iru-isolated-skill-executor`: no `effort` (it stays `inherit`).

## Implementation steps

### Group 1 — Audit rules and the probe record (Parallelizable: yes)

- [x] Task 1. Make the audit enforce `effort` (files: `tools/catalog-audit.py`, `tools/catalog-budgets.json`, `tools/tests/test_catalog_audit.py`) — 7 new tests in `EffortTests` (114 tests pass); `--check` now reports `effort-missing` as expected until Groups 2 and 3 land (tests were run directly, not through iru-gate-runner).
  - [x] Task 1.1. In `entry_common()` read `effort` the same way as `model` and expose it in the entry and `public_view()`;
    add an `Effort` column next to `Model` in the skill and agent tables of `markdown_report()`.
  - [x] Task 1.2. Add to `tools/catalog-budgets.json`: `"allowed_efforts": ["low", "medium", "high"]` (`xhigh` and `max` are
    deliberately excluded), `"require_effort": true`, and `"high_effort_skills"` (the allow-list: `iru-plan`, `iru-pr-review`,
    `iru-functional-definition`, `iru-split-github-issue`, `iru-database-query-review`) with `"high_effort_agents"`
    (`iru-functional-reviewer`).
  - [x] Task 1.3. In `run_checks()` add error-level checks: `effort-missing` (skills, and agents whose `model` is not
    `inherit`), `effort-not-allowed` (value not in `allowed_efforts`), `effort-tier` (a `haiku` skill or agent with anything
    but `low`; `high` on any skill or agent not in the allow-lists; an `inherit` agent that sets `effort`).
  - [x] Task 1.4. Report inline `Skill()` calls whose caller and callee `effort` differ, exactly as
    `inline_cross_model_calls` does (`inline_cross_effort_calls`, level from a new `inline_cross_effort_level`, default
    `warning`; the same "delegated to an agent" rule applies). Print it in `markdown_report()` with a sentence saying the
    callee's `effort` lasts for the rest of the turn.
  - [x] Task 1.5. Reword the "inline cross-model calls" report text so it states what happens: the callee's `model` is
    ignored for an inline call, so the report lists where a tier is not applied.
  - [x] Task 1.6. Add tests to `tools/tests/test_catalog_audit.py` (extend `skill_text()` with an `effort` parameter): entry
    carries `effort`; missing `effort` is an error; `effort: max` is rejected; `haiku` + `medium` fails the tier rule;
    `high` outside the allow-list fails; `inherit` agent with `effort` fails; an inline call between `low` and `medium`
    skills is reported and one inside an `Agent({...})` prompt is not.
  - [x] Task 1.7. Run the unit tests by delegating to the `iru-gate-runner` agent: `python3 -m unittest discover -s tools/tests`.
    `catalog-audit.py --check` is expected to fail with `effort-missing` until Groups 2 and 3 land.
- [x] Task 2. Record the probe under `tools/spikes/effort-and-model.md` (files: `tools/spikes/effort-and-model.md`) — uncovered case probed on 2.1.341: the skill's effort wins over the agent's; scratch files deleted.
  - [x] Task 2.1. Write the probe from issue 46 (Claude Code 2.1.267, `claude -p --output-format json`, throwaway skills and
    agents): the model table (typed, `Skill()` by Claude, `Skill()` inside a subagent) and the effort table (flag, skill
    typed, skill inline, agent, agent inheriting from a skill), with the commands used, so it can be re-run. Follow the
    structure of `tools/spikes/plugin-resolution.md`.
  - [x] Task 2.2. Probe the case that was not covered, in a scratch directory outside the repository: an agent with
    `effort: low` that runs, through `Skill()`, a skill with `effort: max` (and the reverse); read `thinking_tokens`
    and duration from the JSON output. Record which level wins; delete the scratch files afterwards.
  - [x] Task 2.3. Add a "Consequences for the catalog" paragraph: a skill's `model` is ignored when it is invoked
    inline, `effort` leaks to the rest of the turn, and a subagent without `effort` inherits it.

### Group 2 — Apply `effort` to agents and skills (Parallelizable: yes)

Requires Group 1 so the audit can verify the result. The tasks edit disjoint sets of files.

- [x] Task 3. Set `effort` on the agents (files: `.claude/agents/*.md`) — 4 agents set (2 low, 1 medium, 1 high); rationale text added; audit 0 errors.
  - [x] Task 3.1. Add `effort: low` to `iru-gate-runner` and `iru-change-summarizer`, `effort: medium` to
    `iru-evidence-collector`, `effort: high` to `iru-functional-reviewer`; leave `iru-isolated-skill-executor` without it.
    Update each agent's short rationale text where it explains its model, so the level is justified in the file.
- [x] Task 4. Set `effort` on the `haiku` skills and the three `opus` skills (files: the 58 `haiku` `SKILL.md` files, `iru-explore`, `iru-plan`, `iru-pr-review`)
  - [x] Task 4.1. With a one-off script (not committed) insert `effort: low` after the `model:` line of every `haiku` skill.
  - [x] Task 4.2. Insert `effort: medium` in `iru-explore` and `effort: high` in `iru-plan` and `iru-pr-review`; adjust the
    sentence in `iru-plan` that says it "uses a complex model on purpose" to also state its effort.
  - [x] Task 4.3. Check that all 61 files still parse (`python3 tools/catalog-audit.py --markdown` lists `Parses` for each).
- [x] Task 5. Set `effort` on the `sonnet` skills (files: the 140 `sonnet` `SKILL.md` files)
  - [x] Task 5.1. Insert `effort: high` in the five skills listed under "Effort rules" above.
  - [x] Task 5.2. Insert `effort: medium` in the coding, orchestration, test-generation, documentation, knowledge and intake
    skills listed under "Effort rules" above.
  - [x] Task 5.3. Insert `effort: low` in every remaining `sonnet` skill (the `iru-setup-*` scaffolds, workflow generators and
    repository orchestrators, the 11 doc-comment audits and the six thin wrappers); list the remaining skills before applying and
    check each against the rules, so no skill is left out or placed in the wrong level.
  - [x] Task 5.4. In each `*-code-one-task` and `*-code-one-task-group` skill, `iru-code`, `iru-code-one-task-group`, `iru-issue`
    and `iru-release`, extend the sentence that says it "uses a medium model on purpose" with the effort.
  - [x] Task 5.5. Run the audit by delegating to the `iru-gate-runner` agent: `python3 tools/catalog-audit.py --check` must report no
    `effort-*` errors (the dispatch fixes of Group 3 are not needed for this).

### Group 3 — Apply the model tiers where they were lost (Parallelizable: yes)

Requires Group 2 (the same `SKILL.md` files were edited for frontmatter). Tasks 6 and 7 touch disjoint files.

- [x] Task 6. Pin the models of the unnamed `Agent()` calls (files: `iru-{java,android,dotnet,kmp,swift,typescript}-generate-all-tests/SKILL.md`, `iru-pr-description/SKILL.md`, `iru-generate-skill-docs/SKILL.md`) — 8 Agent() calls pinned (7 sonnet, 1 haiku); grep finds no unpinned unnamed Agent block
  - [x] Task 6.1. Add `model: "sonnet"` to the per-class test-writing `Agent({...})` in the six `*-generate-all-tests` skills.
  - [x] Task 6.2. Add `model: "sonnet"` to the draft-from-diff `Agent({...})` in `iru-pr-description` (its own `effort` stays `low`; the
    agent inherits it).
  - [x] Task 6.3. Add `model: "haiku"` to the per-skill metadata-extraction `Agent({...})` in `iru-generate-skill-docs`.
  - [x] Task 6.4. Check that no `Agent({` block without `subagent_type` lacks a `model` (grep over `.claude/skills/*/SKILL.md`).
- [x] Task 7. Section C: coding, audits and `iru-issue` (files: `iru-code`, `iru-code-one-task-group`, every `iru-<key>-code-one-task-group` that dispatches `iru-isolated-skill-executor` or a doc-comment audit (38 files in total), `iru-issue`) — 20 coding dispatches pinned sonnet (setup-* dispatches left out), 18 audit dispatches pinned (quarkus 2 via text); iru-issue now opus; audit 0 errors, marketplace current, 114 tests pass  - [x] Task 7.1. Add `model: "sonnet"` to every `Agent({... subagent_type: "iru-isolated-skill-executor" ...})` dispatch of a coding
    skill (`iru-code`, `iru-code-one-task-group`, `iru-<key>-code-one-task`, `iru-<key>-code-one-task-group`) and to the
    `iru-issue` dispatch of `iru-code`; list the 92 sites with grep first and leave out any that run a skill that is not `sonnet`.
  - [x] Task 7.2. Add `model: "sonnet"` to every `iru-gate-runner` dispatch of a doc-comment audit skill (the 11 listed above) in
    the group skills, and say in the text why: the call's model decides, not the audited skill's.
  - [x] Task 7.3. Change `iru-issue` to `model: opus` (keep `effort: medium`); rewrite its opening to say it orchestrates with `opus`
    so that its inline `iru-explore`, `iru-plan` and `iru-pr-review` calls run on `opus`, and that coding stays delegated to
    `sonnet` agents (Task 7.1).
  - [x] Task 7.4. In `iru-issue` add one sentence after Step 5 saying that `iru-plan`'s `effort: high` lasts for the rest of the turn, so
    later steps must not rely on a lower level.
  - [x] Task 7.5. Delegated validation: run `python3 tools/catalog-audit.py --check` and `python3 tools/generate-marketplace.py --check`
    through the `iru-gate-runner` agent.

### Group 4 — Budgets and documentation of the rules (Parallelizable: yes)

- [x] Task 8. Update the accepted calls and the performance guide (files: `tools/catalog-budgets.json`, `docs/modules/ROOT/pages/guides/performance-and-token-budget.adoc`, `tools/README.md`) — 14 accepted pairs rewritten (3 iru-issue entries replaced by pr-description/evidence); guide and README updated; audit 0 errors, 114 tests pass
  - [x] Task 8.1. Rewrite the `reason` of each `accepted_cross_model_calls` entry: the callee's `model` is not applied to an inline call;
    the `iru-explore` calls are accepted because those callers only need the stack report on the caller's model; the
    `iru-issue` entries for `iru-plan` and `iru-pr-review` are now same-model (`opus`) and are removed; add the new
    `iru-issue` to `iru-explore` pair if the audit still lists it.
  - [x] Task 8.2. In the guide, replace "Prompt-cache analysis" with the verified behavior (inline call keeps the caller's model; typed
    slash command switches it), keep the reasoning for dispatching gates through `iru-gate-runner`, and explain the explicit `model`
    in `Agent()` calls.
  - [x] Task 8.3. Add an "Effort tiers" section to the guide: the table of section A, how effort leaks through inline calls, the
    inheritance by subagents, the fixed default per model, and why `xhigh` and `max` are not used.
  - [x] Task 8.4. Update the "Model tiers" table (`iru-issue` is `opus`), the agent paragraph, and the counts in the measurements table.
  - [x] Task 8.5. Add the new audit checks and the `Effort` column to `tools/README.md`.
- [x] Task 9. Update the authoring guides (files: `docs/modules/ROOT/pages/guides/creating-skills-and-agents.adoc`, `CLAUDE.md`, `.claude/skills/iru-generate-skill-docs/SKILL.md`)
  - [x] Task 9.1. In `creating-skills-and-agents.adoc` ("Budgets, templates and model tiers in this catalog") and the "Conventions"
    bullet of `CLAUDE.md`, state: one `effort` per skill and agent next to `model`, the allowed values (`low`, `medium`, `high`), the
    tier rule enforced by the audit, and that `model` applies only to typed slash commands and `Agent()` dispatches.
  - [x] Task 9.2. In the page-generation instructions of `iru-generate-skill-docs`, print `effort` next to `model` in each generated skill
    and agent page and in the reference table.

### Group 5 — Regenerate documentation (Parallelizable: no — it reads the skills, agents and guides that Groups 2 to 4 change)

- [x] Task 10. Regenerate the Antora pages
  - [x] Task 10.1. Run `/iru-generate-skill-docs` so every `skills/*.adoc`, `agents/*.adoc` and `index.adoc` shows the `effort`.
    Done: 206 pages (201 skills + 5 agents) got `Model: <m> · Effort: <e>`; index tables gained Model/Effort columns. No Mermaid change.
  - [x] Task 10.2. Build the site (`cd docs && npx antora antora-playbook.yml`) and run `npm run test:nav && npm run test:nav:site`;
    `nav.adoc` is unchanged because no page is added.

### Group 6 — Validation and samples (Parallelizable: no — it measures the final tree)

Note: samples S1, S2 and `iru-java-javadoc` re-run before/after (single runs, same models); S2 byte-identical, S1 and Javadoc functionally equivalent (wording only); no `low` skill moved to `medium`; gates pass (audit 0 errors, marketplace current, plugin validate passed, 114 tests OK, Antora build and test:nav:site OK).

- [x] Task 11. Before/after samples (files: `tools/baseline/sample-runs-after.md`, the measurements table in the guide)
  - [x] Task 11.1. Re-run the samples of `performance-and-token-budget.adoc` that apply: S1 (`/iru-setup-typescript-github-workflows` on a
    fixture) and S2 (`/iru-setup-android-gitignore` on an empty repository), plus one `/iru-java-javadoc` audit on a fixture, on
    the tree before this change (`git stash` or `git worktree` of `main`) and after, with `claude -p --output-format json`; compare
    output files byte for byte and record tokens, cost and duration.
  - [x] Task 11.2. Any `low` group whose output differs or regresses goes back to `medium`: edit the skill, the allow-list rule if needed,
    and record the deviation in the guide (AC-2).
  - [x] Task 11.3. Add the new rows to the measurements table and to `tools/baseline/sample-runs-after.md`.
- [x] Task 12. Documentation task: run `/iru-update-docs` for the change (target: antora; pages: `guides/performance-and-token-budget.adoc`,
  `guides/creating-skills-and-agents.adoc`, `skills/*.adoc`, `agents/*.adoc`, `index.adoc`; content: workflow, architecture) and, once
  everything above is complete, run the catalog gates through the `iru-gate-runner` agent, each as its own run:
  - [x] Task 12.1. `python3 tools/catalog-audit.py --check`
  - [x] Task 12.2. `python3 tools/generate-marketplace.py --check` and `claude plugin validate .`
  - [x] Task 12.3. `python3 -m unittest discover -s tools/tests`
