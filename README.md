# freshorama/ci

Dedicated public GitHub Actions runner repository for Freshorama private repositories.

## Security & Architecture
- **Why public**: Private repositories in `freshorama/` have exhausted GitHub Actions minutes; public repositories run GitHub Actions workflows without minute caps.
- **No secrets or proprietary code committed**: Only workflow definitions live here. Secrets are stored exclusively in GitHub Actions repository secrets.
- **`workflow_dispatch` only**: Workflows cannot be triggered by external pull requests or forks.
- **Least-privilege ephemeral tokens**: Each job mints short-lived GitHub App installation tokens via `FRESHORAMA_APP_ID` + `FRESHORAMA_APP_PRIVATE_KEY`, checks out `freshorama/admin-client` and `freshorama/website` with `persist-credentials: false`, and publishes releases + assets directly to `freshorama/admin-client`.

## Workflows
- `build-admin.yml`: Runs the full Django Postgres test suite + Vitest + CSP gate, stamps the Freshorama brand, builds web / Windows NSIS / split Android release APKs (`arm64-v8a`, `armeabi-v7a` <= 50 MiB) / Linux CLI / MCP server / Emacs package, and publishes assets + `SHA256SUMS.txt` to `freshorama/admin-client` Releases.
- `deploy-website.yml`: Deploys `freshorama/website` (`what`: `site` or `server`). The main site and the backend only take `ai/main`; any other branch goes to the separate preview Worker. Build output is not printed, because these logs are public.
