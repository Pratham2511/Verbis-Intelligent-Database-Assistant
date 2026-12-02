## Summary

<!-- Briefly describe what this PR changes and why. -->

Related issue: <!-- e.g. Fixes #123 or N/A -->

## Type of Change

- [ ] Bug fix (non-breaking change addressing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature causing existing behavior to change)
- [ ] Documentation / community standards update

## Affected Areas

- [ ] Extension host (`src/`)
- [ ] Python backend (`python_backend/`)
- [ ] Webview (`webview/`)
- [ ] Documentation / repository config (`README.md`, `.github/`, etc.)

## Verification & Checks

Please mark only checks you actually ran after your final edit:

- [ ] `npm run compile` (TypeScript extension host)
- [ ] `cd webview && npm run build` (React webview bundle)
- [ ] `cd python_backend && pytest -v` (Python backend test suite)
- [ ] Tested manually in VS Code Extension Development Host (`F5`)

## Checklist

- [ ] My changes follow the project guidelines in [CONTRIBUTING.md](https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/blob/main/CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](https://github.com/Pratham2511/Verbis-Intelligent-Database-Assistant/blob/main/CODE_OF_CONDUCT.md).
- [ ] No API keys, database passwords, `.qmind/priv_map.enc`, `.qmind/*.log`, or local machine paths are included in the diff.
- [ ] Relevant documentation (`README.md`, `CHANGELOG.md`, or inline comments) is updated if user-facing behavior changed.
