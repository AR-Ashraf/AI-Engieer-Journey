# AI Engineer Roadmap

**THE AI ENGINEER ROADMAP**

*From Full-Stack PM to LLM / GenAI Engineer*

A 24-Week, Week-by-Week Learning & Portfolio Plan

**Prepared for Ashraf**

July 2026

# **Contents**

*(In Word/Google Docs: right-click → Update Field to populate page numbers.)*

# **0. Start Here — Your Edge and How to Use This**

You are not starting from zero. You already do most of what an AI Engineer does around the model — you just haven't yet gone deep on the model itself. From running **Devs Core** you have shipped production software (React, Django, mobile, WordPress), built **AI agents, LLM-API integrations, chatbots, workflow automations with n8n, and predictive tooling** for real paying clients across 5 countries. At the US Startup, you build workflows and analytics dashboards and lead a sales team. And you're finishing a CS degree with an AI/ML specialization.

That background maps almost perfectly onto the modern AI Engineer role, which the industry now defines as **a software engineer who builds products on top of foundation models** — not an ML researcher who trains them. Andrej Karpathy's often-quoted line: “one can be quite successful in this role without ever training anything.”

This roadmap has two jobs: (1) close the **fundamentals gap** so you understand the *how / why / what*, and (2) sharpen the **applied LLM/GenAI engineering skills** startups hire for. **Section 2 is now a full week-by-week schedule** — each week names exactly what to learn (with the resource) and what to build and publish to GitHub.

### **How to read the weekly plan**

  - > **Each week ≈ 20 hours.** Rough split: \~8 hrs learning, \~10 hrs building, \~2 hrs reading/staying current.

  - > **The “Learn” column** is your completion target for that week. The “Build & ship” column is what must exist on GitHub by Sunday.

  - > **One GitHub repo,** named *ai-engineer-journey*, holds weekly notebooks; the three portfolio projects and the capstone get their own repos.

  - > **Section 3** is the full resource library, Section 4 the project specs, Section 5 the certifications, Section 7 a self-check.

# **1. The Target — What Startups & SMEs Want in 2026**

Reading real job posts (Y Combinator startups, LinkedIn, roadmap articles) the pattern is consistent. Founding/early AI-engineer roles ask for strong software engineering (expert **Python**, often TypeScript for full-stack LLM apps), and a **track record of shipping**: “written prompts, measured and optimised prompts, built RAG pipelines, run evals, moved from prototype to production with high ownership.” They care far more about what you've deployed than about certificates or math proofs.

## **1.1 Core skills employers list**

| **Skill area**          | **What's expected**                                                                                                                                                                      |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Programming             | Expert Python (non-negotiable). TypeScript/JS increasingly expected for full-stack LLM apps (Vercel AI SDK, LangChain.js).                                                               |
| Software fundamentals   | REST APIs, webhooks, auth, containers (Docker), CI/CD — “deploy, don't just build in notebooks.”                                                                                         |
| LLM API usage           | System prompts, few-shot, chain-of-thought; structured outputs / JSON mode; function calling / tool use; token & context management; cost/latency tuning across model tiers; multimodal. |
| Prompt engineering      | Table stakes — writing, measuring, and iterating prompts (not a standalone job).                                                                                                         |
| RAG                     | Called the single most impactful hiring skill: chunking, embeddings, retrieval, reranking, hybrid search, citations.                                                                     |
| Vector DBs & embeddings | Choosing embedding models, chunking strategy, similarity search.                                                                                                                         |
| Agents                  | Tool-using / ReAct loops, multi-agent orchestration, human-in-the-loop, workflow automation.                                                                                             |
| Fine-tuning             | Mostly knowing WHEN it's appropriate (LoRA/QLoRA) more than doing it constantly.                                                                                                         |
| Evaluation              | Eval sets, regression tracking, LLM-as-judge, offline + live metrics — a strong signal.                                                                                                  |
| Deployment / LLMOps     | FastAPI + Docker + cloud; observability, cost monitoring, guardrails, prompt-injection defense.                                                                                          |

## **1.2 The tool stack to be fluent in**

You do not need all of these on day one, but a hireable AI engineer can speak to and use most of each row. Bolded items are the highest-priority ones to learn first.

