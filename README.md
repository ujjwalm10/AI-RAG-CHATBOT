# 🤖 RAG AI Chatbot – PDF Question Answering System

## 📌 Overview

The **RAG AI Chatbot** is an AI-powered application that allows users to upload PDF documents and ask questions about their contents. It uses Retrieval-Augmented Generation (RAG) to extract information from documents, retrieve relevant text, and generate contextual answers.
github repository link - https://github.com/ujjwalm10/AI-RAG-CHATBOT.git
live site -http://192.168.1.28:8501
Instead of relying solely on the AI's pre-trained knowledge, the chatbot searches the uploaded document to provide answers based on the information available in it.

---

## 🎯 Features

- 📄 PDF document text extraction
- ✂️ Text chunking for efficient processing
- 🧠 Embedding generation for semantic understanding
- 🔍 Vector-based document retrieval
- 💬 Natural language question answering
- 📚 Context-based response generation
- 🖥️ Interactive chatbot interface using Streamlit

---

## ⚙️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web-based user interface |
| PDF Processing | Extract text from PDF files |
| Embeddings | Convert text into numerical vectors |
| Vector Database | Store and retrieve document embeddings |
| LLM | Generate answers using retrieved context |
| RAG | Connect document retrieval with AI generation |

---

## 🏗️ Project Architecture

```text
User Uploads PDF
       │
       ▼
Document Processor
       │
       ▼
Text Extraction
       │
       ▼
Text Chunking
       │
       ▼
Embedding Generation
       │
       ▼
Vector Database
       │
       ▼
User Asks a Question
       │
       ▼
Question Embedding
       │
       ▼
Similarity Search
       │
       ▼
Relevant Context Retrieved
       │
       ▼
LLM Generates Answer
       │
       ▼
Answer Displayed in Chatbot
```

---

## 📂 Project Structure

```text
RAG_AI_CHATBOT/
│
├── app.py
├── document_processor.py
├── embedding_generator.py
├── rag_pipeline.py
├── vector_database.py
│
├── data/
│   └── documents/
│       └── uploaded_pdf_files.pdf
│
├── venv/
│
├──
