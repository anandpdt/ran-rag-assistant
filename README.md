# RAN RAG Assistant

Retrieval-augmented troubleshooting for Radio Access Network (RAN) questions. This project combines telecom knowledge and sample network data with hybrid retrieval, reranking, and a locally loaded language model.

> Research prototype. The API currently expects a locally built retrieval index and a GPU-capable model runtime. Generated responses are not validated network engineering advice.

## Capabilities

- FastAPI chat endpoint for telecom fault reports.
- Dense retrieval with ChromaDB and sparse retrieval with BM25.
- Reciprocal Rank Fusion followed by cross-encoder reranking.
- Local Hugging Face language model (`AliMaatouk/Gemma-2B-Tele-it`).
- Dataset examples for 3GPP, TeleQnA, O-RAN anomalies, and network simulations.
- React/Vite interface.

## Layout

```text
frontend/                         React + Vite user interface
backend/chunking_retrieval/       API, agent, retriever, and index builder
backend/dataset/                  Source JSON datasets
```

Generated index files are excluded from Git. Build the index locally before starting the API.

## Requirements

- Python 3.10+ and a CUDA-capable GPU for the current model/retriever configuration.
- Node.js 18+ and npm.
- Disk space and memory for the models and local index.

## Setup

### Backend

```bash
cd backend/chunking_retrieval
python -m venv .venv
pip install -r requirements.txt
python build_retrieval_index.py
python main.py
```

The API listens at `http://localhost:8000`; interactive docs are at `/docs`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal.

## API

`POST /api/chat` accepts JSON such as:

```json
{"issue":"Investigate repeated RRC setup failures and high packet loss."}
```

The response includes a diagnostic report and retrieved log/specification context.

## Notes

The current API enables permissive CORS and has no authentication. Do not expose it to untrusted networks without adding access control, request limits, and an explicit origin allowlist. The retriever selects CUDA devices, so CPU-only use requires code changes. Review licenses and redistribution terms for included datasets, model weights, and source documents.

## License

See [LICENSE](LICENSE). Third-party assets retain their own terms.
