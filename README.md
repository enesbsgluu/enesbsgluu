# Enes Başoğlu

I build AI agent systems that can be governed and measured:

- authority lives in configuration;
- anything that leaves the company waits for a person;
- no claim goes out without a source;
- results tables are written by the evaluation scripts, not typed by hand.

I run [QANATONE](https://www.qanatone.com).

## Projects

Source-available under PolyForm Noncommercial: free to read, run and study; commercial use needs a licence.

**[agent-holding](https://github.com/enesbsgluu/agent-holding)** is a governed multi-agent RAG system over SEC 10-K filings. Live demo: [agent-holding-demo.onrender.com](https://agent-holding-demo.onrender.com).

- BM25, LSA and neural embeddings fused and reranked, with a Qdrant vector-database backend. Plus a two-layer prompt-injection defence, an A/B/C approval gate and a hash-chained audit trail.
- Cited answers. Every number is checked against its source, its claim, its date and its direction (rose / fell). The validator blocks 98.2% of deliberately corrupted answers.
- One OpenTelemetry trace per request, checked in Jaeger by CI. A LangGraph version gives the same answers on all 60 gold questions. It runs in Docker.
- Held-out test with a live model (Gemini Flash-Lite, run once after the protocol was committed): the right evidence cited 75.0% of the time, against 64.3% for the offline baseline.

**[kalkan](https://github.com/enesbsgluu/kalkan)** is a static security auditor for AI-agent projects.

- It finds tool poisoning, hidden instructions, exfiltration directives, hard-coded secrets, unpinned MCP servers and over-broad permissions, in JSON, YAML, Python and TypeScript. Output is SARIF for GitHub code scanning.
- It has been through two blind real-world scans with the detectors frozen before cloning. In the second, the repository list was also published first.
- The wrong findings are published too: 6 of 42 in the second scan.

**[n8n-creative-ops](https://github.com/enesbsgluu/n8n-creative-ops)** is an n8n workflow that turns an ad brief into guarded copy, waits for a person, and only then creates a paused Meta ad draft.

- Brand rules are retrieved by embedding search. Every draft passes deterministic guardrails, and a failed draft gets one repair round.
- The workflow file is generated from tested code. CI runs it in a real n8n end to end.
- All four live-model runs are kept in the README as they happened. Two of them failed an independent re-check that the workflow itself had passed, and both causes were fixed.

**[qanatone-agents](https://github.com/enesbsgluu/qanatone-agents)** holds 37 agent cards defined by authority rather than personality.

- A 12-rule linter checks them. On its first run it found two real problems in the hand-written cards. One was authority: a booking agent could propose meeting times without a person's approval.
- The cards render to Claude Code subagents, to `AGENTS.md`, and to an authority file that agent-holding's approval gate loads. There, all 72 of their actions are tested by behaviour: a level-C action never runs before a person approves it.

## How the work is checked

- Dev and held-out test splits are fixed before tuning. Changes are tuned on dev only; the test split is reported, never tuned on.
- In blind evaluations the code is frozen before any new data is opened.
- CI on every repository runs the tests, a Kalkan scan and CodeQL. Secret scanning and Dependabot are on. agent-holding also fails the build if any metric drops below its regression floor.
- New commits are signed, and GitHub Actions are pinned to commit SHAs.

A research engine I built (closed source) analyses how management teams decide, sector by sector, across 747 US companies in four sectors, from their own filings.

Contact: info@qanatone.com
