# Reflector II

**An ARC-AGI-3 agent in which a model can suggest an explanation, but a controller must ground it, choose one action, and check what actually happened.**

The current runtime is **R2.2**. R2.3 is an experimental planning backend, not a new baseline.

[What the agent does](#what-the-agent-does) · [What happened in AR25](#what-happened-in-ar25) · [Inspect it locally](#inspect-it-locally)

## What the agent does

```text
game frame → model proposes a schema → R2 grounds it in the frame
           → R2 authorizes one action → game returns the next frame
           → R2 checks the prediction before acting again
```

For example, a proposed `FIT(actor, target)` tells R2 what progress might
look like: less gap or overlap deficit between two visible regions. It does
not tell R2 which key to press. The controller has to bind both roles,
find evidence connecting an action to that change, and compare the actual
successor with its prediction.

A planner can propose a route, but only the first validated action can run.
The rest of the route loses authority when the environment returns a new
observation. A prediction stays a prediction until the game settles it.
The model's scratchpad is never evidence by itself.

## What happened in AR25

| Check | Observed result |
| --- | --- |
| R2 on public AR25 | Repeatedly cleared level 1. This is one development game, not a breadth result. |
| [R2.2 matched planning comparison](experiments/r2-2-planner-ar25-v0/RESULTS.md) | Bounded search matched the original controller action for action. Qwen changed one decision; it was slower, gave worse immediate progress, and did not improve the score. |
| [R2.3 goal-prospect planner](experiments/r2-3-prospect-planner-v0/RESULTS.md) | The intended behavior appears in synthetic tests. The recorded AR25 prefix showed no planner divergence or score gain. |

The repo also contains older [PCW development and Kaggle results](SCORES.md).
Those numbers belong to their recorded versions. They are not a score for
R2.2. No held-out transfer or competitive score is claimed for this runtime.

## Inspect it locally

Use Python 3.11 or newer. Installation and the tests do not need model
credentials.

```bash
git clone https://github.com/pauloabelha/reflector.git
cd reflector
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
.venv/bin/python -m pytest -q
```

**Look at the game without a model:**

```bash
.venv/bin/reflector2-arcade --environments-dir environment_files --notes-path /tmp/reflector-notes.json
```

Open <http://127.0.0.1:8766> (or the URL printed by the command). That is the
human-controlled viewer. For the agent, start Agent Arcade with
your own OpenAI-compatible local Qwen service, or explicitly configure a
supported OpenAI model and supply `OPENAI_API_KEY` in your shell. See the
[model and Arcade setup](src/reflector2/r2/README.md). Starting an API-backed
run can incur charges; the tests above don't make those calls.

## Read the code

| Start here | Why |
| --- | --- |
| [Current R2.2 runtime](src/reflector2/r2) | Grounding, action authority, model transport, and settlement |
| [Independent planners](src/reflector2/planner/README.md) | How one-step control, search, and model proposals use the same contract |
| [Agent Arcade](arcade/README.md) | Observe frames and settlements without confusing the UI with the policy |
| [Research guide](docs/R2-GUIDE.md) | Full architecture, causal entity induction, model budgets, and archived experiment pointers |

The goal is to make proposed explanations testable inside a control loop.
The next real test is whether that produces better decisions across
matched games and budgets, not just better explanations on screen.
