# Security Policy

## Supported Versions
| Version | Supported |
|---------|-----------|
| `main` | ✅ |
| `develop` | ✅ |
| Older | ❌ |

## Reporting
**Do not open public issues for security vulnerabilities.**
Email: imranali.mohammed@cotiviti.com
Response within 48 hours, fix timeline within 7 days.

## Security Controls
| Control | Implementation |
|---------|---------------|
| API key | `ANTHROPIC_API_KEY` env var only — never hardcoded |
| Prompt injection | Input sanitisation before sending to Claude |
| KB data | `kb_data/` excluded from version control |
| SSL | Verification always enabled |
