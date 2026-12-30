# Security Policy

If you find a security issue in `deedglass/scan-action`, please report it privately so we can investigate and ship a fix before disclosure.

## Reporting

- **Email:** `security@deedglass.com`
- **GitHub Private Vulnerability Reporting:** [github.com/deedglass/scan-action/security/advisories/new](https://github.com/deedglass/scan-action/security/advisories/new)

Please avoid opening a public issue, pull request, or discussion for an undisclosed vulnerability.

## What to Include

- Affected workflow configuration, action version/tag, and reproduction steps
- Potential security impact (e.g., command injection, path traversal, checksum verification bypass)
- How you would like to be credited (optional)

## Scope

- Action entrypoint and scripts under `src/` and `checksums/`
- Release checksum verification (`action.yml`)
- GitHub Actions workflow definitions in `.github/workflows/`
