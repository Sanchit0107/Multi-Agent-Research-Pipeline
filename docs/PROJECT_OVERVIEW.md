# Technical Project Overview

This document provides a technical walkthrough of the **Multi-Agent Research Pipeline** repository as implemented in source code. A developer should be able to understand the architecture, stage-by-stage data flow, configuration, and limitations without reading every Python file.

## 1. Purpose of the Project

The project automates a four-stage web research workflow using Groq-hosted LLM inference (`llama-3.3-70b-versatile`) orchestrated with LangChain. Given a plain-text research topic, it:

1. Searches the web via Tavily.
2. Scrapes a selected URL from the search output.
3. Writes a structured Markdown research report from the gathered material.
4. Produces a single-pass critique and score for that report.

It exposes this workflow through two entry points: an interactive terminal script (`pipeline.py`) and a Streamlit web app (`app.py`).

## 2. Problem Statement

Manual preliminary research involves repeating the same sequence: running searches, scanning URLs, pulling readable text out of HTML pages, drafting a structured synthesis, and reviewing the draft for gaps. This repository wraps those four steps into a compact, inspectable Python workflow so developers can run, inspect, and experiment with tool-using agents and prompt chains together.

## 3. System Components

The codebase intentionally separates configuration/components (`agents.py`), external tools (`tools.py`), CLI execution (`pipeline.py`), and web UI execution (`app.py`).

**Important distinction:** The system contains **two tool-using agents** and **two ordinary LCEL LLM chains**—not four autonomous agents.

- **Tool-using agents** (`langchain.agents.create_agent`):
  - `build_search_agent()` in `agents.py`
  - `build_reader_agent()` in `agents.py`
- **LCEL LLM chains** (`ChatPromptTemplate | llm | StrOutputParser`):
  - `writer_chain` in `agents.py`
  - `critic_chain` in `agents.py`
- **Tools** (`langchain.tools.tool`):
  - `web_search(query: str) -> str` in `tools.py`
  - `scrape_url(url: str) -> str` in `tools.py`
- **Orchestrators / entry points**:
  - `run_research_pipeline(topic: str) -> dict` in `pipeline.py`
  - Streamlit app script in `app.py`

## 4. Component Responsibilities

### `tools.py`

- Loads environment variables via `load_dotenv()`.
- Initializes a module-level client: `tavily = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))`.
- Imports `print` from `rich` (unused inside `tools.py`).
- Defines two LangChain `@tool` functions:
  - **`web_search(query: str) -> str`**: Calls `tavily.search(query=query, max_results=5)`. Formats each result as `Title`, `URL`, and `Snippet` (`r['content'][:300]`), joined by `\n----\n`.
  - **`scrape_url(url: str) -> str`**: Issues `requests.get(url, timeout=8, headers={"User-Agent": "Mozilla/5.0"})`, parses HTML with `BeautifulSoup(resp.text, "html.parser")`, decomposes `<script>`, `<style>`, `<nav>`, and `<footer>` tags, and returns `soup.get_text(separator=" ", strip=True)[:3000]`. Catches broad `Exception` and returns `f"Could not scrape URL: {str(e)}"`.

### `agents.py`

- Loads environment variables via `load_dotenv()`.
- Configures one shared LLM instance:
  ```python
  llm = ChatGroq(
      model="llama-3.3-70b-versatile",
      temperature=0
  )
  ```
  *(Inline comments also mention `"mixtral-8x7b-32768"` and `"llama3-8b-8192"` as alternatives.)*
- **`build_search_agent()`**: Returns `create_agent(model=llm, tools=[web_search])`.
- **`build_reader_agent()`**: Returns `create_agent(model=llm, tools=[scrape_url])`.
- **`writer_chain`**: `writer_prompt | llm | StrOutputParser()`.
  - System prompt: `"You are an expert research writer. Write clear, structured and insightful reports."`
  - Human prompt expects `{topic}` and `{research}` and instructs the model to output: Introduction, Key Findings (minimum 3 well-explained points), Conclusion, and Sources (all URLs found in the research).
- **`critic_chain`**: `critic_prompt | llm | StrOutputParser()`.
  - System prompt: `"You are a sharp and constructive research critic. Be honest and specific."`
  - Human prompt expects `{report}` and mandates the exact format: `Score: X/10`, `Strengths:`, `Areas to Improve:`, and `One line verdict:`.

### `pipeline.py`

- Implements `run_research_pipeline(topic: str) -> dict`.
- Executes the four stages sequentially with banner prints to stdout.
- Stores outputs in a `state` dict with keys `search_results`, `scraped_content`, `report`, and `feedback`.
- Under `if __name__ == "__main__":`, reads `topic = input("\n Enter a research topic : ")` and invokes `run_research_pipeline(topic)`.

### `app.py`

