# Morphix — Metamorphic Agent System

A production-grade AI assistant that **dynamically morphs into a specialist agent** based on what you ask. Powered by OpenAI `gpt-4o-mini`, driven entirely by a single `flow.yaml` config file.

---

## What It Does

Instead of one generic AI answering everything, Morphix routes your request through a 4-layer pipeline and transforms into the right expert:

```
You: "Why am I getting KeyError: 'name'?"

[ROUTING]   → DEBUGGING (confidence: 97%)
[PLANNING]  → 3 steps, complexity: LOW
[MORPHING]  → Debugging Agent
[EXECUTING] Running Debugging Agent…
[REFINING]  Polishing output…

### Root Cause
Accessing dict key 'name' before it is set…
### Fix
name = data.get('name', 'default')
```

---

## Architecture

```
flow.yaml  ← single source of truth for all intents
    │
    ├── core/flow_loader.py      loads & validates config
    │        │
    │        ├── router_agent/   Layer 1: detects intent (dynamic prompt from YAML)
    │        ├── planner_agent/  Layer 2: breaks task into steps
    │        ├── ??? agent       Layer 3: morphs into specialist
    │        │     ├── code_agent          writes code + self-verifies
    │        │     ├── debug_agent         diagnoses errors
    │        │     ├── explanation_agent   explains concepts
    │        │     └── code_review_agent   reviews for bugs & security
    │        └── refiner_agent/  Layer 4: polishes & validates output
```

---

## Supported Intents

| Intent | What it handles | Example |
|--------|----------------|---------|
| `CODE_GENERATION` | Write scripts, functions, algorithms | *"Write a Python CSV parser"* |
| `DEBUGGING` | Errors, exceptions, broken code | *"Why am I getting KeyError?"* |
| `CONCEPT_EXPLANATION` | Concepts, architecture, theory | *"Explain how RAG works"* |
| `CODE_REVIEW` | Bugs, security (OWASP), performance | *"Review this Python class"* |

Adding a new intent = edit `flow.yaml` + create one agent folder. Nothing else changes.

---

## Quickstart

**1. Clone and enter the project**
```bash
git clone https://github.com/your-username/morphix.git
cd morphix/metamorphic_agent
```

**2. Create and activate a virtual environment**
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set your API key**
```bash
cp .env.example .env
# Open .env and set: OPENAI_API_KEY=sk-...
```

**5. Run**
```bash
python main.py
```

---

## What You See at Startup

```
╔══════════════════════════════════════════════════════╗
║       Adaptive Developer Assistant                   ║
║       Metamorphic Agent System  •  gpt-4o-mini       ║
╚══════════════════════════════════════════════════════╝

  What I can do:

  CODE_GENERATION
    Write, create, or implement code, scripts, or algorithms
    e.g. "Write a Python function to parse JSON"

  DEBUGGING
    Diagnose errors, exceptions, stack traces, or broken code
    e.g. "Why am I getting KeyError: 'name'?"

  CONCEPT_EXPLANATION
    Understand concepts, architectures, technologies, or theory
    e.g. "Explain how RAG works"

  CODE_REVIEW
    Review code for bugs, security, performance, and best practices
    e.g. "Review this Python class for best practices"

  Commands: /quit  /history  /clear  /intents  /help
```

The banner is **generated dynamically from `flow.yaml`** — it always reflects the current config.

---

## CLI Commands

| Command | Description |
|---------|-------------|
| `/intents` | Show all available intents with examples |
| `/history` | Show all queries from this session |
| `/clear` | Clear session history |
| `/help` | Show command list |
| `/quit` | Exit |

---

## Project Structure

```
metamorphic_agent/
├── flow.yaml                      ← intent definitions (source of truth)
├── main.py                        ← CLI entry point
├── requirements.txt
├── .env.example
├── FLOW.md                        ← deep-dive architecture documentation
│
├── core/
│   ├── base_agent.py              ← abstract base: OpenAI call + retry logic
│   ├── config.py                  ← settings from .env (pydantic-settings)
│   ├── exceptions.py              ← typed exception hierarchy
│   ├── flow_loader.py             ← loads & validates flow.yaml
│   ├── logger.py                  ← structured JSON / human-readable logs
│   ├── models.py                  ← Pydantic models for all inter-agent data
│   └── pipeline.py                ← MetamorphicPipeline (4-layer orchestration)
│
└── agents/
    ├── router_agent/              ← Layer 1: intent classification
    ├── planner_agent/             ← Layer 2: task decomposition
    ├── code_agent/                ← Layer 3a: code generation + sandbox execution
    ├── debug_agent/               ← Layer 3b: error diagnosis & fix
    ├── explanation_agent/         ← Layer 3c: concept explanation
    ├── refiner_agent/             ← Layer 4: output polish & validation
    └── code_review_agent/         ← Layer 3d: code review (OWASP-aware)
```

Each agent folder contains:
- `prompt.py` — system prompt (or builder function)
- `agent.py` — agent class extending `BaseAgent`
- `hooks.py` — `before_execution()` / `after_execution()` lifecycle hooks
- `tools.py` — OpenAI function tools available to this agent

---

## Configuration (.env)

```env
# Required
OPENAI_API_KEY=sk-...

# Optional (defaults shown)
MODEL_NAME=gpt-4o-mini
MAX_RETRIES=3
LOG_LEVEL=INFO
LOG_FORMAT=human        # set to "json" for structured logs
CODE_EXECUTION_TIMEOUT=5
MAX_INPUT_CHARS=4000
```

---

## Adding a New Intent

**1. Add to `flow.yaml`:**
```yaml
- id: API_DESIGN
  label: "API Designer"
  description: "Design REST/GraphQL APIs, endpoints, and schemas"
  agent: api_design_agent
  tools: []
  examples:
    - "Design a REST API for a todo app"
```

**2. Create `agents/api_design_agent/`** with the standard 4 files.

**3. Register in `core/pipeline.py`:**
```python
from agents.api_design_agent.agent import ApiDesignAgent

_AGENT_CLASS_MAP = {
    ...
    "api_design_agent": ApiDesignAgent,
}
```

**4. Restart `python main.py`** — banner, router, and dispatch update automatically.

---

## Production Features

- **Typed inter-agent contracts** — Pydantic v2 models, no raw dicts between agents
- **Retry with exponential backoff** — up to 3 attempts on OpenAI rate limits / timeouts
- **Structured logging** — JSON or human-readable, with correlation IDs (never logs raw input)
- **Input validation** — length limit, PII keyword detection before any LLM call
- **Sandboxed code execution** — subprocess with hard 5s timeout, stdout/stderr captured
- **Custom exception hierarchy** — every failure mode has a named, catchable exception
- **Lazy agent instantiation** — specialist agents created only when first needed

---

## Deep-Dive Documentation

See [FLOW.md](FLOW.md) for:
- Full layer-by-layer execution trace
- How `flow.yaml` fields map to each system component
- Hooks lifecycle diagram
- Tools system internals
- Complete end-to-end traces with CLI output
- Step-by-step guide to extending the system

---

## Requirements

- Python 3.10+
- OpenAI API key
