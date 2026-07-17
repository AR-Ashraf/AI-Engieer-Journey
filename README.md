#  AI Engineer Journey

**From Full-Stack PM to LLM / GenAI Engineer — a 24-week, ~500-hour, build-in-public roadmap.**

[![Weeks Complete](https://img.shields.io/badge/weeks-1%2F24-blue)](#progress-tracker)
[![Python](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/)
[![uv](https://img.shields.io/badge/managed%20with-uv-de5fe9)](https://github.com/astral-sh/uv)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## About this journey

I'm Ashraf — I run **Devs Core** (shipping production software, AI agents, LLM integrations, and n8n workflow automation for clients across 5 countries), lead workflows/analytics at a US Tech Startup, and I'm finishing BSc degree with an AI/ML specialization.

This repo is the public log of a 24-week plan to close the gap between *using* AI tools and *engineering* production AI systems — going deep enough on the fundamentals (transformers, RAG, agents, evaluation, fine-tuning, LLMOps) to design and ship real systems, not just call APIs.

**By week 24, the goal is:**
- 3 deployed portfolio projects + 1 deployed capstone (each with its own repo — see [Related Repos](#related-repos))
- 6 written blog posts explaining the how/why of what was built
- One or two globally recognized certifications (targeting NVIDIA NCA-GENL, plus one cloud cert)
- The ability to walk a senior engineer through the architecture and tradeoffs of everything built here, without notes

Full roadmap detail (learning resources, project specs, certification comparisons, self-check list) lives in [`docs/AI_Engineer_Roadmap.md`](docs/AI_Engineer_Roadmap.md).

---

## What lives in this repo

This repo holds **only the weekly learning notebooks** (`week01` → `week24`) — the exercises, experiments, and notes tied to each week's learning objective.

The three portfolio projects and the capstone are **separate, standalone repos**, each deployed with its own README (problem → architecture → evals → cost/latency). That separation is intentional: this repo is a lab notebook, those are polished, hireable deliverables.

### Related repos

| Repo | What it is | Weeks | Status |
|---|---|---|---|
| [`rag-doc-assistant`](#) | Project 1 — RAG document assistant with citations | 10–11 | Not started |
| [`tool-agent`](#) | Project 2 — tool-using ReAct agent (LangGraph + MCP) | 13–14 | Not started |
| [`capstone-ai-agent`](#) | Project 3 — business-workflow automation agent | 20–21 | Not started |
| [`build-gpt`](#) | nanoGPT-style transformer trained from scratch | 6 | Not started |
| [`finetune-lora`](#) | QLoRA fine-tune of a small open model (Unsloth) | 18 | Not started |

*(Links will be filled in as each repo is created.)*

---

## Repo structure

```
ai-engineer-journey/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example           # committed — template for required keys
├── pyproject.toml         # uv-managed dependencies
├── uv.lock
├── docs/
│   └── AI_Engineer_Roadmap.md
├── week01/
│   └── llm_comparison.ipynb
├── week02/
│   └── ...
└── ...
```

`.env` (your real keys) is deliberately **not** in this tree — it's gitignored and only exists locally. `.gitignore` covers `.env`, `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, and other local/build artifacts (see [`.gitignore`](.gitignore) for the full list).

Each `weekXX/` folder is self-contained: notebook(s) plus a short markdown note where relevant. No cross-week dependencies.

---

## Setup

Full one-time environment setup: Python 3.12 via [uv](https://github.com/astral-sh/uv), Cursor (VS Code fork), Git/GitHub with SSH, API keys for OpenAI/Anthropic/Gemini stored in `.env`, and [Ollama](https://ollama.com) for local models.

```bash
# clone and enter
git clone git@github.com:AR-Ashraf/ai-engineer-journey.git
cd ai-engineer-journey

# install dependencies (uv reads pyproject.toml / uv.lock)
uv sync

# add your own API keys — copy the committed template, then fill it in
cp .env.example .env
# edit .env: OPENAI_API_KEY=..., ANTHROPIC_API_KEY=..., GEMINI_API_KEY=...

# run a notebook
uv run jupyter lab
```

---

## 24-week roadmap

~20 hrs/week (~8 learning, ~10 building, ~2 reading/staying current). Each week's "build & ship" deliverable is what should exist in this repo (or a linked repo) by Sunday.

| Phase | Weeks | Focus |
|---|---|---|
| **0 — Setup & Foundations Refresh** | 1–2 | Dev environment, API keys, linear algebra/calculus/stats intuition |
| **1 — ML & Deep Learning Fundamentals (the *why*)** | 3–7 | Neural nets from scratch, Karpathy's zero-to-hero, transformers, Hugging Face |
| **2 — Applied LLM / GenAI Engineering (the *core*)** | 8–14 | Prompting, RAG, LangChain, agents, LangGraph, MCP — Projects 1 & 2 |
| **3 — Production, Evaluation & LLMOps** | 15–19 | Evals (Ragas/DeepEval), observability, FastAPI + Docker, LoRA/QLoRA, guardrails |
| **4 — Capstone, Certification & Portfolio Polish** | 20–24 | Capstone project, certification exams, portfolio + resume polish |

Full week-by-week breakdown (exact courses, videos, and deliverables per week) is in [`docs/AI_Engineer_Roadmap.md`](docs/AI_Engineer_Roadmap.md).

---

## Progress tracker

| Week | Theme | Build & ship | Status |
|---|---|---|---|
| 01 | Dev setup + linear algebra | Notebook comparing 3 LLM APIs (output/tokens/cost/latency) | 🔄 In progress |
| 02 | Calculus/stats + Kaggle refresh | EDA notebook + scikit-learn baseline classifier | ⬜ Not started |
| 03 | Neural nets from scratch | micrograd notebook + backprop notes | ⬜ Not started |
| 04 | CNNs, fast.ai | Image classifier deployed to HF Spaces | ⬜ Not started |
| 05 | Karpathy — makemore | Character-level name generator | ⬜ Not started |
| 06 | Build GPT from scratch | `build-gpt` repo + Blog #1 | ⬜ Not started |
| 07 | Hugging Face LLM course | Fine-tuned text classifier on HF Hub | ⬜ Not started |
| 08 | Prompt engineering | `prompt-lab` repo (structured output across 3 APIs) | ⬜ Not started |
| 09 | RAG fundamentals | Semantic search notebook + embedding comparison | ⬜ Not started |
| 10 | RAG (LlamaIndex) | `rag-doc-assistant` — start | ⬜ Not started |
| 11 | Hybrid search + reranking | `rag-doc-assistant` — deployed + Blog #2 | ⬜ Not started |
| 12 | LangChain | Project 1 refactor with memory | ⬜ Not started |
| 13 | Agents + LangGraph | `tool-agent` — start | ⬜ Not started |
| 14 | MCP + human-in-the-loop | `tool-agent` — deployed + Blog #3 | ⬜ Not started |
| 15 | Evaluation (Ragas/DeepEval) | Eval set + CI badge | ⬜ Not started |
| 16 | Observability (Langfuse/LangSmith) | Cost/latency dashboard | ⬜ Not started |
| 17 | FastAPI + Docker | Dockerized, deployed API | ⬜ Not started |
| 18 | Fine-tuning (LoRA/QLoRA) | `finetune-lora` repo + write-up | ⬜ Not started |
| 19 | Guardrails & security | Security notes + Blog #4 | ⬜ Not started |
| 20 | Capstone — start | `capstone-ai-agent` — start | ⬜ Not started |
| 21 | Capstone — finish | `capstone-ai-agent` — deployed + Blog #5 | ⬜ Not started |
| 22 | Certification study | Study notes repo/folder | ⬜ Not started |
| 23 | Certification exams | NVIDIA NCA-GENL + one cloud cert | ⬜ Not started |
| 24 | Portfolio polish | Finished portfolio + Blog #6 | ⬜ Not started |

---

## Stack

**Languages/tools:** Python 3.12, uv, Cursor, Git/GitHub
**LLM APIs:** OpenAI, Anthropic (Claude), Google Gemini
**Local models:** Ollama
**Frameworks (introduced progressively):** LangChain, LangGraph, LlamaIndex, Chroma, Ragas, DeepEval, Langfuse, FastAPI, Docker, Hugging Face (transformers, TRL, Unsloth)

---

## License

MIT — see [LICENSE](LICENSE).
