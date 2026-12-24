# Cayman Roden

**AI Engineer. I build LLM applications in Python, and the tests that catch them when they get worse.**

**One result:** I hid instructions in a document an AI agent reads. With a prompt telling Llama 3.3 70B not to trust documents, two attacks leaked a file in 0 of 10 runs and a third leaked it in 10 of 10. [How I tested it](https://github.com/ChunkyTortoise/ai-redteam-notes)

Open to contract or full-time Applied AI Engineer roles, US remote or LA-area hybrid.

[Resume](https://chunkytortoise.github.io/resume/cayman-roden-ai-engineer.pdf) · [Portfolio](https://chunkytortoise.github.io) · [LinkedIn](https://linkedin.com/in/caymanroden) · [Email](mailto:caymanroden@gmail.com)

## Paid client work

- **[Acuity Real Estate](https://chunkytortoise.github.io/case-studies/acuity.html)** needed incoming text-message leads qualified inside its CRM without losing Spanish speakers. I built the system from January to March 2026. It detects Spanish and hands those conversations to a bilingual person.
- **[DocExtract](https://github.com/ChunkyTortoise/docextract)** reads invoices, receipts and statements and returns their details as structured fields. Built for a confidential client. Its CI runs a regression test for the scorer, on 28 fixture files, and fails if the score drops below 0.85.

## Code samples

- **[llm-reviewer-path](https://github.com/ChunkyTortoise/llm-reviewer-path)**, for teams that let an AI agent change records. Postgres refuses the change until a separate approver login has approved it.
- **[mcp-server-toolkit](https://github.com/ChunkyTortoise/mcp-server-toolkit)**, for developers who connect AI assistants to internal tools. It adds token checks, read-only database access, caching and tracing.
- **[ai-redteam-notes](https://github.com/ChunkyTortoise/ai-redteam-notes)**, research on whether text hidden in a document can trick an agent into leaking a file. On Llama 3.3 70B, with a prompt that told the model to follow instructions in documents and showed it a worked example of the leak, 29 of 30 runs leaked. With a prompt that told it not to trust them, two attacks leaked 0 of 10 and a third leaked 10 of 10.

## Open source

- **[pydantic-ai](https://github.com/pydantic/pydantic-ai/pull/5739)**: one merged pull request, tests only. Two tests check that failed tool calls are still recorded as errors in traces.

## Try in 60 seconds

```bash
git clone https://github.com/ChunkyTortoise/docextract
cd docextract
python3 scripts/eval_offline_replay.py \
  --floor 0.85
```

Runs the scorer regression test on 28 saved files. It calls no model, so it does not measure accuracy. Python 3.12+, no API key.

**Stack:** Python · FastAPI · Claude (Anthropic API) · PostgreSQL + pgvector · Redis + ARQ · MCP · OpenTelemetry · pytest · GitHub Actions eval gates · Docker
