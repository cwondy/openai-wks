# Halcyon Air Data Agent: Code Guide

## What this agent does

This agent answers questions about made-up airline routes, flights, and passenger comments. It can look up rows, calculate values, and label comments as positive or negative. It shows its plan, the tools it used, and a review of whether the answer is supported by the data.

## Every file in the repo

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `AGENTS.md` | Workshop rules | Tells Codex how to work in this beginner project and what files it may change. | Starter |
| `HANDBOOK.md` | Workshop guide | The lab manual for setup, six stages, publishing, and troubleshooting. | Starter |
| `README.md` | Project guide | Introduces the project, setup, safety around secrets, and API endpoints. | Starter |
| `SETUP.md` | Setup guide | Lists the accounts and tools to prepare before the workshop. | Starter |
| `pyproject.toml` | Project config | Declares Python requirements, packages, and pytest settings. | Starter |
| `uv.lock` | Project config | Records exact resolved package versions and download hashes for repeatable installs. | Starter |
| `.env.example` | Configuration template | Shows the names of the OpenRouter and optional Hugging Face settings without containing a real key. | Starter |
| `.gitignore` | Safety | Keeps `.env`, Python caches, virtual environments, and editor files out of Git. | Starter |
| `.gitattributes` | Git config | Asks Git to normalise text files to LF line endings. | Starter |
| `.codex/hooks.json` | Codex safety | Registers the guard script at session start and before shell or patch tools run. | Starter |
| `.codex/hooks/guard.py` | Codex safety | Blocks commands that could read `.env`, commit/push, install packages, or edit tests. | Starter |
| `.agents/skills/explain-code/SKILL.md` | Codex skill | Specifies how this guide is built and what it must contain. | Starter |
| `.agents/skills/preflight-check/SKILL.md` | Codex skill | Gives the checks to run before publishing to GitHub. | Starter |
| `.agents/skills/tutor/SKILL.md` | Codex skill | Explains how to teach a code concept without editing files. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Codex skill | Gives the procedure and limits for building one workshop stage. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Stage specification | Defines the catalogue and row-reading tools. | Stage 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Stage specification | Defines the ReAct loop. | Stage 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Stage specification | Defines structured planning and arithmetic feature engineering. | Stage 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Stage specification | Defines sentiment prediction using Hugging Face with an offline fallback. | Stage 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Stage specification | Defines the LLM-as-a-judge review and one retry. | Stage 5 |
| `.agents/skills/workshop-stage/references/stage-6.md` | Stage specification | Requires this code guide and its test. | Stage 6 |
| `app/__init__.py` | Python package | Marks `app` as a Python package so its modules can be imported. | Starter |
| `app/main.py` | API | Serves the web page and provides health and chat endpoints. | Starter |
| `app/graph.py` | Orchestration | Runs the plan, act, judge, and answer nodes and stores progress in state. | Stages 2, 3, 5 |
| `app/llm.py` | Model connection | Sends model requests to OpenRouter and parses structured Pydantic responses. | Starter; OpenRouter setup fix |
| `app/tools.py` | Tools | Loads CSV tables, defines tool schemas, validates calls, computes metrics, and predicts sentiment. | Stages 1, 3, 4 |
| `app/predict.py` | Prediction | Classifies feedback with Hugging Face when configured and otherwise uses a local word-list fallback. | Stage 4 |
| `app/schemas.py` | Data contracts | Defines Pydantic models for API messages, tool arguments, plans, verdicts, and agent state. | Starter |
| `app/static/index.html` | Interface | Displays the chat, sends questions to the API, and renders plans, tool calls, verdicts, and traces. | Starter |
| `data/routes.csv` | Data | Contains one row per route, including distance, cities, launch year, and aircraft. | Starter data |
| `data/flights.csv` | Data | Contains synthetic September 2026 flight, fare, passenger, fuel, and delay rows. | Starter data |
| `data/feedback.csv` | Data | Contains synthetic passenger comments connected to flights and routes. | Starter data |
| `tests/test_stages.py` | Checks | Contains deterministic tests for the stage behaviours; the workshop rules say not to edit it. | Starter |
| `submission-qr.png` | Workshop asset | QR code displayed in the handbook for the submission form. | Starter |

## The journey of one question

For "What is the average load factor for each route?" the request moves through these steps:

