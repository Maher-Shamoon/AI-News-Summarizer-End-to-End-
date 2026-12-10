# AI News Summarizer

A **LangGraph** pipeline that fetches the latest AI news, summarizes it with an LLM, and saves a dated Markdown digest with source links. Includes the basic and web search chatbots in the same app.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)
![Tavily](https://img.shields.io/badge/Search-Tavily-5A67D8)

## Features

- Daily, weekly or monthly digests from up to 20 news results
- Summaries sorted by date, each linked to its source
- Results displayed in the app and saved to `AINews/`
- Three use cases in one interface: **AI News**, **Chatbot With Web** and **Basic Chatbot**

## Workflow

```mermaid
flowchart LR
    S([Start]) --> F[fetch_news<br/>Tavily] --> M[summarize_news<br/>Groq LLM] --> R[save_result<br/>Markdown] --> E([End])
```

See a sample digest: [daily_summary.md](AINews/daily_summary.md)

## Getting started

```bash
git clone https://github.com/Maher-Shamoon/AI-News-Summarizer-End-to-End-.git
cd AI-News-Summarizer-End-to-End-
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

In the sidebar, choose **AI News**, enter your [Groq](https://console.groq.com/keys) and [Tavily](https://app.tavily.com/home) API keys, pick a time frame and click **Fetch Latest AI News**.

## Project structure

```
app.py                          Entry point
src/langgraphagenticai/
├── graph/graph_builder.py      Builds the LangGraph workflow for each use case
├── nodes/                      Graph node logic
├── state/state.py              Shared graph state
├── LLMS/groqllm.py             Groq LLM setup
├── tools/                      Agent tools
└── ui/                         Streamlit UI and its config (.ini)
```

## Author

**Shamoon Abbas**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/shamoon-abbas) · [GitHub](https://github.com/Maher-Shamoon)
