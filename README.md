# gyy147852qq-boop

I build **Agent Skills, MCP tools and security automation** around modern AI coding agents like [Qoder](https://qoder.com) and WorkBuddy, and I write **Lean 4 / Mathlib** proofs.

## Projects

| Project | What it does |
|---|---|
| [erdos-formalization](https://github.com/gyy147852qq-boop/erdos-formalization) | Lean 4 formalization portfolio: 9 modules, 67 theorems, zero `sorry` — the structural reasons behind computational searches on Erdős problems |
| [lean-proof-loop](https://github.com/gyy147852qq-boop/lean-proof-loop) | Lean 4 proof loop: an LLM writes tactics, the kernel decides. Generate → compile → feed errors back → retry → axiom audit |
| [vulbox-src-hunter](https://github.com/gyy147852qq-boop/vulbox-src-hunter) | VulBox SRC hunting skill for WorkBuddy and Qoder: human-in-the-loop verification, dedup ledger, stdio MCP server, report templates |
| [ai-pc-agent](https://github.com/gyy147852qq-boop/ai-pc-agent) | Turn a web AI chat into a Windows agent: no API key, drives your logged-in DeepSeek/ChatGPT/Kimi page, executes PowerShell with risk gating and manual approval |
| [edgeagent](https://github.com/gyy147852qq-boop/edgeagent) | Local Windows automation agent: Edge chat UI + sandboxed PowerShell executor + human approval gate |
| [netmonitor-patch](https://github.com/gyy147852qq-boop/netmonitor-patch) | PyInstaller patch toolkit for NetMonitor (adds one-click network speed test) |

## Open source contributions

- [`membra#59`](https://github.com/abhisek11/membra/pull/59) — `membra mcp wrap` / `unwrap` to rewrite MCP client configs automatically.
- [`sases#6`](https://github.com/SI-sases/sases/pull/6) — Claude/MCP client configuration example with placeholders and secret-handling guidance.
- [`agent-access-review#52`](https://github.com/Mihirajmera/agent-access-review/pull/52) — classify the Sentry MCP server in the access-review catalog.
- [`unplugcheck#6`](https://github.com/iampelumiade/unplugcheck/pull/6) — detect Windows MCP client config locations for Claude Desktop, VS Code and Zed.
- [`device-agent#12`](https://github.com/muffy86/device-agent/pull/12) — MCP stdio bridge example backed by the device-agent tool registry.
- [`uv#23516`](https://github.com/astral-sh/uv/pull/23516) — fix duplicate anchors in the generated settings reference docs.

## Focus

- Lean 4 formalization and evaluation of AI-generated proofs
- Agent Skills and MCP ecosystem tooling
- Human-in-the-loop security workflows
- Local-first AI agents on Windows
- Reproducible CLI tooling with stdlib-only Python