| **Category**          | **Tools & frameworks**                                                                                                                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LLM APIs / models     | OpenAI (GPT), **Anthropic Claude**, Google Gemini; open models: **Llama, Mistral**, DeepSeek, Qwen (via Hugging Face).                                                                                         |
| Orchestration         | **LangChain** (+ LangChain.js), **LlamaIndex**, **LangGraph**, Semantic Kernel, Vercel AI SDK.                                                                                                                 |
| Agents                | **LangGraph** (state/control, used in prod by Uber, LinkedIn, Klarna), CrewAI, AutoGen/AG2, OpenAI Agents SDK. Learn **Model Context Protocol (MCP)** — the open standard for connecting agents to tools/data. |
| Vector databases      | **Chroma** (local dev), **pgvector** (Postgres), Pinecone (managed), Qdrant, Weaviate, Milvus, FAISS.                                                                                                          |
| Observability / eval  | **LangSmith**, **Langfuse** (open-source), **Ragas** (RAG metrics), DeepEval (“Pytest for LLMs”), PromptFoo, Arize.                                                                                            |
| Fine-tuning           | LoRA / QLoRA, PEFT, Hugging Face (transformers, TRL), **Unsloth** (QLoRA on a single 16–24GB GPU); SFT vs DPO awareness.                                                                                       |
| Deployment / serving  | **FastAPI**, **Docker**, **Ollama** (local), vLLM (high-throughput serving), serverless & cloud.                                                                                                               |
| Workflow / automation | **n8n** (you already know this — a real hiring signal; “AI Automation Engineer” is now its own title), Zapier, Make.                                                                                           |
| Cloud AI platforms    | AWS Bedrock (Knowledge Bases, Agents, Guardrails), Azure AI Foundry, Google Vertex AI (Search, Agent Builder).                                                                                                 |

## **1.3 What separates a “knowledgeable” engineer from an API-caller**

This is exactly the “understand how/why/what” bar you set for yourself. It is about **systems thinking and measurement**, not tool familiarity:

  - > **Context is a constrained resource, not unlimited input.** Bigger context windows aren't free — latency rises, cost scales, and accuracy degrades (the “lost in the middle” effect).

  - > **Chunking & embeddings are design decisions** — chosen from data type, embedding model, and query patterns, not generic preprocessing.

  - > **Retrieval quality is engineered** — hybrid (sparse + dense) search plus reranking, not naive top-k similarity.

  - > **Knowing when NOT to fine-tune** — prompting/RAG usually beats fine-tuning; LoRA/QLoRA is for domain adaptation.

  - > **Measuring what matters** — token usage, retrieval quality, latency, cost per request, and regression via evals.

  - > **Production & governance rigor** — tool authorization, action logging, retries, human approval for risky actions, prompt-injection defense, PII handling.

Rule of thumb from hiring managers: ***one well-built, deployed RAG project is worth more than ten half-finished notebooks.***

# **2. The 24-Week Plan, Week by Week (\~20 hrs/week)**

Target: \~**480–500 hours** over 24 weeks. Every week names what to **finish learning** and what to **build and push to GitHub**. Deploy links beat screenshots; a short README (problem → architecture → results) is part of every ship.

## **Phase 0 — Setup & Foundations Refresh** *Weeks 1–2*

<table>
<thead>
<tr class="header">
<th><strong>Wk</strong></th>
<th><strong>Learn — finish this week</strong></th>
<th><strong>Build &amp; ship to GitHub</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>1</strong></td>
<td><p><strong>Dev setup: Python 3.12 + uv, VS Code, Git/GitHub, Colab. Get API keys (OpenAI, Claude, Gemini). Install</strong> <a href="https://ollama.com"><span class="underline">Ollama</span></a>.</p>
<p><a href="https://www.3blue1brown.com/topics/linear-algebra"><span class="underline">3Blue1Brown — Essence of Linear Algebra</span></a> (chapters 1–8).</p></td>
<td><p>Notebook that calls 3 LLM APIs on the same prompt and compares output, tokens, cost, latency.</p>
<p><strong>Ship:</strong> create repo <strong>ai-engineer-journey</strong> with README (your 24-week goal) + <em>week01</em> notebook.</p></td>
</tr>
<tr class="even">
<td><strong>2</strong></td>
<td><p><a href="https://www.3blue1brown.com/topics/calculus"><span class="underline">3Blue1Brown — Essence of Calculus</span></a> (key chapters) + <a href="https://www.youtube.com/c/joshstarmer"><span class="underline">StatQuest</span></a> (distributions, Bayes, gradient descent).</p>
<p><a href="https://www.kaggle.com/learn"><span class="underline">Kaggle Learn</span></a>: Python, Pandas, Intro to ML (skim — you know most).</p></td>
<td><p>EDA notebook + a scikit-learn baseline classifier on a small Kaggle dataset.</p>
<p><strong>Ship:</strong> push <em>week02</em> notebook; add Kaggle course certificate links to README.</p></td>
</tr>
</tbody>
</table>