- Streamlit web application with custom CSS styling (dark theme).
- Configures page title `"DeepResearch · Research Agent"`; renders `"DeepMind"` in the hero heading and footer.
- Manages session state keys: `results` (`dict`), `running` (`bool`), and `done` (`bool`).
- Executes the four stages **inline** (does not call `pipeline.run_research_pipeline()`), storing outputs under `st.session_state.results` with keys `search`, `reader`, `writer`, and `critic`.
- Displays Search and Reader outputs inside collapsed `st.expander` blocks, renders the report with `st.markdown()`, provides a Markdown download button (`research_report_<unix_timestamp>.md`), and renders critic feedback with `st.markdown()`.

## 5. End-to-End Execution Flow

```mermaid
sequenceDiagram
    actor User
    participant Entry as pipeline.py / app.py
    participant SA as Search Agent
    participant Tavily as web_search (Tavily API)
    participant RA as Reader Agent
    participant Web as scrape_url (Target URL)
    participant WC as writer_chain
    participant CC as critic_chain

    User->>Entry: Provide topic string
    Entry->>SA: invoke({"messages": [("user", "Find recent, reliable and detailed information about: {topic}")]})
    SA->>Tavily: Tool call: web_search(query)
    Tavily-->>SA: Up to 5 results (Title, URL, Snippet[:300])
    SA-->>Entry: sr["messages"][-1].content

    Entry->>RA: invoke({"messages": [("user", "... {topic} ... Search Results: {search[:800]}")]})
    RA->>Web: Tool call: scrape_url(url)
    Web-->>RA: Clean text[:3000] (or error string)
    RA-->>Entry: rr["messages"][-1].content

    Entry->>WC: invoke({"topic": topic, "research": combined_text})
    WC-->>Entry: Structured Markdown report string

    Entry->>CC: invoke({"report": report})
    CC-->>Entry: Formatted critique string (Score, Strengths, Areas to Improve, Verdict)

    Entry-->>User: Print outputs (CLI) or render panels + .md download (UI)
```

## 6. Data Passed Between Stages

| Transition | Exact Input Passed | Truncation / Formatting | Stored Key (`pipeline.py`) | Stored Key (`app.py`) |
| --- | --- | --- | --- | --- |
| User -> Search Agent | `{"messages": [("user", f"Find recent, reliable and detailed information about: {topic}")]}` | Full `topic` string | `state["search_results"]` | `results["search"]` |
| `web_search` tool -> Search Agent | String joined by `\n----\n` with `Title`, `URL`, `Snippet` | `max_results=5`; snippet sliced to `[:300]` | *(inside agent message history)* | *(inside agent message history)* |
| Search Agent -> Reader Agent | `{"messages": [("user", "... pick the most relevant URL and scrape it ...\n\nSearch Results:\n" + search[:800])]}` | Search output sliced to `[:800]` | `state["scraped_content"]` | `results["reader"]` |
| `scrape_url` tool -> Reader Agent | Stripped text from HTML with `<script>`, `<style>`, `<nav>`, `<footer>` removed, or error string | HTTP `timeout=8`; output sliced to `[:3000]` | *(inside agent message history)* | *(inside agent message history)* |
| Search + Reader -> Writer Chain | `{"topic": topic, "research": f"SEARCH RESULTS...\n{search}\n\nDETAILED SCRAPED CONTENT...\n{scraped}"}` | Uses **full** Search Agent output and full Reader Agent output | `state["report"]` | `results["writer"]` |
| Writer Chain -> Critic Chain | `{"report": report}` | Full report string | `state["feedback"]` | `results["critic"]` |

*(Minor formatting note: `pipeline.py` uses `"SEARCH RESULTS : \n ..."` with extra spaces around colons; `app.py` uses `"SEARCH RESULTS:\n..."`.)*

## 7. Technology Stack and Rationale

| Package / Tool | Why It Is Used Here |
| --- | --- |
| `langchain` | Provides `create_agent` for binding tools to the LLM and `@tool` for exposing Python functions as callable tools. |
| `langchain-core` | Provides `ChatPromptTemplate`, `StrOutputParser`, and LCEL runnable piping (`\|`) for `writer_chain` and `critic_chain`. |
| `langchain-groq` | Connects LangChain to Groq's API via `ChatGroq` using `llama-3.3-70b-versatile` (`temperature=0`). |
| `tavily-python` | Supplies structured web search results (titles, URLs, content snippets) suited for LLM consumption. |
| `requests` | Performs lightweight synchronous HTTP GET requests to scrape selected URLs. |
| `beautifulsoup4` | Parses returned HTML and removes common boilerplate tags before text extraction. |
| `python-dotenv` | Loads API keys from a local `.env` file into `os.environ` without hardcoding credentials. |
| `streamlit` | Rapidly renders a browser-based interactive UI with session state and file download support. |
| `rich` | Imported in `tools.py` (`from rich import print`), though not currently invoked inside `tools.py`. |

