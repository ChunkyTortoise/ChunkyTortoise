# Cayman Roden

**AI Engineer. I build LLM applications in Python, and the tests that catch them when they get worse.**

Open to contract or full-time AI Engineer roles, US remote.

[Resume](https://chunkytortoise.github.io/resume/cayman-roden-ai-engineer.pdf) · [Portfolio](https://chunkytortoise.github.io) · [LinkedIn](https://linkedin.com/in/caymanroden) · [Email](mailto:caymanroden@gmail.com)

## Paid client work

- **[Acuity Real Estate](https://chunkytortoise.github.io/case-studies/acuity.html)** needed incoming text-message leads qualified inside its CRM without losing Spanish speakers. The system ran January to March 2026, detected Spanish and handed those conversations to a bilingual person. The client reported 500+ leads.
- **[DocExtract](https://github.com/ChunkyTortoise/docextract)** reads invoices, receipts and statements so nobody has to type them in. Built for a confidential client. On 28 made-up samples it scores 95.5% for getting the fields right, with part credit for near matches. That is re-scored from saved results, not live accuracy, and a CI check fails if it drops below 85%.

## Code samples

- **[llm-reviewer-path](https://github.com/ChunkyTortoise/llm-reviewer-path)**, for teams that let an AI agent change records. Postgres refuses the change until a separate approver login has approved it.
- **[mcp-server-toolkit](https://github.com/ChunkyTortoise/mcp-server-toolkit)**, for developers who connect AI assistants to internal tools. It adds token checks, read-only database access, caching and tracing.
- **[ai-redteam-notes](https://github.com/ChunkyTortoise/ai-redteam-notes)**, research on whether text hidden in a document can trick an agent into leaking a file. On Llama 3.3 70B with a defensive prompt, two attacks leaked nothing in 10 tries each. A third leaked the file 10 times out of 10.

## Try in 60 seconds

```bash
git clone https://github.com/ChunkyTortoise/docextract && cd docextract && python3 scripts/eval_offline_replay.py --floor 0.85
```

Replays 28 committed extraction fixtures against the CI floor. Python 3.12+, no API key.

**Stack:** Python · FastAPI · Claude (Anthropic API) · PostgreSQL + pgvector · Redis + ARQ · MCP · OpenTelemetry · pytest · GitHub Actions eval gates · Docker
