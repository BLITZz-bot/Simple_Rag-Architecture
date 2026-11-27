# 📚 RAG-Intelligence: AI Document Assistant

An intelligent Retrieval-Augmented Generation (RAG) system built with **Python**, **ChromaDB**, **Sentence Transformers**, and the **Google Gemini API** (`google-genai`), featuring both an interactive **Streamlit Web UI** and a **CLI terminal chat**.

---

## 🚀 Overview

RAG-Intelligence allows you to upload or ingest PDF documents, index them using vector embeddings, and ask questions in natural language. Instead of passing massive documents to the LLM on every query, the system retrieves only the most relevant passages from a persistent vector database and generates factual, context-grounded responses with exact source citations.

---

## 🏗️ Architecture & How It Works

```
                       INGESTION PHASE
PDF File ──> PyPDF Loader ──> Text Chunking ──> Sentence Transformers ──> ChromaDB (Disk)
                                              (Vector Embeddings)

                         QUERY PHASE
User Query ──> Question Embedding ──> ChromaDB Similarity Search (Cosine)
                                                  │
                                                  ▼
                                      Top-K Relevant Chunks
                                                  │
                                                  ▼
                        Gemini LLM (Context + Question Prompt)
                                                  │
                                                  ▼
                                     Ground-Truth Answer + Sources
```

1. **Document Loading (`src/document_loader.py`)**: Reads PDF documents and extracts raw text page-by-page.
2. **Text Chunking (`src/text_splitter.py`)**: Breaks down document text into manageable, overlapping chunks to preserve semantic context.
3. **Embeddings (`src/embeddings.py`)**: Uses `all-MiniLM-L6-v2` locally via `sentence-transformers` to generate normalized 384-dimensional dense vectors.
4. **Vector Store (`src/vector_store.py`)**: Persists chunks and embeddings in ChromaDB (`./database`) using cosine similarity.
5. **RAG Pipeline (`src/rag_pipeline.py`)**: Retrieves top relevant chunks for any query and prompts Google Gemini to answer strictly using the retrieved context.
6. **Web Application (`app.py`)**: Clean Streamlit dashboard for file uploading, vector indexing, and conversational chat.

---

## 📁 Project Structure

```text
RAG-Intelligence/
├── app.py                      # Streamlit Web Application
├── requirement.txt             # Project dependencies
├── .env                        # Environment variables (GEMINI_API_KEY)
├── data/                       # Storage for uploaded/test PDFs
│   └── documents/              # PDF storage folder
├── database/                   # Persistent ChromaDB vector database
├── src/
│   ├── document_loader.py      # PDF text extractor (pypdf)
│   ├── text_splitter.py        # Text chunking logic
│   ├── embeddings.py           # SentenceTransformer model wrapper
│   ├── vector_store.py         # ChromaDB client & similarity search
│   ├── rag_pipeline.py         # End-to-end RAG orchestrator with Gemini
│   └── test_ingestion.py       # Script for batch ingesting documents
└── README.md                   # Project documentation
```

---

## 🛠️ Prerequisites & Installation

### 1. Clone or Open the Project
```powershell
cd "D:\KEEP PRACTICE\RAG-Intelligence"
```

### 2. Create and Activate Virtual Environment
```powershell
python -m venv venv
.\venv\Scripts\activate
```

### 3. Install Dependencies
```powershell
pip install -r requirement.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the project root:
```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```
*(Get your free API key at [Google AI Studio](https://aistudio.google.com/)).*

---

## 💻 How to Run

### Option 1: Streamlit Web UI (Recommended)
Launch the interactive web application:

```powershell
streamlit run app.py
```
- Open the local URL displayed in the terminal (usually `http://localhost:8501`).
- In the sidebar, upload your PDF document(s) and click **Process Documents**.
- Chat with your documents in real time and expand **View Sources** to verify page numbers!

---

### Option 2: CLI Terminal Chat

#### Step 1: Ingest Documents into ChromaDB
To index a local PDF (e.g., `data/documents/Bharath_Resume.pdf`):
```powershell
python -m src.test_ingestion
```

#### Step 2: Start Interactive Conversation
Run the interactive RAG pipeline:
```powershell
python -m src.rag_pipeline
```
- Ask continuous questions about the ingested documents.
- Type `exit` or `quit` to stop the session.

---

## 🧰 Tech Stack

- **Framework**: Python 3.10+
- **Frontend**: Streamlit
- **Vector Database**: ChromaDB
- **Embedding Model**: `sentence-transformers/all-MiniLM-L6-v2` (Local execution)
- **Large Language Model**: Google Gemini (`google-genai` SDK)
- **PDF Extraction**: `pypdf`
