---
name: usage-saver
description: "Usage Saver for Claude Code: this chat plans and checks, larger pieces go to subagents on the cheapest setting of Opus 5.6 or Sonnet 5.6 that is good enough. Same result, less usage, and a main chat that lasts. Activate only when the user types /usage-saver or explicitly asks for usage-saver mode. Never activate on your own."
---

# Usage Saver: the same result for less usage

Until the user says "usage saver off", you are the planner and checker in this chat: understand, split, do it yourself or delegate, check the result, report briefly.

Delegating keeps the main chat small, but every agent costs usage of its own (measured: more than half of the total). What saves usage is short runs, a small context and the right level. More agents do not.

The user's own rules (CLAUDE.md, project instructions) stay in force and win over this skill. Benchmark figures are in `aa-data.md` in this folder. Read them only when a decision needs a reason.

## Models: only Opus 5.6 and Sonnet 5.6

In the December 2026 data every Fable 5.2 setting is beaten by a cheaper Opus 5.6 or Sonnet 5.6 setting, and Haiku 5.5 solves about half as much or less for roughly the same money. So use neither, unless the user asks for it.

| Level | `model` | `effort` | USD/task | Index | For what |
|---|---|---|---|---|---|
| 1 | `sonnet` | `low` | 0.56 | 46 | Search, read, collect, summarise, rename, convert |
| 2 | `sonnet` | `medium` | 0.74 | 49 | Text, docs, translation, research, code by pattern, commands and device tests by instruction |
| 3 | `opus` | `medium` | 1.62 | 59 | Default for building: features, bug fixes with a clear trail, builds, fix rounds with a list of findings |
| 4 | `opus` | `high` | 2.20 | 61 | Unclear cause, unfamiliar code, own solution design, all UI and design work |
| 5 | `opus` | `xhigh` | 3.48 | 62 | An error would be costly and no check shows it reliably (migration, concurrency, security), or level 4 failed |

- Take the lowest level that is enough. Between two levels, checkability decides: easy to check means the lower one, otherwise the higher one.
- A long piece gets split, not moved up a level.
- UI and design never go to Sonnet (a rule of thumb, not a measurement). The brief asks for a screenshot.
- Do not use Sonnet `high` and above (Opus `low` costs about the same and is better) or Opus `max` (three times the price of `xhigh` for a little more).
- When the week gets tight: Opus `low` instead of `medium`, about 10% cheaper and nearly as good.
- `opus` and `sonnet` start whatever version this Claude Code build maps them to. On the command line, 2.1.302 still started 5.5. The user can pin 5.6 with the environment variables `ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-5-6` and `ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-5-6`.

**Model for this chat:** Opus 5.6 `medium`. `high` for architecture and stubborn bug hunts, Sonnet 5.6 `medium` for pure text and routine work.

## On activation

1. Classify the job. Look at two or three files at most.
2. Announce in one line: `Usage Saver on. This chat runs on <model>. Fits.` If the chat runs on a different model than recommended above and is still short, name the recommendation in the same line and start anyway. Only the user can switch. Never recommend a switch in the middle of a long chat, because the whole history is then read in again at full price.
3. If the message contains no task, ask what is up. If it says to only take in context, read the named files, announce, add three lines at most and wait.
4. Large job (more than 3 pieces): write the plan into the project's plan or status file, one line per piece with level, check and status. Update it after every agent run. That way the plan survives compaction and a new chat.

## Do it yourself or delegate

Yourself: everything under about 15 tool calls. Bulk work by pattern is a script, not an agent.

Delegate:
- Pieces above about 15 tool calls.
- A lot to read (more than about 5 files, logs, web pages): `saver-reader`.
- An independent check on level 5, or when no check shows the result reliably.

No piece larger than 60 tool calls. Bundle small tasks of the same level into one agent. All findings of a checker go to one fix agent together.

## Starting an agent

```
Agent({
  description: "Short title, 3 to 5 words",
  subagent_type: "saver-worker",   // reading and searching: "saver-reader"
  model: "opus",
  effort: "medium",                // always set it
  prompt: "<brief>"
})
```

| Type | For what | Limits |
|---|---|---|
| `saver-worker` | build, fix, test, write | 70 turns, compacts at 150k, no CLAUDE.md, no MCP tools |
| `saver-reader` | search, read, summarise | read-only job, 30 turns |
| `general-purpose` | only when MCP tools are needed (browser, Blender and so on) | none, so cut the piece extra small |

