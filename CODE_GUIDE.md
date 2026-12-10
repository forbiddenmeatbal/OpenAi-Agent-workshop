# Halcyon Air Data Agent code guide

## What this agent does

You ask questions about a fictional airline in a chat page. The program looks up flights, calculates figures such as how full they were, and estimates how passengers felt from their comments. The page shows the answer and the steps taken to produce it.

## Every file in the repo

“Starter” identifies material supplied by the workshop.

| File | Layer | What it does | Built in stage |
| --- | --- | --- | --- |
| `.agents/skills/explain-code/SKILL.md` | Codex skill | Specifies the sections and excerpts for this guide. | Starter, used in 6 |
| `.agents/skills/preflight-check/SKILL.md` | Codex skill | Checks publication readiness. | Starter |
| `.agents/skills/tutor/SKILL.md` | Codex skill | Explains workshop code and errors. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Codex skill | Directs Codex through one stage and its tests. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Specification | Defines the table discovery and reading tools. | Starter, used in 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Specification | Defines the model and tool loop. | Starter, used in 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Specification | Defines planning and table calculations. | Starter, used in 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Specification | Defines feedback classification. | Starter, used in 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Specification | Defines the optional judge and retry. | Starter, used in 5 |
| `.agents/skills/workshop-stage/references/stage-6.md` | Specification | Defines the guide and its test. | Starter, used in 6 |
| `.codex/hooks.json` | Codex configuration | Registers the guard script at session start and before tool use. | Starter |
| `.codex/hooks/guard.py` | Codex guard | Blocks commands and edits that match workshop rules. | Starter |
| `.env.example` | Configuration template | Lists optional and required settings with example values. | Starter |
| `.gitattributes` | Git configuration | Lets Git normalise text line endings. | Starter |
| `.gitignore` | Git configuration | Ignores local secrets, caches, and editor files. | Starter |
| `AGENTS.md` | Repository instructions | Defines editing limits, Python conventions, and teaching expectations. | Starter |
| `CODE_GUIDE.md` | Documentation | Maps the files and explains the current code. | 6 |
| `HANDBOOK.md` | Documentation | Covers setup, stages, and submission. | Starter |
| `README.md` | Documentation | Introduces the project and gives commands to get started. | Starter |
| `SETUP.md` | Documentation | Helps students prepare accounts and local tools. | Starter |
| `app/__init__.py` | Python package | Marks the app directory as a Python package. | Starter |
| `app/graph.py` | Orchestration | Runs planning, tool use, review handoff, and answer delivery. | 2 and 3 built, 5 optional |
| `app/llm.py` | Model client | Sends requests to OpenRouter and parses structured replies. | Starter, OpenRouter configuration fixed during the workshop |
| `app/main.py` | API | Serves the chat page, health check, and chat endpoint. | Starter |
| `app/predict.py` | Prediction | Labels comments through Hugging Face or the offline keyword classifier. | 4 |
| `app/schemas.py` | Data contracts | Defines expected shapes for requests, tool arguments, plans, verdicts, and state. | Starter |
| `app/static/index.html` | Browser interface | Sends questions and renders answers and traces. | Starter |
| `app/tools.py` | Tools | Loads and filters rows, calculates summaries, and reports sentiment. | 1, 3, and 4 |
| `data/feedback.csv` | Data | Contains fictional passenger comments linked to flights and routes. | Starter |
| `data/flights.csv` | Data | Contains fictional flight rows with seats, passengers, fares, and delays. | Starter |
| `data/routes.csv` | Data | Contains fictional route names, cities, distances, and launch years. | Starter |
| `pyproject.toml` | Project configuration | Declares Python dependencies and test settings. | Starter |
| `submission-qr.png` | Workshop asset | Provides the QR code for the submission form. | Starter |
| `tests/test_stages.py` | Tests | Checks workshop stages with controlled examples and fake model replies. | Starter |
| `uv.lock` | Dependency lock | Records resolved packages for repeatable setup. | Starter |

## The journey of one question

