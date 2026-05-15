# PRD: Frog v0 — Local CLI Agent for Notebook Repair

## Problem Statement

AI library cookbooks (e.g. `huggingface/cookbook`) are the first thing new users run. They're also the first thing that breaks. When upstream libraries ship major or minor releases — LangChain reorganizes its namespace, the OpenAI SDK ships a rewrite, Transformers deprecates a pipeline argument — notebooks that render fine on GitHub fail immediately on execution. By the time a maintainer notices, users have already filed issues, given up, or moved on.

Existing tools don't close this gap: Dependabot is blind to API-level breakage inside notebooks; `nbval`/`papermill` report failures but don't diagnose or fix them; manual review doesn't scale past ~20 notebooks and is reactive by nature.

Maintainers need a tool that watches, reasons, and acts — not just one that reports.

## Solution

Frog is a local CLI agent that runs against a Jupyter notebook and autonomously diagnoses and fixes API breakage caused by library version changes. It is genuinely agentic: the LLM drives the entire diagnosis-and-fix cycle by calling tools. Python provides the tools and enforces hard limits. The LLM makes every decision.

The primary command, `frog run <notebook.ipynb>`, executes the full agent loop:

1. Extracts imported libraries from the notebook
2. Fetches changelog and migration guides for each library
3. Creates an isolated environment with the latest library versions
4. Runs the agent loop — the LLM diagnoses failures, fetches docs, patches cells, installs missing packages, and re-runs the notebook to verify
5. Writes a diff report and a ready-to-use PR or issue markdown file

A fix is only promoted to a PR when the notebook runs cleanly after patching. Everything uncertain becomes a well-diagnosed issue instead. No commits without review. No merges without approval. No fixes without citations.

## User Stories

1. As a cookbook maintainer, I want to run `frog run notebook.ipynb` and get a PR-ready markdown file, so that I can review and merge a fix without having to diagnose the breakage myself.
2. As a cookbook maintainer, I want Frog to cite the documentation source for every cell it patches, so that I can verify the fix is grounded in current docs rather than model prior knowledge.
3. As a cookbook maintainer, I want Frog to file an issue (not a PR) when it cannot produce a validated fix, so that I get a useful diagnosis without a risky untested patch.
4. As a cookbook maintainer, I want Frog to produce a silent pass when the notebook runs cleanly, so that I'm not flooded with noise on healthy notebooks.
5. As a developer auditing a notebook, I want the diff report to show exactly which cells were changed, what they looked like before and after, and the citation for each change, so that I can review the agent's reasoning.
6. As a developer, I want to use Frog with an OpenRouter API key and a free model, so that I don't need a paid Anthropic API subscription to get started.
7. As a developer, I want to configure the LLM provider and model via environment variables, so that I can switch models without modifying any code.
8. As a developer, I want to see the agent's tool calls in real time in the terminal, so that I can follow what it's doing and catch runaway loops early.
9. As a developer, I want Frog to fail immediately with a clear error if `uv` is not installed, so that I know exactly what to install rather than getting a cryptic crash.
10. As a developer, I want Frog to install missing packages into the isolated environment mid-run when a fix requires them, so that package-split migrations (e.g. `langchain` → `langchain_community`) succeed rather than failing validation.
11. As a developer, I want a `--max-turns` flag so that I can tune how many agent turns to allow before giving up, balancing thoroughness against API rate limits.
12. As a developer, I want a `--turn-delay` flag so that I can add a sleep between agent turns to avoid hitting free-tier rate limits.
13. As a developer, I want a `--no-rerun` flag so that I can regenerate the PR/issue markdown from an existing diff report without re-running the agent.
14. As a developer, I want a `--output-dir` flag so that I can control where Frog writes its output files.
15. As a developer, I want the agent to fix cells in dependency order (earlier failures first), so that cascade failures don't create false signals about downstream cells.
16. As a developer, I want the agent to stop attempting to fix a cell after two failed patch attempts and move on, so that it doesn't thrash on hard problems at the expense of easy ones.
17. As a developer, I want cells that time out during execution to be reported as `timeout` errors rather than silently skipped, so that the agent can flag them honestly instead of treating them as clean.
18. As a developer, I want deprecation warnings from passing cells to be surfaced in the run result, so that the agent can catch soft warnings before they become hard errors in the next release.
19. As a developer, I want Frog to read `CONTRIBUTING.md`, PR templates, and `CODEOWNERS` before composing output, so that generated PR/issue markdown follows the target repo's conventions.
20. As a developer, I want the agent to auto-file an issue if it reaches the turn limit without completing, so that partial progress is never lost silently.
21. As a notebook author, I want the generated PR markdown to include a validation log showing which cells passed after patching, so that reviewers have confidence in the fix.
22. As a notebook author, I want the generated issue markdown to explain why no PR was opened (validation failed, docs not found, turn limit reached), so that a human reviewer knows exactly where to start.
23. As a developer running Frog against a large notebook, I want the full notebook cell sources included in the agent's initial context, so that the agent can reason about the whole notebook without burning turns on reads.

