```
███████╗██████╗  ██████╗  ██████╗
██╔════╝██╔══██╗██╔═══██╗██╔════╝
█████╗  ██████╔╝██║   ██║██║  ███╗
██╔══╝  ██╔══██╗██║   ██║██║   ██║
██║     ██║  ██║╚██████╔╝╚██████╔╝
╚═╝     ╚═╝  ╚═╝ ╚═════╝  ╚═════╝
```

**Frog catches broken cookbooks before your users do.**

An AI agent for cookbook maintainers. Watches upstream releases. Diagnoses broken notebooks. Opens convention-aware PRs when confident — files issues when it isn't.

---

## The Problem

The official cookbooks of major AI libraries are the first thing a new user runs. They're also the first thing that breaks.

LangChain reorganizes its namespace. The OpenAI SDK ships a major rewrite. Transformers deprecates a pipeline argument. The notebook still *renders* fine on GitHub — but cells fail immediately on execution. By the time a maintainer notices, users have already filed issues, given up, or moved on.

The tools that exist today don't close this gap:


| Tool              | What it does                   | Why it falls short                                      |
| ----------------- | ------------------------------ | ------------------------------------------------------- |
| Dependabot        | Bumps versions in lockfiles    | Blind to API-level breakage inside notebooks            |
| nbval / papermill | Executes notebooks in CI       | Reports the failure. Does not diagnose or fix it.       |
| Manual review     | Maintainer notices and patches | Reactive, inconsistent, doesn't scale past 20 notebooks |


Frog is the missing piece — an agent that watches, reasons, and acts so maintainers don't have to.

---

## What Frog Does

Frog runs a continuous agent loop against your cookbook repository:

```
  OBSERVE          REASON             ACT
─────────────   ─────────────────   ──────────────────────────────
Watch upstream  Diagnose why the    PR  →  fix is validated,
release events  notebook broke,         docs cited, conventions
across tracked  not just that it        followed
libraries       broke
                                    Issue  →  breakage confirmed
                Retrieve the            but fix isn't confident
                current docs.
                Ground every        Silent →  nothing broken
                decision in             pass
                evidence, not
                prior knowledge
```

No commits without review. No merges without approval. No fixes without citations. Every action is traceable to a source.

---

## The Agent Loop

```
  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │   1. OBSERVE                                        │
  │   PyPI release event fires for a tracked library    │
  │   (major or minor only — no noise on patches)       │
  │                                                     │
  │   2. SCOPE                                          │
  │   Identify which notebooks import the released      │
  │   library. Ignore unaffected notebooks entirely.    │
  │                                                     │
  │   3. DIAGNOSE                                       │
  │   Walk each affected notebook's AST. Find stale     │
  │   imports, removed symbols, changed signatures.     │
  │   Produce a list of suspect call sites.             │
  │                                                     │
  │   4. RETRIEVE                                       │
  │   Fetch the current documentation and migration     │
  │   guide for the affected package. If nothing can    │
  │   be retrieved — stop here, file an issue.          │
  │                                                     │
  │   5. REASON                                         │
  │   Pass the broken cell + retrieved docs to the LLM. │
  │   Generate a fix grounded in the actual docs,       │
  │   not in prior knowledge. Require a citation.       │
  │                                                     │
  │   6. VALIDATE                                       │
  │   Execute the patched cell in a clean environment.  │
  │   If it fails — stop here, file an issue.           │
  │                                                     │
  │   7. LEARN CONVENTIONS                              │
  │   Read CONTRIBUTING.md, PR template, CODEOWNERS,    │
  │   and recent merged PRs. Learn how this repo        │
  │   expects contributions to look.                    │
  │                                                     │
  │   8. ACT                                            │
  │   Open a PR (fix passed) or issue (fix failed).     │
  │   Cite every source. Never auto-merge.              │
  │                                                     │
  └─────────────────────────────────────────────────────┘
```

---

## Decision Model

The hardest problem in AI agents is not generating outputs — it's knowing when not to. Frog's decision model is explicit:

```
Breakage detected?
│
├─ No  ──────────────────────────────────────► Silent pass. No noise.
│
└─ Yes
   │
   Docs retrieved?
   │
   ├─ No  ──────────────────────────────────► Issue: breakage flagged,
   │                                          migration guide linked
   └─ Yes
      │
      Fix generated + validated?
      │
      ├─ No / low confidence  ─────────────► Issue: diagnosis shared,
      │                                      suggested direction given
      └─ Yes
         │
         Conventions read?
         │
         └─ Yes ──────────────────────────► PR: diff + citations +
                                            validation log + reviewer
                                            tagged per CODEOWNERS
```

A flagged issue is always better than a wrong PR.

---

## Features

