# RAG Knowledge Base API

A simple Retrieval-Augmented Generation (RAG) system built with FastAPI, ChromaDB, and Ollama for querying and managing a knowledge base.

## Features

- **Query Knowledge Base**: Ask questions and get AI-generated answers based on stored context
- **Dynamic Knowledge Addition**: Add new content to the knowledge base via API
- **Vector Search**: Uses ChromaDB for efficient semantic search
- **Local LLM**: Powered by Ollama's TinyLlama model for fast, local inference
- **Docker Support**: Containerized deployment with Docker and Docker Compose

## Prerequisites

### Option 1: Docker (Recommended)
- [Docker](https://www.docker.com/) and Docker Compose
- [Ollama](https://ollama.ai/) running on host machine with the `tinyllama` model

### Option 2: Local Development
- Python 3.8+
- [Ollama](https://ollama.ai/) installed with the `tinyllama` model
- Virtual environment (recommended)

## Installation & Usage

### Docker Deployment (Recommended)

1. Clone the repository and navigate to the project directory

2. Ensure Ollama is running on your host machine:
```bash
ollama serve
ollama pull tinyllama
```

3. Build and run with Docker Compose:
```bash
docker-compose up --build
```

The API will be available at `http://localhost:8000`

**Docker Hub Image**: The application is available as a pre-built image: `chiranjeevthomas/rag-api:latest`

**Using Docker Hub Image:**
```bash
# Pull and run the pre-built image
docker pull chiranjeevthomas/rag-api:latest
docker run -p 8000:8000 -e OLLAMA_HOST=http://host.docker.internal:11434 --add-host host.docker.internal:host-gateway chiranjeevthomas/rag-api:latest
```

### Local Development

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

5. Load initial knowledge base:
```bash
python embed.py
```

6. Start the API server:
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
├── app.py                # FastAPI application with query and add endpoints
├── embed.py              # Script to load initial knowledge from k8s.txt
├── k8s.txt               # Sample knowledge base content
├── Dockerfile            # Docker container configuration
├── docker-compose.yml    # Docker Compose setup for easy deployment
├── db/                   # ChromaDB persistent storage
└── venv/                 # Python virtual environment
```

## How It Works

1. **Embedding**: Text documents are stored in ChromaDB with automatic vector embeddings
2. **Query**: User questions are converted to vectors and matched against stored documents
3. **Generation**: Retrieved context is passed to TinyLlama (via Ollama) to generate relevant answers
4. **Dynamic Updates**: New knowledge can be added on-the-fly via the `/add` endpoint
5. **Docker Integration**: The application runs in a container and connects to Ollama on the host machine via `host.docker.internal`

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
