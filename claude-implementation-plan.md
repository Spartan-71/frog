# Frog CLI — Implementation Plan

## Context

Frog is an AI agent that catches broken Jupyter notebooks in AI library cookbooks before users do. Before building the full GitHub App, we're building a local CLI that validates the core agent loop locally — no GitHub integration required.

The agent is genuinely agentic: the LLM drives the entire diagnosis-and-fix cycle by calling tools. It decides which cells to investigate, when to fetch docs, when to re-run the notebook, when it's stuck, and when it's done. Python provides the tools and the loop. The LLM makes every decision.

The CLI also exposes staged commands (`analyze`, `scan`, `fix`, `validate`) as manual debugging tools — useful for inspecting individual steps, but not the primary path. `frog run` is the primary path.

---

## What Makes This an Agent

A pipeline calls an LLM to fill in one step. An agent gives the LLM tools and lets it decide what to do next.

In Frog, the LLM:
- **Decides which cell to investigate first** (a cell 3 error might be causing cell 7's failure — fix 3 first)
- **Decides whether to fetch docs or try a fix from memory**
- **Decides when to re-run the notebook** to check if an earlier fix resolved downstream errors
- **Decides when it's stuck** and should stop attempting fixes
- **Decides whether to open a PR or an issue** based on its own confidence
- **Adapts its strategy** based on what it observes each turn

The Python code provides tools and enforces hard limits (max turns, timeout). The LLM drives everything else.

---

## Tech Stack

| Layer | Tool | Why |
|-------|------|-----|
| **Language** | Python 3.11+ | Notebook ecosystem is Python-native; `ast`, `nbformat`, `nbconvert` are all stdlib or near-stdlib |
| **CLI** | Typer | Type-hinted commands, auto-generated help, minimal boilerplate |
| **Terminal UI** | Rich | Live panels, syntax-highlighted diffs, progress bars, tool-call trace |
| **Data models** | Pydantic | Strict typing for internal models, clean serialization boundaries |
| **LLM (primary)** | Anthropic SDK | Native tool use for agentic loop; structured outputs for PR composition |
| **LLM (alternative)** | OpenRouter via openai SDK | OpenAI-compatible API — same tool-use interface, access to Gemini, Llama, Deepseek, etc. |
| **HTTP** | httpx | PyPI lookups and doc retrieval |
| **Notebook parsing** | nbformat | Official Jupyter notebook parser |
| **Notebook execution** | nbconvert | `ExecutePreprocessor` runs notebooks cell-by-cell |
| **Static analysis** | ast (stdlib) | Extract imports and symbol references, zero deps |
| **Env isolation** | uv | 10–100x faster than venv + pip |
| **Report format** | Markdown + YAML frontmatter | Human-readable, inspectable, directly passable as LLM context |
| **Frontmatter** | python-frontmatter | Parse YAML frontmatter from markdown reports |
| **Lint / format** | Ruff | Replaces flake8 + isort + pyupgrade in one fast tool |
| **Package management** | uv | Fast resolver, manages project deps and venvs |

**No frameworks (LangChain, LlamaIndex, LangGraph).** The agentic loop is ~50 lines of Python. A framework would add thousands of lines of abstraction over a problem this size.

---

## Commands

| Command | Input | Output |
|---|---|---|
| `frog run <notebook.ipynb>` | single notebook | `frog-diff.md` + PR/issue markdown | 
| `frog gen-pr <frog-diff.md>` | diff report | PR/issue markdown |
| `frog analyze <notebook.ipynb>` | single notebook | `frog-analysis.md` |
| `frog scan <frog-analysis.md>` | analysis report | `frog-scan.md` |
| `frog fix <frog-scan.md>` | scan report | `frog-fix.md` |
| `frog validate <frog-fix.md>` | fix report | `frog-validation.md` |

`frog run` is the primary command — it runs the full agentic loop. The staged commands are debugging tools.

---

## Project Structure

```
frog-ai/
├── pyproject.toml
├── frog/
│   ├── __init__.py
│   ├── cli.py                  # Typer app, registers all subcommands
│   ├── models.py               # Pydantic models (internal in-memory only)
│   ├── display.py              # Rich console helpers (live panel, tool trace, diffs)
│   ├── reports.py              # Markdown report serializers and parsers
│   ├── commands/
│   │   ├── __init__.py
│   │   ├── run.py              # frog run — agentic loop entry point
│   │   ├── gen_pr.py           # frog gen-pr — PR/issue composition
│   │   ├── analyze.py          # staged: analyze only
│   │   ├── scan.py             # staged: scan only
│   │   ├── fix.py              # staged: fix only
│   │   └── validate.py         # staged: validate only
│   └── core/
│       ├── __init__.py
│       ├── llm.py              # provider wrapper (Anthropic + OpenRouter), retry, tool use
│       ├── agent.py            # agentic loop — tool dispatch, message history, turn management
│       ├── tools.py            # tool definitions (schemas) + implementations
│       ├── extract.py          # parse notebook cells → extract imported libraries
│       ├── fetch.py            # PyPI latest version + doc retrieval
│       ├── executor.py         # uv venv creation, notebook + cell execution
│       ├── conventions.py      # read CONTRIBUTING.md, PR/issue templates, CODEOWNERS
│       └── differ.py           # compute diff between original and patched notebook
```

---

## The Agent Loop (`agent.py`)

The agent loop is the core of Frog. It initialises a tool-use conversation, runs turns until the agent stops, and returns the final diff.

```python
def run_agent(
    notebook_path: str,
    analysis: AnalysisReport,
    venv_path: str,
    max_turns: int = 25,
) -> DiffReport:

    system = build_system_prompt(analysis)
    messages = [{"role": "user", "content": initial_prompt(notebook_path)}]

    for turn in range(max_turns):
        response = llm.call_with_tools(messages, TOOL_SCHEMAS)

        if response.stop_reason == "end_turn":
            break   # agent decided it's done

        if response.stop_reason == "tool_use":
            tool_results = []
            for tool_call in response.tool_calls:
                result = tools.dispatch(tool_call.name, tool_call.input)
                display.show_tool_call(tool_call.name, tool_call.input, result)
                tool_results.append(result)

            messages.append(response)
            messages.append({"role": "user", "content": tool_results})

    return differ.compute(notebook_path)
```

**Turn structure:**
- Each turn: LLM receives full message history → returns tool calls or `end_turn`
- Tool calls are dispatched, results appended to history
- LLM sees all prior observations when making the next decision
- Hard stop at `max_turns` — remaining failures treated as unfixed

**Exit conditions:**
- Agent calls `submit_pr()` or `submit_issue()` — normal completion
- Agent returns `end_turn` without submitting — treated as "no action needed" (notebook already clean)
- `max_turns` reached — agent loop exits, unfixed cells go to issue

---

## Tools (`tools.py`)

Every tool the agent can call. The agent uses these to observe the environment and act on it.

### Observation tools
```
read_notebook_cell(cell_index: int) -> str
    Read the current source of a cell (may have been patched in a prior turn)

run_notebook() -> RunResult
    Execute the full notebook in the isolated venv
    Returns: { passed: int, failed: int, errors: List[CellError] }

run_cell(cell_index: int) -> CellResult
    Execute a single cell in isolation
    Returns: { passed: bool, stdout: str, stderr: str, error: str | None }
```

### Retrieval tools
```
fetch_docs(library: str) -> str
    Fetch and truncate the current API reference for a library (~8k chars)

fetch_changelog(library: str) -> str
    Fetch the latest migration guide / changelog for a library (~4k chars)

read_contributing() -> str
    Read the repo's CONTRIBUTING.md (from --repo-root)

read_pr_template() -> str
    Read the repo's PR template (from --repo-root)

read_issue_template() -> str
    Read the repo's issue template (from --repo-root)

read_codeowners() -> str
    Read CODEOWNERS to determine reviewer tags
```

### Action tools
```
patch_cell(cell_index: int, new_source: str, citation: str, confidence: str)
    Overwrite a cell's source in the working notebook copy
    Records the change in the diff log with citation and confidence

submit_pr(title: str, body: str)
    Write PR markdown to frog-pr.md and signal completion

submit_issue(title: str, body: str)
    Write issue markdown to frog-issue.md and signal completion
```

**Tool design notes:**
- `run_notebook()` and `run_cell()` use the same venv created at session start — never reinstalled during a run
- `patch_cell()` writes to a working copy, never the original — the original is preserved for diffing
- `submit_pr()` / `submit_issue()` are the only way for the agent to signal it's finished
- All retrieval tools are cached per session — fetching langchain docs twice returns the same result

---

## System Prompt Design

The system prompt sets the agent's operating context, constraints, and decision heuristics.

```
You are Frog, an AI agent that fixes broken Jupyter notebooks in AI library cookbooks.

CONTEXT
You are working on: {notebook_path}
The following libraries are imported: {library_list}
Their current versions and docs are available via fetch_docs() and fetch_changelog().
An isolated Python environment has been prepared with the latest library versions.

YOUR JOB
1. Run the notebook to see what's broken.
2. Diagnose each failure — understand why it broke before attempting a fix.
3. Fix cells in dependency order — earlier cells often cause downstream failures.
4. After patching cells, re-run the notebook to verify.
5. Repeat until the notebook runs cleanly or you're confident no further progress is possible.
6. Submit a PR for validated fixes. Submit an issue for anything you couldn't fix.

RULES
- Never guess. Fetch docs or changelog before patching a cell.
- Always cite the documentation source when calling patch_cell().
- Fix the minimum required — don't refactor beyond the broken call.
- If a cell fails after 2 patch attempts, move on and flag it in the issue.
- Read CONTRIBUTING.md and PR template before submitting anything.
- A clean issue is better than a speculative PR.
```

---

## `llm.py` — Provider Wrapper

All LLM calls go through `llm.py`. Neither `agent.py` nor `gen_pr.py` import `anthropic` or `openai` directly.

**Configuration via env vars:**

| Env var | Default | Purpose |
|---------|---------|---------|
| `FROG_PROVIDER` | `anthropic` | `anthropic` or `openrouter` |
| `FROG_MODEL` | `claude-sonnet-4-5` | Model identifier |
| `ANTHROPIC_API_KEY` | — | Required when provider is `anthropic` |
| `OPENROUTER_API_KEY` | — | Required when provider is `openrouter` |

**Two functions:**

```python
def call_with_tools(
    messages: list,
    tools: list[ToolSchema],
    system: str = None,
    max_retries: int = 3,
) -> ToolUseResponse:
    # Used by agent.py for the agentic loop

def call_structured(
    prompt: str,
    schema: dict,
    system: str = None,
    max_retries: int = 3,
) -> dict:
    # Used by gen_pr.py for PR/issue composition
```

**Backends:**
- **Anthropic:** native tool use via `anthropic.Anthropic()` — best structured response support
- **OpenRouter:** `openai.OpenAI(base_url="https://openrouter.ai/api/v1")` — same tool-use interface, any model

**Robustness:**
- Exponential backoff on 429 / 5xx
- Retry with corrective prompt when structured output fails schema validation
- 60s timeout per call (configurable)

---

## Core Modules

### `extract.py`
- Load notebook with `nbformat`, walk code cells, parse with `ast`
- Extract all `import X` and `from X import Y` statements
- Return `Dict[str, List[str]]` — library name → imported symbols

### `fetch.py`
- **PyPI lookup:** `GET https://pypi.org/pypi/{library}/json` → latest version
- **Doc URL resolution:** hardcoded map for known libraries → PyPI documentation URL → `https://{lib}.readthedocs.io` → give up
- `httpx` GET → strip HTML → truncate to ~8k chars
- **Session cache:** results cached in memory per `frog run` session — fetch each library once
- Return populated `LibraryInfo`

### `executor.py`

**`create_env(libraries: List[LibraryInfo]) -> str`**
- `subprocess.run(["uv", "venv", tmp_dir])` → create isolated env
- `subprocess.run(["uv", "pip", "install", lib==version ...])` per library
- Capture and surface install failures — don't swallow them
- Return `venv_python` path

**`run_notebook(notebook_path: str, venv_python: str, cell_timeout=60, total_timeout=600) -> RunResult`**
- `nbconvert.ExecutePreprocessor` pointed at `venv_python`
- Heuristic skips: cells with `.fit(`, `.train(`, `from_pretrained(`, `download(` marked `skipped_heavy`
- Don't stop on first error — collect all failures
- Return `RunResult` with per-cell pass/fail + errors

**`run_cell(cell_source: str, venv_python: str, timeout=60) -> CellResult`**
- Write to temp `.py`, `subprocess.run([venv_python, tmp_file])`
- Capture stdout/stderr, return `CellResult`

### `differ.py`
- Load original notebook and working copy
- For each cell that changed: record original source, final source, citations, confidence, iteration fixed
- Return `DiffReport`

### `conventions.py`
- Walk repo root: `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/*.md`, `CONTRIBUTING.md`, `CODEOWNERS`
- Return `RepoConventions` with file contents or `None` for missing files

### `reports.py`
- `write_analysis / read_analysis`
- `write_scan / read_scan`
- `write_fix / read_fix`
- `write_validation / read_validation`
- `write_diff / read_diff`
- Use `python-frontmatter` for YAML frontmatter parsing
- Staged commands use these — `agent.py` works entirely in memory

---

## Internal Data Models (`models.py`)

```python
LibraryInfo:
  name: str
  imported_symbols: List[str]
  latest_version: str
  pypi_url: str
  api_reference_url: str
  api_reference_content: str     # truncated to ~8k chars
  changelog_url: str
  changelog_content: str         # truncated to ~4k chars

AnalysisReport:
  notebook: str
  timestamp: datetime
  libraries: List[LibraryInfo]

# Staged pipeline models (used by scan/fix/validate commands)
Finding:
  cell_index: int
  cell_source: str
  error_type: str
  error_message: str
  traceback: str

ScanReport:
  notebook: str
  timestamp: datetime
  venv_path: str
  findings: List[Finding]
  passed_cells: int
  failed_cells: int
  embedded_library_context: Dict[str, str]

Fix:
  cell_index: int
  original_cell: str
  patched_cell: str
  citations: List[str]
  confidence: "high" | "medium" | "low"
  fix_kind: "llm" | "none"
  generation_succeeded: bool
  unfixed_reason: str | None

FixReport:
  notebook: str
  timestamp: datetime
  fixes: List[Fix]

CellResult:
  cell_index: int
  passed: bool
  stdout: str
  stderr: str
  error_type: str | None

ValidationReport:
  notebook: str
  timestamp: datetime
  results: List[CellResult]
  all_passed: bool

# Agent output models
CellError:
  cell_index: int
  error_type: str
  error_message: str
  traceback: str

RunResult:
  passed: int
  failed: int
  errors: List[CellError]

CellDiff:
  cell_index: int
  original_source: str
  final_source: str
  fixed: bool
  citations: List[str]
  confidence: "high" | "medium" | "low" | None
  unfixed_reason: str | None
  last_error: str | None

DiffReport:
  notebook: str
  timestamp: datetime
  turns_used: int
  cells_fixed: int
  cells_unfixed: int
  diffs: List[CellDiff]

RepoConventions:
  repo_root: str
  pr_template: str | None
  issue_templates: Dict[str, str]
  contributing: str | None
  codeowners: str | None
```

---

## Command Details

### `frog run <notebook.ipynb> [--max-turns 25] [--repo-root .] [--save-intermediates] [--no-conventions]`

The primary command. Runs the full agentic loop.

1. `extract.py` → identify libraries
2. `fetch.py` → retrieve docs and changelogs for each library
3. `executor.create_env()` → create isolated venv (once, reused for all tool calls)
4. `agent.run_agent()` → agentic loop (LLM drives from here)
5. `differ.compute()` → produce `DiffReport`
6. `conventions.py` → read repo conventions (unless `--no-conventions`)
7. `gen_pr` → compose PR/issue from diff + conventions
8. Write `frog-diff.md`, `frog-pr.md` / `frog-issue.md`

`--save-intermediates`: writes `frog-analysis.md` and `frog-agent-trace.md` (full message history)

### `frog gen-pr <frog-diff.md> [--repo-root .] [--output pr.md] [--output-issue issue.md] [--no-conventions]`

Compose PR/issue from a diff report. Useful for re-generating output without re-running the agent.

1. `reports.read_diff()` → `DiffReport`
2. `conventions.py` → read repo conventions
3. `llm.call_structured()` → compose PR (fixed cells) and/or issue (unfixed cells)
4. Routing: all fixed → PR only · some fixed → PR + issue · none fixed → issue only
5. Print Rich panel, write output files

### Staged commands (debugging tools)

**`frog analyze <notebook.ipynb> [--output frog-analysis.md]`**
1. `extract.py` → imports per library
2. `fetch.py` → `LibraryInfo` per library
3. Print summary table, write `frog-analysis.md`

**`frog scan <frog-analysis.md> [--output frog-scan.md]`**
1. Read analysis, create venv, run notebook
2. Embed library context for failed cells into scan report
3. Print results table, write self-contained `frog-scan.md`

**`frog fix <frog-scan.md> [--output frog-fix.md] [--diff-only]`**
1. Read scan, call `llm.call_structured()` per finding
2. Print diffs, write `frog-fix.md`

**`frog validate <frog-fix.md> [--output frog-validation.md]`**
1. Read fix, reuse or recreate venv, run each patched cell
2. Print pass/fail table, write `frog-validation.md`

---

## Rich Display (`display.py`)

- **Agent live panel:** current turn · last tool called · cells fixed so far · cells remaining
- **Tool call trace:** tool name + key inputs + result summary, printed per turn
- **Analysis table:** `library | version | symbols | docs ✓/✗`
- **Diff panel:** syntax-highlighted before/after, grouped by cell
- **Agent summary:** `turns used | cells fixed | cells unfixed | exit reason`
- **PR/issue panel:** formatted markdown block with Frog footer

---

## Report Formats

### `frog-analysis.md`
```markdown
---
notebook: path/to/notebook.ipynb
generated: 2026-05-09T10:00:00
---
# Frog Analysis Report
## langchain
- **Latest version:** 0.3.0
- **Imported symbols:** `ChatOpenAI`, `PromptTemplate`
### API Reference
<fetched content, truncated to 8k>
### Changelog
<fetched content, truncated to 4k>
```

### `frog-diff.md`
```markdown
---
notebook: path/to/notebook.ipynb
generated: 2026-05-09T10:00:00
turns_used: 12
cells_fixed: 4
cells_unfixed: 1
---
# Frog Diff Report

## Cell 3 — Fixed
**Confidence:** high
**Original:**
from langchain import ChatOpenAI
**Final:**
from langchain_community.chat_models import ChatOpenAI
**Citations:** https://python.langchain.com/docs/versions/v0_3/

## Cell 11 — Unfixed
**Last error:** AttributeError: module 'openai' has no attribute 'ChatCompletion'
**Suggested direction:** Migrate to openai >= 1.0 client API
```

---

## Setup

```toml
# pyproject.toml
[project]
name = "frog-ai"
dependencies = [
    "typer",
    "rich",
    "pydantic",
    "anthropic",
    "openai",
    "httpx",
    "nbformat",
    "nbconvert",
    "pyyaml",
    "python-frontmatter",
]

[project.optional-dependencies]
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

1. `uv sync && uv run frog --help` → shows all 6 commands
2. `frog analyze notebook.ipynb` → prints library table, writes `frog-analysis.md`
3. `frog run notebook.ipynb` → agent loop runs, tool calls visible in terminal, writes `frog-diff.md` + `frog-pr.md`
4. `frog run notebook.ipynb --save-intermediates` → also writes `frog-analysis.md`, `frog-agent-trace.md`
5. `frog gen-pr frog-diff.md` → regenerates PR/issue from existing diff
6. Staged: `frog scan → fix → validate` for manual step-through debugging