### `requirements.txt` Breakdown

- **Directly imported runtime packages:** `langchain`, `langchain-core`, `langchain-groq`, `tavily-python`, `requests`, `beautifulsoup4`, `python-dotenv`, `streamlit`, and `rich`.
- **Additional listed packages (not directly imported in current `.py` files):** `langchain-community`, `langchain-openai`, `langchain-google-genai`, `google-generativeai`, `openai`, `lxml`, `aiohttp`, `pandas`, `tiktoken`, `tenacity`, `orjson`, `pydantic`, and `html5lib`.
- **Compatibility constraint:** `requirements.txt` specifies `langchain>=0.2.0`, while `agents.py` imports `from langchain.agents import create_agent`, which requires a LangChain release exposing `create_agent` (LangChain 1.x+).

## 8. Environment Variables and Configuration

| Setting | Source | Value / Behavior |
| --- | --- | --- |
| `GROQ_API_KEY` | `.env` / environment | Read automatically by `langchain_groq.ChatGroq`. |
| `TAVILY_API_KEY` | `.env` / environment | Read explicitly via `os.getenv("TAVILY_API_KEY")` at import time in `tools.py`. |
| LLM model | `agents.py` | `"llama-3.3-70b-versatile"` (hardcoded). |
| Temperature | `agents.py` | `0` (hardcoded for deterministic-leaning output). |
| Search result count | `tools.py` | `max_results=5` (hardcoded). |
| Search snippet cap | `tools.py` | `300` characters per result. |
| Search-to-Reader handoff cap | `pipeline.py`, `app.py` | `800` characters of Search Agent output. |
| Scrape timeout | `tools.py` | `8` seconds, `User-Agent: Mozilla/5.0`. |
| Scrape text cap | `tools.py` | `3000` characters. |
| Downloaded report filename | `app.py` | `research_report_{int(time.time())}.md` (`text/markdown`). |

## 9. Scope and Limitations

- **Linear single-pass execution:** There is no feedback loop from `critic_chain` back to `writer_chain`.
- **Single-page scraping depth:** The Reader Agent is prompted to pick one relevant URL from only the first 800 characters of search output.
- **No JS rendering or document parsing:** `scrape_url` only parses raw HTML returned by `requests.get`. JavaScript SPAs, PDFs, auth-gated pages, or bot-blocked sites may return empty text or an error string.
- **Import-time side effect:** Importing `agents.py` imports `tools.py`, which immediately executes `TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))` and `load_dotenv()`. Missing keys can fail during import or first tool invocation.
- **Orchestration duplication:** `app.py` duplicates `pipeline.py`'s execution logic rather than calling `run_research_pipeline()`.
- **UI quirks in `app.py`:**
  - Step progress cards do not update incrementally mid-run (`st.rerun() if False else None`).
  - Example topic chips are static `<span>` tags, not interactive buttons.
  - Raw `search` and `reader` outputs are rendered via `unsafe_allow_html=True` without HTML escaping.
  - Hero branding says `DeepMind` and page title says `DeepResearch · Research Agent`, while the UI copy describes "Four specialized AI agents".
- **No resilience layer:** No retry logic, exponential backoff, response caching, or token/cost tracking is implemented.
- **Licensing pending:** No `LICENSE` file is present in the repository; applicable licensing terms and any required upstream notices should be confirmed before public release.

## 10. Existing Testing and Evaluation Information

There are **no automated unit tests, integration tests, evaluation scripts, benchmark datasets, or CI workflows** in this repository.

The only evaluation mechanism present is the runtime **`critic_chain`**, which performs a single-pass qualitative LLM critique (`Score: X/10`, strengths, areas to improve, one-line verdict) on the generated report. That critique is not validated against ground-truth sources or stored across runs.

## 11. Suggested Demonstration Procedure

1. Ensure `.env` exists locally with valid `GROQ_API_KEY` and `TAVILY_API_KEY` values (do not show `.env` on screen).
2. Activate the virtual environment with `requirements.txt` installed.
3. **CLI demo:** Run `python pipeline.py`, enter a topic (for example, `Fusion energy progress`), and walk through the printed output for each of the four numbered stages (`step 1` through `step 4`).
4. **Web UI demo:** Run `streamlit run app.py`, enter a topic (for example, `CRISPR gene editing`), and click **Run Research Pipeline**. Once complete:
   - Expand **Search Results (raw)** and **Scraped Content (raw)** to show what the two tool-using agents gathered.
   - Review the **Final Research Report** panel (Introduction, Key Findings, Conclusion, Sources).
   - Click **Download Report (.md)** to demonstrate Markdown export.
   - Review **Critic Feedback** and note that it is a single-pass LLM review rather than a fact-checker or automatic revision loop.
5. **Verification callout:** Open at least one URL from the report's **Sources** section to verify that the claims match the underlying page.
