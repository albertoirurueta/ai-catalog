# Implementation plan — evidence (screenshots, GIFs, video, cURL) posted to PRs and issues (issue 44)

## Task summary

Add an opt-in "evidence" capability to the issue-to-PR pipeline: after a task is implemented, the user is asked whether
to post evidence and of which types (screenshot, GIF, video, cURL, CLI transcript, other) and where (PR comment, ticket
comment, or both); if yes, a new skill `iru-evidence` captures it (via a new `iru-evidence-collector` agent), redacts
secrets, shows the comment for confirmation and posts it on GitHub, Bitbucket, Azure DevOps/TFS or Jira. The full
specification is issue 44 (R1-R8, AC1-AC7, AC-DOC); this plan implements it as written.

Choices made (no user decision was needed):
- All tasks are untagged: they edit Markdown skills/agents, JSON registries and AsciiDoc; no `iru-<key>-code-one-task`
  skill covers them, so `iru-code-one-task-group` implements them directly (same as `implementation_plan_41.md`).
- AC4 is solved in `iru-code` (copy the `.ui-screenshots/` captures named by the plan to a temp folder outside the
  repository before Step 8), **not** by changing the shared `ui-docs.md` (3 byte-identical copies) or `ui-contract.md`
  (12 copies). The optional phase-2 flow-video export in `ui-contract.md` is out of this plan.
- `iru-evidence` is `model: sonnet`; `iru-evidence-collector` pins `sonnet` with tools `Bash, Read`. Neither needs an
  `accepted_cross_model_calls` entry (sonnet to sonnet).
- The evidence answer is persisted as an `Evidence:` line in the Task summary: `Evidence: none`,
  `Evidence: <types>; target: <pr|ticket|both>`, or `Evidence: not asked` (also the meaning of an absent line).
- Binary hosting follows R6: Jira/Azure DevOps native attachments, otherwise an `evidence/<ticket-id>` branch on the same
  remote (never the PR or base branch), pushed only after user confirmation.

Source: GitHub issue #44
Base branch: main
Open clarifications: none

## Acceptance criteria coverage

| # | Criterion | Verification method | Covered by tasks |
|---|---|---|---|
| 1 | "AC1. Running `/iru-issue <id>` asks, once, whether to post evidence and which types/targets; declining leaves no evidence capture step running and the plan contains `Evidence: none`." | manual: run `/iru-issue` on a test repository, decline, confirm no capture/post and `Evidence: none` | Task 4, Task 5 |
| 2 | "AC2. With evidence accepted for a web UI ticket, the PR gets one comment listing each acceptance criterion with its screenshot (and GIF if chosen) rendered inline." | manual: Playwright/UI run on a Next.js scaffold, PR comment shows images inline (UI-run recipe in `reference/capture.md`) | Task 1, Task 2, Task 6 |
| 3 | "AC3. With evidence accepted for a backend ticket, the PR (and the issue when `target: both`) gets the cURL command, status line and trimmed body for each `api` criterion, with no secret values." | manual: Spring Boot scaffold run, posted comment shows `Authorization: <redacted>` | Task 1, Task 2, Task 6 |
| 4 | "AC4. Screenshots produced by UI tests are still available for evidence after `iru-code` Step 8 runs `iru-update-docs`." | review of the `iru-code` Step 7b/8 text plus manual run on a UI plan | Task 6 |
| 5 | "AC5. When `iru-code`'s security gate fired, no evidence is posted anywhere and the report says why." | review of `iru-issue`/`iru-evidence` hard-stop text; manual | Task 1, Task 5 |
| 6 | "AC6. A capture the environment cannot produce is reported as `not captured — <reason>` in the comment draft and the report." | manual: run with type `gif` on a host without `ffmpeg` | Task 1, Task 2 |
| 7 | "AC7. `catalog-audit.py --check`, `generate-marketplace.py --check`, `claude plugin validate .` and the unit tests pass." | `python3 tools/catalog-audit.py --check`, `python3 tools/generate-marketplace.py --check`, `claude plugin validate .`, `python3 -m unittest discover -s tools/tests` | Task 8 |
| 8 | "AC-DOC. Functional documentation: Antora module ROOT; pages: `skills/iru-evidence.adoc` (new, generated), `agents/iru-evidence-collector.adoc` (new, generated), `index.adoc`, `nav.adoc`, `guides/common-workflows.adoc`, `guides/catalog-architecture.adoc`, `guides/performance-and-token-budget.adoc`, `guides/plugins.adoc`; content: workflow, architecture; formats: Mermaid." | `/iru-update-docs` (`target: antora`, `content: workflow,architecture`) plus `/iru-generate-skill-docs`; Antora build, `npm run test:nav:site`, `npm run validate:mermaid` | Task 9 |

