---
title: 'Per-turn metrics and Grafana dashboards for Bedrock AgentCore agents'
description: 'A small Python package that logs turn and tool-call metrics from AgentCore agents and builds matching Grafana dashboards from a runtime ARN.'
pubDate: '2026-12-02'
---

I run agents on Amazon Bedrock AgentCore, and I wanted Grafana to answer a few plain questions. Which users and sessions use the most tokens? Why was this one turn slow? Did it fail in the model or in a tool? Which tools ran at all?

`agentcore-dashboard-metrics` is the package I wrote to get those answers.

## The problem

The data lives in CloudWatch Logs, so the dashboards are CloudWatch Logs Insights queries. Those queries pull fields out of a log line with `parse`, and `parse` is a positional text match:

```text
parse message "UserID: * | SessionID: * | TurnID: * | Status: * | InputTokens: * | OutputTokens: * | TTFTMs: * | LatencyMs: *"
```

If an agent's log line drifts from that shape, the panels show "No data". There is no error. I hit this on an earlier agent: one change added a model ID field in the middle of the line, a later one switched the line to a JSON blob, and each change quietly emptied the dashboards.

The dashboards had a second problem. Every query had the AWS account ID, region and log group hardcoded, in dozens of places across several files. Pointing them at another runtime meant editing JSON by hand.

## What it is

The package handles both halves:

- It writes the metrics log line for you from LangGraph, Strands Agents or CrewAI agents, so the shape can't drift.
- It ships four Grafana dashboards and a CLI that points them at your runtime, given only its ARN.

It has no required dependencies. The framework integrations are duck-typed against the object you pass in, so installing it never pulls in LangChain, Strands or CrewAI. It needs Python 3.9 or newer and is MIT licensed. The current release is 0.6.0, still marked alpha.

## Install

```bash
pip install agentcore-dashboard-metrics
```

## Quick start: logging from an agent

The recommended path is a tracer. Create one, call `.attach()` on your agent, and keep calling the agent the way you already do. Here it is in a Strands agent running on the AgentCore runtime:

```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from agentcore_dashboard_metrics import StrandsTracer

app = BedrockAgentCoreApp()
log = app.logger

@app.entrypoint
async def invoke(payload, context):
    user_id = payload.get("user_id", "anonymous")
    session_id = getattr(context, "session_id", "default-session")
    agent = get_or_create_agent(session_id)  # your own Strands Agent factory

    tracer = StrandsTracer(log, user_id=user_id, session_id=session_id)
    tracer.attach(agent)

    async for event in agent.stream_async(payload.get("prompt")):
        yield event

if __name__ == "__main__":
    app.run()
```

`LangChainTracer` (for a LangGraph `create_react_agent` graph) and `CrewAITracer` work the same way. Each one instruments a single async method: `astream_events`, `stream_async` and `kickoff_async` respectively. A call through any other method, such as LangGraph's `ainvoke`, is not traced.

Every turn now logs one line:

```text
Published metrics — UserID: user-123 | SessionID: sess-abc | TurnID: 3f9c2e1a-... | Status: success | InputTokens: 412 | OutputTokens: 88 | TTFTMs: 640.12 | LatencyMs: 1820.55
```

LangGraph and Strands agents also get one `Call metrics` line per model step and tool call, tied to the turn by `TurnID`:

```text
Call metrics — UserID: user-123 | SessionID: sess-abc | TurnID: 3f9c2e1a-... | CallIndex: 1 | Type: tool | Name: get_weather | Status: success | InputTokens: 0 | OutputTokens: 0
```

For any other framework or a custom loop, there is a context manager:

```python
from agentcore_dashboard_metrics import TurnMetrics

with TurnMetrics(log, user_id=user_id, session_id=session_id) as m:
    result = my_own_agent_call(...)
    m.add_usage(input_tokens=result.input_tokens, output_tokens=result.output_tokens)
    m.add_call(name="get_weather", type="tool")
```

The lines are written when the block exits, including on an exception: the status becomes `error` and the exception is re-raised. There are also one-shot functions, `run_agent_turn`, `run_strands_turn` and `run_crewai_turn`, that run a whole turn and return `(output_text, turn_id)`.

The lines carry IDs, status, token counts, timings and tool or model names. Prompts and responses are not logged.

## Quick start: creating the dashboards

```bash
agentcore-dashboard-metrics create \
  --arn arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/my-agent \
  --output dashboards
```

```text
Parsing runtime ARN
  region      us-east-1
  account id  123456789012
  runtime id  my-agent

Generating dashboards
  [1/4] ███████░░░░░░░░░░░░░░░░░░░░░  25%  home-dashboard.json
  [2/4] ██████████████░░░░░░░░░░░░░░  50%  session-based-dashbaord.json
  [3/4] █████████████████████░░░░░░░  75%  user-based-dashboard.json
  [4/4] ████████████████████████████ 100%  turn-based-dashboard.json

✔ 4 dashboards created successfully
```

