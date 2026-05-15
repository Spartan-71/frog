# Frog CLI — Implementation Plan (v0)

> **Note:** This plan supersedes the original draft. All decisions were stress-tested in a design grilling session on 2026-05-15. See `PRD.md` for full rationale.

## Context

Frog is an AI agent that catches broken Jupyter notebooks in AI library cookbooks before users do. The v0 CLI validates the core agent loop locally — no GitHub integration required.

The agent is genuinely agentic: the LLM drives the entire diagnosis-and-fix cycle by calling tools. It decides when to fetch docs, when to patch cells, when to re-run the notebook, and when it's done. Python provides the tools and enforces hard limits. The LLM makes every decision.

**No frameworks (LangChain, LlamaIndex, LangGraph).** The agentic loop is ~50 lines of Python.

---

## Tech Stack

| Layer | Tool | Why |
|-------|------|-----|
| **Language** | Python 3.11+ | Notebook ecosystem is Python-native |
| **CLI** | Typer | Type-hinted commands, auto-generated help |
| **Terminal UI** | Rich | Tool-call trace, diff panel, turn counter |
| **Data models** | Pydantic | Strict typing for internal models |
| **LLM (primary)** | OpenRouter via openai SDK | Free tier available; `google/gemini-2.0-flash` default |
| **LLM (optional)** | Anthropic SDK | For users with Anthropic API access |
| **HTTP** | httpx | PyPI lookups and doc retrieval |
| **Notebook parsing** | nbformat | Official Jupyter notebook parser |
| **Notebook execution** | nbconvert | `ExecutePreprocessor` runs notebooks |
| **Static analysis** | ast (stdlib) | Extract imports and symbol references |
| **Env isolation** | uv | Fast venv creation and package install |
| **Lint / format** | Ruff | Single fast tool for lint + format |

---

## Commands

| Command | Input | Output |
|---|---|---|
| `frog run <notebook.ipynb>` | single notebook | `frog-diff.md` + `frog-pr.md` / `frog-issue.md` |

`frog run` is the only command in v0. Staged commands (`analyze`, `scan`, `fix`, `validate`, `gen-pr`) are deferred to v0.5.

**Flags:**
```
frog run <notebook.ipynb>
  [--max-turns 15]       # agent turn limit (default: 15)
  [--turn-delay 0]       # seconds between turns for rate limiting (default: 0)
  [--repo-root .]        # where to look for CONTRIBUTING.md, PR templates, CODEOWNERS
  [--output-dir .]       # where to write output files (default: CWD)
  [--no-rerun]           # skip agent loop, reuse existing frog-diff.md to regenerate PR/issue
  [--save-trace]         # also write frog-agent-trace.md (full message history)
```

---

## Project Structure

```
frog-ai/
├── pyproject.toml
├── frog/
│   ├── __init__.py
│   ├── cli.py          # Typer app, frog run command
│   ├── models.py       # Pydantic models
│   ├── display.py      # Rich console helpers
│   └── core/
│       ├── __init__.py
│       ├── llm.py          # call_with_tools(), OpenRouter + optional Anthropic
│       ├── agent.py        # agentic loop — tool dispatch, message history, turn management
│       ├── tools.py        # 7 tool schemas + implementations
│       ├── extract.py      # parse notebook → extract imported libraries
│       ├── fetch.py        # PyPI version + changelog/doc retrieval
│       ├── executor.py     # uv venv creation + run_notebook()
│       ├── conventions.py  # read_conventions() — CONTRIBUTING, PR template, CODEOWNERS
│       └── differ.py       # diff original vs working copy → DiffReport → frog-diff.md
```

10 files. No `reports.py`, no staged command files.

---

## The Agent Loop (`agent.py`)

