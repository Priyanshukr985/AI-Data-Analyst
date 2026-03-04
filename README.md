# AI Data Analyst 

Turn natural language questions into executable SQL against your local SQLite database. This project uses LangChain with local Ollama models and runs on the ultra-fast `uv` Python package manager.

## Features
- Automatic schema extraction from `amazon.db`
- Natural language to SQL using local LLM (Ollama)
- Deterministic SQL generation (`temperature=0`)
- Easily switch models (e.g. DeepSeek-R1 vs QwenCoder)
- Simple Python API (`get_data_from_database(prompt)`) for integration
- Fast environment setup and dependency management via `uv`

## Tech Stack
- Python 3.11+
- SQLite (`amazon.db`)
- SQLAlchemy for schema introspection
- LangChain Core + Community + Ollama integration
- Ollama local models (recommend: `qwen2.5-coder:7b` for speed)
- `uv` for dependency resolution, syncing, and running

## Architecture
1. Extract schema using SQLAlchemy inspector
2. Feed schema + user question to an LLM prompt template
3. Model returns a SQL query (reasoning models may include `<think>` blocks – we strip or avoid them)
4. Execute SQL safely against `amazon.db`
5. Return results list

```
main.py
└─ extract_schema() -> text_to_sql() -> get_data_from_database()
```

## Prerequisites
- Install Ollama: https://ollama.com/download
- Pull a model (choose one):
  - Fast coder model:
    ```bash
    ollama pull qwen2.5-coder:7b
    ```
  - Reasoning model (slower):
    ```bash
    ollama pull deepseek-r1:8b
    ```
- Ensure `amazon.db` exists in the project root.

## Setup (UV)
No need to manually create a virtual environment—`uv` handles it.

```bash
# Install uv if not present
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies from pyproject.toml
uv sync

# Run a module or script
uv run python main.py
```

To add a new dependency:
```bash
uv add package_name
```

To upgrade dependencies:
```bash
uv lock --upgrade
uv sync
```

## Usage
Python API example:
```python
from main import get_data_from_database
results = get_data_from_database("Show the first 5 products")
print(results)
```

Direct script run (if you extend `main.py` with CLI later):
```bash
uv run python main.py
```






## Roadmap / Ideas
- Streamlit frontend (`frontend.py`) to ask questions interactively
- Add SQL validation & sandboxing
- Implement caching layer for repeated queries
- Add tests (unit test for `text_to_sql` stub + schema extraction)
- Support multiple databases (Postgres, DuckDB)


