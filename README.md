# Decision Evaluation Skill

An AI agent skill for making clearer decisions with incomplete information.

## Why this exists

Most hard decisions have to be made without the full picture. Two things usually get in the way of evaluating them clearly:

1. **Judging the decision by the outcome.** A good decision can still turn out badly, and a sloppy one can get lucky. Stepping back from outcome quality lets you focus on decision quality—whether your reasoning holds up given what you can actually know right now.
2. **Not knowing when to keep going or walk away.** It's hard to tell whether a goal is still worth pursuing through a rough patch, or whether circumstances have changed enough that it's no longer meaningful to continue.

This skill structures the conversation around those two lenses. Instead of validating a hunch or generating a fake confidence score, it helps you examine how you're deciding, test your assumptions, and set concrete conditions for when to stay the course or change direction.

## How it works

### Decision quality vs. outcome quality

**Decision quality** is about how well you reasoned with what you could know at the time. **Outcome quality** is about how things turned out afterward.

Say you run a small pilot for a new feature and users struggle to set it up. The pilot didn't fail—it caught a real problem before a wider launch. Separating the two keeps you from misjudging a good bet just because the result wasn't what you hoped for.

### Keep going vs. walk away

A goal can still matter even when chasing it costs too much, and a rough week can make a worthwhile goal feel pointless. When you're deciding whether to persist, pivot, pause, or stop, the skill walks through three checks:

- **Meaning:** If this worked tomorrow, would you still want the result?
- **Feasibility:** What evidence suggests another attempt could work, and what would you do differently?
- **Opportunity cost:** Knowing what you know today, would you invest the next month here—and what are you giving up to do it?

### What you get

At the end of a session, you get a short decision brief covering:

- Your best next step and the strongest argument against it
- What's known vs. what's assumed, plus viable alternatives
- Future trade-offs, costs, and downside on the same time horizon
- Observable checkpoints and dates that tell you when to revisit or reverse the call

For the full mechanics, see the [decision brief template](references/decision-brief.md), [decision quality guide](references/decision-quality.md), [trade-offs and uncertainty](references/tradeoffs-and-uncertainty.md), and [career screening guide](references/career-screening.md).

## Install

Plain Markdown—no runtime code, API keys, or network calls.

Ask a compatible agent:

```text
Install eval-my-thinking from https://github.com/chriszyu/decision-evaluation-skill
```

Or install via the Skills CLI:

```sh
npx skills add chriszyu/decision-evaluation-skill --skill eval-my-thinking --global --yes
```

For a local Codex skill directory:

```sh
git clone https://github.com/chriszyu/decision-evaluation-skill.git
cd decision-evaluation-skill
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/eval-my-thinking"
mkdir -p "$skill_dir"
cp -R skills/eval-my-thinking/. "$skill_dir/"
```

The root [SKILL.md](SKILL.md) is the source of truth; the [Agent Skills package](skills/eval-my-thinking/), [portable plugin manifest](plugin.json), and [Claude Code manifest](.claude-plugin/plugin.json) are generated from it.

## Usage

Invoke the skill directly with `/eval-my-thinking` (or `$eval-my-thinking` in Codex):

```text
/eval-my-thinking Should we launch this product now, delay it, or run a limited pilot?
```

More example prompts:

- `/eval-my-thinking Should I accept a new job or stay in my current role?`
- `/eval-my-thinking Is it time to stop investing in this project?`
- `/eval-my-thinking Help me compare two options without overreacting to a recent setback.`

Share whatever context you already have—the goal, options, stakes, and deadlines—so the agent skips filler questions and focuses on what would actually change the decision.

## Examples

| Example | What it shows |
| --- | --- |
| [Launch or pilot](examples/launch-or-pilot/README.md) | Working around evidence gaps with a bounded experiment and clear stopping criteria. |
| [Lead versus Principal](examples/lead-vs-principal/README.md) | Weighing title vs. scope and deciding whether to pursue interviews. |

Both examples are fictional.

## Maintenance and license

Version 1.0.0. Maintained by [Chris Yu](https://www.chriszyu.com/). Run `python3 scripts/sync_skill.py` to regenerate the portable package from the root files, and `python3 scripts/sync_skill.py --check` to verify parity.

Released under the [MIT License](LICENSE). Inspired by Annie Duke's *Thinking in Bets* and *Quit* (see the [decision quality guide](references/decision-quality.md)).
