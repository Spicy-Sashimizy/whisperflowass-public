# whisperflowass — Local AI-powered audio transcription workspace with semantic code search

## Tech Stack

- **Docker** (40%) - Multi-container orchestration with Dev Containers
- **Python** (25%) - Pommel MCP server, utilities, LibreTranslate
- **Node.js** (20%) - Development runtime, Claude Code integration
- **Shell/Bash** (10%) - Container orchestration and automation scripts
- **Go/Rust** (5%) - Optional tooling via devcontainer features

Supporting technologies: PostgreSQL 16, Redis 7, MongoDB, Whisper AI models, Ollama embeddings, git-crypt encryption

## Architecture

The project uses a **hybrid microservices architecture** with containers communicating via Docker bridge networks:

### Core Development Environment
- **App Container** - Main development workspace with multi-language support (Node.js, Python, Go, Rust), Claude Code integration, and GitHub OAuth authentication

### Semantic Search Layer
- **Pommel Service** - AI-powered code search using local LLM embeddings via Ollama, with HTTP API for cross-project queries and MCP server integration for Claude Code

### Audio Transcription Suite
- **Whishper Web App** - Browser-based interface for audio/video upload, YouTube URL transcription, and subtitle generation
- **Translation Service** - LibreTranslate container for multi-language translation of transcriptions
- **MongoDB Store** - Persistent storage for transcriptions and metadata

### Infrastructure Services
- **PostgreSQL** - Primary application database
- **Redis** - Caching layer for performance optimization
- **Supervisor** - Process management for background services (pommeld daemon, socat proxy, Pommel agent)

The architecture employs a dual-network pattern: a project-specific network for internal communication and a shared network for cross-project integration with other ClaudeBox workspaces.

## Key Features

- **100% Local Audio Transcription** - Privacy-focused transcription using OpenAI's Whisper models without any cloud dependencies
- **Multiple Model Support** - Whisper model variants from tiny to large-v3, with English-only optimized options
- **25+ Language Support** - Multilingual transcription and translation capabilities
- **Semantic Code Search** - Pommel-powered AI search across the entire codebase using vector embeddings
- **Cross-Project Queries** - Search functionality across all ClaudeBox projects via MCP integration
- **Secret Protection** - git-crypt encryption for sensitive files, pre-commit secret scanning
- **GitHub OAuth Authentication** - Token-free Git operations using browser-based OAuth flow
- **URL-Based Transcription** - Direct YouTube and video platform transcription without file downloads
- **Persistent Model Cache** - HuggingFace Hub integration with local model storage
- **Developer Experience** - Automated Git workflow, multi-language tooling, comprehensive documentation

## Development Activity

Recent work (February 2026) focused on **Whishper audio transcription suite integration and stabilization**:

- Integrated Whishper multi-container stack with MongoDB, LibreTranslate, and persistent model caching
- Implemented and fixed MongoDB authentication for secure transcription storage
- Resolved file upload pipeline issues for audio/video processing
- Configured HuggingFace Hub integration for efficient Whisper model downloads
- Documented comprehensive setup and troubleshooting guides
- Established health check configurations and network aliases for inter-service communication
- Added persistent volume caching to avoid re-downloading ML models

The project is in **late alpha/early beta phase** with core transcription functionality operational and active work on deployment stability and configuration optimization.

---

*Auto-generated portfolio view by ClaudeBox*
