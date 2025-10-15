# TDS-P1 Student Service

This FastAPI app receives task payloads from the instructor and automatically:
- Creates a GitHub repository under your account,
- Uses an AI model (AIPipe API) to generate HTML code based on the given brief,
- Pushes files (`index.html` and `README.md`) to the repo,
- Enables GitHub Pages for live hosting.

## How to Run Locally

1. Create a `.env` file in the same folder as `main.py` with these values:
GITHUB_TOKEN=your_personal_access_token
AIPIPE_API_KEY=your_aipipe_key
secret=your_shared_secret
2. Install dependencies:
```bash
pip install -r requirements.txt
Start the FastAPI app:

uvicorn main:app --host 0.0.0.0 --port 8000