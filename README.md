# Decision Evaluation Skill

An AI agent skill for evaluating decisions under uncertainty, comparing alternatives, challenging assumptions and defining when to proceed, pause or quit.

For anyone making a consequential personal, product, business or career decision, especially when uncertainty, competing priorities, incomplete evidence or emotion complicate the choice.

## Problem

A persuasive explanation can make a weak decision feel justified. An AI assistant can reinforce a recent emotion, accept an unsupported premise, or present a confident score despite incomplete evidence. Decision Evaluation Skill guides the conversation toward better evidence, a wider set of alternatives, and concrete conditions for changing course.

## What Decision Evaluation Skill can do

- **Frame a choice:** clarify the real decision, time horizon, constraints, alternatives and what would change your mind.
- **Evaluate trade-offs:** compare future costs, upside, opportunity cost and reversibility; use a decision matrix, scenario analysis or expected value when the evidence supports it.
- **Challenge assumptions:** distinguish observations from inferences, test subjective forecasts, surface cognitive biases and present the strongest credible counterargument.
- **Plan for uncertainty:** use premortems, backcasting, time-bounded experiments and stopping criteria to reduce downside and preserve options.
- **Produce a decision brief:** a provisional recommendation, findings table, dated checkpoints, contingency plan and evidence that would reverse the recommendation.

## How to install

The root [SKILL.md](SKILL.md) is canonical. The portable [Agent Skills package](skills/decision-evaluation-skill/) is generated from it. The [portable plugin manifest](plugin.json) and [Claude Code manifest](.claude-plugin/plugin.json) describe the same implementation. Check your agent's support before installing; inspect the skill first.

Ask a compatible agent:

```text
Install decision-evaluation-skill from https://github.com/chriszyu/decision-evaluation-skill
```

Or, with the Skills CLI installed or available via npm:

```sh
npx skills add chriszyu/decision-evaluation-skill --skill decision-evaluation-skill --global --yes
```

For a local Codex skill directory:

```sh
git clone https://github.com/chriszyu/decision-evaluation-skill.git
cd decision-evaluation-skill
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/decision-evaluation-skill"
mkdir -p "$skill_dir"
cp -R skills/decision-evaluation-skill/. "$skill_dir/"
```

The skill is plain Markdown and requires no runtime code, API keys, plugins or network access to reason with supplied context. A host can use its own tools to verify current information. Python 3 is needed only to maintain the duplicated package.

## How to use it

```text
Use decision-evaluation-skill to help me think through a consequential
decision. Ask focused questions, challenge my assumptions, compare the
alternatives, and produce a decision brief with observable criteria for
proceeding or changing course.
```

Try questions such as:

- "Should we launch this product now, delay it, or run a limited pilot?"
- "Should I accept a new job or stay in my current role?"
- "Is it time to stop investing in this project?"
- "Help me compare two options without overreacting to a recent setback."

Provide the goal, alternatives, stakes, deadlines and constraints you know. The agent should use those details first and ask only questions that could materially improve the decision.

## How to evaluate a decision

### Decision quality vs. outcome quality

**Decision quality** asks whether you made a reasonable choice given what you could have known at the time. **Outcome quality** asks how well the result served your goals and what it cost.

Suppose you test a new feature with a small group and customers struggle to set it up. The pilot exposed a problem before a wider launch. To judge the decision to run it, weigh the risk of a broad rollout against the cost of waiting. To decide what to do next, look at where customers got stuck.

### Grit vs. quit

A goal can still matter even when pursuing it costs too much. A rough week can also make a worthwhile goal feel empty. Before deciding whether to persist, change course, pause or stop, ask three questions.

- **Meaning:** If you succeeded tomorrow, what would that make possible? Do you still want it?
- **Feasibility:** What evidence suggests another attempt could work? What would you try differently?
- **Opportunity cost:** Knowing what you know today, would you invest the next month in this pursuit? What would you give up?

The [decision quality guide](references/decision-quality.md) shows how to use these questions to choose a next step and decide when to revisit it.

## Examples

| Use case | What it demonstrates |
| --- | --- |
| [Launch or pilot](examples/launch-or-pilot/README.md) | Evidence gaps, a bounded experiment, success and stopping criteria, and conditions for scaling. |
| [Lead versus Principal](examples/lead-vs-principal/README.md) | Career decision making, title versus scope, and a filter for deciding whether to pursue interviews. |

Both examples are fictional.

## Output

| Output | Purpose |
| --- | --- |
| Recommendation and counterargument | Identify the best next action and the strongest reason to reconsider. |
| Evidence and alternatives | Separate what is known from assumptions and identify feasible paths. |
| Trade-offs and uncertainty | Compare future consequences, costs, upside and risk on a consistent horizon. |
| States and dates | Define observable decision checkpoints, change-of-course criteria and contingency actions. |

Explore the [decision brief template](references/decision-brief.md), [decision quality guide](references/decision-quality.md), [trade-offs and uncertainty](references/tradeoffs-and-uncertainty.md), and [career screening guide](references/career-screening.md).

## Limitations and privacy

The skill supports judgment under uncertainty. It cannot guarantee outcomes, infer another person's motives reliably, or replace qualified financial, tax, legal, medical or other professional advice. It does not provide a scientifically validated decision-quality score. Verify consequential or current information.

The instructions contain no telemetry or automatic external actions. Do not provide sensitive information you do not want your agent host to process; local and hosted agents have different privacy policies. Do not publish private cases or confidential information.

## Maintenance and license

Version 1.0.0. Root instructions and references are the source of truth; use `python3 scripts/sync_skill.py` to regenerate the portable package and `python3 scripts/sync_skill.py --check` to verify parity. Independently maintained by [Chris Yu](https://www.chriszyu.com/).

The original instructions, examples and code are released under the [MIT License](LICENSE). Read the [decision quality guide](references/decision-quality.md) for conceptual inspiration from Annie Duke's *Thinking in Bets* and *Quit*. No affiliation is implied.
