# First FastAPI App (`Client API`)

A starter web service built with **FastAPI** , demonstrating path parameters, `Enum` validation, and query parameters with automatic OpenAPI/Swagger documentation.

## Project Structure

- `main.py` — FastAPI application and route handlers
- `requirements.txt` — Python dependencies
- `.gitignore` — ignored virtual environment, cache, and environment files
- `README.md` — project overview and usage instructions

## Setup & Running

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" uvicorn
fastapi dev main.py
```

Open `[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)` for interactive Swagger UI documentation.