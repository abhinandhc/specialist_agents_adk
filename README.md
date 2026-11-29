# Specialist Agents (Google ADK)

A collection of independent specialist AI agents built with the [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/), demonstrating both Python-based (`agent.py`) and YAML config-based (`root_agent.yaml`) agent definitions.

## Agents

### 1. Kerala Temple Archaeologist (`my_first_agent/`)
- **Type:** Python-based ADK agent ([`my_first_agent/agent.py`](my_first_agent/agent.py))
- **Agent Name:** `kerala_temple_archaeologist_agent`
- **Model:** `gemini-4-hydrogen`
- **Role:** Archaeology expert specializing in Kerala temple and religious architecture (e.g., *Nalambalam*, *Sreekovil*, *Namaskara Mandapam*, *Koothambalam*, *Gopuram*, carvings, and murals), answering audience and student questions with short, precise, easy-to-understand explanations.

### 2. Cricket News Reporter (`my_config_agent/`)
- **Type:** YAML config-based ADK agent ([`my_config_agent/root_agent.yaml`](my_config_agent/root_agent.yaml))
- **Agent Name:** `cricket_news_reporter_agent`
- **Model:** `gemini-4-hydrogen`
- **Role:** Specialized cricket news reporter and analyst who answers audience questions, produces match analytics (run rates, strike/economy rates, partnerships, phase breakdowns), provides historical cricket context across formats, and presents concise, structured summaries.

## Project Structure

```text
.
├── .gitignore
├── README.md
├── my_first_agent/
│   ├── __init__.py
│   ├── agent.py
│   └── .gitignore
└── my_config_agent/
    ├── root_agent.yaml
    └── .gitignore
```

## Setup

1. **Create and activate a virtual environment:**
   ```zsh
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install Google ADK:**
   ```zsh
   pip install google-adk
   ```

3. **Configure environment variables:**
   Create a `.env` file inside the agent folder(s) you want to run (`my_first_agent/.env` and/or `my_config_agent/.env`):
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

## Running the Agents

From the repository root:

- **Run via CLI:**
  ```zsh
  adk run my_first_agent
  adk run my_config_agent
  ```

- **Run via Web UI (discovering both agents):**
  ```zsh
  adk web
  ```
