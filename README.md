# Agentic RAG with n8n + Ollama

A local, cost-free agentic RAG (Retrieval-Augmented Generation) workflow built with n8n and Ollama. Upload documents, ask questions, and get grounded answers — no API keys, no token limits.

## How it works

**Load Data flow** — accepts uploaded PDF or CSV files, chunks them via a default data loader, generates embeddings using Ollama, and stores them in an in-memory vector store.

**Retriever flow** — an AI Agent receives chat messages, queries the vector store semantically via a Query Data Tool, and generates responses using the Ollama chat model. A Simple Memory node maintains conversation history across turns.

## Stack

- [n8n](https://n8n.io/) — workflow automation (runs in Docker)
- [Ollama](https://ollama.com/) — local LLM serving (llama3.2)
- Docker — containerized n8n instance

## Setup

1. Install [Ollama](https://ollama.com/) and pull the model:
```bash
ollama pull llama3.2
```

2. In Ollama settings, enable **Expose Ollama to the network**

3. Run n8n in Docker:
```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

4. Go to `localhost:5678`, import `My workflow.json`, and set the Ollama node base URL to: http://host.docker.internal:11434/
5. Execute the workflow, open chat, and start querying your documents.
