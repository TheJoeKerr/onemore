# Safe Siri Prototype

A dual-key authorization system using local AI (Ollama) for code generation and security auditing.

## Requirements
- Python 3.6+
- Ollama installed locally with mistral and codellama models
- curl

## Setup
1. Install Ollama: https://ollama.ai/
2. Pull required models:
   ```bash
   ollama pull mistral
   ollama pull codellama:7b