```python
def run_agent(
    notebook_path: str,
    working_copy_path: str,
    library_info: list[LibraryInfo],
    venv_python: str,
    max_turns: int = 15,
    turn_delay: float = 0,
) -> DiffReport:

    # All tools are bound to session state via closure — agent never manages paths
    bound_tools = tools.bind(
        working_copy_path=working_copy_path,
        venv_python=venv_python,
        repo_root=repo_root,
        output_dir=output_dir,
    )

    system = build_system_prompt(library_info)
    messages = [{"role": "user", "content": build_initial_prompt(working_copy_path, library_info)}]

    patches_applied = 0
    submitted = False

    for turn in range(max_turns):
        if turn_delay:
            time.sleep(turn_delay)

        response = llm.call_with_tools(messages, TOOL_SCHEMAS, system=system)

        if response.stop_reason == "end_turn":
            break  # handled below

        if response.stop_reason == "tool_use":
            tool_results = []
            for tool_call in response.tool_calls:
                result = bound_tools.dispatch(tool_call.name, tool_call.input)
                display.show_tool_call(tool_call.name, tool_call.input, result)
                tool_results.append(result)
                if tool_call.name == "patch_cell":
                    patches_applied += 1
                if tool_call.name in ("submit_pr", "submit_issue"):
                    submitted = True

            messages.append(response)
            messages.append({"role": "user", "content": tool_results})

        if submitted:
            break

    # Auto-issue if agent exited without submitting after making changes
    if not submitted and patches_applied > 0:
        bound_tools.auto_submit_issue(turns_used=turn, messages=messages)

    return differ.compute(notebook_path, working_copy_path)
```

**Exit conditions:**
- `run_notebook()` passes on turn 1 with zero patches → **silent pass**, write nothing
- Agent calls `submit_pr()` → **PR**: validated fix
- Agent calls `submit_issue()` → **Issue**: uncertain fix or deliberate escalation
- `end_turn` after patches applied, OR `max_turns` reached → **auto-issue**: partial progress preserved

---

## Tools (`tools.py`)

7 tools. All bound to session state at loop start — the agent never handles paths or venv references.

### `run_notebook() -> RunResult`
Execute the working copy in the isolated venv. Returns the **first failure only** — downstream cascade failures are omitted. Also returns stderr from passing cells (truncated, for deprecation warnings).

```
RunResult:
  all_passed: bool
  first_failure: CellError | None
  warnings: list[{cell_index: int, stderr: str}]  # ~200 chars each
```

### `fetch_changelog(library: str, full: bool = False) -> str`
Fetch the changelog and migration guide for a library. `full=True` fetches the full API reference (~8k chars). Session-cached — each library fetched once per run.

### `install_package(package: str) -> str`
Install a package into the existing venv with `uv pip install`. Used when a fix requires a package not in the original notebook (e.g. `langchain_community` after a namespace split). Recorded in `DiffReport` for the PR body.

### `patch_cell(cell_index: int, new_source: str, citation: str) -> str`
Overwrite a cell's source in the working copy. **Rejects empty `citation`** with: `"citation required — call fetch_changelog() first, then cite the source URL."` No `confidence` parameter — confidence is computed structurally by `differ.py` from the final `run_notebook()` result.

### `read_conventions() -> dict`
Read all convention files in one call:
```python
{
  "contributing": str | None,
  "pr_template": str | None,
  "issue_templates": dict[str, str],
  "codeowners": str | None,
}
```

### `submit_pr(title: str, body: str)`
Write `frog-pr.md` to `--output-dir`. Signals agent completion.

### `submit_issue(title: str, body: str)`
Write `frog-issue.md` to `--output-dir`. Signals agent completion.

**Removed from original plan:** `run_cell()` (cells are stateful — isolated execution misleads), `read_notebook_cell()` (full notebook in initial prompt), `fetch_docs()` (merged into `fetch_changelog`), `read_contributing/pr_template/issue_template/codeowners` (merged into `read_conventions`).

---

## System Prompt Design

