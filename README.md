# Local RAG Chatbot with n8n

A fully self-hosted, privacy-preserving RAG (Retrieval-Augmented Generation) system for chatting with your local documents. Built with n8n workflows, Ollama for local LLM inference, and Qdrant for vector storage.

## Features

- **100% Local & Private**: All data stays on your machine - no external API calls
- **Document Ingestion**: Upload PDF and text documents via webhook
- **Intelligent Chunking**: Configurable text chunking with overlap for better context
- **Semantic Search**: Vector similarity search using Qdrant
- **RAG Chat**: Query your documents with natural language
- **Grounded Responses**: LLM answers only from provided document context

## Architecture

```
┌─────────────┐     ┌──────────┐     ┌─────────┐
│   n8n       │────▶│  Ollama  │     │ Qdrant  │
│  Workflows  │     │  (LLM)   │     │(Vectors)│
└─────────────┘     └──────────┘     └─────────┘
      │                  │                │
      │   Embeddings     │                │
      ├──────────────────┤                │
      │                  │                │
      │   Vector Upsert  │                │
      ├───────────────────────────────────┤
      │                                   │
      │   Similarity Search               │
      └───────────────────────────────────┘
```

## Prerequisites

- Docker & Docker Compose
- At least 8GB RAM (16GB+ recommended for larger models)
- Sufficient disk space for models (~5GB for base models)

## Quick Start

### 1. Clone and Configure

```bash
# Clone the repository
git clone <your-repo-url>
cd local-doc-n8n-chatbot

# Create environment file
cp .env.example .env

# Edit .env to customize settings (especially change the password!)
nano .env
```

### 2. Start the Stack

```bash
# Start all services
docker-compose up -d

# Watch logs (optional)
docker-compose logs -f
```

### 3. Wait for Model Download

The first startup will download the required models (~2-4GB). Monitor progress:

```bash
docker logs -f ollama-init
```

### 4. Import the Workflow

1. Open n8n at `http://localhost:5678`
2. Login with credentials from `.env` (default: admin/changeme)
3. Go to **Workflows** → **Import from File**
4. Select `local-rag-workflow.json`
5. **Activate** the workflow

## Usage

### Ingesting Documents

Send documents to the ingestion webhook:

```bash
# Ingest a text file
curl -X POST http://localhost:5678/webhook/ingest-document \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "my-document.txt",
    "text": "Your document content goes here..."
  }'

# Ingest a PDF (base64 encoded)
curl -X POST http://localhost:5678/webhook/ingest-document \
  -H "Content-Type: application/pdf" \
  -F "file=@/path/to/document.pdf"
```

### Chatting with Documents

Query your ingested documents:

```bash
curl -X POST http://localhost:5678/webhook/chat \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is the main topic of the documents?",
    "top_k": 5
  }'
```

**Response Format:**

```json
{
  "success": true,
  "query": "What is the main topic of the documents?",
  "answer": "Based on the provided documents...",
  "sources": [
    {
      "filename": "my-document.txt",
      "chunk_id": "my-document.txt_chunk_0",
      "score": 0.8542
    }
  ],
  "context_chunks_used": 3,
  "model": "llama3.2",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `N8N_USER` | `admin` | n8n login username |
| `N8N_PASSWORD` | `changeme` | n8n login password |
| `QDRANT_COLLECTION` | `documents` | Qdrant collection name |
| `EMBEDDING_MODEL` | `nomic-embed-text` | Ollama embedding model |
| `EMBEDDING_DIMENSION` | `768` | Vector dimensions (must match model) |
| `CHAT_MODEL` | `llama3.2` | Ollama chat model |
| `CHUNK_SIZE` | `1000` | Characters per chunk |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |
| `TOP_K` | `5` | Number of chunks to retrieve |

### Supported Models

**Embedding Models:**
- `nomic-embed-text` (768 dimensions) - Recommended
- `all-minilm` (384 dimensions)
- `mxbai-embed-large` (1024 dimensions)

**Chat Models:**
- `llama3.2` - Fast and capable
- `mistral` - Good for general tasks
- `phi3` - Lightweight option
- `llama3.2:70b` - More capable, requires more RAM

## Workflow Details

### Document Ingestion Pipeline

1. **Webhook Trigger**: Receives document upload
2. **Document Type Check**: Routes PDF vs text files
3. **Text Extraction**: Extracts text from PDFs
4. **Chunking**: Splits text with configurable size/overlap
5. **Embedding Generation**: Creates vectors via Ollama
6. **Qdrant Upsert**: Stores vectors with metadata

### Chat Query Pipeline

1. **Webhook Trigger**: Receives user question
2. **Query Extraction**: Validates and extracts query
3. **Query Embedding**: Creates query vector via Ollama
4. **Qdrant Search**: Finds similar document chunks
5. **Prompt Building**: Constructs RAG prompt with context
6. **LLM Generation**: Gets response from Ollama
7. **Response Formatting**: Returns structured response

## Troubleshooting

### Ollama Connection Issues

```bash
# Check if Ollama is running
docker logs ollama

# Test Ollama API
curl http://localhost:11434/api/tags
```

### Qdrant Collection Issues

```bash
# Check Qdrant health
curl http://localhost:6333/health

# List collections
curl http://localhost:6333/collections

# Delete and recreate collection
curl -X DELETE http://localhost:6333/collections/documents
curl -X PUT http://localhost:6333/collections/documents \
  -H "Content-Type: application/json" \
  -d '{"vectors": {"size": 768, "distance": "Cosine"}}'
```

### n8n Workflow Issues

1. Check n8n logs: `docker logs n8n`
2. Verify environment variables in the workflow
3. Test individual nodes in the n8n editor

## GPU Acceleration (Optional)

For NVIDIA GPU support, uncomment the GPU sections in `docker-compose.yml`:

```yaml
ollama:
  # ...
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: all
            capabilities: [gpu]
```

Ensure you have the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) installed.

## Security Considerations

- Change default n8n credentials in production
- Use HTTPS with a reverse proxy (nginx/traefik) in production
- Keep documents on local/private networks
- Regularly update Docker images

## License

MIT License - See LICENSE file for details.