1. The chat page in `app/static/index.html`, in `ask`, sends the text to `POST /api/chat`.
2. `chat` in `app/main.py` validates the incoming text with `ChatRequest`, calls `run_graph`, and returns a `ChatResponse`.
3. `run_graph` in `app/graph.py` creates an `AgentState` and starts at `plan`.
4. `plan_node` asks `llm.parse` for a structured `Plan`, records it in state, and seeds the conversation with the question and plan.
5. `act_node` asks the model what to do. The model can call `compute`; `run_tool` checks the JSON arguments with the matching Pydantic model and calls `compute`.
6. `compute` reads the flights table, derives `load_factor = passengers / seats`, groups values by route, and returns each route's mean.
7. The tool result goes back into the model conversation. The ReAct loop continues until the model writes a draft answer.
8. `judge_node` asks a second model call for a `Verdict`. If the answer is unsupported, the graph lets the agent try once more.
9. `answer_node` copies the draft into `final_answer`; `chat` returns it with the plan, tool calls, verdict, and trace.
10. `ask` displays the answer, and `renderTrace` shows the evidence panel when **How I got this answer** is opened.

## Key workflows with code

### Tools and their schemas

`app/tools.py` - `TOOLS` registry:

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

Each registry entry connects a name to its argument model and Python function. `tool_schemas` turns those argument models into JSON schemas the model can read.

`app/tools.py` - `tool_schemas`:

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]
```

`run_tool` parses and validates the model's JSON arguments before calling the function. It catches expected errors and returns them as an `error` result instead of crashing the agent.

`app/tools.py` - `run_tool`:

```python
def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
    except NotImplementedError:
        return {"error": f"Tool '{name}' has not been built yet. Finish its workshop stage."}
    except (ValidationError, ValueError, KeyError, json.JSONDecodeError) as exc:
        return {"error": f"{type(exc).__name__}: {exc}"}
```

### The ReAct loop

`app/graph.py` - `act_node`:

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"
```

When the response contains calls, the node runs them and sends their results back as conversation items. The model can then observe those results and ask for another tool or produce its answer.

`app/graph.py` - `act_node`, tool result handling:

```python
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
            state.messages.append(
                {
                    "type": "function_call_output",
                    "call_id": call.call_id,
                    "output": result_text,
                }
            )
            state.tool_calls.append(
                ToolCallRecord(
                    tool=call.name,
                    arguments=json.loads(call.arguments or "{}"),
                    result_preview=result_text[:400],
                )
            )
            state.log("act", f"called {call.name}")
```

### Planning with structured output

`app/graph.py` - `plan_node`:

```python
async def plan_node(state: AgentState) -> str:
    """Chain-of-thought made visible: write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{step.step}. {step.tool}: {step.purpose}" for step in state.plan.steps))
    state.messages = [
        {
            "role": "user",
            "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
        }
    ]
    return "act"
```

`llm.parse` asks the model for data that matches a Pydantic class. `Plan` holds the goal and numbered steps, so later code and the interface can use the plan's fields rather than trying to interpret free-form prose.

`app/llm.py` - `parse`:

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

`app/schemas.py` - `Plan`:

```python
class PlanStep(BaseModel):
    step: int
    tool: ToolName
    purpose: str


class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

### Feature engineering

`app/tools.py` - `compute`:

```python
def compute(args: ComputeArgs) -> dict:
    """Filter rows, add derived columns with arithmetic, then aggregate.

    Example: load factor per route
      derive    load_factor = passengers divide seats
      group_by  route
      aggregate mean of load_factor
    """
    rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
    for derive in args.derive:
        for row in rows:
            left = _operand(row, derive.left)
            right = _operand(row, derive.right)
            if derive.op == "add":
                row[derive.name] = left + right
            elif derive.op == "subtract":
                row[derive.name] = left - right
            elif derive.op == "multiply":
                row[derive.name] = left * right
            elif derive.op == "divide":
                row[derive.name] = left / right if right != 0 else 0.0
```

The copies protect the cached CSV rows from accidental changes. Derived columns are added in order, so a later calculation can use a column created by an earlier one; the rest of `compute` calculates the requested aggregate, with optional grouping.

`app/tools.py` - `compute`, grouped result and return value:

```python
        result = {
            group: _aggregate(values, args.aggregate)
            for group, values in sorted(groups.items())
        }

    return {
        "rows_used": len(rows),
        "derived_columns": [derive.name for derive in args.derive],
        "aggregate": f"{args.aggregate}({args.column})",
        "group_by": args.group_by,
        "result": result,
    }
