# Debug Agent

A debugging skill for AI coding agents. It helps your agent find bugs using evidence from the running code instead of guesswork.

## Getting Started

```bash
npx debug-agent@latest init
```

This installs the published upstream `debug-agent` skill for detected agents such as Claude Code, Cursor and Codex.

## Usage

- **Claude Code / Codex:** `/debug-agent <describe your issue>`
- **Cursor:** ask the agent to "use the debug-agent skill" and describe the issue

## How It Works

1. The agent forms hypotheses about the cause.
2. It adds lightweight NDJSON logging to your code.
3. You reproduce the bug.
4. It reads the logs to confirm or reject each hypothesis.
5. It applies a fix backed by the log evidence, then verifies it.
