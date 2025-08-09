# 🧠 Docsy

**Self-hosted AI Knowledge platform for developers and teams.**  
Ask questions over your technical docs, design PDFs, and internal content — all processed locally with LLMs.

---

## 🔧 Features

- 📂 Upload any PDF, doc, or markdown file
- 🧩 Chunk + embed content using sentence-transformers
- 🧠 LLaMA-powered local Q&A (via Ollama)
- 💾 Vector search with ChromaDB
- 🗃️ Metadata tracked in Postgres
- 🧱 Modular Go + Python microservices
- 🔐 100% self-hosted — no cloud/SaaS required

---

## 🛠️ Stack

| Layer | Tech |
|-------|------|
| API backend | Go + Gin |
| RAG engine  | Python + FastAPI |
| Vector DB   | ChromaDB |
| Metadata DB | PostgreSQL |
| LLM runtime | Ollama (LLaMA3) |
| Orchestration | Docker Compose |

---

## 🚀 Getting Started

```bash
git clone https://github.com/yourname/docsy
cd docsy
docker-compose up --build
