# domain-specific-rag-chatbot

A fully local, privacy-preserving AI chatbot built on Retrieval-Augmented Generation (RAG). Ask questions about your own documents and get accurate, grounded answers — no cloud API, no data leaving your machine.

Built as a Final Year Project at **Abdul Wali Khan University Mardan (AWKUM)**, Department of Computer Science, 2026.

---

## Demo



> Upload your demo.webm or a GIF here after creating the repo

---

## Key Results

| Metric | Value |
|---|---|
| Hallucination reduction vs. direct LLM | **84%** (43% → 7%) |
| Retrieval Precision@4 | **0.78** |
| Mean end-to-end latency (CPU) | **~12 seconds** |
| User satisfaction score | **4.24 / 5** (n=20) |
| Unit test coverage | **93%** |

---

## Features

- **RAG pipeline** — retrieves relevant document chunks before generating answers, dramatically reducing hallucinations
- **Domain-specific filtering** — separate FAISS index per subject area; a medical query never pulls from a legal corpus
- **Fully local** — Llama 3 runs via Ollama on your own hardware; no external API calls
- **Modern web UI** — React.js frontend with conversation history and PDF export
- **Multi-format ingestion** — supports PDF, TXT, and Markdown documents

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js 18 |
| Backend | FastAPI + LangChain |
| Embedding model | all-MiniLM-L6-v2 (HuggingFace) |
| Vector database | FAISS (Facebook AI Similarity Search) |
| Language model | Llama 3 8B Instruct (via Ollama) |
| Language | Python 3.10 |

---

## System Architecture

```
Presentation Layer  →  React.js Frontend
Application Layer   →  FastAPI + LangChain Orchestrator
Retrieval Layer     →  FAISS Vector Index + MiniLM Embeddings
Inference Layer     →  Ollama + Llama 3 8B Instruct
```

---

## Installation

### Prerequisites
- Python 3.10+
- Node.js 18+
- Ollama ([download here](https://ollama.ai/download))
- 8 GB RAM minimum (16 GB recommended)
- 10 GB free disk space

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/domain-specific-rag-chatbot.git
cd domain-specific-rag-chatbot

# Set up Python environment
cd backend
python -m venv venv
source venv/bin/activate        # Linux/macOS
# venv\Scripts\activate         # Windows WSL2

pip install -r requirements.txt

# Pull the language model
ollama serve &
ollama pull llama3:8b-instruct-q4_K_M

# Create data directories
mkdir -p data/indexes data/metadata data/documents

# Start the API server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
# Open http://localhost:3000
```

### Ingest Your Documents

```bash
cd backend
python ingest.py \
  --files /path/to/your/documents/*.pdf \
  --domain your_domain_name
```

---

## Project Structure

```
fyp-chatbot/
├── backend/
│   ├── main.py               # FastAPI entry point
│   ├── ingest.py             # Document ingestion pipeline
│   ├── config.py             # Configuration constants
│   ├── requirements.txt
│   └── services/
│       ├── rag_service.py    # RAG pipeline orchestration
│       ├── embedding_service.py
│       └── llm_service.py
└── frontend/
    └── src/
        ├── App.js
        └── components/
            ├── ChatWindow.js
            ├── InputBar.js
            ├── DomainSelector.js
            └── ExportButton.js
```

---

## Configuration

Edit `backend/config.py` to customise:

```python
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"
LLM_MODEL       = "llama3:8b-instruct-q4_K_M"
CHUNK_SIZE      = 500
CHUNK_OVERLAP   = 50
TOP_K           = 4
```

---

## Team

| Name | Role |
|---|---|
| Ali Hasnain Raza | AI pipeline, backend, evaluation |
| Maaz Tariq | System design, frontend |
| Hamdan Khan | Data preparation, testing |
| **Supervisor: Miss Sawera Qureshi** | Department of Computer Science, AWKUM |

---

## Citation

If you use this work, please cite:

```
Tariq, M., Khan, H., & Raza, A. H. (2026). Domain-Specific AI Chatbot Using
Retrieval-Augmented Generation (RAG). BS. Thesis, Abdul Wali Khan University
Mardan, Department of Computer Science.
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).
