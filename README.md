# Usage Saver

A Claude Code skill that turns your chat into a planner. It does small things itself, hands the large ones to cheaper helpers, and checks what comes back. You get the same work for less of your usage limit, and the main chat lasts longer.

Three words you need:

- **Planner**: the chat you are talking to. It organises the work.
- **Subagent**: a helper Claude that the planner starts for one piece of work. It can run on a different, cheaper setting than the chat.
- **Effort**: how hard a model thinks, from low to max. More effort costs more.

## What it does

You type `/usage-saver` and your task. From then on the chat works as a planner:

1. **It tells you in one line which model this chat runs on**, and which one would be enough if that is a different one. Then it starts. It does not stop to ask.
2. **It splits the task into pieces.**
3. **Small pieces it does itself.** That is anything under about 15 steps, where a step is one action such as reading a file or running a command.
4. **Large pieces go to subagents**, each on the cheapest setting that is good enough, and each with a hard limit of 60 steps.
5. **It checks every result** before it tells you "done". If something is wrong, a fresh subagent gets the exact defect to fix.

```mermaid
flowchart TD
    A["You type /usage-saver and your task"] --> B["It names the model of this chat<br>and starts"]
    B --> D["It splits the task into pieces"]
    D --> E{"More than about<br>15 steps?"}
    E -- "no" --> F["The planner does it itself"]
    E -- "yes" --> G["A subagent does it, on the cheapest<br>setting that is good enough"]
    F --> H["The planner checks the result"]
    G --> H
    H --> I["It reports to you"]
```

Which setting a subagent gets:

| The piece is about | Model and effort | Cost per benchmark task |
|---|---|---|
| Searching, reading, collecting | Sonnet 5.6, low | $0.56 |
| Text, docs, research, code by pattern | Sonnet 5.6, medium | $0.74 |
| Normal code, builds, clear bug fixes | Opus 5.6, medium | $1.62 |
| Unclear bugs, unfamiliar code, UI and design | Opus 5.6, high | $2.20 |
| Costly errors that no test would show | Opus 5.6, xhigh | $3.48 |

Only two models are left in that table. In the benchmark figures from Artificial Analysis (24 December 2026), every Fable 5.2 setting loses to a cheaper Opus 5.6 or Sonnet 5.6 setting on overall score, code and terminal work. Haiku 5.5 is only cheaper at its two lowest efforts, and there it solves less than a fifth of the code tasks. All 20 settings are in [aa-data.md](aa-data.md).

## Install

The quickest way is to let Claude Code do it. Paste this into any chat:

```
Install this skill: https://github.com/Lampe332/claude-usage-saver
Clone it into ~/.claude/skills/usage-saver
Then copy the two files from its agents folder into ~/.claude/agents
```

Or run it yourself:

```bash
git clone https://github.com/Lampe332/claude-usage-saver ~/.claude/skills/usage-saver
mkdir -p ~/.claude/agents
cp ~/.claude/skills/usage-saver/agents/*.md ~/.claude/agents/
```

On Windows PowerShell:

```powershell
git clone https://github.com/Lampe332/claude-usage-saver "$env:USERPROFILE\.claude\skills\usage-saver"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\agents" | Out-Null
Copy-Item "$env:USERPROFILE\.claude\skills\usage-saver\agents\*.md" "$env:USERPROFILE\.claude\agents\"
```

The skill folder has to be called `usage-saver`. Then open a new chat and type `/usage-saver` followed by your task. Tested on Windows.

The two copied files are the helpers: `saver-worker` builds, `saver-reader` only searches and reads. They start without your MCP tools and without your CLAUDE.md, which keeps them small. The planner is told to pass on the rules that matter. If you skip the copy step the skill still works, with Claude Code's general helper instead.

### On the command line: pin the 5.6 models

