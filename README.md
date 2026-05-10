# 🔬 Multi-Agent AI Deep Researcher
### Group 15 — AI Agent Project

> An AI-powered multi-agent research assistant that performs **multi-hop**, **multi-source** deep investigations — decomposing any research topic into targeted queries, retrieving live web and document sources, analysing findings, detecting contradictions, generating insights, and compiling a structured report — all orchestrated via **LangGraph**.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Live Demo](#-live-demo)
- [Architecture](#-architecture)
- [Agent Pipeline](#-agent-pipeline)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup & Installation](#-setup--installation)
- [Running on Google Colab](#-running-on-google-colab)
- [API Keys Required](#-api-keys-required)
- [Usage](#-usage)
- [Example Output](#-example-output)
- [Design Patterns Used](#-design-patterns-used)
- [Team](#-team)

---

## 🧭 Overview

The **Multi-Agent AI Deep Researcher** spins up 6 specialised AI agents that collaborate to conduct thorough research on any topic. It showcases:

- **Multi-hop querying** — reuses initial queries to generate deeper follow-up searches
- **Retrieval-Augmented Generation (RAG)** — grounding LLM outputs in real web and document sources
- **Reflection design pattern** — self-critique and contradiction detection
- **Agent collaboration** — each agent's output feeds the next in a stateful LangGraph pipeline
- **Long-context synthesis** — condenses thousands of characters of source material into concise insights

---

## 🎬 Live Demo

Run the notebook directly in Google Colab — no local setup needed:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)

> Upload `Multi_Agent_AI_Deep_Researcher.ipynb` → Runtime → Run All → Open Gradio link

---

## 🏗️ Architecture

```
User Input (Topic + optional PDFs)
            │
            ▼
  ┌─────────────────────┐
  │   1. Query Planner  │  ← Decomposes topic into 5 sub-queries
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │  2. Retriever Agent │  ← Tavily web search + ChromaDB PDF search
  └──────────┬──────────┘
             │
             ▼
  ┌──────────────────────────┐
  │  3. Source Validator     │  ← Scores & filters by relevance + credibility
  └──────────┬───────────────┘
             │
             ▼
  ┌──────────────────────────┐
  │  4. Critical Analysis    │  ← Summarises findings, detects contradictions
  └──────────┬───────────────┘
             │
             ▼
  ┌──────────────────────────┐
  │  5. Insight Generator    │  ← Trends, hypotheses, recommendations
  └──────────┬───────────────┘
             │
             ▼
  ┌──────────────────────────┐
  │  6. Report Builder       │  ← Structured Markdown research report
  └──────────┬───────────────┘
             │
             ▼
     Gradio Web UI Output
```

---

## 🤖 Agent Pipeline

| # | Agent | Role | Technology |
|---|---|---|---|
| 1 | **Query Planner** | Decomposes the research topic into 4–6 targeted sub-queries for multi-hop coverage | `langchain_openai.ChatOpenAI` via OpenRouter |
| 2 | **Contextual Retriever** | Fetches live web sources and performs semantic search over uploaded PDFs | Tavily API + ChromaDB + PyPDFLoader |
| 3 | **Source Validator** | Scores each source for relevance (0–10) and credibility (0–10); filters weak sources | GPT-based LLM prompt |
| 4 | **Critical Analysis** | Summarises all findings into concise paragraphs; detects conflicting claims between sources | GPT-based LLM prompt *(Reflection pattern)* |
| 5 | **Insight Generator** | Synthesises key trends, testable hypotheses, actionable recommendations, and future directions | GPT-based LLM prompt |
| 6 | **Report Builder** | Compiles all agent outputs into a structured Markdown report with references and agent activity log | GPT-based LLM prompt |

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| **LLM** | OpenAI GPT-4o-mini via [OpenRouter](https://openrouter.ai) |
| **Embeddings** | `text-embedding-ada-002` via OpenRouter |
| **Orchestration** | [LangGraph](https://github.com/langchain-ai/langgraph) |
| **Web Search** | [Tavily API](https://tavily.com) |
| **PDF Processing** | `PyPDFLoader`, `langchain_text_splitters` |
| **Vector Database** | [ChromaDB](https://www.trychroma.com/) |
| **LLM Framework** | [LangChain](https://langchain.com/) |
| **UI** | [Gradio](https://gradio.app/) |
| **Runtime** | Google Colab (Python 3.10+) |

---

## 📁 Project Structure

```
Multi-Agent-AI-Deep-Researcher/
│
├── Multi_Agent_AI_Deep_Researcher.ipynb   # Main Colab notebook (all-in-one)
├── README.md                              # This file
│
└── (generated at runtime)
    └── report_<timestamp>.md              # Downloaded research reports
```

> The project is designed as a **single self-contained Colab notebook** — no local environment or separate files needed.

---

## ⚙️ Setup & Installation

All dependencies are installed automatically in **Cell 1** of the notebook:

```bash
pip install langchain langchain-openai langchain-community langgraph
pip install tavily-python chromadb pypdf langchain-text-splitters
pip install gradio openai tiktoken
```

No `requirements.txt` or local virtual environment needed — Colab handles everything.

---

## 🚀 Running on Google Colab

### Step-by-step

1. **Open Colab** → [colab.research.google.com](https://colab.research.google.com)
2. Click **File → Upload notebook** → select `Multi_Agent_AI_Deep_Researcher.ipynb`
3. **Run Cell 1** — installs all packages (~2 min first time)
4. **Run Cell 2** — enter your API keys securely (hidden input fields)
5. **Run Cells 3–6** — initialises LLM, agents, and LangGraph pipeline
6. **Run Cell 7** — launches Gradio UI with a **public shareable link**
7. Open the Gradio link, enter your research topic, and click **Run Deep Research**

> 💡 **Tip:** Use **Runtime → Run all** to execute all cells at once after entering API keys.

---

## 🔑 API Keys Required

| Service | Where to get | Cost |
|---|---|---|
| **OpenRouter** | [openrouter.ai](https://openrouter.ai) | Free tier available |
| **Tavily** | [tavily.com](https://tavily.com) | Free tier: 1,000 calls/month |

You will be prompted to enter both keys securely (input is hidden) in Cell 2 of the notebook. No keys are stored or logged.

---

## 💻 Usage

### Via Gradio UI (recommended)

1. Enter a research topic in the text box  
   *Example: "Impact of large language models on software engineering productivity"*
2. Optionally upload one or more **PDF files** for semantic search
3. Click **🚀 Run Deep Research**
4. Watch agent activity in the **Colab console** (real-time print statements)
5. Read the report in the UI or **download** it as a `.md` file

### Via Direct Python (no UI)

Edit and run **Cell 8** in the notebook:

```python
TEST_TOPIC = "Your research topic here"
result = app.invoke(initial_state)
print(result["final_report"])
```

---

## 📄 Example Output

Running the pipeline on *"Impact of AI on healthcare diagnostics"* produces a report with these sections:

```
# 🔬 Deep Research Report
Topic: Impact of AI on healthcare diagnostics
Sources analysed: 18

1. Executive Summary
2. Research Scope & Methodology
3. Key Findings
4. Contradictions & Debates
5. Strategic Insights & Recommendations
6. Conclusion
7. References (with URLs)
8. Agent Activity Log
```

---

## 🧩 Design Patterns Used

| Pattern | Where Applied |
|---|---|
| **Multi-hop querying** | Query Planner breaks topic → sub-queries → each fed back into retrieval |
| **RAG (Retrieval-Augmented Generation)** | Retriever grounds LLM responses in real web + PDF sources |
| **Reflection** | Critical Analysis agent self-critiques and detects contradictions in sources |
| **Agent Collaboration** | LangGraph manages stateful handoffs between all 6 agents |
| **Long-context synthesis** | Sources capped at 1500 chars each, condensed to ~6000 chars for analysis |
| **Tool Use** | Tavily search tool invoked programmatically by the Retriever agent |

---

## 👥 Team

**Group 15**

| Member | Contribution |
|---|---|
| Sudarshan | Architecture design, API integration planning, Query Planning agent |
| *(add members)* | *(add roles)* |
| *(add members)* | *(add roles)* |

---

## 📜 License

This project was created for academic and educational purposes.

---

*Built with ❤️ using LangGraph · LangChain · Tavily · ChromaDB · Gradio · OpenRouter*