## **Phase 1 — ML & Deep Learning Fundamentals (the WHY)** *Weeks 3–7*

<table>
<thead>
<tr class="header">
<th><strong>Wk</strong></th>
<th><strong>Learn — finish this week</strong></th>
<th><strong>Build &amp; ship to GitHub</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>3</strong></td>
<td><p><a href="https://www.coursera.org/specializations/deep-learning"><span class="underline">Andrew Ng — Deep Learning Specialization</span></a>, Course 1 (Neural Networks &amp; Deep Learning).</p>
<p><a href="https://www.3blue1brown.com/topics/neural-networks"><span class="underline">3Blue1Brown — Neural Networks series</span></a> (ch. 1–4).</p></td>
<td><p><a href="https://github.com/karpathy/nn-zero-to-hero"><span class="underline">Karpathy — micrograd</span></a>: build an autograd engine + tiny NN from scratch (video 1).</p>
<p><strong>Ship:</strong> micrograd notebook with your own notes explaining backprop.</p></td>
</tr>
<tr class="even">
<td><strong>4</strong></td>
<td><p>Ng DL Spec, Course 2 (hyperparameters, regularization, optimization).</p>
<p><a href="https://course.fast.ai/"><span class="underline">fast.ai — Practical Deep Learning</span></a>, lessons 1–2.</p></td>
<td><p>Train an image classifier with fast.ai; deploy the demo to <a href="https://huggingface.co/spaces"><span class="underline">Hugging Face Spaces</span></a>.</p>
<p><strong>Ship:</strong> live HF Space link + repo folder + README.</p></td>
</tr>
<tr class="odd">
<td><strong>5</strong></td>
<td><a href="https://karpathy.ai/zero-to-hero.html"><span class="underline">Karpathy — Zero to Hero</span></a>: makemore parts 1–3 (bigram → MLP → activations/BatchNorm).</td>
<td><p>Character-level name generator (makemore) trained yourself.</p>
<p><strong>Ship:</strong> makemore notebook with a short write-up of what each layer does.</p></td>
</tr>
<tr class="even">
<td><strong>6</strong></td>
<td><p><a href="https://karpathy.ai/zero-to-hero.html"><span class="underline">Karpathy — “Let's build GPT from scratch”</span></a>.</p>
<p><a href="https://www.3blue1brown.com/topics/neural-networks"><span class="underline">3Blue1Brown — “Attention in transformers, visually explained”</span></a>.</p></td>
<td><p>Train a tiny nanoGPT-style transformer on a text corpus you pick.</p>
<p><strong>Ship:</strong> repo <strong>build-gpt</strong> + <strong>Blog post #1</strong>: “How a transformer predicts the next token.”</p></td>
</tr>
<tr class="odd">
<td><strong>7</strong></td>
<td><p><a href="https://huggingface.co/learn/llm-course"><span class="underline">Hugging Face LLM Course</span></a>, chapters 1–4 (transformers, pipelines, tokenizers, datasets).</p>
<p>Optional: start Raschka's <a href="https://github.com/rasbt/LLMs-from-scratch"><span class="underline">Build an LLM from Scratch</span></a>.</p></td>
<td><p>Use pretrained models via <em>transformers</em>; fine-tune a small text classifier; push the model to the HF Hub.</p>
<p><strong>Ship:</strong> HF Hub model card + repo folder.</p></td>
</tr>
</tbody>
</table>

## **Phase 2 — Applied LLM / GenAI Engineering (the CORE)** *Weeks 8–14*