The skill asks for `opus` and `sonnet`, and Claude Code decides which version that means. In the desktop app I got 5.6. On the command line, version 2.1.302 still started 5.5. Two environment variables fix that:

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-5-6
export ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-5-6
```

On Windows PowerShell, for all new terminals:

```powershell
[Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_OPUS_MODEL", "claude-opus-5-6", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_SONNET_MODEL", "claude-sonnet-5-6", "User")
```

### Update and remove

To update, run `git -C ~/.claude/skills/usage-saver pull` and copy the two files again. To remove it, delete the skill folder and the two `saver-` files.

## Why it works this way

All costs are API list prices applied to the token counts in Claude Code's own transcripts. The tests in points 1 and 2 ran in November 2026 on the models of that time, Fable 5.2 and the 5.5 generation. I have not repeated them on 5.6.

> [!NOTE]
> One author, one machine. See [About the numbers](#about-the-numbers) before you rely on them.

**1. The model of the chat matters.** I ran the same seven-part coding job three times and scored each run with hidden tests that none of the models got to see.

| Chat ran on | Cost | Hidden checks passed |
|---|---|---|
| Fable 5.2, medium effort | $2.26 | 253 of 253 |
| Opus 5.5, medium effort | $1.54 | 253 of 253 |
| Sonnet 5.5, high effort | $0.85 | 253 of 253 |

It was not quite a tie: Sonnet's docs came out about half as detailed.

**2. Sending everything to subagents costs more, not less.** The first version of this skill handed every piece to a subagent. On five small tasks that cost 3.4 times as much as letting the chat do them ($4.61 against $1.36). Before a subagent does anything it has to read everything Claude Code loads at the start, and then the planner pays again for the task description, for waking up when the report arrives, and for checking it. Hence the 15 steps.

**3. Long runs are the real cost.** Every step re-reads the whole conversation so far. Over 60 days of my own transcripts, that re-reading was 45% of the total bill. In early November, subagent runs of more than 80 steps made up 57% of a week's cost. Since every task description carries the 60-step limit, they are at 0 to 1%.

The limit has a price. Of 1,235 subagent runs between 25 November and 7 December, 42% stopped because they reached it. That is why a subagent has to save its work and report from step 50 on, and why building and testing on a device are now two separate runs.

## When not to use it

- **For one-liners.** The skill has to be loaded first, and on small jobs that is pure overhead. The November version cost 31% more on five small tasks when the chat was already on the right model.
- **If you want it to switch the model for you.** Claude Code does not let a chat change its own model. The click in the model menu is yours.
- **For models other than Claude.**

It is a prompt, not code. The model reads the rules in `SKILL.md` and judges your task against them, and nothing enforces the outcome except the turn limits in the two helper files. It is also not proven on really hard code: every job in the November tests was one that all three models could finish.

## Two helper scripts

Both are optional and need Node 18 or newer.

```bash
node ~/.claude/skills/usage-saver/cost.mjs
```

`cost.mjs` reads Claude Code's transcript files and prints what your recent sessions cost, main chat and subagents together, split by model. Nothing leaves your machine.

```
2026-11-13 11:38  ·  $4.61  ·  4 subagents  ·  5 min  ·  "five small tasks, old version"
   fable    $   3.30     23 calls      2.6M read      23k output
   opus     $   1.06     16 calls      1.4M read      12k output
   sonnet   $   0.25      6 calls      0.5M read       7k output
```

```bash
node ~/.claude/skills/usage-saver/aa-update.mjs
```

`aa-update.mjs` fetches the current Claude benchmark figures from Artificial Analysis and rewrites [aa-data.md](aa-data.md). Run it when a new Claude model ships, after adding the model to `FAMILIES` at the top of the script.

If you edit `SKILL.md`: never put a dollar sign directly before a digit. Claude Code replaces `$1`, `$2` and so on with the words typed after the command. That is why the file writes amounts as `1.62 USD` or puts the unit in the table header.

## About the numbers

- The November tests are single runs. I have not measured the spread between runs.
- The test project is synthetic: a 48-module Node project generated by a script, with three planted bugs. The hidden tests were written before the runs and checked against a reference solution.
- The step counts and percentages in point 3 come from my own daily work, nearly all of it on Opus 5.5. Yours will look different.
- Dollars mean API list prices. A subscription may weigh models differently.
- The level table rests on one outside source, Artificial Analysis.

## Credits

Benchmark figures are the work of [Artificial Analysis](https://artificialanalysis.ai). This project is not affiliated with them or with Anthropic.

MIT licensed, see [LICENSE](LICENSE).
