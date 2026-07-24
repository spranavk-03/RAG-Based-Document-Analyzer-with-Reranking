# RAG-Based Document Analyzer with Cross-Encoder Reranking

An end-to-end Retrieval-Augmented Generation (RAG) application that enables users to upload PDF documents and ask natural language questions about their contents.

The application extracts text from uploaded PDFs, converts the text into vector embeddings, stores them in a vector database, retrieves the most relevant information for a user's query using semantic search, reranks the retrieved results using a Cross-Encoder model, and generates context-aware responses using an LLM.

---

# Features

- Upload one or multiple PDF documents
- Ask natural language questions about uploaded PDFs
- Semantic search using vector embeddings
- Cross-Encoder reranking for improved retrieval accuracy
- Conversation memory for follow-up questions
- Streamlit-based chat interface
- FastAPI backend
- Modular and scalable project structure

---

# Tech Stack

| Component | Technology |
|----------|------------|
| Frontend | Streamlit |
| Backend | FastAPI |
| PDF Processing | PyMuPDF |
| Chunking | Custom Chunker |
| Embeddings | Sentence Transformers (all-MiniLM-L6-v2) |
| Vector Database | ChromaDB |
| Retrieval | Semantic Search |
| Reranking | Cross Encoder (ms-marco-MiniLM-L-6-v2) |
| LLM | Groq (Llama 3.3) |
| Language | Python |

---

# Project Architecture

```text
                         USER
                           │
                           ▼
                    Streamlit UI
                           │
                           ▼
                     FastAPI API
                           │
                           ▼

=====================================================
                 PDF INDEXING PIPELINE
=====================================================

Upload PDF
      │
      ▼
PyMuPDF
      │
Extract Text
      │
      ▼
Custom Chunker
      │
Split into Chunks
      │
      ▼
SentenceTransformer
      │
Generate Embeddings
      │
      ▼
ChromaDB
Store:
• Chunk Text
• Embeddings

=====================================================
              QUESTION ANSWERING PIPELINE
=====================================================

User Question
      │
      ▼
SentenceTransformer
Question Embedding
      │
      ▼
ChromaDB
Semantic Search
      │
Retrieve Top 5 Chunks
      │
      ▼
Cross Encoder
Reranking
      │
Top 3 Chunks
      │
      ▼
Prompt Builder

Prompt contains:
• Conversation History
• Retrieved Chunks
• Current Question

      │
      ▼
Groq Llama 3.3
      │
Generate Answer
      │
      ▼
Streamlit UI
```

---

# Workflow

## 1. Upload PDF

The user uploads one or more PDF documents using the Streamlit interface.

The PDFs are sent to the FastAPI backend and stored for processing.

---

## 2. Text Extraction

PyMuPDF extracts text from each uploaded PDF.

---

## 3. Chunking

The extracted text is divided into smaller chunks using a custom chunking function.

Chunking improves retrieval accuracy while keeping the context manageable for the language model.

---

## 4. Embedding Generation

Each chunk is converted into a dense vector embedding using the SentenceTransformer model:

```text
all-MiniLM-L6-v2
```

These embeddings capture the semantic meaning of each chunk.

---

## 5. Vector Storage

Each embedding, along with its corresponding chunk text, is stored in ChromaDB for efficient semantic retrieval.

---

## 6. Question Processing

When the user asks a question:

- The question is converted into an embedding using the same SentenceTransformer model.
- ChromaDB performs semantic similarity search.
- The five most relevant chunks are retrieved.

---

## 7. Reranking

A Cross-Encoder model reranks the retrieved chunks and selects the most relevant results before passing them to the language model.

---

## 8. Prompt Construction

The prompt is constructed using:

- Conversation history
- Retrieved document chunks
- Current user question

---

## 9. Answer Generation

The prompt is sent to Groq's Llama 3.3 model, which generates the final response.

The generated answer is returned to the Streamlit chat interface.

---

# Folder Structure

```text
rag_based_document_analyzer/

│

├── app/
│   ├── main.py
│   ├── pdf_reader.py
│   ├── chunker.py
│   ├── embeddings.py
│   ├── vector_store.py
│   ├── retriever.py
│   ├── reranker.py
│   ├── prompt_builder.py
│   ├── llm.py
│   └── memory.py
│

├── frontend/
│   └── streamlit_app.py
│

├── uploads/

├── chroma_db/

├── requirements.txt

├── .env

└── README.md
```

---

# Project Objectives

This project was developed to gain hands-on experience with:

- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Databases
- Embedding Models
- Cross-Encoder Reranking
- Prompt Engineering
- FastAPI
- Streamlit