<table>
<thead>
<tr class="header">
<th><strong>Wk</strong></th>
<th><strong>Learn — finish this week</strong></th>
<th><strong>Build &amp; ship to GitHub</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>8</strong></td>
<td><p><a href="https://learn.deeplearning.ai/courses/chatgpt-prompt-eng"><span class="underline">DeepLearning.AI — ChatGPT Prompt Engineering for Developers</span></a>.</p>
<p><a href="https://github.com/anthropics/prompt-eng-interactive-tutorial"><span class="underline">Anthropic prompt tutorial</span></a> + <a href="https://www.promptingguide.ai/"><span class="underline">promptingguide.ai</span></a>.</p></td>
<td><p>A reusable prompt library + a structured-output (JSON mode) extraction tool working across OpenAI, Claude, Gemini.</p>
<p><strong>Ship:</strong> repo <strong>prompt-lab</strong> with documented prompt patterns.</p></td>
</tr>
<tr class="even">
<td><strong>9</strong></td>
<td><p><a href="https://www.deeplearning.ai/courses/retrieval-augmented-generation"><span class="underline">DeepLearning.AI — RAG</span></a> (part 1: semantic search, BM25, Reciprocal Rank Fusion).</p>
<p>HF LLM Course: embeddings chapter.</p></td>
<td><p>Semantic search over your own docs with <a href="https://www.trychroma.com/"><span class="underline">Chroma</span></a>; compare 2 embedding models.</p>
<p><strong>Ship:</strong> notebook + write-up on your chunking &amp; embedding choices.</p></td>
</tr>
<tr class="odd">
<td><strong>10</strong></td>
<td><p>Finish DeepLearning.AI RAG course.</p>
<p><a href="https://developers.llamaindex.ai/python/framework/"><span class="underline">LlamaIndex docs</span></a> — RAG understanding section.</p></td>
<td><p><strong>PROJECT 1 start:</strong> RAG document assistant over Devs Core case studies / Gardyn help docs, with citations.</p>
<p><strong>Ship:</strong> repo <strong>rag-doc-assistant</strong> (work-in-progress).</p></td>
</tr>
<tr class="even">
<td><strong>11</strong></td>
<td>LlamaIndex advanced retrieval: hybrid search + reranking.</td>
<td><p><strong>PROJECT 1 finish:</strong> add hybrid (sparse+dense) search + a reranker + a React/Next.js UI; deploy it.</p>
<p><strong>Ship:</strong> live link + README (architecture) + <strong>Blog post #2</strong>.</p></td>
</tr>
<tr class="odd">
<td><strong>12</strong></td>
<td><p><a href="https://www.deeplearning.ai/courses/langchain"><span class="underline">DeepLearning.AI — LangChain for LLM App Development</span></a>.</p>
<p><a href="https://python.langchain.com/"><span class="underline">LangChain docs</span></a> (chains, memory, retrieval).</p></td>
<td><p>Refactor Project 1 with LangChain; add conversation memory.</p>
<p><strong>Ship:</strong> updated repo + a note comparing raw vs LangChain implementation.</p></td>
</tr>
<tr class="even">
<td><strong>13</strong></td>
<td><p><a href="https://www.deeplearning.ai/courses/ai-agents-in-langgraph"><span class="underline">DeepLearning.AI — AI Agents in LangGraph</span></a>.</p>
<p>Function calling / tool use across providers.</p></td>
<td><p><strong>PROJECT 2 start:</strong> a tool-using ReAct agent; add multi-step control with LangGraph.</p>
<p><strong>Ship:</strong> repo <strong>tool-agent</strong> (WIP).</p></td>
</tr>
<tr class="odd">
<td><strong>14</strong></td>
<td><p><a href="https://modelcontextprotocol.io/"><span class="underline">Model Context Protocol docs</span></a>.</p>
<p>Human-in-the-loop patterns (LangGraph).</p></td>
<td><p><strong>PROJECT 2 finish:</strong> connect the agent to a real tool/data source via MCP; add human approval for risky actions; deploy.</p>
<p><strong>Ship:</strong> live link + README + <strong>Blog post #3</strong>.</p></td>
</tr>
</tbody>
</table>

## **Phase 3 — Production, Evaluation & LLMOps** *Weeks 15–19*

Read [<span class="underline">Chip Huyen — “AI Engineering”</span>](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) as the spine across this phase (a chapter or two per week).

