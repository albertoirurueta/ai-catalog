# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`ai-catalog` is a collection of Claude Code Skills — reusable, version-controlled playbooks for common
software engineering workflows, each invoked on demand with a slash command (`/iru-plan`, `/iru-pr-review`, etc.).
There is no application code, no `pom.xml`/`package.json` at the root, and nothing to compile or unit-test
in this repository itself — the deliverable is the skills (and the Antora docs describing them).

## Commands

The only buildable artifact is the Antora documentation site under `docs/`:

```bash
cd docs && npm ci                          # install Antora + extensions (only needed once / after changes)
cd docs && npx antora antora-playbook.yml  # build the site into docs/build/site (gitignored, generated)
cd docs && npx pagefind --site build/site  # write the search index into the built site (replaces Lunr)
cd docs && npm run test:nav && npm run test:nav:site  # nav override unit tests and the built-HTML dead-end check
cd docs && npm i --no-save mermaid@11 jsdom@31 puppeteer@25 && npm run validate:mermaid  # every diagram: static, parse, headless render
```

A green Antora build proves nothing about Mermaid diagrams (the extension only copies them into the page; the browser
renders them), so run `validate:mermaid` after touching any `[mermaid]` block. Rules (label escaping, size limit):
`.claude/skills/iru-setup-antora/reference/mermaid.md`, shared byte-identical by the six Antora documentation skills.
`docs/scripts/mermaid/` is mirrored from `iru-setup-antora` like the rest of `docs/scripts/`.

The documentation build also produces the downloadable zips: the Antora collector (`ext.collector` in `docs/antora.yml`) runs
`tools/build-packages.py`, which writes the catalog and per-plugin zips to `docs/build/packages` (ignored with the rest
of `docs/build/`); the collector adds them to the `ROOT` module's attachments in memory, so nothing lands in
`docs/modules/`. Run it by hand with `python3 tools/build-packages.py --out <dir>`.

The toolchain is pinned exactly in `docs/package.json` and `docs/package-lock.json` (Antora 3.2.2, Pagefind 1.6.0; source
of truth `.claude/skills/iru-setup-antora/reference/toolchain.md`). `docs/node_modules/` is never committed.
`docs/ui-overrides/` and `docs/scripts/` are byte-identical copies from `iru-setup-antora` (enforced by
`catalog-audit.py --check`, `mirrored_directories`).

Nav override decision (measured with `docs/scripts/site-metrics/measure.mjs build/site`): the nav is 58-69% of a typical
skill page (threshold 30%; 219 nav entries, below the 300 threshold; site about 13 MiB), so the slimming nav override
(`nav-tree.hbs`, `nav-item-state.js`) is enabled alongside the Pagefind overrides, with the default knobs. With only two
nav levels the default expand depth removes little (nav about 29 KB per page before and after); revisit if the nav grows.

Nav authoring rules (the nav override depends on them; `iru-generate-skill-docs` and hand edits of `nav.adoc` follow them):

- Every nav entry is an `xref:` link or a text-only group heading **with children**. Never add an empty group heading.
- Nav entries never link to a `#fragment`: it renders as `href="#..."` and the bundle's script then strips every
  `is-active` class and collapses the default-open groups.
- A group renamed in `nav.adoc` that is listed in `site.keys.nav_open_groups` must be renamed there too.
- Prefer a section `index.adoc` link over a text-only heading for a group whose pages should be reachable from other
  sections.
- After any `nav.adoc` change, build and run `cd docs && npm run test:nav:site`.

CI (`.github/workflows/docs.yml`) runs the same build, indexes it with Pagefind and publishes `docs/build/site` to the
`gh-pages` branch on every push to `main`. The skills and agents themselves are checked by the scripts below.

## Checks to run before opening a pull request

The `tools/` scripts guard the skills and agents themselves (see `tools/README.md`); CI runs them in
`.github/workflows/catalog-check.yml`:

```bash
python3 tools/catalog-audit.py --check          # budgets: description size and shape, SKILL.md lines, frontmatter, model tiers, shared files, asset paths
python3 tools/generate-marketplace.py --check   # .claude-plugin/marketplace.json is current (also runs `claude plugin validate` when the CLI is installed)
claude plugin validate .                        # marketplace manifest; also `claude plugin validate .claude/skills`
python3 -m unittest discover -s tools/tests     # tests of the two scripts
```

`pip install pyyaml` is the only dependency. `python3 tools/catalog-audit.py --markdown` prints the full report.

## Conventions

Every skill and agent in this catalog carries an `iru-` prefix (directory name, frontmatter `name`, and every
cross-reference to it) so its slash command can't collide with a same-named skill installed from another
marketplace once both sit side by side in a consuming repository's `.claude/skills/`. Any new skill or agent
added to this catalog must follow the same convention — see
`docs/modules/ROOT/pages/guides/creating-skills-and-agents.adoc`.

Each skill is a single, self-contained `SKILL.md` file: YAML frontmatter with `name` and `description` (the
description is what Claude Code uses to decide when the skill is relevant — it should state the exact
invocation form, e.g. `/iru-check-license` or `/iru-check-license <path-or-glob>`), followed by step-by-step
instructions written for an agent to follow. A skill is adopted by another repository by copying its
directory into that repository's `.claude/skills/` — skills must not assume they're running inside
`ai-catalog` itself (they detect language/platform/tooling at runtime rather than hardcoding it).