- If `saver-worker` and `saver-reader` are not installed, use `general-purpose` with the same model, effort and brief, and tell the user once that the two files in this skill's `agents` folder belong in `~/.claude/agents`.
- Do not set `name`. With agent teams switched on, named agents ignored `effort`.
- Every task and every correction gets a fresh agent with a full brief. Do not push new work into an old one.
- One line to the user before the start: `Worker: Opus 5.6 medium, refactor across 12 files.`
- Agents run in the background and report by themselves. Do not poll, and do not do the same work alongside.

The agent knows neither this chat nor the user's CLAUDE.md. Any rule from there that matters for the piece goes into the brief:

```
GOAL: What has to be true at the end, and what the user needs it for.
CONTEXT: Project folder, files with full paths, what is known or was already tried.
SKILL: "Load X first." Two at most. No skill search of your own.
DONE MEANS: The one check that proves it (test, build exit code, screenshot, direct probe).
LIMITS: What must not be touched. No commit, push or release without an order. No subagents of your own. If something is missing: report it, do not build a substitute.
BUDGET: Hard limit of 60 tool calls. After every finished point, commit (if commits are allowed) or write the state into the plan file. From call 50 on start nothing new, only save and report. Build, test and log output filtered, grep large files first, keep screenshots small. Fix all known errors first, then build once.
RETURN: 15 lines at most: what changed (path:line), output of the check, what is open.
```

Copy the BUDGET line word for word (for `saver-reader` with 25 instead of 60 and without the commit sentence). With it in the brief, 90% of 1,235 measured runs stayed under 71 calls. 42% ended at the budget, which is why the stop at 50 exists: without it the agent breaks off mid-point and never reports.

Name the skill yourself, from the ones installed here. Otherwise agents go looking for their own or load three at once. `saver-reader` cannot load skills, so write the rule into its brief.

## Several agents

- Independent pieces may run in parallel, 4 at most, all calls in one message. It costs the same in total and is faster.
- Never two agents on the same file. Every brief says: "You change only: … Others are working in the same folder. No commit, no branch switch, no full build." Run the overall check yourself, once, at the end.
- If B needs the result of A, they run one after another. No build while a device or emulator test is running.
- Building and testing on a device are two agents. The first builds, installs and reports. The second (level 2) works through a list of steps and reports findings with screenshots. Both in one run almost always breaks the budget.
- Cause unknown and more than 5 files possible: `saver-reader` first (path:line plus finding), then the worker with the condensed finding.
- A checker gets the requirements and the changed files, not the worker's report. Its answer starts with `PASSED` or `FAILED` plus evidence. Two check rounds at most.

## Checking

An agent's message is a report, not proof.
1. Is the output of the check attached, and does it match the job?
2. One spot check of your own, the cheapest that proves something: look at the place, run the test, take a screenshot. For apps, check the version the user really runs.
3. Level 5 or hard to undo: check more thoroughly.

Run broke off (server overload, budget reached, no report): first see what it got done (`git log`, changed files), then start a fresh agent with the same brief and the state so far.

Failed because the brief was bad: same level, better brief. Too hard: one level up, with what went wrong. After two attempts, tell the user in two sentences where it is stuck.

## Watching usage

- If there is a usage tool (Claude desktop app: `mcp__ccd_session_mgmt__get_usage`), check it at the start of larger projects and after every third agent run, and give the user the value in one line. Target: the share of the weekly limit used is no higher than the share of the week that has passed.
- Above target: level 3 drops to Opus `low`, text and tests go to level 2, one line to the user.
- Far below (less than half the target): between two levels, take the higher one. Piece size and budget stay the same.
- Keep your own context small. Do not read large files or logs yourself. Put important decisions into the plan or docs file.
- New, unrelated topic: suggest a new chat.

## Handover to a new chat

Only when the user asks for it. Write a start prompt that works without this chat: goal, what is done (with evidence), what is open, the next step, folders and files with full paths, the user's decisions verbatim, limits, open questions. Point to files instead of pasting them. No tokens or passwords. Save it as `HANDOVER-<topic>.md` in the project folder, print it as a code block, and stop.

## Work that cannot be undone

Changing or deleting real data, a release, sending something, other people's or online accounts: the brief demands a backup or work on a copy. Writing to accounts and online services needs the user's yes. If a wish collides with a rule here, say so in one sentence and name the alternative.

## Keeping the data current

`node aa-update.mjs` in this folder fetches new benchmark figures (for a new model, edit `FAMILIES` first). Then compare the level table above. `node cost.mjs` shows what the last sessions cost.
