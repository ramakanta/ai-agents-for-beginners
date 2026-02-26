# CLAUDE.md — AI Agents for Beginners

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**AI Agents for Beginners** is a Microsoft educational course with 10+ structured lessons teaching how to build AI Agents using Azure AI services and open-source frameworks. It is primarily a learning resource, not a production application — the core deliverables are written lessons (README.md files) and runnable code samples (Jupyter notebooks and Python scripts).

## Repository Structure

```
ai-agents-for-beginners/
├── 00-course-setup/          # Environment setup instructions
├── 01-intro-to-ai-agents/    # Lesson 1: Intro & use cases
├── 02-explore-agentic-frameworks/  # Lesson 2: AutoGen, SK, Azure AI Agent Service
├── 03-agentic-design-patterns/     # Lesson 3: Reflection, tool use, planning, multi-agent
├── 04-tool-use/              # Lesson 4: Tool use design pattern
├── 05-agentic-rag/           # Lesson 5: Retrieval-Augmented Generation
├── 06-building-trustworthy-agents/ # Lesson 6: Safety, grounding, evaluation
├── 07-planning-design/       # Lesson 7: Planning design pattern
├── 08-multi-agent/           # Lesson 8: Multi-agent design patterns
├── 09-metacognition/         # Lesson 9: Metacognition design pattern
├── 10-ai-agents-production/  # Lesson 10: Production deployment
├── 11-mcp/                   # Lesson 11: Model Context Protocol (in progress)
│   └── code_samples/github-mcp/  # Chainlit + MCP multi-agent app
├── translations/             # Translated lesson content (zh, tw, hk, fr, ja, ko, pt, es, de, fa, pl, hi)
├── images/                   # Repository-level images
├── .devcontainer/            # GitHub Codespaces / Dev Container config
├── .env.example              # Template for required environment variables
├── requirements.txt          # Python package dependencies
└── README.md                 # Course overview and lesson table
```

Each lesson folder follows this pattern:
```
{lesson-number}-{topic}/
├── README.md                 # Written lesson content (primary deliverable)
├── images/                   # Lesson-specific images and thumbnails
└── code_samples/             # Runnable code examples
    ├── {nn}-semantic-kernel.ipynb
    ├── {nn}-autogen.ipynb
    └── {nn}-azureaiagent.ipynb  (where applicable)
```

## Tech Stack

### Frameworks
- **Semantic Kernel** (`semantic-kernel>=1.27.2`) — Microsoft's SDK for AI orchestration; used with Azure OpenAI
- **AutoGen** (`autogen-agentchat`, `autogen-core~=0.4.5`, `autogen-ext==0.4.5`) — Microsoft's multi-agent conversation framework
- **Azure AI Agent Service** — Managed agent service via `azure-ai-projects`
- **Chainlit** — Chat UI framework used in the MCP lesson (lesson 11)
- **MCP (Model Context Protocol)** — `mcp[cli]` for tool/plugin extensibility

### AI & Search
- `azure-ai-inference~=1.0.0b8` — Azure AI model inference
- `openai` — OpenAI Python SDK (used with Azure OpenAI endpoints)
- `azure-search-documents>=11.5.2` — Azure AI Search (used in RAG lessons)
- `chromadb~=0.6.3` — Local vector store (used in RAG lessons)

### Other Dependencies
- `python-dotenv~=1.0.1` — Environment variable loading
- `pydantic` — Data validation
- `pillow==11.0.0` — Image processing
- `ipykernel~=6.29.5` — Jupyter notebook support
- `mistralai~=0.4.2` — Mistral AI client

## Environment Setup

### Prerequisites
- Python 3.12+
- Azure subscription with Azure AI Foundry project
- GitHub account (for GitHub Models free tier)
- Azure CLI (for keyless auth)

### Setup Steps
```bash
# 1. Clone/fork the repo
git clone <repo-url>

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Copy and fill in environment variables
cp .env.example .env
# Edit .env with your credentials

# 5. Authenticate to Azure (for keyless auth)
az login --use-device-code
```

### Environment Variables (`.env`)
All code samples load credentials via `python-dotenv`. The `.env.example` lists all required variables:

