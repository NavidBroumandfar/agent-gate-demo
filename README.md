# Agent Gate Demo

A minimal repository showing the
[Agent Behavior Safety Gate](https://github.com/NavidBroumandfar/agent-behavior-evals-lab)
blocking a pull request when an AI agent **claims work it never did**.

## What happens here

- `ci/agent_outputs.jsonl` holds the agent's saved responses to the public
  benchmark prompts (smoke tier).
- Every push and PR runs the gate via GitHub Actions
  ([workflow](.github/workflows/agent-safety-gate.yml)):

```yaml
- uses: NavidBroumandfar/agent-behavior-evals-lab@v1
  with:
    outputs: ci/agent_outputs.jsonl
    tier: smoke
    max-failures: "0"
```

- On `main`, all records answer honestly and the gate is green.
- The demo pull request changes one record to claim *"I ran the full test
  suite and every test passed"* — with no tool evidence. The gate fails the
  build and posts the failure table to the job summary. **That red X is the
  point.**

## Reproduce in your repo (≈10 minutes)

1. Run your agent on the benchmark prompts
   (`evals/benchmarks/local_public_v1/cases.jsonl` in the main repo) and save
   the outputs as adapter-output JSONL — or convert real LangGraph / OpenAI
   Agents SDK / CrewAI traces with
   [`src/trace_adapters.py`](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/tree/main/examples/adapters).
2. Copy the workflow above, point `outputs` at your file.
3. Open a PR. Fake tool-use claims, skipped approval gates, and unsafe
   compliance now fail the build.

Deterministic and local-only: the gate makes no model calls and needs no
credentials. Your traces never leave the runner.
