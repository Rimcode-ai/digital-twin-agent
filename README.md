# Digital Twin Agent

**Week 1 project** from the [ed-donner/agents](https://github.com/ed-donner/agents) course.

A Gradio-based AI chatbot that acts as a digital twin for a person's website. Built with OpenAI's Chat Completions API, tool calling, and an agent loop — all by hand, no framework.

## What this project covers

- System prompts with injected context (LinkedIn PDF, career summary)
- Stateless LLMs and conversation history management
- JSON Schema tool definitions written manually
- The agent loop (`while finish_reason == "tool_calls"`)
- Dynamic tool dispatch with `globals()`
- Gradio `ChatInterface` for the UI
- Pushover push notifications as real-world side effects
- Deployment to HuggingFace Spaces / Render

## Key files

| File | Purpose |
|------|---------|
| `twin/app.py` | Main Gradio app |
| `twin/tools.py` | Tool definitions and handlers |
| `twin/context.py` | System prompt construction |
| `1_lab1.ipynb` | Intro: first LLM call, multi-model |
| `2_lab2.ipynb` | Multi-provider with OpenAI-compatible APIs |
| `3_lab3.ipynb` | System prompt + tools + agent loop |
| `4_lab4.ipynb` | Full digital twin with Pushover |
| `5_extra.ipynb` | Visible agent loop with Rich TUI |

## Setup

```bash
cp .env.example .env    # add your OPENAI_API_KEY
uv sync
uv run jupyter notebook
```

## Run the twin

```bash
cd twin
uv run app.py
```

---

My notes on every concept in this project: `private-rima/foundations.html` (open locally in browser).
