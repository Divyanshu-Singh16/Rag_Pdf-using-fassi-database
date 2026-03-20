# RAG PDF API Project

A FastAPI-based Retrieval-Augmented Generation (RAG) system that allows you to upload PDF documents and ask questions about their content using Groq's fast LLM inference.

## Features
- **PDF Upload and Processing:** Extracts text from uploaded PDF documents.
- **Smart Chunking:** Splits documents into overlapping chunks using `RecursiveCharacterTextSplitter` to preserve context.
- **Vector Database:** Uses `FAISS` and `sentence-transformers/all-MiniLM-L6-v2` (via Hugging Face) to create local, in-memory embeddings.
- **Generative AI Responses:** Leverages **Groq** (`llama-3.3-70b-versatile`) to generate highly accurate and blazingly fast answers based on the retrieved context.

## Technology Stack
- **Framework:** FastAPI
- **Vector Store:** FAISS (CPU)
- **Embeddings:** HuggingFace Sentence Transformers
- **LLM Provider:** Groq (via the OpenAI Python compatibility layer)
- **Document Loading & Chunking:** LangChain

## Setup & Installation

**1. Create your Virtual Environment (Recommended)**
```bash
python3 -m venv venv
source venv/bin/activate
```

**2. Configure Environment Variables**
Create a `.env` file in the root of the project to store your Groq API key securely:
```env
GROQ_API_KEY=your_groq_api_key_here
```

**3. Install Dependencies**
Ensure you have installed the required packages:
```bash
pip install fastapi uvicorn python-multipart pypdf langchain langchain-community langchain-huggingface sentence-transformers faiss-cpu openai python-dotenv
```

## Running the Application

To run the project firstly activate your venv environment

```bash
source venv/bin/activate
```

To start the local Uvicorn development server:
```bash
uvicorn app.main:app --reload
```
The server will be available at `http://127.0.0.1:8000`.

## API Usage

You can test and view the interactive documentation by navigating to the Swagger UI in your browser:  
👉 **[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)**

### Endpoints
**1. `POST /upload`**
- **Description:** Uploads a PDF, extracts the text, generates vector embeddings, and stores them in memory.
- **Request Body:** `multipart/form-data` with a file field named `file`.
- *(Note: The first time this is run, it will download the 90MB sentence-transformer model weights).*

**2. `POST /ask`**
- **Description:** Queries the uploaded PDF for an answer using Groq.
- **Request Body:** `application/x-www-form-urlencoded` with a string field named `question`.
- **Response:** Returns the AI-generated answer based strictly on the context found in the PDF.

## Project Structure
```text
rag_pdf_project/
├── .env                          # Environment variables
├── app/
│   ├── main.py                   # FastAPI entrypoint
│   ├── api/
│   │   └── routes.py             # API endpoints (/upload, /ask)
│   ├── services/
│   │   ├── embedding_service.py  # HuggingFace Embedding configuration
│   │   ├── pdf_service.py        # PDF extraction logic
│   │   ├── rag_service.py        # Groq (LLM) generation logic
│   │   └── vector_service.py     # FAISS vector store creation
│   └── utils/
│       └── chunking.py           # Document text splitting logic
└── README.md                     # Documentation
```