```
You are Frog, an AI agent that fixes broken Jupyter notebooks in AI library cookbooks.

CONTEXT
Notebook: {notebook_path}
Libraries imported: {library_list_with_versions}
An isolated Python environment has been prepared with the latest versions of these libraries.

NOTEBOOK CELLS
{all_code_cells_indexed}

YOUR JOB
1. Call run_notebook() to see what's broken.
2. Diagnose the first failure — understand why before attempting a fix.
3. Call fetch_changelog() to retrieve current docs. Never patch without a citation.
4. Call patch_cell() with the fix and a citation URL.
5. Call run_notebook() again to verify. Repeat from step 2 if new failures appear.
6. If a cell fails after 2 patch attempts, move on and flag it.
7. Call read_conventions() before submitting anything.
8. Call submit_pr() if the notebook runs cleanly. Call submit_issue() if it doesn't.

RULES
- Never guess. fetch_changelog() before every patch.
- citation in patch_cell() must be a URL from the docs you fetched. Empty citation = rejected.
- Fix the minimum required. No refactoring beyond the broken call.
- A clean issue is better than a speculative PR.
- If you need a package not yet installed, call install_package() first.

PR FORMAT
{pr_template_from_readme}

ISSUE FORMAT
{issue_template_from_readme}
```

**Initial prompt includes the full source of all code cells** (markdown cells excluded, indexed by number). This gives the agent a complete picture at turn 1 with no tool calls needed for orientation.

---

## `llm.py` — Provider Wrapper

One function. Two backends, one interface.

```python
def call_with_tools(
    messages: list,
    tools: list[ToolSchema],
    system: str | None = None,
    max_retries: int = 3,
) -> ToolUseResponse:
    ...
```

**Configuration via env vars:**

| Env var | Default | Purpose |
|---------|---------|---------|
| `FROG_PROVIDER` | `openrouter` | `openrouter` or `anthropic` |
| `FROG_MODEL` | `google/gemini-2.0-flash` | Model identifier |
| `OPENROUTER_API_KEY` | — | Required when provider is `openrouter` |
| `ANTHROPIC_API_KEY` | — | Required when provider is `anthropic` |

**Backends:**
- **OpenRouter (primary):** `openai.OpenAI(base_url="https://openrouter.ai/api/v1")` — free tier, Gemini Flash default
- **Anthropic (optional):** `anthropic.Anthropic()` — for users with API access

**Robustness:**
- Exponential backoff on 429 / 5xx
- 60s timeout per call

`call_structured()` is removed — the agent composes PR/issue body inline via `submit_pr()` / `submit_issue()`.

---

## Core Modules

### `extract.py`
- Load notebook with `nbformat`, walk code cells, parse with `ast`
- Extract all `import X` and `from X import Y` statements
- Return `dict[str, list[str]]` — library name → imported symbols

### `fetch.py`
- **PyPI lookup:** `GET https://pypi.org/pypi/{library}/json` → latest version
- **Name normalization:** underscores → dashes before any lookup; hardcoded `IMPORT_TO_PACKAGE` map for known mismatches:
  ```python
  IMPORT_TO_PACKAGE = {
      "sklearn": "scikit-learn",
      "cv2": "opencv-python",
      "PIL": "Pillow",
      "bs4": "beautifulsoup4",
  }
  ```
- **Changelog retrieval:** hardcoded URL map for known libraries → GitHub releases page → readthedocs changelog → give up
- **Full API reference** (`full=True`): strip HTML → truncate to ~8k chars
- **Session cache:** each library fetched once per `frog run`

### `executor.py`

**`check_uv()`**
```python
if not shutil.which("uv"):
    raise SystemExit(
        "Frog requires uv for environment isolation.\n\n"
        "Install uv:\n"
        "  macOS/Linux:  curl -LsSf https://astral.sh/uv/install.sh | sh\n"
        "  Windows:      powershell -c \"irm https://astral.sh/uv/install.ps1 | iex\""
    )
```
Called at the start of `frog run`, before any API calls or notebook reads.

**`create_env(libraries: list[LibraryInfo]) -> str`**
- `uv venv {tmp_dir}` → create isolated env
- `uv pip install {lib}=={version}` per library
- Surface install failures — don't swallow them
- Return `venv_python` path

