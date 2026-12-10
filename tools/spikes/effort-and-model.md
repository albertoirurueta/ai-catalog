# Effort and model per invocation form

Throwaway experiment (issue #46, Task 2) run outside the repository, in a scratch repository with throwaway skills and
agents. Questions: (1) is a skill's `model:` applied when the skill is not typed as a slash command, and (2) is `effort:`
honoured in skills and agents, and how does it propagate?

- Claude Code version: **2.1.267** for the model and effort tables (issue #46 analysis, 2026-12-10); the uncovered case
  (agent and skill with different `effort`) was probed afterwards on **2.1.341**.
- Method: `claude -p --output-format json`, one run per case, reading `modelUsage` and the thinking and output token
  counts and `duration_ms` from the JSON. The effort puzzle is a counting problem with a known answer; every answer was
  correct.

## Summary of answers

| # | Question | Outcome |
|---|---|---|
| (a) | Is a skill's `model:` applied when the user types `/skill`? | **Yes.** |
| (b) | ... when Claude runs it with `Skill()` in the main conversation? | **No**, the session's model is kept. |
| (c) | ... when `Skill()` is called inside a subagent? | **No**, the agent's model is kept. |
| (d) | Is `effort:` honoured in a skill (typed and inline) and in an agent? | **Yes**, in all three forms. |
| (e) | Does an agent without `effort` inherit one? | **Yes**: the level of the turn (session or the skill that spawns it). |
| (f) | Per-call `Agent({model})` versus the agent definition's `model` | The per-invocation value wins. |
| (g) | An agent that sets `effort` runs a skill that sets another | **The skill's level wins** (probed, see below). |

## Model

Skill `model: haiku`, sonnet session.

| Case | Model that ran |
|---|---|
| Typed `/skill` | haiku only |
| `Skill()` invoked by Claude | sonnet only |
| `Skill()` invoked inside a subagent (sonnet agent, sonnet session) | sonnet only |

## Effort

Same counting puzzle, `sonnet`, one run per cell.

| Case | `low` | `max` |
|---|---|---|
| Control: `--effort` flag | 231 thinking tokens, 3.2 s | 2,229, 15.4 s |
| Skill `effort`, typed | 134, 3.5 s | 2,560, 17.9 s |
| Skill `effort`, invoked with `Skill()` | 110, 4.1 s | 1,450, 12.6 s |
| Agent `effort` (session at `low`) | 809 output tokens in total, 8.0 s | 2,535, 17.4 s |
| Agent with no `effort` (session at `low`) | 715 output tokens when spawned from the plain session, 7.1 s | 2,795, 20.3 s when spawned by a skill with `effort: max` |

## Not covered by the first probe: agent `effort` versus skill `effort`

Scratch directory outside the repository (`.../scratchpad/effort-probe`, deleted afterwards): skills `probe-low` and
`probe-max` (`model: sonnet`, the puzzle "how many integers from 1 to 3000 have a digit sum divisible by 7 and contain a
digit 3", answer 120), agents `agent-low` and `agent-max` that only call the skill they are told to. `thinking tokens` is
the sum of `thinkingTokens` in `modelUsage` (agent and skill together, the JSON does not separate them).

| Case | Thinking tokens | Duration |
|---|---|---|
| Control: typed `/probe-low` | 1,840 | 12.0 s |
| Control: typed `/probe-max` | 5,779 | 35.5 s |
| `agent-low` runs `Skill(probe-max)` (run 1 / run 2) | 4,755 / 4,859 | 32.5 s / 33.1 s |
| `agent-max` runs `Skill(probe-low)` (run 1 / run 2) | 2,674 / 2,107 | 20.9 s / 16.4 s |

Reading: **the skill's `effort` wins over the agent's**, in both directions. `agent-low` with a `max` skill behaves like
`max` (about 4.8k tokens, 33 s, against 5.8k and 35 s typed); `agent-max` with a `low` skill stays near `low` (2.1k to
2.7k tokens, 16 to 21 s, against 1.8k and 12 s typed; the extra is the agent's own turn). Two runs per direction on a
different Claude Code version than the first tables, so treat it as strong evidence rather than proof. A first attempt with an easy puzzle (a
range to 300) gave 100 to 134 thinking tokens in every cell and could not discriminate; the puzzle must be hard enough
for `max` to think visibly more than `low`.

## Consequences for the catalog

- A skill's `model` is **ignored when the skill is invoked inline** (`Skill()` in the main conversation or in a subagent):
  it applies only to a typed slash command. The model that runs is the caller's, so the model tier of a callee is not
  applied by an inline call; set the model explicitly in the `Agent({... model: ...})` call that dispatches the work.
- A skill's `effort` **lasts for the rest of the turn**, so an inline call leaves the caller running at the callee's
  level (for example `iru-issue` calling `iru-plan` stays at `high` for the later steps). Callers must not rely on their
  own level after an inline call; the audit reports inline calls between skills with a different `effort`.
- A **subagent without `effort` inherits the level of the turn** that spawns it, including one set by a skill, so agents
  that must stay cheap (`iru-gate-runner`, `iru-change-summarizer`) have to pin `effort: low`. An `inherit` agent
  (`iru-isolated-skill-executor`) sets none, because the skill it runs sets its own level, and that level wins over the
  agent's.

- A typed skill's `model` and `effort` **last only for that turn**. If the skill stops and the user replies in chat, the
  following turn runs on the session's model and effort (observed while running `/iru-issue 46`; an `AskUserQuestion`
  answer stays inside the turn). A pipeline skill therefore keeps its tier only while it does not hand the turn back.

## Re-running the checks

```bash
D="$(mktemp -d)"; cd "$D"; git init -q .
mkdir -p .claude/skills/probe-max .claude/skills/probe-low .claude/agents
Q='Count how many integers from 1 to 3000 have a digit sum divisible by 7 and contain at least one digit 3 in decimal. Work it out carefully step by step without using any tools, and answer with just the number.'
for k in max low; do
  printf -- "---\nname: probe-$k\ndescription: \"Probe skill. Invoke as /probe-$k.\"\nmodel: sonnet\neffort: $k\n---\n$Q\n" > .claude/skills/probe-$k/SKILL.md
  printf -- "---\nname: agent-$k\ndescription: \"Probe agent.\"\nmodel: sonnet\neffort: $k\n---\nCall the Skill tool exactly as instructed and reply with the number.\n" > .claude/agents/agent-$k.md
done
P=(claude -p --output-format json --model sonnet --permission-mode acceptEdits --allowedTools=Skill,Agent)
"${P[@]}" '/probe-max' > typed-max.json
"${P[@]}" '/probe-low' > typed-low.json
"${P[@]}" 'Use the Agent tool with subagent_type "agent-low" and prompt "Call the Skill tool with skill probe-max and reply with the number." Reply with the number only.' > agent-low-skill-max.json
"${P[@]}" 'Use the Agent tool with subagent_type "agent-max" and prompt "Call the Skill tool with skill probe-low and reply with the number." Reply with the number only.' > agent-max-skill-low.json
# thinking tokens and duration per run
python3 -c "
import json,sys
for f in sys.argv[1:]:
    d=json.load(open(f)); m=d['modelUsage'].values()
    print(f, d['duration_ms'], sum(x.get('thinkingTokens',0) for x in m), d['result'][:30])" *.json
# model cases: set 'model: haiku' in a probe skill and compare the keys of modelUsage for typed vs Skill() runs
cd - && rm -rf "$D"
```