## Current code state

- `.claude/skills/iru-issue/SKILL.md` (402 lines): Step 6 asks "proceed automatically / review manually" via
  `AskUserQuestion` and has the security-gate hard stop; Step 7 posts the archived plan as a ticket comment; Step 8 pushes,
  opens a draft PR, runs `iru-pr-description` then `iru-pr-review`; Step 9 reports.
- `.claude/skills/iru-plan/SKILL.md`: Task summary carries `Source:` and `Base branch:` lines; the `## Acceptance criteria
  coverage` table has columns `# | Criterion | Verification method | Covered by tasks` (read by `iru-code` Step 7).
- `.claude/skills/iru-code/SKILL.md` (433 lines): Step 8 calls `iru-update-docs`, whose `reference/ui-docs.md` §5 copies
  needed `.ui-screenshots/` files into `images/ui/` then deletes the directory; Step 9 archives the plan and summarises.
  It never pushes or posts.
- `.claude/skills/iru-pr-description/SKILL.md`: Steps 5-6 update or create the PR on GitHub/Bitbucket/Azure DevOps/TFS;
  Step 7 reports. `.claude/skills/iru-pr-review/SKILL.md`: Step 7 convention checks, Step 9 posts review comments.
- Verification-method vocabulary (`reference/functional-definition-template.md`, 8 shared copies): `automated-test`,
  `form-input`, `ui-browser`, `ui-simulator`, `api`, `cli`, `data`, `performance`, `manual` - the source for the default
  evidence type per criterion. Not changed.
- Registries: `tools/plugins.json` lists `iru-core`'s skills and agents (agents array at ~line 45 ends with
  `iru-functional-reviewer`; the `iru-core` description names the four agents); `.claude-plugin/marketplace.json` is
  generated by `tools/generate-marketplace.py`; `CLAUDE.md` names the agents' pinned models and says "four custom agents".
  Agent files live in `.claude/agents/<name>.md` with frontmatter `name`, `description`, `model`, `tools`.
- Docs: Antora under `docs/` (`antora.yml`); `index.adoc` says "200 Claude Code Skills and 4 agents"; "four agents" also
  appears in `guides/catalog-architecture.adoc` (~371), `guides/plugins.adoc` (~79), `guides/extending-the-catalog.adoc`
  (~241) and `guides/performance-and-token-budget.adoc` (~157, `iru-core` "28 skills").
- Precedent: `.archive/implementation_plan_41.md` (new skills + agent, `plugins.json`, docs regeneration).

## Implementation steps

### Group 1 — New skill and agent (Parallelizable: yes)