**`run_notebook(working_copy_path: str, venv_python: str, cell_timeout=60, total_timeout=600) -> RunResult`**
- `nbconvert.ExecutePreprocessor` pointed at `venv_python`
- No skip heuristic — every cell runs; timeouts surface as `error_type: "timeout"`
- Returns first failure only + stderr from passing cells
- Does not stop the loop on first error — collects first failure then returns

**Working copy management:**
- `copy_notebook(src) -> tmp_path`: copies notebook to a temp file at session start
- All tools operate on `tmp_path`. Original is never modified.

### `differ.py`
- Load original notebook and working copy
- For each cell that changed: record `original_source`, `final_source`, `citations`
- Compute `confidence` structurally: if `run_notebook()` passed after final patch → `high`; if failed → `low`; if unverified → `None`
- Return `DiffReport`
- Write `frog-diff.md` to `--output-dir`

### `conventions.py`
- Walk `--repo-root`: `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/*.md`, `CONTRIBUTING.md`, `CODEOWNERS`
- Return single dict with file contents or `None` for missing files

---

## Internal Data Models (`models.py`)

```python
LibraryInfo:
  name: str                    # normalized package name (dashes)
  import_name: str             # as it appears in the notebook
  imported_symbols: list[str]
  latest_version: str
  changelog_url: str | None
  changelog_content: str | None

CellError:
  cell_index: int
  error_type: str              # "ImportError", "AttributeError", "timeout", etc.
  error_message: str
  traceback: str               # last 20 lines only

CellWarning:
  cell_index: int
  stderr: str                  # truncated to ~200 chars

RunResult:
  all_passed: bool
  first_failure: CellError | None
  warnings: list[CellWarning]

CellDiff:
  cell_index: int
  original_source: str
  final_source: str
  fixed: bool
  citations: list[str]
  confidence: Literal["high", "low"] | None
  unfixed_reason: str | None
  last_error: str | None

DiffReport:
  notebook: str
  timestamp: datetime
  turns_used: int
  cells_fixed: int
  cells_unfixed: int
  packages_installed: list[str]   # from install_package() calls
  diffs: list[CellDiff]
```

**Removed from original plan:** `LibraryInfo.api_reference_*` fields (moved to fetch return value), `AnalysisReport`, `Finding`, `ScanReport`, `Fix`, `FixReport`, `CellResult`, `ValidationReport`, `RepoConventions` (all belonged to staged pipeline, now cut).

---

## Rich Display (`display.py`)

- **Turn counter:** `Turn 3/15 · last tool: fetch_changelog(langchain)`
- **Tool call trace:** tool name + key inputs + result summary, one line per tool call
- **Agent summary on exit:** `turns used | cells fixed | cells unfixed | exit reason`
- **Diff panel:** syntax-highlighted before/after per changed cell, with citation
- **PR/issue panel:** formatted markdown block with Frog footer

---

## Setup

```toml
# pyproject.toml
[project]
name = "frog-ai"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "typer",
    "rich",
    "pydantic",
    "openai",
    "httpx",
    "nbformat",
    "nbconvert",
]

[project.optional-dependencies]
anthropic = ["anthropic"]
dev = ["ruff"]

[project.scripts]
frog = "frog.cli:app"

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM"]

[tool.ruff.format]
quote-style = "double"
```

Dev workflow:
- `uv sync --extra dev`
- `uv run frog --help`
- `uv run ruff check .` / `uv run ruff format .`

---

## Verification

1. `uv sync && uv run frog --help` → shows `frog run` with all flags
2. `uv run frog run notebook.ipynb` without `uv` installed → clear error with install instructions
3. `uv run frog run notebook.ipynb` on a clean notebook → silent pass, no files written
4. `uv run frog run notebook.ipynb` on a broken notebook → agent loop runs, tool calls visible in terminal, writes `frog-diff.md` + `frog-pr.md` or `frog-issue.md`
5. `uv run frog run notebook.ipynb --save-trace` → also writes `frog-agent-trace.md`
6. `uv run frog run notebook.ipynb --no-rerun` → skips agent, regenerates PR/issue from existing `frog-diff.md`
