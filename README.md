# Reflector II

**What if an agent had to test its theory of the game before relying on it?**

Reflector II plays ARC-AGI-3 by testing explanations about how a game works.
A vision model might suggest that two pieces are supposed to fit together.
The controller has to identify the pieces, measure whether they are getting
closer to a fit, and check what a move actually changes.

## What's different

In a direct vision-model player, the model sees the grid and picks the next
move. In Reflector II, **the model proposes what might be true; the game
provides the evidence.** The controller turns a proposal into a prediction it
can check against the next frame. It can use a move to test an uncertain
mechanism. If the game contradicts the prediction, the explanation can lose
its authority over later moves.

That distinction matters for planning, too. A proposed route can justify
only the first validated move. Once the next frame arrives, the controller
has to decide again. Even a schema carried over from a previous level starts
without evidence in the new one.

**Evidence so far:** R2 repeatedly cleared level 1 of AR25, a public
development game. Adding a planner did not improve the score in the
[matched AR25 runs](#what-happened-in-ar25). Generalization to unseen games
remains unproven.

The current runtime is **R2.2**. R2.3 is an experimental planning backend.

[Follow one move](#what-the-agent-does) · [Results](#what-happened-in-ar25) · [Run it locally](#inspect-it-locally)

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

The next frame can support or contradict that action's prediction. The
controller records that outcome separately from the model's explanation, so
you can inspect what the model guessed and what the game actually confirmed.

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
