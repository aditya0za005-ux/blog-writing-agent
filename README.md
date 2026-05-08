# Blog Writing Agent

An AI-powered Blog Writing Agent built using LangGraph, Streamlit, and LLMs.

This project generates structured technical blogs using:

* Routing
* Research
* Multi-agent orchestration
* Worker nodes
* Markdown generation
* AI-generated image planning
* Streamlit UI

---

# Features

* LangGraph-based multi-agent workflow
* Research-aware blog generation
* Automatic planning and section generation
* Evidence collection using Tavily
* AI image planning and insertion
* Markdown export
* ZIP bundle export (Markdown + images)
* Past blog loading system
* Streamlit UI
* Supports Groq / Gemini / OpenAI models

---

# Tech Stack

* Python
* LangGraph
* LangChain
* Streamlit
* Tavily Search
* Groq API
* Gemini API
* Pydantic
* Pandas

---

# Project Architecture

```text
User Input
   ↓
Router Node
   ↓
Research Node
   ↓
Orchestrator Node
   ↓
Worker Nodes (Fanout)
   ↓
Reducer Subgraph
   ├── merge_content
   ├── decide_images
   └── generate_and_place_images
   ↓
Final Blog Output
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/aditya0za005-ux/blog-writing-agent.git
cd blog-writing-agent
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

### Linux / Mac

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

---

# Install Dependencies

```bash
pip install langgraph langchain langchain-openai langchain-community langchain-groq langchain-google-genai openai tavily-python google-genai streamlit pandas python-dotenv pydantic
```

---

# Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENAI_API_KEY=your_openai_api_key
```

---

# Running The Project

```bash
streamlit run app.py
```

Then open:

```text
http://localhost:8501
```

---

# Supported Models

## Groq

* llama-3.3-70b-versatile
* llama-3.1-8b-instant

## Google Gemini

* gemini-2.5-flash

## OpenAI

* gpt-4.1-mini

---

# Folder Structure

```text
blog-writing-agent/
│
├── agent_backend.py
├── app.py
├── images/
├── .env
├── .gitignore
├── README.md
└── venv/
```

---

# How It Works

1. User enters a blog topic.
2. Router determines whether research is needed.
3. Research node collects evidence.
4. Orchestrator creates a blog plan.
5. Worker nodes generate sections in parallel.
6. Reducer merges content.
7. Image planner inserts diagrams/placeholders.
8. Final blog is rendered in Streamlit.

---

# Future Improvements

* RAG integration
* Vector database memory
* SEO optimization
* PDF export
* Multi-language blog generation
* Agent evaluation metrics
* Deployment pipeline

---

# Author

Aditya Oza

GitHub:
[https://github.com/aditya0za005-ux](https://github.com/aditya0za005-ux)

---

# License

This project is for educational and research p