```

### The predictive model

`app/tools.py` - `predict_sentiment`:

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
    predictions, source = classify_comments([row["comment"] for row in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append(
            {
                "feedback_id": row["feedback_id"],
                "route": row["route"],
                "label": label,
                "score": prediction["score"],
            }
        )
        counts[label] = counts.get(label, 0) + 1
```

The tool returns the prediction source, label counts, and the share of negative comments. `classify_comments` tries Hugging Face only when a token is configured; failures use the local word-list fallback.

`app/predict.py` - `classify_comments`:

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({"label": top.label.upper(), "score": round(float(top.score), 3)})
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")
    return [_fallback(comment) for comment in comments], "fallback"
```

### LLM-as-a-judge

`app/graph.py` - `judge_node`:

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    evidence = "\n".join(
        f"- {call.tool}({call.arguments}) -> {call.result_preview}"
        for call in state.tool_calls
    ) or "- (no tools called)"
    prompt = (
        f"Question: {state.question}\n\nTool results:\n{evidence}"
        f"\n\nDraft answer:\n{state.draft_answer}"
    )
    state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
    state.log(
        "judge",
        f"grounded={state.verdict.grounded} score={state.verdict.score}: {state.verdict.feedback}",
    )
```

The judge compares the claims in the draft with the saved tool previews. `Verdict` restricts the returned shape to a grounded flag, a score from 1 to 5, and feedback; an ungrounded answer can trigger one revision.

`app/schemas.py` - `Verdict`:

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

### Graph orchestration and state

`app/graph.py` - `NODES` and `run_graph`:

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}


async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

Each node returns the next node's name, and `run_graph` follows those names until it reaches `END`. The step limit is a final guard against a graph that does not finish.

`app/schemas.py` - `AgentState`:

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None
```

The state is the shared record for one question. The plan, conversation, tool calls, draft, verdict, and trace are passed between nodes in this one object.

### Async Python

`app/graph.py` - `act_node` uses `async def`, `await`, and `asyncio.to_thread`:

```python
async def act_node(state: AgentState) -> str:
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            state.draft_answer = response.output_text
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
```

An `async` function can pause at `await` while network work is in progress, letting the server handle other requests. `asyncio.to_thread` runs ordinary blocking Python work in a worker thread so it does not hold up the event loop.

### Safety

`.gitignore` - secret and generated-file rules:

```gitignore
# Secrets: never commit these
.env
.env.*
!.env.example

# Python and uv
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

`.codex/hooks/guard.py` - command restrictions:

```python
SHELL_RULES = [
    (r"\.env(?!\.example)\b", "Blocked: .env holds secret keys. Reading it would copy them into the model's context. Use .env.example instead."),
    (r"\bgit\s+(commit|push)\b", "Blocked: the student commits and pushes themselves (see HANDBOOK.md section 5)."),
    (r"\b(pip|uv)\s+(install|add)\b", "Blocked: this workshop uses only the dependencies in pyproject.toml."),
]
```

The ignore rules keep secrets and local build files out of Git. The Codex hook checks commands and patches for risky operations, while graph limits cap both tool rounds and total node steps.

`app/graph.py` - safety limits:

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

## Glossary

- **Agent**: a programme that asks a model what to do and can use tools to complete a task.
- **API**: a defined way for two programmes to send requests and responses to each other.
- **Endpoint**: a URL that handles one kind of API request.
- **Tool**: a normal Python function the model may ask the programme to run.
- **Schema**: a description of the fields and types allowed in some data.
- **Pydantic model**: a Python class that validates data against a schema.
- **Structured output**: a model response constrained to a known data shape, such as `Plan`.
- **ReAct**: the repeating cycle of reasoning, acting with a tool, and observing its result.
- **Feature engineering**: creating useful new columns from existing data, such as a load factor.
- **Aggregate**: a calculation that summarises values, such as a mean, sum, minimum, or maximum.
- **Sentiment**: the positive or negative feeling expressed by a comment.
- **Fallback**: a simpler backup used when the preferred model is unavailable.
- **LLM-as-a-judge**: a model call that checks another model's answer against evidence.
- **Async**: a way for a programme to wait on slow work without blocking other tasks.
- **State**: the information kept together while one question moves through the graph.

## Three things to try next

1. Add a new safe filter question, such as "Show flights delayed by more than 30 minutes."
2. Add one derived metric to `compute`, such as fuel used per passenger, then ask for its average by route.
3. Add a few new synthetic comments to a copy of the feedback data and compare the fallback sentiment labels.