The CLI reads the region, account ID and runtime ID from the ARN and derives the log group from AgentCore's default naming, `/aws/bedrock-agentcore/runtimes/<runtime_id>-DEFAULT`. It reads no AWS credentials. It only writes JSON files, which you then import into a Grafana that has a CloudWatch data source. Most panel queries use that data source's default region, so set it to your runtime's region.

The other `create` options:

- `--log-group NAME` if your log group doesn't follow the default naming.
- `--uids '{"session": "myses123"}'` to change dashboard UIDs, for example when two runtimes' dashboards go into one Grafana.
- `--template-dir DIR` to convert your own dashboards instead of the bundled four.
- `--quiet` to print only the output path, for scripts.

## The dashboards you get

| Dashboard | What it shows |
|---|---|
| Home | Top 5 sessions and top 5 users by tokens, turn status breakdown, tokens and call count by tool or model, plus AgentCore's own CloudWatch metrics (`Errors`, `Latency`, `SystemErrors`, `Duration`) |
| Session based | For one session ID: invocations over time, average TTFT, success and error split, session metadata, and a per-turn table |
| User based | For one user ID: token usage per session, totals, invocations over time, and a per-session table |
| Turn based | For one turn ID: user, session, latency, TTFT, status, input and output tokens, and which tools and agents ran, with tokens and calls per tool or model |

The session, user and turn dashboards take their ID from a text-box variable, but you rarely type one. ID cells link across dashboards with the ID and time range carried over, so you can click from Home to a user, then to a session, then to a single turn. The templates are in Grafana's v2 dashboard JSON format (`apiVersion: dashboard.grafana.app/v2`).

## How it works

**Tracers.** `.attach()` replaces the traced method on that one object with a wrapper. The wrapper calls the original method, reads timing and token usage from events as they pass, and yields every event unchanged. The installed framework is not modified and other objects are not touched. Attaching a new tracer to an object that is already wrapped, such as a cached agent reused across requests, swaps the active tracer rather than wrapping it twice. If the caller stops reading early with a `break` or a cancelled task, the turn is not marked as an error.

Token counts are copied from what the framework already reports: LangGraph's `on_chat_model_end` and `on_tool_end` events, and Strands' `AgentResult.metrics`. Strands metrics accumulate over an agent's whole life, so a reused agent would over-report. The tracer takes the latest invocation's usage and compares tool counters against a snapshot taken when the turn started.

**The generator.** It finds the values a dashboard already points at: log-group ARNs, runtime ARNs, `/aws/bedrock-agentcore/runtimes/<id>-DEFAULT` names, and `accountId` and `region` keys. It replaces them in the string values of the parsed JSON, never in keys, and leaves unrelated log groups in the same query alone. All replacements happen in one regex pass, longest match first. Doing them one after another breaks in a subtle way: with an old runtime ID `Agent-x` and a new one `Agent-x2`, the already-replaced `Agent-x2-DEFAULT` would become `Agent-x22-DEFAULT`. A file with nothing to replace raises an error instead of writing an unchanged copy.

That detection is what makes your own dashboards work. Export them from Grafana, put the JSON files in a folder, and run:

```bash
agentcore-dashboard-metrics create \
  --arn arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/my-agent \
  --template-dir my-dashboards \
  --output dashboards/custom
```

Only top-level `*.json` files in the folder are read, and output files keep their input names.

## Design decisions and lessons learned

**The log line is the contract.** One flat, fixed-order line per turn is what `parse` reads reliably. Keeping its format in one package, instead of an f-string in every agent, is the whole point.

**One line per call, not an array.** Logs Insights can't unnest an array inside a log line into rows, but it can group flat lines by name. So each model step and tool call gets its own `Call metrics` line, joined to its turn by `TurnID`.

**Detection beat placeholders.** In 0.4.0 the templates used placeholders like `{{ACCOUNT_ID}}`, so your own dashboards needed editing before conversion. From 0.5.0 the generator detects the existing values instead, and a dashboard exported straight from Grafana works as-is.

**Text-box variables.** When I built these dashboards, I couldn't find a CloudWatch variable type that reads its values from logs. The options were metric-based, and custom metric dimensions cost extra. Text-box variables plus cross-dashboard links avoid both.

**PyPI never reuses a filename.** One `twine upload` returned `400 Bad Request` with no detail. The retry said `400 File already exists`: the first upload had worked. Check `https://pypi.org/pypi/<package>/json` before assuming an upload failed.

## What's next

- CrewAI agents get the turn line but not per-call lines yet. Until then, `add_call()` on `TurnMetrics` records calls by hand.
- I'm still deciding whether the log format should move to structured JSON. That would mean changing every dashboard query with it.

## Links

- PyPI: [agentcore-dashboard-metrics](https://pypi.org/project/agentcore-dashboard-metrics/)
