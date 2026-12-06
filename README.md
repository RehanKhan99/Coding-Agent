# decode

`decode` is a terminal-first coding agent built in Python. It combines a steerable Rich/prompt-toolkit terminal interface with a Pydantic-AI ReAct loop, a tool registry, permissions, context management, sandbox backends, session recording, subagents, and evaluation tooling.

## Architecture

- **CLI and TUI:** `decode.cli` uses Click; the terminal UI streams agent events and accepts user input.
- **Agent loop:** `src/decode/agent` coordinates model requests, tool calls, retries, and conversation state.
- **Tools:** `src/decode/tools` provides file, shell, web, LSP, task, approval, skills, and subagent operations.
- **Harness:** `src/decode/harness` manages queueing and runner decisions around agent turns.
- **Permissions:** `src/decode/permissions` defines allow/deny rules and enforces approvals.
- **Context:** `src/decode/context` stores session logs and compacts long conversations.
- **Sandboxes:** `src/decode/sandbox` supports host, Docker, and Modal execution.
- **Observability:** `src/decode/observability` reports cost and tracing through providers such as Opik.
- **Recording:** `src/decode/runtime/recording.py` records runs for replay and debugging.
- **Evaluations:** `evals/` contains benchmark tasks, regression cases, and evaluation runners.

```text
User -> Click CLI -> TUI -> Agent Loop -> Model
                       |             |
                       |             +-> Tool Registry -> Files / Bash / Web / LSP
                       |
                       +-> Harness -> Sandbox / Permissions / Context / Recording
```

## Installation

### Requirements

- macOS or Linux
- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/)
- Docker, optionally, for Docker sandboxing
- A supported model-provider API key

### Setup

```bash
git clone <your-repository-url>
cd building-a-coding-agent-from-scratch-course

make install
cp .env.example .env
```

Add one provider key to `.env`:

```env
GEMINI_API_KEY=your_key
# or
OPENROUTER_API_KEY=your_key
```

Start the terminal agent:

```bash
uv run decode
```

Install the `decode` command globally for editable use:

```bash
make install-cli
decode
```

## Development

```bash
make test
make lint-check
make format-check
make ci
```

Use `make help` to list all available commands.

## License

This project was created by Paul-Emil Iusztin and is distributed under the [Apache License 2.0](LICENSE). This repository is a modified fork maintained by Rehan Khan; the upstream copyright and license notices are retained.