<table>
<thead>
<tr class="header">
<th><strong>Wk</strong></th>
<th><strong>Learn — finish this week</strong></th>
<th><strong>Build &amp; ship to GitHub</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>15</strong></td>
<td><a href="https://docs.ragas.io/"><span class="underline">Ragas docs</span></a> (faithfulness, context precision/recall) + <a href="https://www.deepeval.com/"><span class="underline">DeepEval</span></a>.</td>
<td><p>Build an eval set for Project 1; run Ragas metrics; add DeepEval tests in CI (GitHub Actions).</p>
<p><strong>Ship:</strong> eval results table in README + green CI badge.</p></td>
</tr>
<tr class="even">
<td><strong>16</strong></td>
<td><a href="https://langfuse.com/"><span class="underline">Langfuse</span></a> or <a href="https://www.langchain.com/langsmith"><span class="underline">LangSmith</span></a>: tracing, prompt management, cost monitoring.</td>
<td><p>Instrument Projects 1 &amp; 2 with tracing; add a cost/latency dashboard.</p>
<p><strong>Ship:</strong> dashboard screenshots + a short cost write-up.</p></td>
</tr>
<tr class="odd">
<td><strong>17</strong></td>
<td><p><a href="https://fastapi.tiangolo.com/"><span class="underline">FastAPI</span></a> + <a href="https://docs.docker.com/get-started/"><span class="underline">Docker</span></a>; serving concepts (Ollama/vLLM).</p>
<p>One managed platform: AWS Bedrock Knowledge Bases OR Google Vertex AI Search.</p></td>
<td><p>Wrap an app in FastAPI + Docker; deploy to a cloud (Render/Railway/AWS).</p>
<p><strong>Ship:</strong> dockerized repo + live API endpoint.</p></td>
</tr>
<tr class="even">
<td><strong>18</strong></td>
<td>HF fine-tuning + TRL; LoRA/QLoRA; <a href="https://github.com/unslothai/unsloth"><span class="underline">Unsloth</span></a>; SFT vs DPO.</td>
<td><p>One QLoRA fine-tune of a small open model with Unsloth on Colab.</p>
<p><strong>Ship:</strong> repo <strong>finetune-lora</strong> + write-up: “when fine-tuning beats RAG.”</p></td>
</tr>
<tr class="odd">
<td><strong>19</strong></td>
<td>Guardrails, prompt-injection defenses, PII handling. Chip Huyen chapters on evaluation &amp; agents.</td>
<td><p>Add input/output validation + injection defenses to Projects 1 &amp; 2.</p>
<p><strong>Ship:</strong> security notes in READMEs + <strong>Blog post #4</strong> on evals &amp; guardrails.</p></td>
</tr>
</tbody>
</table>

## **Phase 4 — Capstone, Certification & Portfolio Polish** *Weeks 20–24*

<table>
<thead>
<tr class="header">
<th><strong>Wk</strong></th>
<th><strong>Learn — finish this week</strong></th>
<th><strong>Build &amp; ship to GitHub</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>20</strong></td>
<td>Revisit LangGraph + n8n integration patterns for the capstone.</td>
<td><p><strong>CAPSTONE start (Project 3):</strong> business-workflow automation agent — lead scoring, document extraction + human review, or a Gardyn “ops copilot.” Combine n8n + LLM + agent.</p>
<p><strong>Ship:</strong> repo <strong>capstone-ai-agent</strong> (WIP).</p></td>
</tr>
<tr class="even">
<td><strong>21</strong></td>
<td>Apply everything: evals + tracing + guardrails on the capstone.</td>
<td><p><strong>CAPSTONE finish:</strong> audit logging, guardrails, eval set, deploy; polish the UI.</p>
<p><strong>Ship:</strong> live link + README + <strong>Blog post #5</strong>.</p></td>
</tr>
<tr class="odd">
<td><strong>22</strong></td>
<td><strong>Study your chosen cert:</strong> <a href="https://www.databricks.com/learn/certification/genai-engineer-associate"><span class="underline">Databricks GenAI Engineer</span></a> OR <a href="https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/"><span class="underline">AWS ML Engineer Associate</span></a>; plus <a href="https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/"><span class="underline">NVIDIA NCA-GENL</span></a> objectives + practice exams.</td>
<td><p>Gap-fill labs from the exam objectives you're weakest on.</p>
<p><strong>Ship:</strong> a <em>study-notes</em> repo/folder.</p></td>
</tr>
<tr class="even">
<td><strong>23</strong></td>
<td>Final review + timed practice tests.</td>
<td><p><strong>Sit the exams (online-proctored):</strong> NVIDIA NCA-GENL + one cloud cert.</p>
<p><strong>Ship:</strong> add credential badges to LinkedIn + portfolio.</p></td>
</tr>
<tr class="odd">
<td><strong>24</strong></td>
<td>Review <a href="https://www.latent.space/p/ai-engineer"><span class="underline">Latent Space — “The Rise of the AI Engineer”</span></a> for positioning language.</td>
<td><p>Polish all READMEs (problem/architecture/evals/cost); pin the best repos; reframe Devs Core + Gardyn as AI-engineering on resume/LinkedIn.</p>
<p><strong>Ship:</strong> finished portfolio + <strong>Blog post #6</strong>: “6 months to AI Engineer.”</p></td>
</tr>
</tbody>
</table>

**By week 24 you will have:** 3 deployed projects + 1 deployed capstone, 6 blog posts, at least one globally recognized certification, and the ability to walk a senior engineer through your architecture and tradeoffs.

# **3. The Curated Learning Library**

The full reference behind the weekly plan. “Free to audit” means you can watch/learn free; you only pay for the certificate. Prices are approximate (USD).

