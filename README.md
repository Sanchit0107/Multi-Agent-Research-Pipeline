# Multi-Agent Research Pipeline

A Python research automation project that combines two tool-using LangChain agents, two sequential LLM chains, Groq-hosted Llama inference, Tavily web search, and BeautifulSoup scraping to turn a user-provided topic into a structured Markdown report with an automated single-pass critique. It provides both an interactive CLI (`pipeline.py`) and a Streamlit web interface (`app.py`).

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [How the Workflow Works](#how-the-workflow-works)
- [System Architecture](#system-architecture)
- [Component Breakdown](#component-breakdown)
- [Technology Stack](#technology-stack)
- [Project Directory Structure](#project-directory-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Variable Configuration](#environment-variable-configuration)
- [How to Run the Project](#how-to-run-the-project)
- [Example Research Topics](#example-research-topics)
- [Expected Output and Workflow](#expected-output-and-workflow)
- [Limitations](#limitations)
- [Responsible AI and Source Verification](#responsible-ai-and-source-verification)
- [Future Improvements](#future-improvements)
- [Testing and Verification Status](#testing-and-verification-status)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements and Attribution](#acknowledgements-and-attribution)

## Project Overview

The Multi-Agent Research Pipeline automates a linear four-stage research workflow for a given topic:

1. Searches the web using the Tavily Search API.
2. Scrapes a selected URL from the search results to extract readable text.
3. Synthesizes the search snippets and scraped content into a structured research report.
4. Evaluates the drafted report and outputs a formatted critique and score.

> **Architecture note:** `agents.py` implements **two tool-using agents** (`build_search_agent`, `build_reader_agent`) built with `langchain.agents.create_agent`, followed by **two LCEL LLM chains** (`writer_chain`, `critic_chain`) with no attached tools. While the Streamlit UI hero copy currently refers to "Four specialized AI agents", the downstream writer and critic stages are single-step prompt chains.

## Problem Statement

Gathering background research on a topic manually requires querying search engines, opening individual pages, filtering out page boilerplate (navigation, scripts, footers), organizing notes into a coherent report, and checking the draft for weaknesses. Combining those steps into a repeatable Python script reduces manual copy-paste effort while keeping the gathered source text and final evaluation inspectable.

## Objectives

- Provide a minimal, readable Python implementation of a multi-stage LLM research workflow.
- Combine tool-calling agents (for external search and web scraping) with deterministic prompt chains (for drafting and critique).
- Run all LLM stages through a single configured Groq model (`llama-3.3-70b-versatile` with `temperature=0`).
- Offer two ways to run the workflow: a terminal script (`pipeline.py`) and a Streamlit web app (`app.py`).
- Keep credentials outside source control via `.env` loading with `python-dotenv`.

## Key Features

- **Web search agent:** Uses `tavily-python` via the `@tool`-decorated `web_search` function to return up to 5 results (title, URL, and snippet).
- **Web scraping agent:** Uses `requests` and `BeautifulSoup` via the `@tool`-decorated `scrape_url` function to fetch a URL and strip `<script>`, `<style>`, `<nav>`, and `<footer>` tags.
- **Structured report writer chain:** Generates a report with Introduction, Key Findings, Conclusion, and Sources sections using the combined search and scraped outputs.
- **Single-pass critic chain:** Reviews the generated report and returns a score (`X/10`), Strengths, Areas to Improve, and a one-line verdict.
- **Dual interfaces:**
  - Interactive command-line runner (`pipeline.py`) printing each stage's output to stdout.
  - Streamlit web UI (`app.py`) with expandable raw intermediate outputs, rendered Markdown report, Markdown download button, and rendered critic feedback.
- **Single-model configuration:** Centralized in `agents.py` using `ChatGroq(model="llama-3.3-70b-versatile", temperature=0)`.

## How the Workflow Works

1. **Input:** The user supplies a research topic string (via `input()` in `pipeline.py` or the text input in `app.py`).
2. **Stage 1 — Search Agent:** Invoked with a prompt asking for recent, reliable, and detailed information on the topic. It can call the `web_search` tool, which queries Tavily with `max_results=5` and trims each snippet to 300 characters.
3. **Stage 2 — Reader Agent:** Receives the topic and the **first 800 characters** of Stage 1's output (`[:800]`). It is prompted to pick the most relevant URL and call `scrape_url`, which fetches the page (8-second timeout), strips boilerplate HTML tags, and returns up to 3,000 characters of text (or an error string if fetching fails).
4. **Stage 3 — Writer Chain:** Receives the topic plus the concatenated full Stage 1 output and Stage 2 output. It invokes `writer_prompt | llm | StrOutputParser()` to produce a structured Markdown report.
5. **Stage 4 — Critic Chain:** Receives the Stage 3 report and invokes `critic_prompt | llm | StrOutputParser()` to produce a structured evaluation. The critique is displayed to the user; it is **not** automatically fed back to revise the report.

## System Architecture

```mermaid
flowchart TD
    User["User (Research Topic)"] --> Entry{"Execution Interface"}
    Entry --> CLI["CLI: pipeline.py"]
    Entry --> UI["Web UI: app.py (Streamlit)"]

    CLI --> S1
    UI --> S1

    subgraph LLM["Shared Model Configuration (agents.py)"]
        Groq["ChatGroq: llama-3.3-70b-versatile (temperature=0)"]
    end

    subgraph S1["Stage 1: Tool-Using Agent"]
        SearchAgent["Search Agent (create_agent)"]
        WebSearch["Tool: web_search (Tavily API, max_results=5)"]
        SearchAgent <--> WebSearch
    end

    subgraph S2["Stage 2: Tool-Using Agent"]
        ReaderAgent["Reader Agent (create_agent)"]
        ScrapeURL["Tool: scrape_url (requests + BeautifulSoup)"]
        ReaderAgent <--> ScrapeURL
    end

    subgraph S3["Stage 3: LCEL LLM Chain (No Tools)"]
        WriterChain["writer_chain (writer_prompt | llm | StrOutputParser)"]
    end

    subgraph S4["Stage 4: LCEL LLM Chain (No Tools)"]
        CriticChain["critic_chain (critic_prompt | llm | StrOutputParser)"]
    end

    S1 -->|"Full search output -> Writer; first 800 chars -> Reader"| S2
    S1 --> S3
    S2 -->|"Scraped content (up to 3,000 chars)"| S3
    S3 -->|"Draft Markdown report"| S4
    S3 --> Out["Outputs: Report (+ .md download in UI)"]
    S4 --> Out2["Outputs: Critique & Score"]

    Groq -.-> SearchAgent
    Groq -.-> ReaderAgent
    Groq -.-> WriterChain
    Groq -.-> CriticChain
```

For a deeper technical breakdown of stage-to-stage data flow, exact state dictionary keys, and code-level constraints, see [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md).

## Component Breakdown

| Component | File | Type | Tools Used | Responsibility |
| --- | --- | --- | --- | --- |
| Search Agent (`build_search_agent`) | `agents.py` | Tool-using agent (`create_agent`) | `web_search` | Searches the web for recent information on the topic and summarizes results with URLs. |
| Reader Agent (`build_reader_agent`) | `agents.py` | Tool-using agent (`create_agent`) | `scrape_url` | Selects a relevant URL from the truncated search output and retrieves page text for additional detail. |
| Writer Chain (`writer_chain`) | `agents.py` | LCEL LLM chain (`prompt \| llm \| StrOutputParser`) | None | Synthesizes search results and scraped content into a structured report (Introduction, Key Findings, Conclusion, Sources). |
| Critic Chain (`critic_chain`) | `agents.py` | LCEL LLM chain (`prompt \| llm \| StrOutputParser`) | None | Evaluates the drafted report and outputs a score, strengths, areas to improve, and one-line verdict. |
| `web_search` | `tools.py` | LangChain `@tool` | Tavily API | Queries `TavilyClient.search(query=query, max_results=5)` and formats title, URL, and snippet (first 300 chars each). |
| `scrape_url` | `tools.py` | LangChain `@tool` | `requests`, `BeautifulSoup` | Downloads HTML (`timeout=8`), removes `<script>`, `<style>`, `<nav>`, and `<footer>`, and returns up to 3,000 chars of clean text or an error message. |
| Pipeline (`run_research_pipeline`) | `pipeline.py` | CLI orchestrator | Calls agents & chains | Runs all four stages sequentially from a terminal topic prompt, prints outputs, and returns a `state` dict. |
| Streamlit UI | `app.py` | Web interface | Calls agents & chains directly | Provides a dark-themed web interface with topic input, status cards, expandable raw outputs, rendered report/critique panels, and `.md` report download. |

> **Implementation note:** `app.py` executes the four stages inline rather than calling `run_research_pipeline()` from `pipeline.py`, and uses `DeepResearch · Research Agent` as the page title with `DeepMind` in the hero heading and footer.

## Technology Stack

| Technology | Role in This Repository |
| --- | --- |
| Python | Runtime language |
| `langchain` & `langchain-core` | Agent factory (`create_agent`), `@tool` decorator, `ChatPromptTemplate`, `StrOutputParser`, LCEL piping |
| `langchain-groq` | `ChatGroq` integration using model `llama-3.3-70b-versatile` (`temperature=0`) |
| `tavily-python` | Web search API client used by `web_search` |
| `requests` | HTTP client used by `scrape_url` |
| `beautifulsoup4` | HTML parsing and tag stripping used by `scrape_url` |
| `python-dotenv` | Loads `GROQ_API_KEY` and `TAVILY_API_KEY` from `.env` |
| `streamlit` | Web interface in `app.py` |
| `rich` | Imported as `from rich import print` in `tools.py` |

*(Optional model names `"mixtral-8x7b-32768"` and `"llama3-8b-8192"` appear in comments in `agents.py`; `"llama-3.3-70b-versatile"` is the active configured model.)*

## Project Directory Structure

```text
Multi-Agent-Research-Pipeline/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md         # GitHub issue template for bugs
│       └── feature_request.md    # GitHub issue template for feature ideas
├── docs/
│   └── PROJECT_OVERVIEW.md       # Detailed technical overview and data-flow documentation
├── .env.example                  # Placeholder environment variable template
├── .gitignore                    # Git exclusion rules (protects .env and local caches)
├── CONTRIBUTING.md               # Contribution and PR guidelines
├── README.md                     # Project documentation
├── agents.py                     # Groq LLM setup, 2 tool-using agents, and 2 LCEL chains
├── app.py                        # Streamlit web interface
├── pipeline.py                   # CLI entry point and run_research_pipeline()
├── requirements.txt              # Python dependency list
└── tools.py                      # web_search (Tavily) and scrape_url (BeautifulSoup) tools
```

## Installation and Setup

### Prerequisites

- Python installed locally (check with `python --version` or `python3 --version`).
- A **Groq API key** (`GROQ_API_KEY`) for `ChatGroq` inference.
- A **Tavily API key** (`TAVILY_API_KEY`) for web search.

### 1. Clone the Repository

Replace the placeholder URL with your actual GitHub repository URL once published:

```bash
git clone <your-repository-url>
cd Multi-Agent-Research-Pipeline
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Dependency note:** `requirements.txt` includes all direct third-party imports used by the source files (`langchain`, `langchain-core`, `langchain-groq`, `tavily-python`, `requests`, `beautifulsoup4`, `python-dotenv`, `streamlit`, and `rich`). Because `agents.py` imports `from langchain.agents import create_agent`, your environment must provide a LangChain release that exposes `create_agent` (LangChain 1.x+). Additional packages listed in `requirements.txt` (such as `langchain-openai`, `langchain-google-genai`, `google-generativeai`, `openai`, `pandas`, and `tiktoken`) are not directly imported by the current `.py` files.

## Environment Variable Configuration

Copy `.env.example` to `.env` in the repository root and replace the placeholders with your own API keys:

**Windows (PowerShell):**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Contents of `.env`:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

| Variable | Required | Where Used | Purpose |
| --- | --- | --- | --- |
| `GROQ_API_KEY` | Yes | `agents.py` (`ChatGroq`) | Authenticates requests to the Groq API for `llama-3.3-70b-versatile`. |
| `TAVILY_API_KEY` | Yes | `tools.py` (`TavilyClient`) | Authenticates requests to the Tavily Search API at module import time. |

Never commit `.env` or paste real API keys into code, issues, pull requests, or screenshots. `.gitignore` excludes `.env` and `.env.*` while keeping `.env.example` trackable.

## How to Run the Project

Activate your virtual environment and verify `.env` is configured before running either interface.

### Option 1: Command-Line Interface (`pipeline.py`)

```bash
python pipeline.py
```

When prompted with `Enter a research topic : `, type your topic and press Enter. All four stages execute sequentially and print their outputs to the terminal.

### Option 2: Streamlit Web Interface (`app.py`)

```bash
streamlit run app.py
```

Streamlit will start a local web server and open (or print the URL for) the app in your browser. Enter a topic in the **Research Topic** field and click **Run Research Pipeline**.

## Example Research Topics

The following example topics appear directly in `app.py` (input placeholder and example chip labels):

- `Quantum computing breakthroughs in 2025`
- `LLM agents 2025`
- `CRISPR gene editing`
- `Fusion energy progress`

## Expected Output and Workflow

Actual outputs depend on live Tavily search results, target website accessibility, and Groq API responses.

When executed on a topic:

1. **Search Agent output:** A summary of recent web results returned by `web_search` (up to 5 Tavily results with titles, URLs, and 300-character snippets).
2. **Reader Agent output:** Content gathered by calling `scrape_url` on a URL selected from the first 800 characters of the search output (or a `"Could not scrape URL: ..."` error message if the request fails).
3. **Final Research Report (`writer_chain`):** A report prompted to follow this structure:
   - `Introduction`
   - `Key Findings` (minimum 3 points)
   - `Conclusion`
   - `Sources` (URLs found in the research)
4. **Critic Feedback (`critic_chain`):** An evaluation prompted to follow this exact format:
   - `Score: X/10`
   - `Strengths:` (bullet list)
   - `Areas to Improve:` (bullet list)
   - `One line verdict:`

In the CLI, each stage prints to stdout and `run_research_pipeline(topic)` returns a dictionary with keys `search_results`, `scraped_content`, `report`, and `feedback`.

In the Streamlit UI, Search and Reader outputs appear inside collapsed expanders, the final report is rendered as Markdown with a **Download Report (.md)** button (saving `research_report_<timestamp>.md`), and the critic feedback is rendered in its own panel.

## Limitations

- **Single-pass execution:** `critic_chain` evaluates the report once and does not trigger automatic revision via `writer_chain`.
- **Context truncation between stages:**
  - `web_search` returns up to 5 results, each snippet capped at 300 characters.
  - Both entry points pass only the first 800 characters of Search Agent output (`[:800]`) to the Reader Agent.
  - `scrape_url` caps extracted page text at 3,000 characters.
- **Static HTML scraping:** `scrape_url` uses `requests.get(..., timeout=8)` with BeautifulSoup `html.parser`. It does not execute JavaScript, bypass paywalls/bot protection, or extract text from PDFs.
- **Import-time client initialization:** `tools.py` instantiates `TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))` at import time.
- **UI implementation details (`app.py`):**
  - Orchestration logic is defined inline rather than reusing `run_research_pipeline()`.
  - All four stages execute within a single Streamlit pass (`st.rerun() if False else None`), so step status cards update when the run completes rather than between stages.
  - Example topic chips are static `<span>` elements rather than interactive buttons.
  - Raw Search and Reader outputs are rendered inside HTML containers with `unsafe_allow_html=True` without HTML escaping.
  - Exported `.md` files contain only the final report, excluding critic feedback.
  - Page branding (`DeepResearch · Research Agent`, `DeepMind`) and the "Four specialized AI agents" subtitle do not match the project title or 2-agent + 2-chain architecture.
- **No automated tests, CI, or retry layer:** There is no automated test suite, evaluation harness, GitHub Actions workflow, response cache, or retry/backoff handling for Groq or Tavily API calls.

## Responsible AI and Source Verification

- Outputs are generated by an LLM (`llama-3.3-70b-versatile`) from truncated web snippets and a single scraped webpage. They may contain inaccuracies, outdated claims, missing context, or hallucinated details.
- Always open and verify URLs listed in the **Sources** section before citing or acting on a generated report.
- Treat the `critic_chain` score (`X/10`) as an uncalibrated LLM self-review—not an objective measure of factual accuracy or source quality.
- Do not submit sensitive, confidential, or personal data as research topics, as queries are sent to third-party APIs (Groq and Tavily) and scraped URLs are fetched over the public internet.

## Future Improvements

Planned or suggested enhancements (not currently implemented):

- Reuse `run_research_pipeline()` in `app.py` (or pass a progress callback) to remove duplicated orchestration and enable live step status updates in Streamlit.
- Support scraping multiple URLs from the full search results instead of slicing search output to 800 characters.
- Add an optional critic-to-writer revision loop when the report score falls below a configurable threshold.
- Escape HTML or use native Streamlit components (`st.code` / `st.text` / `st.markdown`) for displaying raw Search and Reader outputs.
- Make the Streamlit example topic chips clickable buttons.
- Add unit tests with mocked Groq/Tavily/HTTP responses and document tested dependency versions (pinning `langchain` compatibility for `create_agent`).
- Add structured error handling, retries, and rate-limit backoff for external API requests.
- Audit and prune unused provider packages from `requirements.txt` after verifying runtime imports in a clean environment.

## Testing and Verification Status

The repository currently has no automated unit tests, integration tests, or CI workflows. Runtime validation relies on executing `python pipeline.py` or `streamlit run app.py` against live Groq and Tavily APIs, plus the qualitative single-pass evaluation generated by `critic_chain`.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, branch/PR conventions, secret-handling reminders, and how to report bugs or suggest features using the templates in `.github/ISSUE_TEMPLATE/`.

## License

No `LICENSE` file is currently included in this repository. Applicable licensing terms for the codebase and any reused components must be confirmed and added before public distribution under an open-source license. Until then, all rights remain reserved by the respective copyright holder(s).

## Acknowledgements and Attribution

- **Source / upstream attribution:** `[Retain any required original repository URL, author attribution, and license notice here.]`
- **Frameworks and APIs:** Built with [LangChain](https://www.langchain.com/), [Groq](https://groq.com/), [Tavily](https://tavily.com/), [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/), and [Streamlit](https://streamlit.io/).
