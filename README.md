# OpenClaw Governance Scan Results

Full governance scan of the entire public OpenClaw skill corpus using [Saturnday](https://github.com/honouralexwill/saturnday).

## Summary

| Metric | Value |
|--------|-------|
| Skills scanned | 23,794 |
| Skills with code | 10,551 |
| Total findings | 401,052 |
| Finding types | 83 |
| Scan failures | 4 (0.017%) |
| Duration | 3 hours 22 minutes |
| Scanner | Saturnday v0.3.10 |
| Date | 2026-03-23 |

## What Saturnday checked

Saturnday ran its full 50+ check governance engine across Python, TypeScript, JavaScript, and shell files in every skill directory. The checks include:

- **19 Python security checks** — SQL injection, auth bypass, CSRF, XSS, hardcoded secrets, WebSocket auth, OAuth, token handling, rate limiting, IDOR, user enumeration, cookie security
- **19 TypeScript security checks** — same checks adapted for TypeScript/JavaScript
- **17 quality checks** — syntax, dependencies, dead code, test quality, project hygiene, placeholders, typosquat detection
- **AI-specific checks** — hallucinated imports, no-assert tests, tautological assertions, dead code (cross-file)
- **2 expansion pack checks** — frontend secret exposure, payment secret frontend

## Top findings

| Finding | Count |
|---------|------:|
| missing_type_hint | 117,131 |
| import_check | 106,748 |
| package_not_importable | 43,517 |
| declared_not_installed | 21,704 |
| dependency_declaration | 18,048 |
| readme_missing_section | 11,195 |
| missing_license | 10,369 |
| missing_readme | 6,763 |
| python_version_compat | 6,577 |
| dead_code | 5,993 |
| test_no_assert | 4,846 |
| sql_string_building | 3,410 |
| route_no_auth | 1,709 |
| hardcoded_secret | 101 |
| hallucinated_import | 37 |
| private_key | 23 |

## Files in this repo

| File | Size | Description |
|------|------|-------------|
| `report.json` | 2.5 KB | Summary with findings count per category |
| `findings.jsonl` | 75 MB | Every individual finding — one JSON object per line |
| `OPENCLAW_CORPUS_SCAN_REPORT.md` | 12 KB | Detailed report with analysis and methodology |

## findings.jsonl format

One JSON object per line:

```json
{"skill": "owner/name", "check": "sql_injection", "kind": "sql_string_building", "file": "app.py", "detail": "SQL query built with string formatting. Use parameterized queries instead."}
```

## How to reproduce this scan

```bash
pip install saturnday

# Clone the OpenClaw skills corpus
git clone https://github.com/openclaw/skills.git

# Run the full scan
saturnday scan --openclaw ./skills --output ./results --format both
```

## Full report

- [Detailed report (in this repo)](OPENCLAW_CORPUS_SCAN_REPORT.md)
- [Medium article](https://medium.com/@onur.aydogan2/we-scanned-23-794-openclaw-skills-here-is-what-the-full-governance-scan-found-d4bc6ef96860)

## About Saturnday

Saturnday is an open source runtime governance layer for AI coding agents. It governs AI-built software from brief to plan to build to check to repair to evidence.

- Website: [saturnday.dev](https://www.saturnday.dev)
- GitHub: [github.com/honouralexwill/saturnday](https://github.com/honouralexwill/saturnday)
- PyPI: [pypi.org/project/saturnday](https://pypi.org/project/saturnday/)
- ClawHub: [clawhub.ai/skills/saturnday](https://clawhub.ai/skills/saturnday)

## License

MIT — Waynestark Enterprises Limited
