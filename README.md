# RAN RAG Assistant

Retrieval-augmented troubleshooting for Radio Access Network (RAN) questions. This project combines telecom knowledge and sample network data with a hybrid retrieval pipeline, reranking, and a locally loaded language model to produce cited, structured diagnostic responses.

> **Project status:** Research / prototype. The backend currently expects a prebuilt local retrieval index and GPU-capable model runtime. The checked-in sample data and generated responses are not a substitute for validated network engineering advice.

## Capabilities

- FastAPI chat endpoint for telecom fault reports.
- Dense retrieval with ChromaDB and sparse retrieval with BM25.
- Reciprocal Rank Fusion followed by cross-encoder reranking.
- Local Hugging Face language model (`AliMaatouk/Gemma-2B-Tele-it`).
- Knowledge data covering 3GPP extracts, TeleQnA, O-RAN anomalies, and simulation examples.
- React/Vite chat interface.

## Architecture

```text
frontend/                         React + Vite user interface
backend/chunking_retrieval/
  main.py                          FastAPI application
  agent.py                         Local LLM and diagnostic workflow
  retriever.py                     Chroma + BM25 + reranking pipeline
  build_retrieval_index.py         Rebuilds local indexes from JSON data
backend/dataset/                   Source datasets (see their original terms)
```

Generated vector/BM25 indexes are intentionally excluded from version control. Build them locally before starting the API.

## Requirements

- Python 3.10 or later (a CUDA-capable GPU is expected by the current retriever and model configuration).
- Node.js 18 or later and npm.
- Disk space and memory for the Hugging Face model, embedding model, reranker, and locally built index.

## Setup

### Backend

```bash
cd backend/chunking_retrieval
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python build_retrieval_index.py
python main.py
```

The API listens at `http://localhost:8000`; interactive API documentation is at `http://localhost:8000/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal. Configure the frontend API base URL using the project’s Vite configuration/environment mechanism if the backend is not on its default address.

## API

`POST /api/chat`

```json
{"issue": "Investigate repeated RRC setup failures and high packet loss."}
```

The response contains a generated report (`content`) plus retrieved/interpreted log context (`logs`) and specification context (`specs`).

## Rebuilding the index

Run `build_retrieval_index.py` from `backend/chunking_retrieval/`. It reads the JSON files in `backend/dataset/`, downloads/loads the configured embedding model, and writes generated artifacts under `retrieval_index/`. Index files can be large and are not committed.

## Configuration and deployment notes

- The current API enables permissive CORS and has no authentication layer. Do not expose it to untrusted networks without adding access control, request limits, and an explicit CORS allowlist.
- Model and retriever code currently selects CUDA devices; CPU-only deployment requires code/configuration changes and may be slow or unsupported.
- The index must exist and its expected Chroma collection and BM25 pickle must be present before the API starts.
- Keep credentials and local environment files out of Git. No secrets belong in source code.

## Data and model attribution

Review the source, redistribution conditions, and attribution requirements for every dataset, Hugging Face model, and upstream document before redistribution or commercial use. The included project license does not override third-party dataset or model terms.

## License

See [LICENSE](LICENSE) for this project’s license. Third-party assets retain their own licenses and terms.