## Implementation Decisions

### Architecture

Frog v0 is a single CLI command (`frog run`) backed by an agentic loop. The LLM is given 7 tools and drives all diagnosis and repair decisions. Python enforces hard constraints (turn limit, timeouts, citation requirement). There are no staged pipeline commands in v0 — those are deferred to v0.5.

### Project Structure

10 modules with clear single responsibilities:

- **cli** — Typer app, registers `frog run`, parses flags
- **models** — Pydantic data models (RunResult, CellError, CellDiff, DiffReport)
- **display** — Rich console: live turn counter, tool call trace, final diff panel
- **core/llm** — `call_with_tools()`, OpenRouter via OpenAI SDK, exponential backoff on 429/5xx, 60s timeout per call
- **core/agent** — agent loop: initialises message history, dispatches tool calls, enforces turn limit and exit conditions
- **core/tools** — 7 tool schemas + implementations, all bound to session state via closure
- **core/extract** — parses notebook with `nbformat`, walks code cells with `ast`, extracts imported libraries and symbols
- **core/fetch** — PyPI version lookup + changelog/migration guide retrieval, session cache, library name normalization
- **core/executor** — `uv` venv creation, `nbconvert` notebook execution, working copy management
- **core/conventions** — reads `CONTRIBUTING.md`, PR/issue templates, `CODEOWNERS` from `--repo-root`
- **core/differ** — diffs original notebook against working copy, produces `DiffReport`, writes `frog-diff.md`

### The 7 Tools (locked)

1. `run_notebook()` → `RunResult` — executes the working copy in the isolated venv; returns first failure only (downstream cascade failures are noise) plus stderr from passing cells (truncated, for deprecation warnings)
2. `fetch_changelog(library, full=False)` → `str` — fetches changelog/migration guide by default; `full=True` for full API reference
3. `install_package(package)` — installs a package into the existing venv incrementally; recorded in `DiffReport` for the PR body
4. `patch_cell(cell_index, new_source, citation)` — overwrites a cell in the working copy; rejects empty `citation` with a corrective error
5. `read_conventions()` → `dict` — reads all convention files in one call; returns `{contributing, pr_template, issue_templates, codeowners}` with `None` for missing files
6. `submit_pr(title, body)` — writes `frog-pr.md` and signals agent completion
7. `submit_issue(title, body)` — writes `frog-issue.md` and signals agent completion

### Agent Loop Design

```
initialise:
  copy notebook → working copy (temp path, injected into all tools)
  build initial prompt: all code cell sources (indexed) + library list + versions
  system prompt: operating context + 7-tool descriptions + PR/issue template + rules

loop (max 15 turns default):
  call LLM with full message history and tool schemas
  if stop_reason == end_turn:
    if zero patches applied → silent pass
    else → auto-file issue (partial progress)
    break
  if stop_reason == tool_use:
    dispatch each tool call
    append results to message history
  if turn == max_turns:
    auto-file issue with whatever was found
    break

post-loop:
  differ.compute() → DiffReport
  write frog-diff.md to CWD (or --output-dir)
  write frog-pr.md / frog-issue.md
```

### Exit Conditions

- **Silent pass**: `run_notebook()` passes on turn 1 with zero patches applied
- **PR**: agent calls `submit_pr()` after patched notebook runs cleanly
- **Issue**: agent calls `submit_issue()`, OR `end_turn` after any patches applied, OR `max_turns` reached

The agent never exits silently after making changes.

### Confidence Model

Confidence is structural, not LLM-reported. `differ.py` computes it from the final `run_notebook()` result:
- `run_notebook()` passed after patching → `high` → PR
- `run_notebook()` failed after patching → `low` → issue
- `max_turns` reached, patch unverified → `none` → issue

`patch_cell()` does not accept a confidence parameter.

### Working Copy

At session start, `executor.py` copies the notebook to a temp path. Every tool operates on the working copy. The original is never touched. `differ.py` reads both at the end to compute the diff.

### RunResult Shape

```
RunResult:
  all_passed: bool
  first_failure: CellError | None   # cascade failures omitted
  warnings: List[{cell_index: int, stderr: str}]  # stderr from passing cells, ~200 chars each
```

### LLM Provider

- **Primary**: OpenRouter via `openai` SDK (`base_url="https://openrouter.ai/api/v1"`)
- **Default model**: `google/gemini-2.0-flash` (free tier, 1M context window)
- **Optional**: Anthropic SDK via `ANTHROPIC_API_KEY`
- **Config**: `OPENROUTER_API_KEY`, `FROG_MODEL`, `FROG_PROVIDER` env vars

`llm.py` exposes one function: `call_with_tools(messages, tools, system)`. No `call_structured()`.

### Doc Retrieval

`fetch_changelog(library, full=False)`:
- Default: fetches changelog + migration guide (bounded, high signal)
- `full=True`: fetches full API reference (~8k chars truncated)
- Session cache: each library fetched once per `frog run`
- Name normalization: underscores → dashes; hardcoded `IMPORT_TO_PACKAGE` map for known mismatches (`sklearn`→`scikit-learn`, `cv2`→`opencv-python`, `PIL`→`Pillow`, `bs4`→`beautifulsoup4`)

