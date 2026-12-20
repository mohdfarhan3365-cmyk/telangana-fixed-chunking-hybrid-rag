# telangana-fixed-chunking-hybrid-rag
A RAG application using fixed-size chunking, BM25 and semantic hybrid retrieval, and Streamlit for answering questions from the Invest Telangana Global Summit 2026 PDF.
# Invest Telangana Global Summit 2026 – Hybrid RAG Application

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) application using the *Invest Telangana Global Summit 2026 Report* PDF.

The application allows users to ask questions about the report and receive relevant answers using document retrieval and Google's Gemini language model.

The project implements three main components:

1. PDF Data Ingestion using Fixed-Size Chunking.
2. Hybrid Retrieval using BM25 and Semantic Search.
3. Interactive Question-Answering Application using Streamlit.

## Project Objectives

- Extract text from PDF documents.
- Divide document text into fixed-size chunks.
- Generate semantic embeddings for document chunks.
- Implement keyword-based retrieval using BM25.
- Implement semantic retrieval using Sentence Transformers.
- Combine retrieval results using Reciprocal Rank Fusion (RRF).
- Generate context-based answers using Google Gemini.
- Build an interactive Streamlit application.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyPDF | PDF text extraction |
| Sentence Transformers | Semantic embeddings |
| BM25 | Keyword-based retrieval |
| NumPy | Vector operations |
| Google Gemini | Answer generation |
| Streamlit | Web application |
| Python Dotenv | Environment configuration |

## Project Architecture

```text
PDF Document
     |
     v
PDF Text Extraction
     |
     v
Fixed-Size Chunking
(1000 Characters, 150 Overlap)
     |
     v
Document Embeddings
     |
     +----------------------+
     |                      |
     v                      v
  BM25 Search         Semantic Search
     |                      |
     +----------+-----------+
                |
                v
    Reciprocal Rank Fusion
                |
                v
       Relevant Documents
                |
                v
       Google Gemini LLM
                |
                v
       Generated Answer
                |
                v
       Streamlit Chat UI
```

## Project Structure

```text
telangana_fixed_hybrid_rag/
│
├── app.py
├── ingest.py
├── query.py
├── requirements.txt
├── .env.example
├── README.md
├── PRACTICE_QUESTIONS.md
│
├── data/
│   └── Invest Telangana Global Summit 2026 Report.pdf
│
├── rag/
│   ├── __init__.py
│   ├── config.py
│   ├── ingestion.py
│   ├── retrieval.py
│   └── answer.py
│
└── storage/
```

## 1. Data Ingestion Pipeline

The ingestion pipeline extracts text from the PDF document and divides it into fixed-size chunks.

**Chunking Configuration:**
- Chunk Size: 1000 characters.
- Chunk Overlap: 150 characters.

The extracted chunks are converted into semantic embeddings using the Sentence Transformers model `all-MiniLM-L6-v2`.

Generated files:
- `chunks.json`
- `embeddings.npy`

## 2. Hybrid Retrieval Pipeline

The application uses two retrieval techniques:

**BM25 Retrieval**

BM25 performs keyword-based searching and identifies document passages containing important query terms.

**Semantic Retrieval**

Semantic search uses embeddings to identify passages based on contextual meaning rather than exact keyword matches.

**Reciprocal Rank Fusion (RRF)**

RRF combines the ranked results from BM25 and semantic retrieval to produce a unified list of relevant document passages.

## 3. Streamlit Application

The Streamlit interface provides an interactive chatbot where users can:

- Enter questions related to the PDF.
- Retrieve relevant document passages.
- Generate answers using Google Gemini.
- View retrieved source passages and page references.

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/telangana-fixed-chunking-hybrid-rag.git
```

### Step 2: Open the Project

```bash
cd telangana-fixed-chunking-hybrid-rag
```

Open the folder in VS Code.

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Gemini API Key

Create a `.env` file using `.env.example`.

Add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash
```

Do not upload your `.env` file to GitHub.

### Step 7: Run Data Ingestion

```bash
python ingest.py
```

### Step 8: Test Query Retrieval

```bash
python query.py "How much investment was announced at the summit?"
```

### Step 9: Launch Streamlit

```bash
streamlit run app.py
```

## Example Questions

1. How much investment was announced at the Invest Telangana Global Summit 2026?
2. Which sector received the highest investment commitments?
3. What are the CURE, PURE and RARE development zones?
4. How many MoUs were signed during the summit?
5. Which companies announced data centre investments?
6. What are the major employment opportunities mentioned in the report?
7. What is the Telangana–Texas Startup Corridor?
8. When is the next Global Summit scheduled?

## Learning Outcomes

Through this project, I gained practical experience in:

- Retrieval-Augmented Generation (RAG).
- PDF document processing.
- Fixed-size text chunking.
- Semantic embeddings.
- BM25 keyword retrieval.
- Hybrid information retrieval.
- Reciprocal Rank Fusion.
- LLM-based question answering.
- Streamlit application development.

## Conclusion

This project demonstrates how a PDF-based knowledge retrieval system can be developed using fixed-size chunking, hybrid retrieval and Large Language Models.

It provides an interactive way to retrieve information and answer questions from the Invest Telangana Global Summit 2026 report.

---

**Project:** Invest Telangana Global Summit 2026 – Hybrid RAG Application

**Developed using:** Python, BM25, Sentence Transformers, Google Gemini and Streamlit.


git add README.md
git commit -m "Add project documentation"
git push
