# PrivateGPT Docker Setup Guide

This guide will help you set up PrivateGPT with Ollama (GPU-enabled) and Qdrant vector database.

## 📋 What's Included

Your custom Docker Compose setup includes:

1. **Ollama** - LLM inference engine with NVIDIA GPU support
2. **Qdrant** - Vector database for embeddings
3. **PrivateGPT** - Main application for RAG (Retrieval Augmented Generation)
4. **Model Puller** - Automatically downloads your specified models on first run

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose installed
- NVIDIA GPU drivers installed
- NVIDIA Container Toolkit installed (for GPU support)

### Step 1: Verify NVIDIA Docker Support

```bash
# Check if NVIDIA runtime is available
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi
```

If this works, you're ready to go!

### Step 2: Start the Services

```bash
# Start all services
docker-compose -f docker-compose.custom.yml up -d

# View logs
docker-compose -f docker-compose.custom.yml logs -f
```

### Step 3: Wait for Model Downloads

The first startup will take some time as it downloads the models:
- `qwen3-embedding:8b` (~4.5 GB)
- `gpt-oss:20b` (~11 GB)

Monitor the download progress:
```bash
docker-compose -f docker-compose.custom.yml logs -f init-ollama
```

### Step 4: Access the Services

Once everything is running:

- **PrivateGPT UI**: http://localhost:8001
- **Qdrant Dashboard**: http://localhost:6333/dashboard
- **Ollama API**: http://localhost:11434

## 🔧 Configuration

### Environment Variables (.env)

Your `.env` file contains all customizable settings:

```bash
# Models
EMBEDDING_MODEL=qwen3-embedding:8b
LLM_MODEL=gpt-oss:20b

# Ports
PRIVATE_GPT_PORT=8001

# Network
TIMEZONE=America/Chicago
```

You can modify these values and restart the services:
```bash
docker-compose -f docker-compose.custom.yml restart
```

### Custom Settings (settings-custom.yaml)

The `settings-custom.yaml` file contains PrivateGPT configuration:
- RAG parameters
- Ollama model settings
- Qdrant connection
- UI customization

## 📊 Usage

### Ingesting Documents

1. Open http://localhost:8001
2. Click on the document upload area
3. Upload your documents (PDF, TXT, DOCX, etc.)
4. Wait for ingestion to complete

### Asking Questions

1. Select "RAG" mode from the dropdown
2. Type your question in the chat box
3. PrivateGPT will search your documents and generate answers

## 🛠️ Common Commands

### View Running Services
```bash
docker-compose -f docker-compose.custom.yml ps
```

### View Logs
```bash
# All services
docker-compose -f docker-compose.custom.yml logs -f

# Specific service
docker-compose -f docker-compose.custom.yml logs -f private-gpt
docker-compose -f docker-compose.custom.yml logs -f ollama
docker-compose -f docker-compose.custom.yml logs -f qdrant
```

### Restart Services
```bash
# Restart all
docker-compose -f docker-compose.custom.yml restart

# Restart specific service
docker-compose -f docker-compose.custom.yml restart private-gpt
```

### Stop Services
```bash
docker-compose -f docker-compose.custom.yml down
```

### Stop and Remove All Data
```bash
docker-compose -f docker-compose.custom.yml down -v
```

## 🐛 Troubleshooting

### GPU Not Detected

If Ollama doesn't detect your GPU:

1. Check NVIDIA drivers:
   ```bash
   nvidia-smi
   ```

2. Verify Docker GPU support:
   ```bash
   docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi
   ```

3. Check Ollama container:
   ```bash
   docker exec ollama nvidia-smi
   ```

### Models Not Pulling

If models fail to download:

1. Check Ollama logs:
   ```bash
   docker-compose -f docker-compose.custom.yml logs ollama
   ```

2. Manually pull models:
   ```bash
   docker exec ollama ollama pull qwen3-embedding:8b
   docker exec ollama ollama pull gpt-oss:20b
   ```

3. List downloaded models:
   ```bash
   docker exec ollama ollama list
   ```

### PrivateGPT Can't Connect to Ollama

1. Verify Ollama is running:
   ```bash
   docker-compose -f docker-compose.custom.yml ps ollama
   ```

2. Test Ollama API:
   ```bash
   curl http://localhost:11434/api/tags
   ```

3. Check network connectivity:
   ```bash
   docker exec private-gpt curl http://ollama:11434/api/tags
   ```

### Qdrant Connection Issues

1. Verify Qdrant is running:
   ```bash
   docker-compose -f docker-compose.custom.yml ps qdrant
   ```

2. Access Qdrant dashboard:
   Open http://localhost:6333/dashboard

3. Check collections:
   ```bash
   curl http://localhost:6333/collections
   ```

## 📦 Data Persistence

All data is stored in Docker volumes:
- **ollama_storage**: Model files and Ollama data
- **qdrant_storage**: Vector embeddings
- **./local_data**: Ingested documents and PrivateGPT data

To backup your data:
```bash
# Backup ingested documents
tar -czf privategpt-backup.tar.gz ./local_data

# Backup Docker volumes
docker run --rm -v ollama_storage:/data -v $(pwd):/backup ubuntu tar -czf /backup/ollama-backup.tar.gz /data
docker run --rm -v qdrant_storage:/data -v $(pwd):/backup ubuntu tar -czf /backup/qdrant-backup.tar.gz /data
```

## 🔄 Updating Models

To use different models, update your `.env` file:

```bash
EMBEDDING_MODEL=new-embedding-model:tag
LLM_MODEL=new-llm-model:tag
```

Then restart and pull new models:
```bash
docker-compose -f docker-compose.custom.yml down
docker-compose -f docker-compose.custom.yml up -d
docker exec ollama ollama pull new-embedding-model:tag
docker exec ollama ollama pull new-llm-model:tag
```

## 🌐 Network Configuration

Your setup uses the `research-net` bridge network for internal communication. All services can communicate using their service names:
- `ollama:11434`
- `qdrant:6333`
- `private-gpt:8001`

## 📚 Additional Resources

- [PrivateGPT Documentation](https://docs.privategpt.dev/)
- [Ollama Models](https://ollama.ai/library)
- [Qdrant Documentation](https://qdrant.tech/documentation/)

## ⚙️ System Requirements

- **CPU**: Multi-core processor (6+ cores recommended)
- **RAM**: 16GB minimum (32GB recommended)
- **GPU**: NVIDIA GPU with 8GB+ VRAM (you have RTX 4070 Super Ti - perfect!)
- **Storage**: 50GB+ free space for models and data

## 🎯 Your Current Setup

- **GPU**: NVIDIA 4070 Super Ti
- **LLM Model**: gpt-oss:20b (~11GB)
- **Embedding Model**: qwen3-embedding:8b (~4.5GB)
- **Vector DB**: Qdrant (separate instance)
- **Port**: 8001 (PrivateGPT)
- **Timezone**: America/Chicago

Enjoy your fully private, GPU-accelerated RAG system! 🚀
