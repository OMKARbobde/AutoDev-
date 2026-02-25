# AutoDev-
Auto_Dev is a fully autonomous multi-agent AI pipeline that turns a simple idea into a working full-stack web app. It uses specialized agents for planning, frontend, backend, and testing, with built-in auto-fix, dependency management, CORS handling, and real-time error detection to deliver stable, runnable applications.

# Auto_DevCode Phase 1

Autonomous multi-agent pipeline that turns a project idea into a working full-stack app, tests it, and auto-fixes failures.

## What it does

- Takes your idea from `pm_input.txt` (or Streamlit UI input).
- `PM_Agent.py` creates a structured plan with Groq.
- `fullstack_agent.py` generates:
  - `output/backend/app.py` (Flask backend)
  - `output/frontend/preview/index.html`
  - `output/frontend/preview/styles.css`
  - `output/frontend/preview/script.js`
- `tester_agent.py` launches both servers, validates API/frontend integration, monitors runtime errors, and writes feedback.
- `autofix_agent.py` patches generated files when tester fails.
- `pipeline.py` orchestrates retries + regeneration loops.

## Project structure

```text
.
├── PM_Agent.py
├── fullstack_agent.py
├── tester_agent.py
├── autofix_agent.py
├── pipeline.py
├── Streamlit.py
├── backend_agent.py
├── frontend_agent.py
├── error_analyzer.py
├── pm_input.txt
├── .env
├── core/
│   ├── db_config.py
│   └── student_api_contract.json
├── output/
│   ├── backend/
│   └── frontend/preview/
└── logs/