1. You open the page served by `index()` and ask “What is the average load factor for each route?” The browser’s `ask()` sends the question to `POST /api/chat` as JSON.
2. `chat()` receives a validated `ChatRequest` and calls `run_graph()`, which creates `AgentState` and starts at `plan_node()`.
3. `plan_node()` calls `llm.parse()` to get a structured plan and puts it in the conversation with the question.
4. `act_node()` asks the model what to do next through `llm.respond()`. A typical first request uses `run_tool()` to call `describe_table()` and check the flight column names.
5. `run_tool()` can call `compute()` to derive load factor as passengers divided by seats and group by route. `_aggregate()` takes the mean of the flight-level ratios for each group.
6. `act_node()` shares the tool results with the model and saves its eventual text as the draft. The current `judge_node()` logs that review was skipped, and `answer_node()` copies the draft to the final answer.
7. `chat()` returns a `ChatResponse`. The browser’s `ask()` displays the answer and calls `renderTrace()` to show the plan and tool calls under **How I got this answer**.

## Key workflows with code

### Tools and their schemas

**`app/tools.py` · TOOLS**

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

**`app/tools.py` · tool_schemas**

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

**`app/tools.py` · run_tool**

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


The registry connects each tool name to its function and Pydantic argument model. `tool_schemas()` advertises the available tools to the language model, and `run_tool()` validates incoming arguments before dispatching the call.

### The ReAct loop

**`app/graph.py` · act_node, first part**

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

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
            state.messages.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": result_text,
```

**`app/graph.py` · act_node, continued**

```python
            })
            state.tool_calls.append(ToolCallRecord(
                tool=call.name,
                arguments=json.loads(call.arguments or "{}"),
                result_preview=result_text[:400],
            ))
            state.log("act", f"called {call.name}")

    state.draft_answer = (
        "I ran out of tool rounds before reaching an answer. Try a narrower question."
    )
    state.log("act", "stopped: tool round limit reached")
    return "judge"
