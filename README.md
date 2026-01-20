# RAG Knowledge Base API

A simple Retrieval-Augmented Generation (RAG) system built with FastAPI, ChromaDB, and Ollama for querying and managing a knowledge base.

## Features

- **Query Knowledge Base**: Ask questions and get AI-generated answers based on stored context
- **Dynamic Knowledge Addition**: Add new content to the knowledge base via API
- **Vector Search**: Uses ChromaDB for efficient semantic search
- **Local LLM**: Powered by Ollama's TinyLlama model for fast, local inference

## Prerequisites

- Python 3.8+
- [Ollama](https://ollama.ai/) installed with the `tinyllama` model
- Virtual environment (recommended)

## Installation

1. Clone the repository and navigate to the project directory

2. Create and activate a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install fastapi uvicorn chromadb ollama
```

4. Pull the TinyLlama model in Ollama:
```bash
ollama pull tinyllama
```

## Usage

### Initial Setup - Load Knowledge Base

Run the embedding script to load initial data from `k8s.txt`:
```bash
python embed.py
```

### Start the API Server

```bash
uvicorn app:app --reload
```

The API will be available at `http://localhost:8000`

### API Endpoints

#### Query the Knowledge Base
```bash
POST /query
```

**Parameters:**
- `q` (string): Your question

**Example:**
```bash
curl -X POST "http://localhost:8000/query?q=What is Chiranjeev's favorite cat name?"
```

**Response:**
```json
{
  "answer": "Chiranjeev Thomas's favourite cat's name is Kittuu."
}
```

#### Add New Knowledge
```bash
POST /add
```

**Parameters:**
- `text` (string): Content to add to the knowledge base

**Example:**
```bash
curl -X POST "http://localhost:8000/add?text=Python is a programming language"
```

**Response:**
```json
{
  "status": "success",
  "message": "Content added to knowledge base",
  "id": "uuid-here"
}
```

## Project Structure

```
.
├── app.py           # FastAPI application with query and add endpoints
├── embed.py         # Script to load initial knowledge from k8s.txt
├── k8s.txt          # Sample knowledge base content
├── db/              # ChromaDB persistent storage
└── venv/            # Python virtual environment
```

## How It Works

1. **Embedding**: Text documents are stored in ChromaDB with automatic vector embeddings
2. **Query**: User questions are converted to vectors and matched against stored documents
3. **Generation**: Retrieved context is passed to TinyLlama to generate relevant answers
4. **Dynamic Updates**: New knowledge can be added on-the-fly via the `/add` endpoint

## API Documentation

Once the server is running, visit:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Notes

- The database persists in the `./db` directory
- Each added document gets a unique UUID
- The system retrieves the top 1 most relevant document for each query
- TinyLlama is used for fast local inference without requiring GPU

## License

MIT
