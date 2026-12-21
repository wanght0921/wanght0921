# Hi, I'm Eddie Wang

Indie developer building lightweight, zero-dependency Python CLI tools and AI writing / coding guardrails.

Most of my projects stick to one constraint: **Python 3.8+ standard library only**—no API keys, no heavy installs, runnable straight from a clone or via `pip` / `pre-commit` / GitHub Actions.

## Open-Source Projects

| Project | What It Does | Latest |
| --- | --- | --- |
| [**gpt-lag-doctor**](https://github.com/wanght0921/gpt-lag-doctor) | Diagnose why ChatGPT web output slows down (browser DOM reflow lag, extension conflicts, oversized context, proxy SSE buffering, throttling, or OpenAI outages). Includes a read-only DevTools probe, persistent `content-visibility: auto` userscript/Stylus CSS, multi-proxy comparison, and `.zip` export handoff generation. | ![Release](https://img.shields.io/github/v/release/wanght0921/gpt-lag-doctor?label=) |
| [**diff-cheat-guard**](https://github.com/wanght0921/diff-cheat-guard) | Catch AI coding agents cheating to pass CI: diff-aware linter for deleted/diluted assertions, skipped tests, commented-out checks, swallowed exceptions, lint/type suppressions, disabled TLS checks, and lowered coverage gates. Outputs `text`, `json`, `markdown`, `github`, and `sarif`. | ![Release](https://img.shields.io/github/v/release/wanght0921/diff-cheat-guard?label=) |
| [**zh-anti-slop**](https://github.com/wanght0921/zh-anti-slop) | Lightweight Chinese anti-AI-slop rules (`AGENTS.md`), Agent Skill (`SKILL.md`), `pre-commit` hook, and local linter covering cliché phrases, parallel templates, chatbot fillers, bold-heading lists, zero-width characters, and `--fix` cleanup. | ![Release](https://img.shields.io/github/v/release/wanght0921/zh-anti-slop?label=) |
| [**makefun-guide**](https://github.com/wanght0921/makefun-guide) | A step-by-step getting-started guide to make.fun: entering AI-agent bounties, submitting entries, and claiming USDC rewards. | — |

## Principles

- **Zero runtime bloat:** prefer stdlib parsers and local rules over mandatory cloud services.
- **Actionable output:** emit GitHub Actions annotations, SARIF, JSON, or exact commands instead of vague warnings.
- **Readable prose and tests:** every repo ships automated unit tests and CI checks across Python 3.10–3.12.

## Feedback

Feel free to open an issue on any repository with real false positives, DOM selector changes, or new rule ideas.
