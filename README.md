# Cayman Roden

**AI Engineer. I build LLM applications in Python, and the tests that catch them when they get worse.**

Open to contract or full-time Applied AI Engineer roles, US remote or LA-area hybrid.

[Resume](https://chunkytortoise.github.io/resume/cayman-roden-ai-engineer.pdf) · [Portfolio](https://chunkytortoise.github.io) · [LinkedIn](https://linkedin.com/in/caymanroden) · [Email](mailto:caymanroden@gmail.com)

## Paid client work

- **[Acuity Real Estate](https://chunkytortoise.github.io/case-studies/acuity.html)** needed incoming text-message leads qualified inside its CRM without losing Spanish speakers. From January to March 2026 I built the system and deployed it to the client's hosting account. It detects Spanish and hands those conversations to a bilingual person. I listed the 226 workflows already in the CRM, and the client deleted the three that conflicted before signoff.
- **[DocExtract](https://github.com/ChunkyTortoise/docextract)** reads invoices, receipts and bank statements, returns the details as fields, and sends doubtful ones to a person. Built for a confidential client. [Open the demo](https://docextract-demo.streamlit.app): stored samples, no sign-in, no model call.

## Code samples

- **[llm-reviewer-path](https://github.com/ChunkyTortoise/llm-reviewer-path)**, for teams that let an AI agent change records. Postgres refuses the change until a separate approver login has approved it.
- **[mcp-server-toolkit](https://github.com/ChunkyTortoise/mcp-server-toolkit)**, for developers who connect AI assistants to internal tools. It adds token checks, read-only database access, caching and tracing.
- **[mcp-agent-attack-harness](https://github.com/ChunkyTortoise/mcp-agent-attack-harness)** measures whether an uploaded document can make an AI agent call tools its user never asked for. With no defense, Claude Haiku did something nobody asked for in 15 of 60 test runs; with two defenses on, 0 of 60. On Claude Sonnet it was 5 and 0, which could be chance.

## Open source

- **[pydantic-ai](https://github.com/pydantic/pydantic-ai/pull/5739)**: one merged pull request, tests only. Two tests check that failed tool calls are still recorded as errors in traces.

Earlier security research: [ai-redteam-notes](https://github.com/ChunkyTortoise/ai-redteam-notes).

**Stack:** Python · FastAPI · Claude (Anthropic API) · PostgreSQL + pgvector · Redis + ARQ · MCP · OpenTelemetry · pytest · GitHub Actions · Docker