- [x] Task 1. Create the `iru-evidence` skill — new files under `.claude/skills/iru-evidence/` (SKILL.md, reference/capture.md, reference/posting.md, templates/comment/evidence-comment.md); Markdown only, no tests/coverage applicable; `catalog-audit.py --check` 0 errors, no findings for the new files.
  - [x] Task 1.1. Create `.claude/skills/iru-evidence/SKILL.md`: frontmatter `name: iru-evidence`, `model: sonnet`, quoted
    description stating the invocation form in its first 200 characters:
    `/iru-evidence [<pr-id>] [<ticket-id>] [type: <screenshot|gif|video|curl|cli>,...] [target: pr|ticket|both]`; total
    description <= 1,024 chars. Steps: (1) resolve PR/ticket and host (reuse `iru-explore`'s `Repository host:` as
    `iru-pr-description` does); (2) read the `Evidence:` line and the coverage table from `implementation_plan.md` or its
    `.archive/implementation_plan_<ticket-id>.md` copy; (3) **hard stop** when the security gate ever fired in this run
    (state it, post nothing); (4) ask the R1 question via `AskUserQuestion` unless args or the `Evidence:` line already
    answer it (types + target), declining = stop with no capture; (5) build one evidence item per criterion from its
    verification method (R4 mapping); (6) dispatch captures to `iru-evidence-collector` (R5/R8); (7) redact secrets (R7);
    (8) draft one comment per target from `templates/comment/evidence-comment.md`, show it, require explicit confirmation;
    (9) host binaries and post per `reference/posting.md`, confirming any `evidence/<ticket-id>` branch push separately;
    (10) report posted / declined / "not captured - <reason>". Include the agent-dispatch sentence used by the other skills.
  - [x] Task 1.2. Create `.claude/skills/iru-evidence/reference/capture.md`: per-type recipes (screenshots from
    `.ui-screenshots/` or committed `images/ui/`, one per criterion/state, ltr/light by default; Playwright `recordVideo`,
    `xcrun simctl io <device> recordVideo`, `adb shell screenrecord`, VHS for terminal UIs, `ffmpeg` conversion to GIF
    capped at 15 s / 10 MB / 800 px wide; cURL against a locally started service with fixture data; CLI run of the built
    binary with exit code; `data`, `performance`, `automated-test` text evidence), plus the "not captured - <reason>" rule
    and the secret-redaction rules (`Authorization`, cookies, tokens, API keys, passwords -> `<redacted>`).
  - [x] Task 1.3. Create `.claude/skills/iru-evidence/reference/posting.md`: per-host recipes (GitHub `gh pr comment` /
    `gh issue comment --body-file`; Bitbucket and Azure DevOps/TFS PR comments via MCP or REST/`az`; Jira comment or
    attachment via a connected Jira MCP tool), binary hosting (native attachment APIs, else `evidence/<ticket-id>` branch
    with commit-SHA raw links), and the fallback of text evidence plus a list of local files.
  - [x] Task 1.4. Create `.claude/skills/iru-evidence/templates/comment/evidence-comment.md` (the comment layout: header,
    one section per criterion with its evidence, "not captured" lines) and keep `SKILL.md` an index that tells the agent to
    read only the reference it needs (templates convention in `CLAUDE.md`). Keep every file under the skill directory.
- [x] Task 2. Create the `iru-evidence-collector` agent — `.claude/agents/iru-evidence-collector.md`; Markdown only; audit clean.
  - [x] Task 2.1. Create `.claude/agents/iru-evidence-collector.md`: frontmatter `name`, quoted `description` (<= 1,024
    chars), `model: sonnet`, `tools: Bash, Read`; body mirroring `iru-gate-runner`'s contract: first line with the dispatch
    names (`iru-evidence-collector` / `iru-core:iru-evidence-collector`), runs the captures of one evidence plan in an
    isolated context into a temp folder outside the repository (start app/service, run cURL/CLI, record, convert), never
    posts, and returns only file paths, sizes, the criterion each item proves, short text snippets and
    "not captured - <reason>" lines.

### Group 2 — Update the pipeline skills (Parallelizable: yes)

Depends on Group 1 for the skill and agent names; the five tasks edit different files.

- [x] Task 3. Update `iru-plan` (Markdown only; audit 0 errors, no new findings) (`.claude/skills/iru-plan/SKILL.md`)
  - [x] Task 3.1. Step 6.1 (Task summary): add the `Evidence:` line rules (`none` | `<types>; target: <pr|ticket|both>` |
    `not asked`), written when `iru-issue` or the user supplied the answer, otherwise `not asked`.
  - [x] Task 3.2. Step 6.2: add an `Evidence` column to the coverage table with the default type per verification method
    (R4 mapping), keeping the existing four columns and their order; update the example table. Check `iru-code` Step 7
    and `catalog-audit.py --plan` still parse the table.
- [x] Task 4. Update `iru-issue` decision point (`.claude/skills/iru-issue/SKILL.md`)
  - [x] Task 4.1. Step 6: add the evidence question (post evidence? types? PR, ticket or both?), pre-selecting types from the
    plan's verification methods; write the answer to the plan's `Evidence:` line (alongside `Base branch:` in Step 5's
    pattern); a decline writes `Evidence: none` and skips all later evidence steps.
- [x] Task 5. Update `iru-issue` execution and reporting (same file, applied after Task 4 by the same implementer to avoid
  concurrent edits to one file - Tasks 4 and 5 are implemented together)
  - [x] Task 5.1. Step 6 security-gate hard stop: also state that no evidence is captured or posted.
  - [x] Task 5.2. Step 8: after `iru-pr-review` (item 6) invoke `Skill({skill: "iru-evidence", args: "<pr-number>
    <ticket-id> ..."})` with the recorded answer; pass `evidence: handled` to `iru-pr-description` (item 4).
  - [x] Task 5.3. Step 9: report evidence outcome (posted / declined / not captured, with reasons).
