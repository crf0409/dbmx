# dbmx — Local LLM Deployment with Ollama

Deploy and manage large language models locally using [Ollama](https://ollama.ai).

## Overview

This project provides scripts and configurations to set up Ollama on Linux, pull models, and expose a local REST API for inference.

## Requirements

- Linux x86_64
- 16 GB+ RAM recommended
- Ollama binary (included)

## Quick Start

```bash
# Extract and install Ollama
tar -xf ollama-linux-amd64.tar.zst
./ollama serve &
./ollama run llama3
```

## License

MIT
