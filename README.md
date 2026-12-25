<div align="center">

# Usage Saver

**A Claude Code skill that gets more work out of your usage limit.**

<img src="assets/how-it-works.svg" width="860" alt="Your task goes to the chat, which splits it. Pieces under about 15 steps it does itself. Larger pieces go to a helper on Sonnet 5.6 or Opus 5.6. The chat checks every result before it reports to you.">

</div>

Your chat becomes a planner. It does small pieces itself and gives large ones to a helper on the cheapest setting that is good enough:

| Work | Helper |
|:---|:---|
| Searching and reading | Sonnet 5.6, low |
| Text, docs, research | Sonnet 5.6, medium |
| Normal code and clear bug fixes | Opus 5.6, medium |
| Unclear bugs, UI and design | Opus 5.6, high |
| Errors that would be costly | Opus 5.6, xhigh |

## Install

Paste this into Claude Code:

```
Install this skill: https://github.com/Lampe332/claude-usage-saver
Clone it into ~/.claude/skills/usage-saver
Then copy the two files from its agents folder into ~/.claude/agents
```

Open a new chat and start with your task:

```
/usage-saver Add a dark mode to the settings page and test it
```

On the command line, [pin the 5.6 models](DETAILS.md#using-the-command-line-pin-the-56-models) first. Tested on Windows only.

## Good to know

- Skip it for one-liners. Loading the skill costs more than it saves there.
- It is a prompt, so apart from a turn limit on the helpers, nothing enforces the rules.
- The rules come from my own cost tests on older models: one machine, single runs. [See the numbers](DETAILS.md#what-i-measured).

**More:** [manual install, tests and cost scripts](DETAILS.md) · [benchmark data](aa-data.md)

<sub>[MIT](LICENSE). Benchmarks by [Artificial Analysis](https://artificialanalysis.ai). Not affiliated with them or Anthropic.</sub>
