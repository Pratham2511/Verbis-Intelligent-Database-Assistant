<div align="center">
  <img src="media/icon.png" alt="Verbis logo" width="88" />
  <h1>Verbis — Intelligent Database Assistant</h1>
  <p><strong>Talk to your databases in plain English inside VS Code.</strong></p>
  <p>
    <a href="https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/releases"><img src="https://img.shields.io/github/v/release/Pratham2511/Verbis-Intelligent-Database-Assistant" alt="Latest Release" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/github/license/Pratham2511/Verbis-Intelligent-Database-Assistant" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/VS%20Code-1.85%2B-007ACC?logo=visualstudiocode&logoColor=white" alt="VS Code 1.85+" />
    <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" />
  </p>
  <p>
    <a href="https://verbis-lp.vercel.app">Project Website</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#quick-start">Quick Start</a> ·
    <a href="#commands">Commands</a> ·
    <a href="./CONTRIBUTING.md">Contributing</a> ·
    <a href="./SECURITY.md">Security</a>
  </p>
</div>

---

Verbis is a VS Code extension that turns plain-English questions into dialect-aware SQL (and NoSQL), lets you inspect and execute queries safely, tracks query history, and protects sensitive schema and result data — without leaving your workspace.

Its primary conversational interface is a **terminal-based REPL** hosted inside VS Code's integrated terminal, backed by a local Python **FastAPI** service bound strictly to `127.0.0.1` for schema introspection, query generation, execution, and privacy controls.

