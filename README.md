# Chat with PDFs using Gemini

A Streamlit application that lets users upload PDF files and ask questions about their contents. The app uses a Retrieval-Augmented Generation (RAG) workflow with Google Gemini, LangChain, and FAISS.

## Overview

This project helps users interact with PDF documents through natural language. After PDFs are uploaded, the app extracts their text, splits the text into searchable chunks, creates vector embeddings, stores them in a FAISS index, and retrieves the most relevant chunks when a user asks a question.

The retrieved context is then passed to a Gemini chat model to generate an answer based on the uploaded documents.

## Features

- Upload and process multiple PDF files
- Extract text from PDF pages using PyPDF2
- Split long document text into overlapping chunks
- Generate semantic embeddings with Google Gemini embeddings
- Store and search document vectors using FAISS
- Ask natural-language questions about uploaded PDFs
- Generate context-aware answers with Gemini
- Simple browser-based interface using Streamlit

## Tech Stack

- Python
- Streamlit
- LangChain
- Google Gemini API
- FAISS
- PyPDF2
- python-dotenv

## How It Works

1. The user uploads one or more PDF files.
2. The app extracts text from each PDF.
3. Extracted text is split into chunks for efficient search.
4. Gemini embeddings convert each text chunk into vectors.
5. FAISS stores the vectors locally in `faiss_index`.
6. When the user asks a question, the app searches FAISS for relevant chunks.
7. Gemini generates an answer using the retrieved document context.

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file based on `.env.example`:

```bash
GOOGLE_API_KEY=your_google_api_key_here
```

Run the app:

```bash
streamlit run app.py
```

## LinkedIn Project Description

Built a Retrieval-Augmented Generation app that enables users to chat with uploaded PDF documents. Implemented PDF text extraction, semantic chunking, Gemini embeddings, FAISS vector search, and context-aware answer generation using LangChain and Streamlit.

## Notes

- Do not commit your `.env` file because it contains your API key.
- The `faiss_index` folder is generated after processing PDFs and does not need to be committed.
- The `venv` folder should stay local and should not be uploaded to GitHub.
