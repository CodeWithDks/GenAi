# 02 · Conditional Workflows

In [`01_Sequential_Workflows`](../01_Sequential_Workflows) every run followed the same line of nodes. Real workflows
must **choose**: after a node finishes, the graph looks at the state and picks the next node. That is a conditional
workflow. The two tools are **conditional edges** (a router function reads the state and returns a label) and
**`Command`** (a node returns its update and its next stop together).

The three notebooks teach this with one running project, the **ShopEasy refund desk**: an online shop where small
refunds are approved by the system, big ones go to a manager, suspicious ones go to a fraud team, and
out-of-policy ones are politely rejected. No model is needed, so every result can be asserted.

## Notebooks

| Notebook | What it covers | Capstone |
|---|---|---|
| [`01_first_fork.ipynb`](./01_first_fork.ipynb) | One fork: node vs router vs `path_map`, which branch ran, what a router can and cannot do, drawing a fork, a "stop here" road with `END`, five mistakes | Boundary tests at ₹2,000 / ₹2,001 |
| [`02_decision_desk.ipynb`](./02_decision_desk.ipynb) | The full rulebook with five outcomes: rules as a plain function (first match wins), a gate at `START`, four roads from one decision, a shared ending node, several roads at once (list return), rule-order and forgotten-label mistakes | 16 scenarios run through the finished desk |
| [`03_command_routing.ipynb`](./03_command_routing.ipynb) | `Command(update, goto)`: the three moves (node, `END`, list), why the return annotation matters, three silent mistakes, how to choose between the two styles | The same desk built with `Command`, **proved identical** to the edge version on the 16 scenarios |

Two notebooks that were already in this folder are unchanged:

| Notebook | How it relates |
|---|---|
| `simple_workflow.ipynb` | Keyword intent router: the classify-then-route pattern of notebook 01 |
| `reviews_reply_workflow.ipynb` | The same pattern with a model as the classifier (sentiment) |

## Why this order

Notebook 01 isolates one decision so the vocabulary (node, router, `path_map`) is clear and the failure modes are
visible. Notebook 02 stacks decisions the way a real rulebook does, and teaches that rules are plain Python that you
test first. Notebook 03 moves the routing *inside* the nodes and uses the finished desk from 02 as the answer key.

## Findings worth knowing

All measured by running, on langgraph 1.0.0 through 1.3.4.

- **Only the chosen road runs.** The router is not a node and never appears in the `updates` stream. It sees the
  state **after** the previous node's update.
- **A router cannot change the state.** Edits it makes are ignored. An exception inside it reaches the caller.
- **Loud failures:** a label missing from the `path_map` raises `KeyError`; a router that returns `None` raises
  `KeyError`; a `path_map` pointing to a missing node raises `ValueError` at `compile()`.
- **Silent failure #1:** with **no** `path_map`, a wrong node name returned by the router does not raise. The run
  **ends early** and only a `WARNING` log line ("wrote to unknown channel ...") appears. A `Command` with a wrong
  `goto` behaves the same way.
- **Silent failure #2:** `add_edge("a", "b")` plus a conditional edge (or a `Command`) on the same node makes **both**
  fire.
- **Drawings can lie.** Without a `path_map` or a `Literal[...]` return hint (for `Command`: `Command[Literal[...]]`),
  the graph runs correctly but the diagram shows no roads. With a `path_map` the dotted arrows carry the labels.
- **A router can return a list**: those nodes run in parallel in one step. Two of them writing the same key without a
  reducer raise `InvalidUpdateError`.
- **Many roads into one node is fine:** only one is walked per run, so the shared node runs once. When the list-return
  branches both lead to it, it also ran once.
- **A conditional edge can start at `START`**, which makes a clean "gate" for bad input.
- **`Command` and conditional edges produced identical results** on all 16 scenarios. The `Command` desk has one extra
  step in the stream (its gate is a node).

## What was verified, and what wasn't

**Verified (by running):**
- Every code cell of all three notebooks executed, with their `assert`s, on langgraph **1.0.0, 1.1.0, 1.2.0, 1.2.17,
  1.2.19 and 1.3.4** (each old version installed in its own folder, loaded version confirmed).
- The edge desk and the `Command` desk were compared on 16 scenarios (decision, reason, payout, inspection, notice,
  executed nodes). The checks use the `log` audit trail, not only the final decision.
- Python 3.12.

**Not verified:**
- Anything with a **model as the router** (structured-output classification, as in `reviews_reply_workflow`). These
  notebooks use no model.
- Your two existing notebooks in this folder were read but **not run or changed**.
- Routing together with a **checkpointer, subgraphs, or `Command(graph=Command.PARENT)`**; those belong to later
  folders.
- The wording of the "unknown channel" warning on versions I did not run (the assertions only check that the wrong
  name appears in a log line).
- The order of parallel nodes in `log` (observed, never promised, so the tests compare **sets**).
- Running inside Jupyter or VS Code on Windows. The notebooks are shipped without saved outputs.

## What you should be able to do after this folder

- Explain the difference between a node, a router and a `path_map`, and write a fork.
- Choose `add_conditional_edges` or `Command`, and say what each one costs.
- Write the rules as a plain function first and test every outcome with a scenario table.
- Name the silent routing failures and the test that catches each.

## Prerequisites

```bash
pip install -U langgraph
```

No API key is needed.

## Running

Open a notebook and run the cells top to bottom. Each step ends with a check (`assert`), so a failure tells you which
step broke.

## Next

[`../03_Parallel_Workflows`](../03_Parallel_Workflows): running nodes side by side on purpose. Fan-out, fan-in,
reducers, and the join trap.