Conventions enforced by the tools (`tools/catalog-audit.py --check`):

- **Descriptions** are budgeted: at most 1,024 characters (internal skills target 400), the invocation form within the
  first 200, values quoted in YAML. **Model tiers** (one `model:` per skill, enforced): `haiku` for mechanical gates,
  version bumps and gitignore scaffolds; `sonnet` for coding skills and scaffold/workflow generators; `opus` only for
  `iru-explore`, `iru-plan`, `iru-pr-review` and `iru-issue` (which orchestrates them); the agents pin their own (`iru-gate-runner` and
  `iru-change-summarizer` `haiku`, `iru-isolated-skill-executor` `inherit`, `iru-functional-reviewer` `opus`, `iru-evidence-collector` `sonnet`).
  **Effort tiers** (one `effort:` per skill and agent next to `model:`, allowed `low`, `medium`, `high`; `xhigh` and `max` are
  not used): every `haiku` skill and agent is `low`, `high` is reserved for the allow-lists in the budgets file
  (`iru-plan`, `iru-pr-review`, `iru-functional-definition`, `iru-split-github-issue`, `iru-database-query-review`, agent
  `iru-functional-reviewer`), an `inherit` agent sets none; the audit fails on a missing, disallowed or out-of-tier `effort`.
  A skill's `model` applies only to a typed slash command and to `Agent()` dispatches (pin `model` in the call); an inline
  `Skill()` call keeps the caller's model, but the callee's `effort` lasts for the rest of the turn.
- **Templates**: a skill's embedded file templates live in `.claude/skills/<skill>/templates/<variant>/<path of the
  generated file>`; its `SKILL.md` keeps an index table and tells the agent to read only the variant it needs.
  Guidance goes in `reference/`. Keep all of a skill's files under its own directory so copying it still works.
- **Shared byte-identical files**: files listed under `shared_identical_files` in `tools/catalog-budgets.json` (the
  contracts `ui-contract.md`, `cli-contract.md`, `ui-docs.md`, `accessibility-detection.md`, plus the Antora toolchain
  `reference/toolchain.md`, `ui-overrides/**` and `scripts/**`) exist as one copy per skill that needs them and must stay
  byte-identical (`catalog-audit.py --check` fails on drift); `mirrored_directories` does the same for this repository's
  `docs/ui-overrides/` and `docs/scripts/` against `iru-setup-antora`. Change one, copy it to all.
- **Plugins**: the catalog is also a plugin marketplace, `ai-catalog` (`iru-core` plus one plugin per stack, over the
  unchanged `.claude/` tree). `.claude-plugin/marketplace.json` is generated by `tools/generate-marketplace.py` from
  `tools/plugins.json`: never edit it by hand, and add every new skill or agent to a plugin there.
- **Ticket intake**: every issue or ticket filed by the intake skills (`iru-create-github-issue`, `iru-create-jira-ticket`,
  `iru-draft-github-issue`, `iru-knowledge-to-*`) follows the functional definition (`iru-functional-definition`, reviewed by
  `iru-review-functional-definition` and the `iru-functional-reviewer` agent): Context, Requirements and Acceptance criteria
  including the mandatory documentation criterion `AC-DOC`. The template and checklist are shared byte-identical files.
- **Agent dispatch**: skills dispatch `subagent_type: "iru-gate-runner"` (and the other three agents); installed as a
  plugin the name is `iru-core:iru-gate-runner`, and each caller explains the rule.

## Documentation (`docs/`)

An Antora site (`docs/antora.yml`, `docs/antora-playbook.yml`) with two kinds of pages under
`docs/modules/ROOT/pages/`, which matters because they're maintained differently:

- **Generated**: `index.adoc`, every `skills/*.adoc`, and `agents/*.adoc` are regenerated by the
  `iru-generate-skill-docs` skill (`/iru-generate-skill-docs`) directly from the
  `SKILL.md` files and agent usage actually on disk, including the reference table, dependency graph, and
  purpose groups. Re-run it after adding, removing, or materially changing a skill — hand edits to these
  pages are overwritten on the next run.
- **Hand-maintained**: everything under `guides/` (`claude-md.adoc`, `common-workflows.adoc`,
  `creating-skills-and-agents.adoc`, etc.) is regular prose, edited directly like any other doc.

`nav.adoc` lists every page and must gain an entry when a new skill or guide page is added (the
`iru-generate-skill-docs` skill handles this for generated pages automatically).

`docs/build/` is gitignored — never hand-edit generated site output.

## Where the detail lives

Under `docs/modules/ROOT/pages/guides/`: `catalog-architecture.adoc` (the pipelines, repository bootstrap and shared
inputs, ticket intake, release, the Android reference repository, guidance sources, the UI contract, template
verification and the five custom agents — moved here from this file), `performance-and-token-budget.adoc` (budgets,
model tiers, prompt-cache analysis, before/after numbers), `plugins.adoc` and `packaging-and-distribution.adoc`
(installing the catalog), `creating-skills-and-agents.adoc`, `extending-the-catalog.adoc`, `common-workflows.adoc`,
`building-user-interfaces.adoc`, `rolling-deployments.adoc` and `creating-tickets.adoc`.