- **Release-triggered** — activates on major/minor releases only. No noise on patches. Manual dispatch and monthly cron as fallback.
- **Doc-grounded fixes** — retrieves current docs before generating anything. No docs retrieved → no fix, just a flagged issue.
- **Patch validation** — every fix runs in a clean isolated environment before becoming a PR. Fails validation → issue instead.
- **Confidence-gated routing** — validated fix → PR. Uncertain fix → issue with diagnosis. Nothing broken → silent pass.
- **Convention-aware** — reads `CONTRIBUTING.md`, PR template, `CODEOWNERS`, and recent merged PRs before opening anything.
- **Breakage registry** — known API changes are applied directly without LLM generation. Faster, cheaper, more reliable.
- **Minimal permissions** — read contents, write PRs, write issues. Nothing else.
- **One-click install** — available on the GitHub Marketplace. No local setup required.

---

## What a Frog PR Looks Like

```markdown
fix(notebook): update LangChain imports for v0.3.0

### What broke
`langchain.chat_models.ChatOpenAI` raises ImportError on langchain >= 0.3.0.
The class moved to `langchain_community.chat_models`.

Affected notebooks:
  - notebooks/rag_zephyr_langchain.ipynb  (cell 3)
  - notebooks/agent_change_llm.ipynb      (cell 1)

### Change
- from langchain.chat_models import ChatOpenAI
+ from langchain_community.chat_models import ChatOpenAI

### Sources
- LangChain v0.3 migration guide: https://python.langchain.com/docs/versions/v0_3/
- API reference: https://python.langchain.com/api_reference/community/chat_models.html

### Validation
✓ Import resolved in clean env (Python 3.11, langchain 0.3.0)
✓ Cell 3 executed without error
✓ Downstream cells unaffected

Confidence: high
─────────────────────────────────────────────────
🐸 Frog · triggered by langchain v0.3.0 release
   Review before merging. Never auto-merged.
```

---

## What a Frog Issue Looks Like

```markdown
[frog] Suspected breakage in rag_zephyr_langchain.ipynb

### Detected
`ChatOpenAI` imported from `langchain.chat_models` — removed in langchain 0.3.0.
No validated fix could be generated.

### Suggested direction
The current import path per the migration guide is:
  from langchain_community.chat_models import ChatOpenAI

Reference: https://python.langchain.com/docs/versions/v0_3/

### Why this is an issue, not a PR
The patched cell failed validation in a clean environment.
Manual review is needed before this fix is safe to merge.

─────────────────────────────────────────────────
🐸 Frog · triggered by langchain v0.3.0 release
```

---

## Who Frog Is For

Frog is built for **maintainers of AI library cookbooks** — repositories whose primary purpose is to demonstrate working code against fast-moving Python libraries.


| Cookbook                                | Primary libraries                             |
| --------------------------------------- | --------------------------------------------- |
| `huggingface/cookbook`                  | transformers, datasets, accelerate, peft, trl |
| `openai/openai-cookbook`                | openai                                        |
| `anthropics/claude-cookbooks`           | anthropic                                     |
| `langchain-ai/langgraph-101`            | langchain, langgraph                          |
| `deepset-ai/haystack-cookbook`          | haystack-ai                                   |
| `weaviate/recipes`                      | weaviate-client + integrations                |
| `run-llama/llama_index` (docs/examples) | llama-index                                   |


v0 ships against `huggingface/cookbook`. v1 generalizes to any Python notebook repository.

---

## Roadmap


| Version  | What ships                                                                                                                                                  | Status         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| **v0**   | CLI · dynamic detection · doc-grounded fix · patch validation · run against local notebooks or any public GitHub repo                                       | 🔨 In progress |
| **v0.5** | Curated breakage registry for 10 core libraries (LangChain, LangGraph, OpenAI, Anthropic, Transformers, LlamaIndex, Haystack, Weaviate, Pinecone, ChromaDB) | 📋 Planned     |
| **v1**   | GitHub App · convention-aware PRs and issues · release-triggered agent loop · target: `huggingface/cookbook`                                                | 📋 Planned     |
| **v1.5** | GitHub Marketplace launch · any Python notebook repository                                                                                                  | 📋 Planned     |
| **v2**   | Behavioral change detection · cross-library compatibility · long-tail failure modes                                                                         | 🔭 Future      |


---

## Tracked Libraries (v0.5 registry)

The breakage registry is a structured record of known API changes per library version — used to skip LLM generation entirely for known patterns.

```yaml
langchain:
  "0.0.x → 0.1.0":
    - from: "langchain.chat_models.ChatOpenAI"
      to:   "langchain_community.chat_models.ChatOpenAI"
      source: "https://python.langchain.com/docs/versions/v0_1/"
      confidence: high
```

---

*Frog catches broken cookbooks before your users do.*