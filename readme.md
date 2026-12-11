# DocLens-RAG

**A PDF research assistant built by [Prateek Kumar (@Prateek-xav)](https://github.com/Prateek-xav).**

Upload a PDF, ask questions in plain language, and check the answer against excerpts with page numbers. Compare two PDFs to find common themes, differences, and possible contradictions.

## Features

- **Document library** — upload PDFs up to 50 MB, see when they are ready, and manage saved documents.
- **Question answering and summaries** — ask about one PDF and inspect the passages retrieved for the answer.
- **Two-document comparison** — generate a structured comparison or ask a specific question about both PDFs.

## How it works

1. FastAPI saves the PDF locally and uses PyPDF2 to extract its text page by page.
2. Sentence Transformers converts overlapping passages into embeddings. ChromaDB stores them with their page numbers so it can search by meaning.
3. For each question, the backend retrieves relevant passages and sends them to Groq to generate an answer. SQLite tracks document metadata and indexing status.

The React frontend is in `rag_pdf_platform/frontend`. The FastAPI backend and document processing code are in `rag_pdf_platform/backend`.

## Run locally on Windows

Install Python and Node.js, then open PowerShell:

```powershell
git clone https://github.com/Prateek-xav/DocLens-RAG.git
cd DocLens-RAG
python -m venv .venv
..venvScriptspython.exe -m pip install -r rag_pdf_platformackend
equirements.txt
```

Start the backend:

```powershell
cd rag_pdf_platformackend
.....venvScriptspython.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8765
```

In a second PowerShell window, start from the repository root:

```powershell
cd rag_pdf_platformrontend
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and add your Groq API key in **Settings** to use Chat and Compare.

PDFs need selectable text because the app does not perform OCR. PDF files and the search index are stored locally. Chat and Compare send selected excerpts to Groq.

## Author

I built DocLens as a solo project. The original commits were made under my earlier GitHub account, [@Mayank-GH](https://github.com/Mayank-GH). [@Prateek-xav](https://github.com/Prateek-xav) is my current account.
