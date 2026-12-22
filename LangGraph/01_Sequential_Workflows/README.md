# 01 · Sequential Workflows

The simplest LangGraph shape: nodes that run one after another, each exactly once, in a fixed order
(`START → a → b → c → END`). There is no branching, no loop and no parallel work, so this is the right place to see
how a graph handles data before anything gets complicated.

Both notebooks keep the projects you wrote (a BMI calculator and a one-node chat graph) and build the teaching around
them: updates-only nodes, input validation, what a model call really sends, and grounding. Vocabulary (state, nodes,
edges, super-steps) comes from [`../00-Fundamentals`](../00-Fundamentals).

## Notebooks

| Notebook | What it covers | Capstone |
|---|---|---|
| [`01_bmi_workflow.ipynb`](./01_bmi_workflow.ipynb) | Sequential order, `stream` modes, **return only what you changed**, drawing a graph, input validation (raise vs record), `add_sequence`, silent mistakes | Clinic intake: `validate_input → calculate_bmi → label_bmi → advise`, with rejected rows and band-boundary asserts |
| [`02_simple_chat_workflow.ipynb`](./02_simple_chat_workflow.ipynb) | An LLM as an ordinary node, why `.content` and not the message, what the client really sends, `max_tokens` on two providers, prompt-building node, **grounding** | Support-reply drafter: `classify → build_prompt → draft → check_reply`, with deterministic checks |

## Why this order

The BMI notebook has no model, so every effect (ordering, updates, validation) is the graph's own. The chat notebook
then shows that a model call is just another node, and reuses those ideas. If a result surprises you in notebook 02,
check whether the same rule appeared in notebook 01.

## Findings worth knowing

All measured by running, on langgraph 1.0.0 through 1.3.4 (see the last section).

- **Return only the keys you changed.** Returning the whole state works in a sequence. Two parallel nodes that both do it
  fail with `InvalidUpdateError: At key 'weight_kg': Can receive only one value per step`.
- **In-place changes without a return are lost, silently.** A misspelled key in a return is dropped, silently.
  Returning a non-dict raises `InvalidUpdateError: Expected dict, got ...`.
- **`TypedDict` state does not check input.** `"80"` entered the graph and failed inside a node with a `TypeError`.
  Height `0` gave `ZeroDivisionError`, a missing key `KeyError`. A node's own exception type reaches the caller.
- **Wrong edge order is a run-time error, not a compile error** (`KeyError: 'bmi'`). The order of `add_node` calls does
  not matter, only the edges.
- **A node that returns `None` still appears in `stream_mode="updates"`**, as `{'node': None}`.
- **`draw_mermaid_png()` needs internet** (it calls mermaid.ink). `draw_mermaid()` text and `print_ascii()`
  (needs `grandalf`) work offline.
- **`ChatOpenAI(...)` with no model name sent `gpt-3.5-turbo`** in langchain-openai 0.3.35, 1.0.0 and 1.8.10.
- **Storing the whole `AIMessage` in a `str` field raises nothing.** The state then holds an `AIMessage`.
- **`max_tokens=` is portable.** OpenAI receives `max_completion_tokens`, Groq receives `max_tokens`. Passing
  `max_completion_tokens` to Groq worked but printed a warning.
- **No API key fails at model creation**, before any graph runs. A failing model call is **not** swallowed by the graph.
- Your saved answer to "what is langgraph" was confidently wrong. Notebook 02 uses it as the teaching case for grounding.

## What was verified, and what wasn't

**Verified (by running):**
- Every code cell of both notebooks executed, with their `assert`s, on langgraph **1.0.0, 1.1.0, 1.2.0, 1.2.17,
  1.2.19 and 1.3.4**. Each old version was installed in its own folder and the loaded version was confirmed.
- The chat notebook ran with `LLM=fake`. The real `ChatOpenAI` / `ChatGroq` classes were also run against a pretend
  HTTP server (`httpx.MockTransport`) to read the exact request they build. The non-fake code path ran once through a
  local HTTP server that returned a canned reply.
- Python 3.12.

**Not verified:**
- How any real model answers. The graph runs use a stand-in, so nothing here shows that grounding improves a real
  model's answer. Do that run yourself (section 5 of notebook 02).
- That `gpt-4o-mini` is available on your account, or that `openai/gpt-oss-120b` is on Groq today.
- `draw_mermaid_png()` **succeeding**: only the offline failure was seen. Mermaid text was not rendered in any
  external tool.
- The default model of `langchain-openai` was read from three versions, not re-checked against your installed one.
- langchain, langchain-core and the provider packages were held at the sandbox versions while the langgraph version
  changed; they were not varied in the matrix.
- Running inside Jupyter or VS Code on Windows. The notebooks are shipped without saved outputs, so run them and
  refresh.

## What you should be able to do after this folder

- Build a straight-line graph, show the order it ran in, and explain why a node should return only what it changed.
- Add a validation node and choose between raising and recording an error.
- Put a model call in a node, store its text correctly, and name the model and `max_tokens` yourself.
- Give a model facts to answer from, and check its reply with plain Python.

## Prerequisites

```bash
pip install -U langgraph langchain langchain-openai python-dotenv
pip install grandalf          # optional: print_ascii in notebook 01
pip install langchain-groq    # optional: Groq
```

Notebook 01 needs no key. Notebook 02 runs with `LLM=fake` and no key. For a real model set `OPENAI_API_KEY` (or
`GROQ_API_KEY`) in `.env` and `LLM=openai:gpt-4o-mini` or `LLM=groq:openai/gpt-oss-120b`.

## Running

Open a notebook and run the cells top to bottom. The `# %pip install` lines are commented; install once if needed.
To run the chat notebook offline: `LLM=fake`.

## Next

[`../02_Conditional_Workflows`](../02_Conditional_Workflows): graphs that choose their next node, which is how a failed
check (or an `error` key) stops being a dead end.
