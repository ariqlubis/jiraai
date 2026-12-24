# JiraAI

[![Tests](https://github.com/ariqlubis/jiraai/actions/workflows/tests.yml/badge.svg)](https://github.com/ariqlubis/jiraai/actions/workflows/tests.yml)

A command-line agent that turns a rough description, or a PDF spec, into a structured Jira ticket. It uses Gemini function calling, and **nothing is written to Jira until you approve the draft**.

**Stack:** Python, Gemini on Vertex AI (function calling), Jira REST API, Rich, prompt_toolkit

## What a session looks like

```text
$ python main.py engineer
Project key (e.g. PROJ): PROJ
> login button does nothing on iOS Safari since v2.3, high priority

### Draft (not applied to Jira yet)
Project: PROJ
Title: Login button does not respond on iOS Safari
Type: Bug
Priority: High
Description preview: ...

Confirm? Reply yes to apply, no to cancel, or tell me what to change.
```

*Illustrative and shortened. The wording comes from the model.*

## How it works

```mermaid
flowchart LR
    U[You] --> P[Read attached PDF pages]
    P --> G[Gemini]
    G -- tool call --> D{Did you just<br/>type yes?}
    D -- no --> R[Show a draft]
    R --> U
    D -- yes --> J[(Jira)]
    G -- read-only tool --> J
```

The model decides which of five tools to call: create, read, update, list, or add subtasks.

**The approval rule is in code, not only in the prompt.** A write needs two things: the model sets `confirm=true`, and the program sees that your last message was an explicit yes. If the model claims approval by mistake, the call still returns a draft. The tests cover this case.

## Features

- **`engineer` mode:** describe one ticket, then review, edit and confirm it.
- **`pm` mode:** chat to create, update and list tickets.
- **PDF input:** `@/path/to/prd.pdf#pages=1-3,7` pulls those pages into the prompt. Type `@` and press Tab to complete a path.
- **Subtasks:** ask for a breakdown, or add subtasks to an existing ticket.
- **Jira Cloud formatting:** converts Markdown headings and lists to Atlassian Document Format, and retries as plain text if Jira rejects it.

## Run it

You need Python 3.11 or newer, a Google Cloud project with Vertex AI enabled, and a Jira Cloud account.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # then fill in the values
gcloud auth application-default login

python main.py engineer
python main.py pm
python main.py pm --tone snarky   # same agent, more attitude
```

## Configuration

| Variable | Meaning |
|---|---|
| `JIRA_URL` | For example `https://your-domain.atlassian.net` |
| `JIRA_USERNAME` | Your Jira email |
| `JIRA_PASSWORD` | A [Jira API token](https://id.atlassian.com/manage-profile/security/api-tokens), not your password |
| `PROJECT_ID` | Google Cloud project ID |
| `LOCATION` | Vertex AI region, default `us-central1` |
| `VERTEX_MODEL` | Gemini model. `.env.example` sets `gemini-3.1-flash-lite-preview` |
| `JIRA_USE_ADF` | `true` or `false` to force the description format. Detected from the URL if unset |
| `JIRAAI_TONE` | `pro` (default) or `snarky` |
| `JIRAAI_ATTACHMENT_MAX_CHARS` | Most characters read from one PDF, default 8000 |
| `JIRAAI_UI` | `modern` (default) or `classic` |

## Tests

```bash
pip install pytest
python -m pytest
```

They need no credentials. They cover the approval rule for every write tool, prompt building and PDF page selection.

## Limits

- Ticket quality has not been measured on a fixed set of examples.
- Ticket text and PDF content are sent to Vertex AI.
- Assigning by email can fail if your Jira hides email addresses.
- Scanned PDFs without a text layer can't be read.

## License

[MIT](LICENSE)
