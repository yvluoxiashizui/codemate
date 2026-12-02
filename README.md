# CodeMate

A local coding agent written in Go with the standard library only. It reads a repository, edits files and runs commands from the terminal, driving multi-step tasks to completion. Tool calls use a text protocol, context is assembled section by section under a character budget, and session state plus memory live on disk so an interrupted task can be resumed.

[中文说明](README.zh.md)

## Capabilities

- **Turn loop**: build the prompt, call the model, parse the reply, run the tool, feed the result back, repeat until the model returns a final answer. Tool steps and model retries are counted separately; when steps run out the loop makes one extra request that asks for a final answer only.
- **Tool protocol**: the model returns exactly one `<tool>...</tool>` or `<final>...</final>` block. Malformed replies are not retried as-is; the format hint is appended to history so the model can see its own mistake and correct it.
- **Built-in tools**: `list_files`, `search`, `read_file`, `write_file`, `patch_file`, `run_shell`, `load_skill`, `delegate`. `patch_file` requires the target text to occur exactly once and is rejected before execution otherwise. Every result carries status, error code, risk level and affected paths.
- **Sub-agent delegation**: `delegate` spawns a read-only child agent for investigation and returns only its conclusion to the parent context; nesting depth is capped.
- **Context management**: each prompt is split into five sections (prefix, memory, relevant notes, history, current request) with individual budgets and floors; when the total exceeds the limit, sections are reduced in a fixed order. History is layered by recency: recent entries keep their text, older ones collapse to one line and are deduplicated by key.
- **Memory**: short-term memory holds the task summary, file summaries and process notes; long-term memory persists across sessions in four categories (project conventions, key decisions, dependency facts, user preferences). Saying "remember this" promotes notes automatically, and a newer note on the same subject replaces the older one.
- **Permission gates**: three checks for paths outside the workspace, dangerous commands and file modifications; the policy can be ask, auto or never. Read-only mode and a per-run tool allowlist are supported.
- **Security boundary**: secret-looking environment variables are redacted before anything is written to artifacts or session files; child processes inherit only allowlisted environment variables.
- **Diff review**: a unified diff is generated before any write and shown for confirmation.
- **Session resume**: history, workspace fingerprint and checkpoints are persisted together; if the fingerprint, model or tool signature changed, resume is refused and a runtime identity mismatch event is recorded.
- **Run artifacts**: every run writes model requests, parse results, tool executions, task state, checkpoints and a summary report into its run directory.
- **Model providers**: OpenAI-compatible, Anthropic-compatible and Ollama; request timeout, sampling parameters, output limit and prompt caching are supported.
- **Evaluation**: task sets load from a file and are validated; metrics come either from in-memory results or from aggregated run artifacts; ablation, context pressure, memory dependency and regression experiments are built in.
- **Skills**: scans `SKILL.md` files and loads their bodies on demand.

## Build

```bash
go build -o bin/codemate ./cmd/codemate
```

## Flags

```bash
bin/codemate                       # interactive mode
bin/codemate --resume latest       # resume the most recent session
bin/codemate --read-only           # read-only tools only
bin/codemate --tool read_file --tool search
bin/codemate --approval auto       # ask | auto | never
bin/codemate --max-new-tokens 512
```

## Evaluation

```bash
go run ./cmd/eval                                  # run the built-in task set
go run ./cmd/eval -benchmark tasks.json            # run a task set file
go run ./cmd/eval -ablate context_reduction        # ablation comparison
go run ./cmd/eval -stress                          # context pressure measurement
go run ./cmd/eval -save-baseline base.json         # record a baseline
go run ./cmd/eval -baseline base.json -tolerance 0.05   # regression check, non-zero exit above tolerance
go run ./cmd/eval -memory "the token expires in 30 minutes"  # memory dependency probe
go run ./cmd/eval -runs .codemate/runs             # aggregate past run artifacts
```

Task set format:

```json
{
  "version": 1,
  "tasks": [
    {
      "name": "create a file",
      "prompt": "write hi into hello.txt",
      "files": {"a.txt": "initial content"},
      "check": {"type": "file_contains", "path": "hello.txt", "text": "hi"}
    }
  ]
}
```

Supported check types are `file_equals`, `file_contains`, `file_missing` and `file_not_contains`. Fixture paths may not be absolute or escape the workspace.

`MINI_CODE_MODEL_MODE=mock` runs the pipeline offline; every task fails by design, so it only verifies the plumbing.

## Configuration

Model settings live in `~/.mini-code/settings.json` or in the project-local `.mini-code/settings.json`. OpenAI-compatible, Anthropic-compatible and Ollama endpoints are supported.

A project `.env` is also picked up: the program walks up from the current directory and fills in missing keys, while real environment variables take precedence. Recognised keys: `ANTHROPIC_MODEL`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY`, `OPENAI_MODEL`, `OLLAMA_MODEL`, `MINI_CODE_PROVIDER`, `MINI_CODE_TIMEOUT`, `MINI_CODE_TEMPERATURE`, `MINI_CODE_TOP_P`, `MINI_CODE_MAX_OUTPUT_TOKENS`.

## Known limits

Single machine, single user; no concurrency or multi-tenant design.

`run_shell` is constrained by approval and an allowlist, not by sandboxing, and has no resource limits.

Tool calls use a text protocol: no MCP, no native function calling. The cost is reliance on the model following the format; models with poor format adherence will fail to parse frequently.

Short-term and long-term memory are stored unencrypted under `.codemate/` in the workspace. Secret-looking content is redacted, ordinary business text is stored as-is.

## License

MIT, see [LICENSE](LICENSE).
