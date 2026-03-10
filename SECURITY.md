# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please **do not** open a public GitHub issue.

Instead, please report it privately by emailing the project maintainer. You can find the contact information in the GitHub profile associated with this repository.

We will acknowledge receipt within 48 hours and will provide a more detailed response within 7 days indicating the next steps.

## API Keys and Secrets

This project uses a `.env` file to store API keys and other secrets. The `.env` file is **excluded from version control** via `.gitignore` and is **never committed** to this repository. Only the `.env.example` template (containing no real credentials) is tracked.

If you believe a secret has been accidentally exposed in this repository's commit history, please report it immediately so it can be revoked and purged.

## Dependencies

This project relies on third-party libraries. We recommend running `pip audit` or using GitHub's Dependabot alerts to stay informed of any known vulnerabilities in dependencies.
