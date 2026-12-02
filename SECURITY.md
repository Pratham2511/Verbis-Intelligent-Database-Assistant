# Security Policy

## Supported Versions

Security updates and fixes are applied to the current release line on `main`:

| Version | Supported |
|---------|-----------|
| `1.4.x` | :white_check_mark: Supported |
| `< 1.4.0` | :x: Not supported — please upgrade to `1.4.x` |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Open [GitHub Security Advisories](https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/security/advisories) and select **Report a vulnerability** to send a private report to the maintainer.

When submitting a report, please include as much of the following as possible:

- A clear description of the vulnerability and its potential impact
- Affected Verbis version, VS Code version, Python version, and operating system
- Step-by-step reproduction instructions or a minimal proof of concept
- Any suggested remediation or mitigation, if known

### What to Expect

The maintainer reviews private security reports on a best-effort basis, will acknowledge valid reports, and will coordinate remediation and disclosure once a fix is verified. Please allow reasonable time to investigate and address the issue before any public disclosure.

## Security Model & Scope

Verbis is designed around local-first execution and strict credential isolation:

- **Credential storage:** LLM API keys and database passwords are stored in the OS keychain via VS Code `SecretStorage` (`src/services/SecretsService.ts`) and are not written to `.qmind/` configuration files on disk.
- **Per-request LLM keys:** Cloud LLM keys are forwarded per request to the local backend and discarded after the call. Session-only keys are kept in memory only and cleared when the assistant terminal closes or resets.
- **Loopback-only backend:** The Python FastAPI backend (`python_backend/main.py`) binds to `127.0.0.1` and rejects non-loopback requests.
- **Read-only execution by default:** `verbis.execution.readOnlyByDefault` is `true` by default, blocking write/DDL statements (`INSERT`, `UPDATE`, `DELETE`, `DROP`, etc.) across multi-statement scripts unless explicitly disabled by the user.
- **Cloud generation:** Verbis sends schema context to the configured cloud provider. The current generation path does not use the Privacy Shield helper or the `verbis.privacy.enableShield` setting.
- **Local SQL results:** The backend masks detected sensitive columns before returning results and logs masking events locally (`python_backend/services/pii_service.py`).

### In Scope

- The VS Code extension host (`src/`)
- The local Python FastAPI backend (`python_backend/`)
- The React webview (`webview/`)
- Credential handling, SQL validation, localhost enforcement, Privacy Shield, and PII masking logic

### Out of Scope

- Vulnerabilities in third-party LLM APIs (Google Gemini, Groq) or user-hosted Ollama instances
- Vulnerabilities in external database engines or user-managed network configurations
- Issues requiring physical access to an unlocked user workstation or OS keychain
