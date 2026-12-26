# VeriLingo – AI-Based Fake News & Claim Verification System

VeriLingo is a Python-based claim verification project designed to help users assess information by comparing claims against a stored evidence database.

## Features

- Claim verification through a REST API.
- Evidence-based verdict generation.
- Confidence score in API responses.
- Semantic similarity and evidence retrieval modules.
- Trusted source references.

## Technologies Used

- Python
- FastAPI
- Sentence Transformers
- Scikit-learn
- Uvicorn
- JSON

## Project Structure

```text
VeriLingo/
├── main.py
├── retrieval.py
├── semantic_similarity.py
├── verifier.py
├── evidence.json
├── data/
│   └── evidence.json
├── test_retrieval.py
├── test_verifier.py
├── requirements.txt
└── README.md
```

## Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/VeriLingo.git
```

2. Open the project folder:

```bash
cd VeriLingo
```

3. Create a virtual environment:

```bash
python3 -m venv .venv
```

4. Activate it:

```bash
source .venv/bin/activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Start the application:

```bash
uvicorn main:app --reload --port 8001
```

7. Open the API documentation:

http://127.0.0.1:8001/docs

## API Endpoint

**POST /verify**

Example request:

```json
{
  "claim": "The Reserve Bank of India has announced that UPI will be discontinued."
}
```

The API returns:
- Original claim
- Verification verdict
- Confidence score
- Supporting evidence and source URL

## Current Development Status

This is an early-stage project. The current API uses exact claim matching against a local evidence database. Semantic retrieval and similarity modules are implemented separately and are not yet integrated into the API endpoint.

## Future Improvements

- Integrate semantic evidence retrieval into the verification API.
- Improve claim verification accuracy.
- Add a user-friendly web interface.
- Integrate reliable external information sources.
- Deploy the application online.

---

**Developed as a Python-based AI and claim verification project.**
