# Copilot instructions for rag-evaluator-v1

This repository currently contains only a Python virtual environment directory (`venv/`). There are no obvious application source files, tests, or docs in the repository root. Use the steps below to bootstrap discovery, avoid editing the virtual environment, and be conservative when changing repo structure.

1. Big picture / first goals
- Confirm where the project source lives (common locations: `src/`, `app.py`, `main.py`, `server/`, `notebooks/`). Use code search queries such as `rg "if __name__ == '__main__'|def main\(|class .*:`".
- If no source exists, ask the maintainer whether files were omitted from the repo or whether this workspace is only an environment snapshot.

2. Environment & common commands (Windows)
- Activate the venv: `venv\Scripts\activate`.
- Install dependencies if a `requirements.txt` or `pyproject.toml` is present: `pip install -r requirements.txt` or `pip install .`.
- Run quick project search: `rg "__main__|def main\(|flask|fastapi|uvicorn|gradio|streamlit"`.

3. Project-specific conventions discovered
- The only guaranteed item is `venv/` — do not edit/delete virtualenv files. Treat `venv/` as a binary artifact.
- If you create or update files, place source under `src/` or the repository root and add a `requirements.txt` and `README.md` so developers can reproduce the environment.

4. Coding-agent behavior
- Before making any non-trivial code changes, list files you will modify and why; wait for confirmation if the repo lacks source files.
- Prefer minimal, reversible edits. When adding new files, include a short README or a one-line docstring explaining purpose.
- Do not commit `venv/` or other generated artifacts; suggest adding `venv/` to `.gitignore` if missing and confirm with the user.

5. Debugging & tests
- If tests exist, they will likely be runnable with `pytest`. Run `pytest -q` after installing deps.
- If no tests exist, create a minimal smoke test for any new module you add.

6. Integration points to check (when source exists)
- Look for typical RAG/LLM patterns: connectors to vector stores, embeddings, prompt templates, and model wrappers. Search for `faiss`, `chromadb`, `pinecone`, `openai`, `huggingface_hub`, `langchain`.
- Check for notebook evidence (`.ipynb`) that may contain runnable experiments.

7. Examples (how to find things)
- Find entrypoints: `rg "if __name__ == '__main__'" -n`.
- Find requirements: `ls | rg requirements`.

8. When you are blocked
- Report back the exact file listing and any attempts you made to locate source files. Example response: "I inspected the repo and only found `venv/`. No `requirements.txt`, `README.md`, or source files were present. Please provide the project sources or confirm this workspace is only an environment snapshot."

If you want, I can create a minimal `README.md` and a `requirements.txt` template, or scaffold a `src/` layout — tell me which you'd prefer.
