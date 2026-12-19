# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately to the project maintainer at tusharnagare2006@gmail.com. If GitHub private vulnerability reporting is enabled, you can also use the repository's Security tab. Do not publish credentials, exploit details, personal data or sensitive screenshots in public issues and pull requests.

Include the affected component and version or commit, a description, impact, and minimal reproduction steps using synthetic data. Do not access other users' records or disrupt the deployed service. Coordinate any public disclosure with the maintainer.

## Safe development

- Keep populated environment files, API keys and database credentials out of version control.
- Use unique secrets for each environment and least-privilege database accounts.
- Do not place private credentials in frontend build variables.
- Use synthetic student records; do not publish resumes, transcripts, or generated reports.
- If a secret is accidentally committed, revoke or rotate it immediately. Removing a file in a later commit does not remove it from Git history.
- Review export directories, Git history and deployment environments before sharing the repository.

The current development branch is the focus for security maintenance; there is no formal supported-version or response-time guarantee.