```


The model can request tools or finish with text on each turn. The loop pairs each tool result with its request by call ID and feeds it back to the model, while keeping a preview for the trace.

### Planning with structured output

**`app/graph.py` · plan_node**

```python
async def plan_node(state: AgentState) -> str:
    """Write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(
        f"{step.step}. {step.tool}: {step.purpose}" for step in state.plan.steps
    ))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

**`app/llm.py` · parse**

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

**`app/schemas.py` · PlanStep and Plan**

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


The model returns a `Plan` whose steps carry a number, a tool name, and a purpose. The planning node shares the plan as JSON with the model turn that begins tool use.

### Feature engineering

**`app/tools.py` · compute, derivation**

```python
def compute(args: ComputeArgs) -> dict:
    """Filter rows, add derived columns with arithmetic, then aggregate.

    Example: load factor per route
      derive    load_factor = passengers divide seats
      group_by  route
      aggregate mean of load_factor
    """
    rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
    for derivation in args.derive:
        for row in rows:
            left = _operand(row, derivation.left)
            right = _operand(row, derivation.right)
            if derivation.op == "add":
                row[derivation.name] = left + right
            elif derivation.op == "subtract":
                row[derivation.name] = left - right
            elif derivation.op == "multiply":
                row[derivation.name] = left * right
            elif derivation.op == "divide":
                row[derivation.name] = left / right if right != 0 else 0.0

    if rows and args.column not in rows[0]:
        raise ValueError(f"Unknown column '{args.column}'")
```

**`app/tools.py` · compute, aggregation and return**

```python
    count_rows = args.aggregate == "count"
    if args.group_by is None:
        values = [1.0 if count_rows else float(row[args.column]) for row in rows]
        result = _aggregate(values, args.aggregate)
    else:
        groups: dict[str, list[float]] = {}
        for row in rows:
            group = str(row[args.group_by])
            value = 1.0 if count_rows else float(row[args.column])
            groups.setdefault(group, []).append(value)
        result = {
            group: _aggregate(values, args.aggregate)
            for group, values in sorted(groups.items())
        }

    return {
        "rows_used": len(rows),
        "derived_columns": [derivation.name for derivation in args.derive],
        "aggregate": f"{args.aggregate}({args.column})",
        "group_by": args.group_by,
        "result": result,
    }
```


The tool calculates derived columns on copies of the matching rows, so the original table data is preserved. It then summarises the chosen column across all matches or for each group.

### The predictive model

**`app/tools.py` · predict_sentiment, classification and counting**

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[:args.limit]
    predictions, source = classify_comments([row["comment"] for row in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1
```

**`app/tools.py` · predict_sentiment, result**

```python
    total = len(per_row)
    return {
        "model_source": source,
        "rows_scored": total,
        "counts": counts,
        "share_negative": round(counts.get("NEGATIVE", 0) / total, 3) if total else 0.0,
        "predictions": per_row,
    }
```

**`app/predict.py` · classify_comments**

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
                results.append({
                    "label": top.label.upper(),
                    "score": round(float(top.score), 3),
                })
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")

    return [_fallback(comment) for comment in comments], "fallback"
```


The tool pairs each feedback row with its predicted label and score. The classifier tries Hugging Face when a token is configured and uses an offline keyword classifier if the request fails or no token is available. The result identifies the model source and gives the share of scored comments labelled negative.

### LLM-as-a-judge

**`app/graph.py` · judge_node**

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    # TODO (Stage 5, stretch): replace this placeholder with an LLM-as-a-judge check.
    state.log("judge", "skipped (Stage 5 not built yet)")
    return "answer"
```

**`app/schemas.py` · Verdict**

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```


The current judge node logs a skipped review and advances to the answer. The optional Stage 5 specification uses the `Verdict` model to record whether the tool results support the draft, assign a score, and give feedback for up to one revision.

### Graph orchestration and state

**`app/graph.py` · NODES and run_graph**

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

**`app/schemas.py` · AgentState**

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None

    def log(self, node: str, detail: str) -> None:
        self.trace.append(TraceStep(node=node, detail=detail))
```


`NODES` maps step names to functions, and `run_graph()` follows the step name that each function returns. The nodes share one `AgentState`, which holds the question, conversation, results, draft, and trace.

### Async Python

**`app/llm.py` · respond**

```python
async def respond(instructions: str, input_items: list[Any], tools: list[dict]) -> Any:
    """One turn of the ReAct loop: the model either calls tools or answers."""
    return await get_client().responses.create(
        instructions=instructions,
        input=input_items,
        tools=tools,
        tool_choice="auto",
        **_common_params(),
    )
```

**`app/graph.py` · act_node, tool execution**

```python
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```


An `async def` function can pause at `await` while the server handles other work. The model request waits for the network, and `asyncio.to_thread()` moves synchronous tool execution off the server’s event loop.

### Safety

**`.gitignore` · Secret file patterns**

```text
# Secrets: never commit these
.env
.env.*
!.env.example
```

**`.codex/hooks/guard.py` · Rule checks**

```python
rules = SHELL_RULES if tool == "Bash" else PATCH_RULES if tool == "apply_patch" else []
for pattern, reason in rules:
    if re.search(pattern, command):
        print(reason, file=sys.stderr)
        sys.exit(2)

sys.exit(0)
```

**`app/graph.py` · Round, revision, and graph step limits**

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```


Git ignores local secret files and allows the example configuration to be shared. The workshop hook checks configured rules before commands and edits, and the round and graph step limits bound execution. The revision limit is reserved for the optional judge.

## Glossary

- **Agent** — a program that lets a model use tools and respond to their results.
- **API endpoint** — a URL where a program sends a request.
- **Tool** — a Python function that the model can ask the application to run.
- **Tool schema** — a description of the arguments a tool accepts.
- **Pydantic model** — a Python class that defines and validates a data shape.
- **Structured output** — a model reply that follows a requested shape.
- **ReAct** — a loop in which the model takes actions and reads their results.
- **Graph node** — a function that performs a step and names the next step.
- **State** — information the graph carries from one step to the next.
- **Derived column** — a new column calculated from values in a row.
- **Aggregation** — combining several values into a summary such as a mean or count.
- **Sentiment** — the positive or negative tone predicted for a comment.
- **Grounded answer** — an answer whose claims are supported by the available evidence.

## Three things to try next

1. Add a starter question to the chat cards in `app/static/index.html`, such as “How many flights departed late on SIN-NRT?”
2. Change the default limit in `ReadRowsArgs` from 20 to 10 and call `read_rows` without a limit to see the difference.
3. Add one word to the offline classifier’s negative vocabulary and compare how it labels the same comment before and after the change.
