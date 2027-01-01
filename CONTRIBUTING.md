# Contributing

Contributions to **Multi-Agent Research Pipeline** are welcome. Follow the lightweight workflow below when opening issues or pull requests.

## Project Setup

1. Fork or clone the repository and switch into the project directory.
2. Create and activate a virtual environment:
   - Windows (PowerShell): `python -m venv .venv` then `.\.venv\Scripts\Activate.ps1`
   - Linux / macOS: `python3 -m venv .venv` then `source .venv/bin/activate`
3. Install dependencies: `pip install -r requirements.txt`
4. Copy `.env.example` to `.env` and add your own `GROQ_API_KEY` and `TAVILY_API_KEY` locally.

## Branch and Pull Request Workflow

1. Create a descriptive branch from `main` (e.g., `docs/clarify-setup` or `fix/scrape-timeout`).
2. Keep pull requests focused on a single change or fix.
3. Explain what changed, why it is needed, and how you checked it in the PR description.
4. Keep documentation consistent with the code (for example, distinguish the two tool-using agents from the two LCEL chains).

## Code Readability

- Follow standard Python formatting (PEP 8) and keep functions small and clear.
- Add brief comments only when explaining non-obvious behavior or constraints.
- Avoid refactoring unrelated files in the same pull request.

## Testing Changes

There is currently **no automated test suite** or CI pipeline in this repository. Before opening a PR:

- Run `python pipeline.py` and/or `streamlit run app.py` if your change affects runtime behavior, and note the exact command and topic tested (without pasting private data or secrets).
- If adding tests, mock external calls to Groq, Tavily, and target websites so tests do not require live API keys.

## Protecting API Keys

- Never commit `.env`, API keys, tokens, or screenshots showing credentials.
- Confirm `.env` is ignored by Git (`git status` should not list it) before pushing.
- If a key is accidentally committed, revoke and rotate it immediately.

## Reporting Bugs and Suggesting Improvements

- For bugs, use the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md).
- For new ideas or documentation improvements, use the [Feature Suggestion template](.github/ISSUE_TEMPLATE/feature_request.md).
