# QueryCoach AI

Practice SQL interviews one question at a time. Choose a difficulty, get a table schema and a question, then submit a query. If your answer needs work, the interviewer gives feedback and lets you retry.

**[Open the notebook](QueryCoach-AI.ipynb)** · Python 3.12 · Gradio · Gemini

## A practice round

> **Interviewer** · Given `employees(employee_id, department_id, salary)`, find the departments with more than five employees.

```sql
SELECT department_id, COUNT(*)
FROM employees
WHERE COUNT(*) > 5
GROUP BY department_id;
```

> **Feedback** · You grouped by the right column. The filter runs before the groups exist. Which clause can filter the groups after counting?

This example shows how the coach leaves the next attempt to you. The exact questions and feedback vary across sessions.

## Run locally

Clone the repository and open its folder in a terminal. Use Python 3.12 and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/vedant11460/QueryCoach-AI.git
cd QueryCoach-AI
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux.

```bash
python -m pip install -r requirements.txt
python -c "from pathlib import Path; p = Path('.env'); p.exists() or p.write_text(Path('.env.example').read_text())"
```

On first setup only, put your key after `GEMINI_API_KEY=` in the local `.env` file. Keep it out of the notebook and Git. If you already have a local `.env`, skip the copy step.

Run `python -m jupyterlab`, open **QueryCoach-AI.ipynb**, and run the cells in order. Open the local Gradio link or use the embedded chat. The interface uses Gradio 5's message format, so keep the pinned Gradio version.

## Interview controls

Choose **Beginner** for filtering and sorting, **Intermediate** for joins and groups, or **Advanced** for CTEs and window functions. Press Enter to send and Shift + Enter to add a line.

| Command | What it asks the interviewer to do |
| --- | --- |
| `/hint` | Offer a clue for the current question |
| `/solution` | Show the query and explain it |
| `/skip` | Move on to another question |
| `/harder` | Increase the difficulty |
| `/easier` | Decrease the difficulty |
| `/report` | Review the session and suggest topics to practice |

## How it works

1. `get_system_message()` checks for an exact command and adds instructions for the current turn.
2. `chat()` combines the system prompt, prior turns and latest message. It sends the resulting list to Gemini through the OpenAI Python SDK.
3. The generator accumulates streamed text and yields each update to the same Gradio chat bubble.

**Limits and privacy** — Gemini reviews SQL as text. There is no database execution or independent scorekeeper, so verify solutions and report totals before relying on them. The app sends the prompt and conversation history to Gemini with each turn. Use fictional data and never paste confidential schemas or records. API usage counts against your key's quota.

## Quick check

Start an intermediate interview, send `/hint`, then submit an answer and try `/report`. Check that the hint refers to the active question and that the report reflects the attempt. Clear notebook outputs before committing your own changes.