The default LLM provider is **Google Gemini** (`gemini-3.6-flash`, free tier available via [Google AI Studio](https://aistudio.google.com/app/apikey)). **Groq** (`llama-3.3-70b-versatile`) and **Ollama** (`sqlcoder:latest`, local & offline) are also supported. API keys and database passwords are stored in the OS keychain via VS Code `SecretStorage` and are never written to files on disk.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Using the Assistant Terminal](#using-the-assistant-terminal)
- [Database Workflow](#database-workflow)
- [LLM & API Configuration](#llm--api-configuration)
- [API Key Behavior](#api-key-behavior)
- [SQL/Database Scope Restriction](#sqldatabase-scope-restriction)
- [Commands & Keybindings](#commands)
- [Development & Layout](#development)
- [Troubleshooting](#troubleshooting)
- [Security Model](#security-model)
- [Contributing, Conduct & License](#contributing)

---

## Features

- **Natural language to SQL / NoSQL:** Ask a question in plain English and receive a dialect-aware query with confidence scoring.
- **Terminal assistant REPL:** Interactive integrated-terminal workflow with local slash commands, `Ctrl+C` cancellation, and per-session conversation persistence.
- **Safe generate-vs-execute split:** Asking a question only generates SQL; execution happens only when you explicitly run `/run` (subject to row limits, timeout, read-only guard, and history logging).
- **SQL/database scope guard:** Deterministic pre-filter + few-shot classifier keeps off-topic prompts from wasting LLM calls while fast-pathing clear database queries.
- **Text2Schema:** Describe a system in plain English (e.g., *"a school management app with students, teachers, and courses"*) to generate structured schema JSON, dialect-aware DDL, and a Mermaid ER diagram, with iterative refinement.
- **Schema Explorer & ER Diagram:** Introspect live tables/columns and view an auto-generated Mermaid ER diagram.
- **Query Tree (DAG):** Visualize, fork, and checkpoint query history with ReactFlow.
- **Business Glossary:** Define organization terms (such as `"MRR"` or `"active user"`) once and reuse them across queries.
- **PII masking:** Mask detected sensitive columns in SQL query results and log masking events locally.
- **Multi-database support:** **PostgreSQL**, **MySQL**, and **SQLite** are supported end-to-end out of the box for live connection, introspection, and execution. (`mssql` and `mongodb` also appear in connection dialect options; `mssql` requires `pyodbc` and ODBC drivers separately, and `mongodb` is not yet wired for live execution.) Switch connections from the sidebar or quick-pick.

---

## Installation

### From a `.vsix` package (end users)

1. Install the Verbis `.vsix` extension in VS Code (`1.85.0+`).
2. On first activation, Verbis offers to **auto-install the Python backend** — creating an isolated virtual environment in the extension's global storage (`~120 MB`, `~60 s`, using `uv` when available and falling back to `pip`). Python (`3.9+` minimum for the auto-installer; `3.11+` recommended) must be available on your system.
3. Set your LLM API key when prompted (or choose `local` mode with Ollama).

### From source (development)

**Prerequisites:** **Node.js 20+**, **Python 3.11+**, **VS Code 1.85+**.

```bash
git clone https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant.git
cd Verbis-Intelligent-Database-Assistant

npm install                         # extension host
cd webview && npm install && cd ..  # React webview

# Python backend — needed for local development (end users get the auto-installer)
cd python_backend && pip install -r requirements.txt && cd ..
```

---

## Quick Start

1. **Build** (from source):
   ```bash
   cd webview && npm run build && cd ..   # produces webview/dist/
   npm run compile                        # produces out/
   ```
2. **Launch:** Open the repository folder in VS Code and press `F5` to start an Extension Development Host. (If using a packaged `.vsix`, skip step 1.)
3. **Set an API key:** Follow the first-run prompt or run **`Verbis: Set API Key`** from the Command Palette.
4. **Add a connection:** Run **`Verbis: Add Database Connection`** (optional — required for live schema introspection and `/run` execution).
5. **Open the assistant:** Press `Ctrl+Shift+Q` (`Cmd+Shift+Q` on macOS) or run **`Verbis: Open Assistant`** and ask a question.

---

## Using the Assistant Terminal

The assistant runs inside the VS Code **integrated terminal**:

- **Open / Focus:** Run `Verbis: Open Assistant` or press `Ctrl+Shift+Q` / `Cmd+Shift+Q`. Re-running focuses the existing terminal instead of spawning duplicates.
- **Ask:** Type a natural-language database question and press `Enter`. Verbis prints the generated SQL before showing explanation text and `/run` guidance.
- **Execute:** Run `/run` to execute the most recently generated (or recalled) SQL statement. `/run` does not accept natural-language arguments — ask your question first, then run `/run`.
- **Cancel:** Press `Ctrl+C` (or `/cancel`) to abort an in-flight request. When idle, `Ctrl+C` clears the current input line.
- **Single active turn:** While a request is in flight, additional `Enter` presses are ignored with a status notice.

### Terminal Slash Commands

Slash commands are handled locally in the terminal and never sent to the backend or LLM:

| Command | Action |
|---------|--------|
| `/help` | Show available commands |
| `/run` | Execute the last generated or recalled SQL |
| `/status` | Show active backend, connection, and session status |
| `/model` | Show the active LLM provider and model |
| `/history` | Show turns in the current conversation |
| `/clear` | Clear the terminal display (keeps saved conversation) |
| `/reset` | Start a new conversation (fresh `sessionId`) |
| `/cancel` | Cancel an in-flight request |
| `/exit` | Close the assistant terminal |

Conversation context is persisted per session via a stable `sessionId`; `/reset` starts a fresh session.

---

## Database Workflow

1. **Connect:** `Verbis: Add Database Connection` walks through dialect, host, port, database, user, and password (stored in the OS keychain). For SQLite, bare database names resolve cleanly inside `<workspace>/.qmind/databases/<name>.db`. Switch active connections anytime via `Verbis: Select Database Connection` or the **Connections** sidebar view.
   - **Edit / Delete:** Right-click a connection in the **Connections** sidebar (or use `Verbis: Edit Database Connection` / `Verbis: Delete Database Connection`). Editing prefills existing fields in place and preserves the stored password if left blank. Deleting removes only the Verbis config and keychain secret — it **never** deletes the underlying database or files.
2. **Inspect schema:** `Verbis: Show Schema & ER Diagram` (`Ctrl+Alt+S` / `Cmd+Alt+S`) opens the schema explorer and Mermaid ER diagram. The backend introspects the active database and indexes tables/columns locally in ChromaDB.
3. **Ask:** Type a plain-English question in the assistant terminal. Verbis retrieves relevant schema context, generates dialect-appropriate SQL, and displays it.
4. **Run:** Enter `/run` to execute against the active connection. Results render as formatted tables in the terminal (truncated safely to configured limits) and are logged to **Recent Queries**.
5. **Create a schema (optional):** Use the **Createdb** webview tab to turn a plain-English description into schema JSON, dialect DDL, and an ER diagram, refine iteratively, and execute DDL when desired.

---

## LLM & API Configuration

Select your provider via `verbis.llm.provider`:

| Provider | Setting value | Default model | Notes |
|----------|---------------|---------------|-------|
| Google Gemini (default) | `gemini` | `gemini-3.6-flash` | Free tier at [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| Groq | `groq` | `llama-3.3-70b-versatile` | Cloud alternative ([console.groq.com](https://console.groq.com)) |
| Ollama (local) | `local` | `sqlcoder:latest` | Fully offline; no API key required |

The extension forwards `verbis.llm.geminiModel` or `verbis.llm.groqModel` per request to the backend. In `local` mode, the backend uses its configured Ollama model.

> [!NOTE]
> **Gemini model retirement:** Google retired `gemini-2.5-flash` and earlier 2.x/1.x models for new users. Verbis defaults to `gemini-3.6-flash`. If `verbis.llm.geminiModel` is explicitly set to a retired model, Verbis displays a one-time warning and returns an actionable error without modifying your settings.

### Extension Settings

| Setting | Values / Type | Default | Description |
|---------|---------------|---------|-------------|
| `verbis.llm.provider` | `gemini` \| `groq` \| `local` | `gemini` | Active LLM provider |
| `verbis.llm.geminiModel` | `string` | `gemini-3.6-flash` | Gemini model tag |
| `verbis.llm.groqModel` | `string` | `llama-3.3-70b-versatile` | Groq model tag |
| `verbis.privacy.enableShield` | `boolean` | `true` | The current cloud generation path does not use this setting |
| `verbis.query.rowLimit` | `number` (`10`–`10000`) | `500` | Maximum rows returned per query |
| `verbis.execution.timeoutSeconds` | `number` | `60` | Query execution timeout in seconds |
| `verbis.execution.readOnlyByDefault` | `boolean` | `true` | Block `INSERT` / `UPDATE` / `DELETE` / `DROP` unless disabled |
| `verbis.backend.startPort` | `number` | `8765` | Starting localhost port for the Python backend |

### Local (Offline) Mode

```bash
# Install Ollama from https://ollama.com, then:
ollama pull sqlcoder
ollama serve
```

Set `verbis.llm.provider` to `local`. No API key is needed.

---

## API Key Behavior

Cloud providers require an API key (`gemini` or `groq`). Keys are stored in the **OS keychain** via VS Code `SecretStorage` — never in `.qmind/`, `config.json`, or plain files on disk. The backend receives the key per request, uses it for that call, and discards it.

You can manage keys in three ways:
- **First-run prompt:** Click **Set API Key** on the welcome notification.
- **Command Palette:** Run `Verbis: Set API Key` or `Verbis: Remove API Key`.
- **Webview panel:** Use the API Keys card in the Verbis panel.

### Existing Key vs. Session-Specific Key

On your first question in a terminal session (when using a cloud provider), Verbis asks how you want to authenticate:
- **Existing configured key:** Use the key stored in VS Code `SecretStorage`.
- **Session-specific key:** Paste a key kept **only in memory** for the active terminal session (discarded on `/reset`, `/exit`, terminal close, or window reload).
- **Manage keys…:** Jump directly to `Verbis: Set API Key`.

Cancelling the prompt aborts the turn so a stored key is never used unexpectedly. `/status` displays the active credential source without exposing the key.

---

## SQL/Database Scope Restriction

Verbis restricts generation to database and SQL tasks using a two-layer guard before generating SQL:

1. **Deterministic pre-filter:** Rejects obvious off-topic requests (jokes, poems, weather, general chat) immediately with zero LLM cost, while fast-pathing clear database questions.
2. **Few-shot LLM classifier:** Handles ambiguous inputs and **fails open** (treats input as database-related on error) so valid queries are not blocked.

Classifications use a 200-entry LRU cache that clears automatically when you set/remove an API key or switch providers.

---

## Commands

| Command | Purpose | Keybinding |
|---------|---------|------------|
| `Verbis: Open Assistant` | Open or focus the assistant terminal | `Ctrl+Shift+Q` / `Cmd+Shift+Q` |
| `Verbis: Run Last Query` | Re-execute the most recent saved query | `Ctrl+Shift+R` / `Cmd+Shift+R` |
| `Verbis: Show Schema & ER Diagram` | Open the schema explorer panel | `Ctrl+Alt+S` / `Cmd+Alt+S` |
| `Verbis: Open Query Tree` | Open the ReactFlow DAG of query history | `Ctrl+Alt+T` / `Cmd+Alt+T` |
| `Verbis: Set API Key` | Set or replace your Gemini / Groq key | — |
| `Verbis: Remove API Key` | Remove stored API keys from the OS keychain | — |
| `Verbis: Add Database Connection` | Add a new database connection | — |
| `Verbis: Edit Database Connection` | Edit an existing connection (prefilled) | — |
| `Verbis: Delete Database Connection` | Remove a Verbis connection (keeps DB intact) | — |
| `Verbis: Select Database Connection` | Quick-pick to switch the active connection | — |
| `Verbis: Reveal Database File` | Reveal a SQLite database file in the OS file manager | — |
| `Verbis: Copy Database Path` | Copy a SQLite database path to the clipboard | — |
| `Verbis: Open Database File` | Open/reveal a SQLite database file | — |
| `Verbis: Recall Query` | Load a saved query into the assistant terminal | — |
| `Verbis: Install / Reinstall Backend` | Manually trigger Python venv installation | — |
| `Verbis: Restart Python Backend` | Restart the FastAPI subprocess | — |
| `Verbis: Run Schema Evolution Robustness Test` | Run EvoSchema perturbation suite | — |
| `Verbis: Open Business Glossary Editor` | Open the business glossary editor | — |

The **Verbis** activity-bar container also provides **Connections**, **Schema**, and **Recent Queries** sidebar views.

---

## Development

```bash
npm run compile          # TypeScript -> out/
npm run watch            # TypeScript (watch)
npm run build:webview    # React webview -> webview/dist/
npm run watch:webview    # webview (watch)
npm run package          # vsce package --no-yarn -> .vsix
```

*(Note: `package.json` also defines `lint` and `test` scripts, though no `.eslintrc*` config or TypeScript `*.test.ts` files are currently present on `main`.)*

Python backend tests:

```bash
cd python_backend
pytest -v
```

### Repository Layout

```text
├── package.json              # Extension manifest
├── src/                      # Extension host (TypeScript)
│   ├── extension.ts          # Activation + command registration
│   ├── BackendManager.ts     # Python subprocess lifecycle
│   ├── assistant/            # AssistantSession (UI-independent controller)
│   ├── terminal/             # Pseudoterminal REPL + terminal lifecycle
│   ├── panels/               # Webview panels (main, schema, query tree)
│   ├── services/             # BackendClient, BackendInstaller, SecretsService, WorkspaceService
│   ├── types/                # Shared TypeScript interfaces
│   └── views/                # Sidebar tree providers
├── webview/                  # React + Vite webview app
└── python_backend/           # FastAPI backend (Python)
    ├── main.py
    ├── config.py
    ├── api/routes/           # /api/generate, /api/execute, /api/schema, ...
    ├── models/               # Pydantic request/response schemas
    ├── services/             # llm_service, intent_service, sql_generator, ...
    └── tests/                # Pytest test suite
```

---

## Troubleshooting

- **"The configured Gemini model '…' is no longer available."** Update `verbis.llm.geminiModel` to `gemini-3.6-flash` (the default) or another currently supported Gemini model.
- **"No valid API key for the selected provider."** Run `Verbis: Set API Key` or provide a session-specific key when prompted.
- **Backend won't start / 404 errors.** Run `Verbis: Restart Python Backend`. If the problem persists, run `Verbis: Install / Reinstall Backend` to rebuild the virtual environment.
- **Off-topic requests are refused.** Expected behavior — Verbis intentionally handles database/SQL tasks only.
- **Local mode produces no response.** Verify `ollama serve` is running and the model is pulled (`ollama pull sqlcoder`).

If you find a bug, [open a GitHub issue](https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/issues/new/choose) and choose **Bug Report**.

---

## Security Model

- **Credentials off disk:** API keys and database passwords are stored in VS Code `SecretStorage` (OS keychain).
- **Per-request LLM keys:** Keys are forwarded in the request body for a single call and never persisted server-side.
- **Loopback only:** The FastAPI backend binds to `127.0.0.1` and rejects non-loopback requests.
- **Read-only by default:** Write and DDL statements (`INSERT`, `UPDATE`, `DELETE`, `DROP`, etc.) are blocked unless `verbis.execution.readOnlyByDefault` is `false`.
- **Execution guardrails:** Configurable row limits (`500` default, up to `10,000`) and query timeouts (`60 s` default).
- **Cloud generation:** Schema context is sent to the configured cloud provider. The current generation path does not use the Privacy Shield helper to anonymize it.
- **Local SQL results:** The backend masks detected sensitive columns before returning results and logs masking events locally.

See [`SECURITY.md`](./SECURITY.md) for vulnerability reporting instructions.

---

## Contributing

Contributions are welcome! Please review [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) before opening an issue or pull request.

## Changelog

Release history is tracked in [`CHANGELOG.md`](./CHANGELOG.md).

## License

MIT — see [`LICENSE`](./LICENSE) for details.
