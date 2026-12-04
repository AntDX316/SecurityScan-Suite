# SecurityScan-Suite

SecurityScan-Suite brings dependency vulnerabilities, code analysis, secrets in files and Git history, configuration, and license checks into one Docker-based workflow.

Combines Trivy, Grype, Semgrep, and TruffleHog, with optional OWASP ZAP web scanning and a legacy opt-in Clair integration.

Produces searchable HTML, combined JSON, and SARIF reports with deduplication, scanner evidence, baseline comparisons, and severity policies. GitHub Actions checks pull requests and runs weekly scans. See the [detailed project guide](https://github.com/AntDX316/SecurityScan-Suite/blob/a80738869d6b4485a065125cab03ce8907c16a6d/README.md) for the original setup and usage notes.