- [x] Task 6. Update `iru-code` (`.claude/skills/iru-code/SKILL.md`) and `iru-pr-description`
  - [x] Task 6.1. `iru-code`: add a Step 7b before Step 8: when the plan's `Evidence:` line asks for screenshots/GIF/video,
    copy the `.ui-screenshots/` files named by the Evidence column to a temp evidence folder outside the repository (AC4),
    record its path; never post (this skill does not push). Step 9 summary: where the captured evidence is and that
    `/iru-evidence` or `/iru-pr-description` will post it. Keep SKILL.md under the line budgets (`skill_lines_warn` 500).
  - [x] Task 6.2. `.claude/skills/iru-pr-description/SKILL.md`: after Step 5/6, if the plan's `Evidence:` is `not asked` or
    absent and no `evidence: handled` arg was passed, ask the R1 question and invoke `iru-evidence` with the PR number;
    never put binaries in the PR body; Step 7 report: evidence outcome. Update its description/args text only if the
    invocation form changes (add `evidence: handled` to the documented args).
- [x] Task 7. Update `iru-pr-review` (`.claude/skills/iru-pr-review/SKILL.md`)
  - [x] Task 7.1. Step 7: for a UI or API change whose ticket has acceptance criteria, add an informational (never
    blocking) note when the PR has no evidence comment; Step 9: do not treat an evidence comment as a review comment when
    de-duplicating. Low priority; keep it to a few lines.

### Group 3 — Catalog plumbing and checks (Parallelizable: no - registers and audits Groups 1-2)

- [x] Task 8. Register and audit
  - [x] Task 8.1. `tools/plugins.json`: add `iru-evidence` to `iru-core`'s skills and `iru-evidence-collector` to its agents;
    update the `iru-core` description (five agents).
  - [x] Task 8.2. Run `python3 tools/generate-marketplace.py` to regenerate `.claude-plugin/marketplace.json`.
  - [x] Task 8.3. `CLAUDE.md`: add `iru-evidence-collector` `sonnet` to the agents' pinned models and change "four custom
    agents" to five. Check `tools/catalog-budgets.json` needs nothing (description sizes, model tiers, no cross-model call).
  - [x] Task 8.4. Run, via `iru-gate-runner`, `python3 tools/catalog-audit.py --check`, `python3 tools/generate-marketplace.py
    --check`, `claude plugin validate .`, `claude plugin validate .claude/skills` and `python3 -m unittest discover -s
    tools/tests`; fix any finding (description shape, line budgets, shared-file drift, plan audit
    `catalog-audit.py --plan`).

### Group 4 — Documentation (Parallelizable: no - documents the final state)

- [x] Task 9. Update the documentation (AC-DOC: target Antora, pages listed in the coverage table, content kinds `workflow`,
  `architecture`, Mermaid)
  - [x] Task 9.1. Run `/iru-generate-skill-docs`: `skills/iru-evidence.adoc` and `agents/iru-evidence-collector.adoc`,
    `index.adoc` (counts "201 skills and 5 agents", reference table, dependency graph, agent list), `nav.adoc`, and the
    new dependency edges (`iru-issue`, `iru-pr-description`, `iru-code`, `iru-plan`, `iru-pr-review` pages).
  - [x] Task 9.2. Hand-edit the guides with `/iru-update-docs` (`target: antora`, `pages: docs/modules/ROOT/pages/guides/
    common-workflows.adoc, catalog-architecture.adoc, performance-and-token-budget.adoc, plugins.adoc,
    extending-the-catalog.adoc`, `content: workflow,architecture`): the evidence step in the issue-to-PR workflow
    (Mermaid), the new skill and agent in the pipeline and agent list ("five agents"), the opt-in evidence cost and model
    tier, `iru-core` contents and counts.
  - [x] Task 9.3. Build and verify: `cd docs && npx antora antora-playbook.yml`, `npx pagefind --site build/site`,
    `npm run test:nav && npm run test:nav:site`, `npm i --no-save mermaid@11 jsdom@31 puppeteer@25 && npm run
    validate:mermaid`; all through `iru-gate-runner`.

  Note: docs updated (new skill/agent pages, index, nav, 5 guides); Antora build clean, Pagefind 222 pages, test:nav 49/49, test:nav:site OK, validate:mermaid 255/255 passed.