### Citation Enforcement

`patch_cell()` validates that `citation` is a non-empty string. If empty, the tool returns: `"citation required — call fetch_changelog() first, then cite the source URL."` The agent sees this as a tool failure and self-corrects. Structural enforcement, not just a system prompt rule.

### Environment Isolation

- Hard dependency on `uv` — checked at start of `frog run` via `shutil.which("uv")`
- Fail fast with clear error message + platform-specific install instructions:
  - macOS/Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
  - Windows: `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`
- One venv created per `frog run`, reused for all `run_notebook()` calls
- `install_package()` adds packages incrementally to the existing venv — no rebuild

### Cell Execution

- No per-cell isolated execution — `run_notebook()` only (cells are stateful)
- No skip heuristic for heavy cells — per-cell timeout (60s) with `error_type: "timeout"`
- `nbconvert.ExecutePreprocessor` pointed at the venv Python binary
- `cell_timeout=60`, `total_timeout=600`
- First failure returned; downstream failures omitted

### Initial Prompt

Includes all code cell sources (indexed, markdown cells excluded) and library list with latest versions. No `read_notebook_cell()` tool — agent has full context at turn 1.

### Dependencies (v0)

Required: `typer`, `rich`, `pydantic`, `openai`, `httpx`, `nbformat`, `nbconvert`
Optional: `anthropic`
Dev: `ruff`

Removed from original plan: `python-frontmatter`, `pyyaml` (no staged reports needed)

### Output Files

All written to CWD by default, overridable with `--output-dir`:
- `frog-diff.md` — cell-by-cell diff with citations and confidence
- `frog-pr.md` — PR markdown (when fix validated)
- `frog-issue.md` — issue markdown (when fix uncertain or failed)

### CLI Flags

`frog run <notebook.ipynb> [--max-turns 15] [--turn-delay 0] [--repo-root .] [--output-dir .] [--no-rerun] [--save-trace]`

## Testing Decisions

A good test asserts external behavior — what the module returns or writes given specific inputs — not how it achieves that result internally. Tests should not mock internal collaborators unless crossing a true I/O boundary (network, filesystem, subprocess).

**Modules to test:**

- **extract** — given a notebook with specific import statements, returns the correct library→symbols mapping. Pure function, no I/O, easy to unit test with synthetic notebooks.
- **fetch** — given a library name with underscores, normalizes to dashes before lookup. Given a known mismatch (`sklearn`), maps to `scikit-learn`. Test against a real PyPI response or a recorded fixture.
- **executor** — given a notebook with a known error, `run_notebook()` returns `first_failure` pointing at the correct cell with the correct error type. Test with a real `uv` venv and a minimal synthetic notebook.
- **tools / patch_cell** — rejects empty citation with a corrective error message. Applies a patch to the working copy and verifies the cell source changed. Test without a live LLM.
- **differ** — given an original notebook and a patched working copy, returns a `DiffReport` with the correct cell diffs, citations, and confidence values.
- **agent (integration)** — given a synthetic broken notebook and a mocked LLM that returns a fixed sequence of tool calls, the agent loop produces the correct `DiffReport` and writes the correct output files. Mock only the LLM call; let all tools run against real files and a real venv.

## Out of Scope

- **GitHub App / PR/issue creation** — v0 writes local markdown files only; no GitHub API calls
- **Staged commands** (`frog analyze`, `scan`, `fix`, `validate`, `gen-pr`) — deferred to v0.5
- **Breakage registry** — curated known API changes for 10 core libraries — deferred to v0.5
- **Release-triggered agent loop** — PyPI webhooks, GitHub Actions integration — deferred to v1
- **Convention-aware PRs opened to GitHub** — deferred to v1
- **Multi-notebook batch runs** — v0 targets a single notebook per invocation
- **Non-Python notebooks** — v0 targets Python kernel notebooks only
- **Behavioral change detection** (output changed but no error) — deferred to v2
- **Cross-library compatibility analysis** — deferred to v2

## Further Notes

- v0 primary target: `huggingface/cookbook`. The HuggingFace target libraries (`transformers`, `datasets`, `accelerate`, `peft`, `trl`) all match their import names exactly — the `IMPORT_TO_PACKAGE` map can start minimal.
- The agent loop is ~50 lines of Python. No LangChain, LangGraph, or orchestration framework. The simplicity is intentional and load-bearing.
- Gemini Flash (free tier) has ~15 RPM on OpenRouter. With `--max-turns 15`, a full run makes at most 15 API calls. At 4s average latency, that's ~1 minute of API time plus notebook execution. The `--turn-delay` flag is the escape hatch if rate limits are hit.
- The system prompt should include the exact PR and issue template formats from the README so that `submit_pr()` / `submit_issue()` bodies are consistently structured without a separate formatting pass.
