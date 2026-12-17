# skills

My agent skills for [Claude Code](https://code.claude.com/docs/en/skills). Each skill is a folder with a `SKILL.md` file, the open Agent Skills format, so other agents that read `SKILL.md` can use them too.

I'm a systems engineering student. These skills are how I work with AI agents: with a method, and with me still making the decisions.

## Skills

| Skill | What it does |
|---|---|
| [`real-engineer-workflow`](skills/real-engineer-workflow/SKILL.md) | Runs a whole project or feature as **grill → spec → vertical-slice tickets (published as GitHub issues) → one ticket per chat with TDD → review → retro and handoff**, in *learning mode*: the agent asks for my reasoning before it gives its own, and I type the code myself from its step-by-step guidance. Docs and handoffs live outside the repo. |
| [`handoff`](skills/handoff/SKILL.md) | Ends a session with a note that a fresh session, or a friend, can continue from: where we stopped, the exact next steps and the decisions, plus a **what I learnt** section with the session's main themes that I can come back to later. Run it with `/handoff`. |
| [`sttp`](skills/sttp/SKILL.md) | **Straight to the point.** Reorders a reply so the answer comes first in one or two lines, then the most important supporting detail, then the rest. Nothing is cut, only reordered. Manual only: `/sttp <question>`. |
| [`good-morning`](skills/good-morning/SKILL.md) | My daily start routine, in order: an **inbox briefing** with the day's weather and **today's Google Calendar**, handed over as **one HTML page** that shows the day step by step ([example](skills/good-morning/example.html)), then it asks whether to draw the day's **Miro board** (carrying over yesterday's unfinished tasks, in my sketchbook + bullet-journal style). Manual only: `/good-morning`. |
| [`good-night`](skills/good-night/SKILL.md) | The evening half of `good-morning`: plans **tomorrow**. Reads tomorrow's **Google Calendar** and the weather, takes what I tell it about the day, and proposes it as **time blocks** with a reason for each (meals, focus blocks, exercise that dodges the rain, named free time, tasks kept off the calendar). Only after my yes does it put the blocks in Google Calendar, with a fixed **colour per category**, tidy names and descriptions. Manual only: `/good-night`. |

## Agents

| Agent | What it does |
|---|---|
| [`reviewer`](agents/reviewer.md) | A read-only sub-agent that reviews a diff with fresh eyes, against the ticket, the spec and `CONTEXT.md`. It flags tests that were weakened to turn red into green, and names the principle behind each serious finding. |

## Hooks

| Hook | Event | What it does |
|---|---|---|
| [`commit-gate.sh`](hooks/commit-gate.sh) | `PreToolUse` | Claude can't `git commit` while the project's tests fail; the failures go back to Claude to fix. It gates *commits*, not turns, so the TDD Red step (ending on a failing test) still works. Turn it on per repo, with that repo's test command. |

## Install

Clone the repo, then **link** each skill into your personal skills folder. Don't copy it: a link keeps one source of truth, so `git pull` updates the skill everywhere.

**Windows (PowerShell, no admin needed):**
```powershell
New-Item -ItemType Junction `
  -Path   "$env:USERPROFILE\.claude\skills\real-engineer-workflow" `
  -Target "<path-to-this-repo>\skills\real-engineer-workflow"
```

**macOS / Linux:**
```bash
ln -s "<path-to-this-repo>/skills/real-engineer-workflow" ~/.claude/skills/real-engineer-workflow
```

Personal skills load in every project. Check it worked by starting `claude` and typing `/real`; the skill should autocomplete.

**Agents and hooks:** link the whole folders the same way, to `~/.claude/agents` and `~/.claude/hooks`. To turn the commit gate on in a repo, add this to that repo's `.claude/settings.json`, with its own test command:
```json
{
  "hooks": {
    "PreToolUse": [ { "matcher": "Bash|PowerShell", "hooks": [ {
      "type": "command",
      "command": "bash ~/.claude/hooks/commit-gate.sh 'npm test'",
      "timeout": 300
    } ] } ]
  }
}
```
On Windows, Claude Code runs hook commands through Git Bash, which is why the hook is a bash script.

## Credits

The workflow is adapted from **Matt Pocock's [Skills For Real Engineers](https://github.com/mattpocock/skills)** (MIT) and his AI Engineer 2026 workshop. His repo splits the process into small, composable skills (`grill-me`, `to-spec`, `to-tickets`, `tdd`, `code-review`, `retro`, `handoff`, …). If you want the original, use his.

### What I changed
- **One skill, start to finish.** The grill → spec → tickets → TDD → review → retro pipeline lives in a single skill I start at the beginning of every project.
- **Learning mode.** For decisions I can reason about, the agent asks what I'd pick and why *before* recommending, then compares the two answers and explains the difference.
- **USER-DRIVES tickets.** At least one substantial ticket per project is written by me, with the agent giving hints and reviewing, so I keep coding skills and don't only review.
- **Handoff as a learning record.** Matt's `handoff` is a note in transit, saved to the temp folder. Mine is kept: besides where we stopped and what's next, it has a section on what I learnt and the session's themes, and the project's learning log links to it.
- **A learning log.** Every retro appends a concept learned, a mistake caught and why it happened, and one thing to try next time.

### How this was made
I wrote this skill with Claude (Anthropic), starting from Matt's workflow, and I review and use it on my own projects.

## License

[MIT](LICENSE). The copyright notice keeps Matt Pocock's line, because this is a derivative of his work.