## **3.1 Math & foundations (intuition, not grind)**

  - > [<span class="underline">3Blue1Brown</span>](https://www.3blue1brown.com/) — visual intuition for linear algebra, calculus, neural nets, and the transformer/attention explainer. Free.

  - > [<span class="underline">StatQuest (Josh Starmer)</span>](https://www.youtube.com/c/joshstarmer) — probability/statistics for ML, clearly. Free.

  - > [<span class="underline">Khan Academy</span>](https://www.khanacademy.org) — interactive drills for linear algebra/calculus/probability. Free.

  - > [<span class="underline">Mathematics for Machine Learning (Imperial College, Coursera)</span>](https://www.coursera.org/specializations/mathematics-machine-learning) — the three math pillars framed for ML. Free to audit.

## **3.2 Python & data (quick refresh)**

  - > [<span class="underline">Kaggle Learn</span>](https://www.kaggle.com/learn) — free micro-courses: Python, Pandas, Intro to ML, Feature Engineering. Runs in-browser. Free.

## **3.3 ML & deep learning fundamentals (the why)**

  - > [<span class="underline">Andrew Ng — Machine Learning Specialization</span>](https://www.coursera.org/specializations/machine-learning-introduction) — the canonical “understand ML properly” course. Free to audit. (Skim if your degree covered this.)

  - > [<span class="underline">Andrew Ng — Deep Learning Specialization</span>](https://www.coursera.org/specializations/deep-learning) — neural nets → CNNs → sequence models/attention. Free to audit.

  - > [<span class="underline">fast.ai — Practical Deep Learning for Coders</span>](https://course.fast.ai/) — top-down, build-first PyTorch. Free (book free online).

  - > [<span class="underline">Andrej Karpathy — Neural Networks: Zero to Hero</span>](https://karpathy.ai/zero-to-hero.html) ([<span class="underline">code</span>](https://github.com/karpathy/nn-zero-to-hero)) — build GPT from scratch. Free. **The single best deep-understanding resource.**

  - > [<span class="underline">Hugging Face LLM Course</span>](https://huggingface.co/learn/llm-course) — transformers, tokenizers, datasets, fine-tuning; the practical bridge to real tooling. Free.

## **3.4 LLM / GenAI engineering (the core focus)**

### **DeepLearning.AI short courses (free, \~1–2 hrs each, taught by the tool creators)**

  - > [<span class="underline">Full catalog (filter to short courses)</span>](https://www.deeplearning.ai/courses). Highest priority, in order:
    
      - > [<span class="underline">ChatGPT Prompt Engineering for Developers</span>](https://learn.deeplearning.ai/courses/chatgpt-prompt-eng)
    
      - > [<span class="underline">Retrieval Augmented Generation (RAG)</span>](https://www.deeplearning.ai/courses/retrieval-augmented-generation)
    
      - > [<span class="underline">LangChain for LLM Application Development</span>](https://www.deeplearning.ai/courses/langchain)
    
      - > [<span class="underline">AI Agents in LangGraph</span>](https://www.deeplearning.ai/courses/ai-agents-in-langgraph)

### **Prompting & API references**

  - > [<span class="underline">Anthropic Prompt Engineering Interactive Tutorial</span>](https://github.com/anthropics/prompt-eng-interactive-tutorial) (and [<span class="underline">all Anthropic courses</span>](https://github.com/anthropics/courses)). Free.

  - > [<span class="underline">Prompting Guide (promptingguide.ai)</span>](https://www.promptingguide.ai/) — few-shot, chain-of-thought, ReAct reference. Free.

  - > [<span class="underline">OpenAI Cookbook</span>](https://cookbook.openai.com/) — runnable API patterns. Free.

### **Frameworks, ops & the AI-Engineer scene**

  - > [<span class="underline">LangChain docs</span>](https://python.langchain.com/) • [<span class="underline">LlamaIndex docs</span>](https://developers.llamaindex.ai/python/framework/) — the two dominant RAG/agent frameworks.

  - > [<span class="underline">Ragas</span>](https://docs.ragas.io/) • [<span class="underline">DeepEval</span>](https://www.deepeval.com/) • [<span class="underline">Langfuse</span>](https://langfuse.com/) • [<span class="underline">LangSmith</span>](https://www.langchain.com/langsmith) — evaluation & observability.

  - > [<span class="underline">FastAPI</span>](https://fastapi.tiangolo.com/) • [<span class="underline">Unsloth (fine-tuning)</span>](https://github.com/unslothai/unsloth) • [<span class="underline">Model Context Protocol</span>](https://modelcontextprotocol.io/).

  - > [<span class="underline">Latent Space — the AI Engineer podcast & newsletter</span>](https://www.latent.space/) — start with [<span class="underline">“The Rise of the AI Engineer”</span>](https://www.latent.space/p/ai-engineer).

  - > [<span class="underline">AI Engineer World's Fair talks (YouTube)</span>](https://www.youtube.com/@aiDotEngineer) — free recordings of what practitioners build.

## **3.5 Books**

  - > [<span class="underline">AI Engineering — Chip Huyen (O'Reilly, 2025)</span>](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) ([<span class="underline">repo</span>](https://github.com/chiphuyen/aie-book)) — **THE defining book for this exact role**: prompting, RAG, fine-tuning, agents, evaluation, cost/latency. \~$50–65.

  - > [<span class="underline">Build a Large Language Model (From Scratch) — Sebastian Raschka (Manning, 2024)</span>](https://www.manning.com/books/build-a-large-language-model-from-scratch) ([<span class="underline">code</span>](https://github.com/rasbt/LLMs-from-scratch)) — the book-length counterpart to Karpathy. \~$50–60.

  - > [<span class="underline">Hands-On Machine Learning (3rd ed.) — Aurélien Géron</span>](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/) — the practical ML/DL reference bible. \~$60.

  - > [<span class="underline">Designing Machine Learning Systems — Chip Huyen</span>](https://www.amazon.com/Designing-Machine-Learning-Systems-Production-Ready/dp/1098107969) — production/system-design thinking (skim). \~$50.

## **3.6 YouTube channels & blogs to follow ongoing**

### **Blogs & newsletters**

  - > [<span class="underline">Lil'Log — Lilian Weng</span>](https://lilianweng.github.io/) — rigorous explainers (agents, transformers, hallucination).

  - > [<span class="underline">Ahead of AI — Sebastian Raschka</span>](https://magazine.sebastianraschka.com/) — architecture comparisons and LLM implementations.

  - > [<span class="underline">Chip Huyen's blog</span>](https://huyenchip.com/) — production ML & AI engineering essays.

  - > [<span class="underline">Simon Willison's Weblog</span>](https://simonwillison.net/) — near-daily, practical LLM/tooling coverage.

### **YouTube**

  - > [<span class="underline">Andrej Karpathy</span>](https://www.youtube.com/@AndrejKarpathy) — from-scratch deep dives.

  - > [<span class="underline">Umar Jamil</span>](https://www.youtube.com/@umarjamilai) — coding transformers/BERT from scratch, paper walkthroughs.

  - > [<span class="underline">Sam Witteveen</span>](https://www.youtube.com/@samwitteveenai) — applied LLMs and agents, tool-focused.

  - > [<span class="underline">Two Minute Papers</span>](https://www.youtube.com/channel/UCbfYPyITQ-7l4upoX8nvctg) — short research summaries to stay current.

## **3.7 Hands-on platforms**

  - > [<span class="underline">Hugging Face Hub</span>](https://huggingface.co) — models, datasets, Spaces (deploy demos free).

  - > [<span class="underline">Kaggle</span>](https://www.kaggle.com) — datasets, notebooks with free GPU, competitions.

  - > [<span class="underline">Google Colab</span>](https://colab.research.google.com) — free GPU notebooks; native for Karpathy/HF/Raschka code.

  - > [<span class="underline">Papers with Code</span>](https://paperswithcode.com) — papers linked to implementations.

# **4. Portfolio — The Projects in Detail**

These are the builds scheduled in Section 2. A hireable portfolio is **3–5 complete, deployed projects** with READMEs that show architecture, evaluation results, and cost/latency. Lean on your Devs Core / Gardyn domains.

### **Project 1 — RAG Document Assistant (Weeks 10–11)**

  - > Chat over a private document set (Devs Core case studies, or Gardyn product/help docs) with cited answers.

  - > Stack: LlamaIndex or LangChain + Chroma (then pgvector) + an LLM API + a simple React/Next.js UI.

  - > **Show depth:** chunking strategy, embedding choice, hybrid search + reranking, and citations, each with a why-note.

### **Project 2 — Tool-Using AI Agent (Weeks 13–14)**

  - > An agent that calls tools/APIs to complete a multi-step task (research + summarize, or query a DB and act).

  - > Stack: LangGraph for control flow; connect a tool/data source via MCP; human-in-the-loop approval for risky actions.

### **Project 3 — Business-Workflow Automation Agent (Capstone, Weeks 20–21)**

  - > Automate a genuinely useful workflow: lead scoring for your sales funnel, invoice/document extraction with human review, or a Gardyn e-commerce “ops copilot.”

  - > Combine n8n (your strength) with LLM calls + an agent; add audit logging and guardrails.

### **Cross-cutting requirements for every project**

  - > **Deploy it** (FastAPI + Docker + cloud, or Hugging Face Spaces). A live link beats a screenshot.

  - > **Evaluate it** (Ragas/DeepEval eval set + results in the README).

  - > **Instrument it** (Langfuse/LangSmith tracing + a cost/latency note).

  - > **Write it up** (a short blog post explaining the how/why — doubles as interview prep).

# **5. Certifications — Globally Recognized Exams**

You asked specifically about **proctored exams whose certificate is globally recognized** — not just course-completion certificates. Important distinction: DeepLearning.AI, Coursera, and Hugging Face give *completion certificates* (you finished coursework), great for learning but weaker “proof of skill.” The exams below are independently assessed and carry brand weight. All are online-proctored. Scheduled in Weeks 22–23.

| **Certification**                                                                                                                                                         | **Cost** | **Why / notes**                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [<span class="underline">Databricks Certified Generative AI Engineer Associate</span>](https://www.databricks.com/learn/certification/genai-engineer-associate)           | $200     | Most on-topic: RAG, LLM app design, model/tool selection, problem decomposition. No formal prereqs; \~6 months hands-on recommended. Best title-to-role match.            |
| [<span class="underline">AWS Certified Machine Learning Engineer – Associate</span>](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) | $150     | Best brand recognition + real engineering/MLOps validation. AWS is the most common startup cloud, so it travels furthest globally. Harder — which is why it signals more. |
| [<span class="underline">NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)</span>](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/) | $125     | Cheapest & fastest (60 min), explicitly LLM/GenAI-scoped (transformers, fine-tuning, prompting, RAG). Great low-cost GenAI-specific credential.                           |
| [<span class="underline">AWS Certified AI Practitioner</span>](https://aws.amazon.com/certification/certified-ai-practitioner/)                                           | $100     | Foundational literacy badge, no prereqs. Fine as a quick warm-up, weak as a standalone engineering signal.                                                                |
| [<span class="underline">Google Cloud Professional ML Engineer</span>](https://cloud.google.com/learn/certification/machine-learning-engineer)                            | $200     | Very respected but hard (recommends \~3 yrs experience) and broader ML/MLOps than pure GenAI. A later stretch goal.                                                       |

### **Recommendation**

Best signal-to-effort combo for GenAI/LLM startup roles: **one cloud engineering cert (Databricks GenAI Engineer or AWS ML Engineer Associate) + NVIDIA NCA-GENL** — brand-name breadth plus GenAI-specific depth for roughly $275–350 total. Your Weeks 1–21 projects ARE your prep.

Note on Microsoft: the old *AI-102* exam retired June 30, 2026. If you want the Microsoft path, target its successor, **AI-103 / “Azure AI Apps and Agents Developer Associate”** — confirm current pricing on Microsoft Learn before booking. Skip the pure “awareness” certs (Azure AI-900, Google Gen AI Leader) as standalone credentials.

# **6. Staying Current & Habits**

  - > **Weekly:** read Simon Willison + one Latent Space issue; skim one Lil'Log or Ahead of AI post.

  - > **Monthly:** rebuild one small thing with a newer tool/model to feel the churn firsthand.

  - > **Ship in public:** post builds on GitHub + LinkedIn/X; the AI-engineer community hires from visible work.

  - > **Read papers lightly:** use Two Minute Papers / Umar Jamil to decide what's worth a deeper read on Papers with Code.

  - > **Reframe your experience:** present Devs Core (AI agents, RAG, LLM APIs, n8n) and Gardyn (workflows, dashboards) as AI-engineering work — because it is.

# **7. Concept Self-Check (know these cold)**

If you can explain each of these to a senior engineer without notes, you've hit the “understands how/why/what” bar:

  - > Tokens, embeddings, context window; why bigger context isn't free (cost, latency, “lost in the middle”).

  - > Self-attention and the transformer block; why next-token prediction produces useful behavior.

  - > Pretraining vs fine-tuning vs RAG — and when to use each.

  - > RAG internals: chunking, embedding models, vector search, hybrid (sparse+dense) search, reranking, citations.

  - > Prompting techniques: few-shot, chain-of-thought, ReAct; structured output / JSON mode; function calling / tool use.

  - > Agents: tool loops, planning, memory, human-in-the-loop; what MCP is and why it exists.

  - > Fine-tuning: LoRA/QLoRA, SFT vs DPO, and when NOT to fine-tune.

  - > Evaluation: eval sets, LLM-as-judge, faithfulness/context precision, regression testing.

  - > Production: latency/cost tradeoffs, model routing, caching, guardrails, prompt-injection defense, PII handling.