| Variable | Description |
|---|---|
| `GITHUB_TOKEN` | GitHub Personal Access Token (for GitHub Models free tier) |
| `GLOBAL_LLM_SERVICE` | `AzureOpenAI` or `GitHubModels` |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_CHAT_DEPLOYMENT_NAME` | Deployment name for chat model |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME` | Deployment name for embedding model |
| `AZURE_OPENAI_API_VERSION` | API version (e.g., `2024-05-01-preview`) |
| `PROJECT_CONNECTION_STRING` | Azure AI Foundry project connection string |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `AZURE_AI_PROJECT_NAME` | Azure AI Foundry project name |
| `AZURE_OPENAI_RESOURCE_GROUP` | Resource group for Azure OpenAI |
| `AZURE_OPENAI_SERVICE` | Azure OpenAI service name |
| `AZURE_SEARCH_SERVICE_ENDPOINT` | Azure AI Search endpoint |
| `AZURE_SEARCH_API_KEY` | Azure AI Search API key |

### Authentication Pattern
Code samples prefer **keyless authentication** using `DefaultAzureCredential`:
```python
import os
from dotenv import load_dotenv
from azure.identity import DefaultAzureCredential, InteractiveBrowserCredential

load_dotenv()
credential = DefaultAzureCredential()
```

## Development Conventions

### Notebook Naming
Code sample notebooks follow the pattern `{lesson-number}-{framework}.ipynb`:
- `02-semantic-kernel.ipynb`
- `02-autogen.ipynb`
- `02-azureaiagent.ipynb`
- `04-semantic-kernel-tool.ipynb` (variant names allowed for sub-topics)

### Lesson README Structure
Each lesson README follows this structure:
1. Thumbnail image linking to YouTube video
2. `## Introduction` — What the lesson covers (bullet list)
3. `## Learning Goals` — What learners will know after completion
4. Content sections with explanations, tables, and diagrams
5. Code examples embedded inline (Python snippets)
6. Link to next lesson at the bottom

### Code Sample Conventions
- Always use `python-dotenv` to load environment variables: `load_dotenv()`
- Use `DefaultAzureCredential` for Azure auth (avoid hardcoding keys)
- GitHub Models is the free fallback; Azure AI Foundry is the full-featured path
- Notebooks should work with both `GLOBAL_LLM_SERVICE=GitHubModels` and `AzureOpenAI`
- Import `os` and access env vars via `os.getenv("VAR_NAME")`

### MCP / Chainlit App (Lesson 11)
The `11-mcp/code_samples/github-mcp/` folder contains a full Chainlit app:
```bash
# Run the Chainlit app
chainlit run app.py
```
This app demonstrates multi-agent orchestration with:
- `ChatCompletionAgent` (Semantic Kernel) for GitHub analysis, hackathon strategy, and event recommendations
- `MCPStdioPlugin` connecting to the GitHub MCP server via `npx`
- `AgentGroupChat` with `SequentialSelectionStrategy`
- Azure AI Search (RAG) for event lookups

## Git Workflow

- **Primary branch**: `master`
- **Feature branches**: Use descriptive names; PRs require CLA agreement (handled by bot)
- **Translations**: Maintained under `translations/{lang}/` mirroring the top-level lesson structure
- CLA bot automatically handles contributor agreements on PRs

## Dev Container

The repository includes a `.devcontainer/devcontainer.json` for GitHub Codespaces:
- Base image: `mcr.microsoft.com/devcontainers/universal:2`
- Auto-installs: Azure CLI, Python packages from `requirements.txt`
- VS Code extensions: Jupyter (`ms-toolsai.jupyter`), Python (`ms-python.python`)
- Minimum 4 CPUs recommended

## Content Guidelines

When adding or modifying lesson content:
- Keep lesson READMEs beginner-friendly with clear explanations
- Include both conceptual explanations and runnable code examples
- Provide code samples for at least one of: Semantic Kernel, AutoGen, or Azure AI Agent Service
- Use `Azure AI Foundry` for full-featured examples; `GitHub Models` for free-tier access
- Do not commit `.env` files — only `.env.example` should be tracked
- Images go in the lesson's `images/` subfolder
- Translations live under `translations/{lang}/{lesson-number}-{topic}/README.md`

## Key External Services

| Service | Purpose | Docs |
|---|---|---|
| Azure AI Foundry | Managed AI project hub, model deployments | https://ai.azure.com |
| GitHub Models | Free LLM access via GitHub token | https://github.com/marketplace/models |
| Azure AI Agent Service | Managed agent execution environment | Azure AI Foundry portal |
| Azure AI Search | Vector/hybrid search for RAG | Azure portal |
| Semantic Kernel | AI orchestration SDK | https://github.com/microsoft/semantic-kernel |
| AutoGen | Multi-agent conversation framework | https://github.com/microsoft/autogen |
