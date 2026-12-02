# Contributing to Verbis

Thank you for your interest in contributing to **Verbis — Intelligent Database Assistant**!

By participating in this project, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

## Ways to Contribute

- For a bug, [open a GitHub issue](https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/issues/new/choose) and choose **Bug Report**. Include your Verbis version, VS Code version, OS, database backend, and LLM provider. Never paste API keys or database passwords.
- **Request a feature:** Open a [Feature Request](./.github/ISSUE_TEMPLATE/feature_request.yml) describing the problem and proposed workflow.
- Follow [the security policy](./SECURITY.md) to report a vulnerability privately.
- **Submit a pull request:** Fork the repository, create a focused branch off `main`, run the checks below, and fill out the [Pull Request template](./.github/PULL_REQUEST_TEMPLATE.md).

## Development Setup & Workflow

Prerequisites: **Node.js 20+**, **Python 3.11+** (or `3.9+` minimum for the auto-installer), and **VS Code 1.85+**.

```bash
git clone https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant.git
cd Verbis-Intelligent-Database-Assistant

npm install
cd webview && npm install && cd ..
cd python_backend && pip install -r requirements.txt && cd ..
```

Run the three processes during active development:

```bash
# Terminal 1: Watch TypeScript (extension host)
cd Verbis-Intelligent-Database-Assistant
npm run watch

# Terminal 2: Watch React webview (Vite)
cd webview
npm run dev

# Terminal 3: Run Python backend directly (for debugging)
cd python_backend
python main.py --port 8765 --workspace /path/to/test/workspace

# Launch VS Code with Extension Development Host
code --extensionDevelopmentPath=$(pwd)
```

### Verification Commands

Before opening a pull request, run the relevant checks and report only what you actually ran:

```bash
npm run compile                       # TypeScript extension host -> out/
cd webview && npm run build && cd ..  # React webview -> webview/dist/
cd python_backend && pytest -v        # Python backend tests
```

*(Note: `package.json` also declares `lint` and `test` scripts, though no `.eslintrc*` config or TypeScript `*.test.ts` files are currently present on `main`.)*

---

## Developer Notes

### Debugging the Python Backend

The backend logs to `stderr` (visible in the VS Code Output panel → **Verbis** channel).
For verbose logs:

```bash
python main.py --port 8765 --workspace . --log-level DEBUG
```

Common debug commands:

```bash
# Health check
curl http://127.0.0.1:8765/api/health

# Trigger robustness test from CLI
curl -X POST http://127.0.0.1:8765/api/robustness \
  -H 'Content-Type: application/json' \
  -d @sample-robustness-payload.json
```

### Adding a New Service

1. Create `python_backend/services/<your_service>.py`.
2. Register it in `python_backend/api/dependencies.py` (`init_app_state()`).
3. Add a route in `python_backend/api/routes/<your_route>.py` if user-facing.
4. Register the router in `python_backend/main.py`.
5. If new types are needed, add them to both:
   - `src/types/index.ts` (TypeScript)
   - `python_backend/models/requests.py` (Pydantic)
6. Add the matching component UI in `webview/src/components/` if interactive.

### Privacy Shield Helper

`python_backend/services/privacy_shield.py` derives the AES-256-GCM key for
`.qmind/priv_map.enc` from the `QM_PRIVMAP_SALT` environment variable. The
helper uses a fixed development fallback when the variable is unset. The
extension does not supply a per-profile salt.

Changing `QM_PRIVMAP_SALT` changes the key used to read and write the map.
The helper cannot decrypt entries written with the previous key and does
not reset or rebuild the file. The current cloud generation path does not
call this helper.

### Testing PII Masking

To verify PII masking works end-to-end:

1. Configure a connection to a database with PII columns (e.g., `employees.ssn`).
2. Run any query that returns the PII column.
3. Verify the result grid shows `XXX-XX-XXXX` instead of real SSNs.
4. Check `.qmind/pii_audit.log` for the audit trail entry.

To customize masking rules, edit `.qmind/pii_rules.json`:

```json
{
  "email": { "pattern": "^[\\w.+-]+@[\\w.-]+\\.[a-z]{2,}$", "mask": "xxx@xxx.com" },
  "phone": { "pattern": "^\\+?\\d{10,15}$", "mask": "XXX-XXX-XXXX" },
  "ssn":   { "pattern": "^\\d{3}-?\\d{2}-?\\d{4}$", "mask": "XXX-XX-XXXX" }
}
```

### Plan Similarity (APTED)

The plan similarity engine checks for the `apted` Python package
(`pip install apted`). If `apted` is unavailable, `optimizer_service.py` logs
`apted not installed — plan similarity disabled.` and skips
`_find_similar_plan_hint` (when `apted` is available, `_find_similar_plan_hint`
uses `_similarity_ratio` to score normalized historical SQL).
