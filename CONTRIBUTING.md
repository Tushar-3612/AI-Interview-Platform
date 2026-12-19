# Contributing to PrepHire

Thank you for helping improve PrepHire. Contributions to accessibility, reliability, documentation, assessment quality, tests and maintainability are welcome.

## Local development

1. Fork the repository if you do not have write access, then clone your copy.
2. Use Node.js 22.x, npm and a local or dedicated development MongoDB database.
3. Install dependencies from the repository root:

   ```bash
   npm install
   npm --prefix frontend install
   ```

4. Copy `.env.example` to `.env` and populate values for your development instance. Use separate test API credentials. Copy `frontend/.env.example` to `frontend/.env` if required.
5. Run the backend with `npm run dev` and the frontend in another terminal with `npm --prefix frontend run dev`.
6. Open http://localhost:5173.

See the [README](README.md) for architecture and setup. Never use production student data, secrets or shared admin accounts.

## Workflow

- Search existing issues before opening a new one.
- For larger changes, discuss the proposed approach in an issue first.
- Branch from updated `main`; examples: `fix/assessment-timer`, `feat/accessibility`, `docs/setup`.
- Keep changes focused; follow existing React and Node.js conventions and avoid unrelated formatting.
- Add or update tests for meaningful behavior changes; use only synthetic fixtures.
- Run `npm --prefix frontend run lint` and `npm --prefix frontend run build` when relevant. Test changed backend routes locally with non-production data; note any checks you could not run.
- Describe the issue, solution, testing, and screenshots (with no personal data) in your pull request. Link related issues.
- Address reviewer feedback and keep the branch current. An invitation to contribute does not guarantee acceptance.

## Data and security

Do not commit credentials, resumes, interview transcripts, exports, logs containing personal information, or assessment records. Simulated examples should be clearly marked. Report vulnerabilities privately using [SECURITY.md](SECURITY.md), not a public issue.

By submitting a contribution, confirm you have the right to submit it under the repository's MIT license and respect the licenses of third-party material.
