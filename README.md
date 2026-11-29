# Specialist Agents (Google ADK)

A collection of independent specialist AI agents built with the [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/), demonstrating both Python-based (`agent.py`) and YAML config-based (`root_agent.yaml`) agent definitions.

## Agents

### 1. Kerala Temple Archaeologist (`archeologist_expert/`)
- **Type:** Python-based ADK agent ([`archeologist_expert/archeologist.expert_py`](archeologist_expert/archeologist.expert_py))
- **Agent Name:** `kerala_temple_archaeologist_agent`
- **Model:** `gemini-4-hydrogen`
- **Role:** Archaeology expert specializing in Kerala temple and religious architecture (e.g., *Nalambalam*, *Sreekovil*, *Namaskara Mandapam*, *Koothambalam*, *Gopuram*, carvings, and murals), answering audience and student questions with short, precise, easy-to-understand explanations.

### 2. Cricket News Reporter (`cricket_reporter/`)
- **Type:** YAML config-based ADK agent ([`cricket_reporter/reporter_analyst.yaml`](cricket_reporter/reporter_analyst.yaml))
- **Agent Name:** `cricket_news_reporter_agent`
- **Model:** `gemini-4-hydrogen`
- **Role:** Specialized cricket news reporter and analyst who answers audience questions, produces match analytics (run rates, strike/economy rates, partnerships, phase breakdowns), provides historical cricket context across formats, and presents concise, structured summaries.

## Project Structure

```text
.
├── .gitignore
├── README.md
├── archeologist_expert/
│   ├── __init__.py
│   ├── archeologist.expert_py
│   └── .gitignore
└── cricket_reporter/
    ├── reporter_analyst.yaml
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
   Create a `.env` file inside the agent folder(s) you want to run (`archeologist_expert/.env` and/or `cricket_reporter/.env`):
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

## Running the Agents

From the repository root:

- **Run via CLI:**
  ```zsh
  adk run archeologist_expert
  adk run cricket_reporter
  ```

- **Run via Web UI (discovering both agents):**
  ```zsh
  adk web
  ```
