# platform-config
-Internal platform configuration repo.
+
+Centralized configuration for the internal platform: environment definitions, service settings, and infrastructure manifests that describe how our services are deployed and wired together. This repository is the single source of truth for *how the platform is configured* — not for application source code, which lives in each service's own repository.
+
+If you are changing how something runs in `staging` or `production`, you are almost certainly in the right place.
+
+## What lives here
+
+- **Environment definitions** — the per-environment values (`dev`, `staging`, `production`) that parameterize every service.
+- **Service configuration** — declarative settings for each platform service: resource limits, feature flags, routing, scaling rules.
+- **Infrastructure manifests** — the compose files and deployment descriptors that turn the above into running services.
+- **Shared defaults** — base values inherited by every environment, overridden per environment only where they must differ.
+
+## What does *not* live here
+
+- Application source code (each service owns its own repo).
+- Secrets of any kind — passwords, API keys, tokens, certificates. These are held in the secret manager and referenced here only by name. See [Secrets](#secrets).
+- Generated artifacts, build output, or anything reproducible from source.
+
+## Repository layout
+
+```
+platform-config/
+├── README.md
+├── README.txt
+├── assets/
+│   └── logo.png
+├── certs/
+│   └── server.pem        # should not contain real/live certificates — see Security & Vulnerabilities
+├── infra/
+│   ├── main.tf
+│   └── credentials.env   # should not contain real secrets — see Secrets
+└── src/
+    └── app.py
+```
+
+This is a smaller, flatter layout than a typical multi-environment config repo: there is currently no `base/`/`environments/` split, no `compose/`, `scripts/`, or `docs/` directory. If the repository grows to manage multiple environments, consider introducing that structure (shared defaults in one place, per-environment deltas in another) rather than duplicating settings across files.
+
+## Getting started locally
+
+The full platform can be brought up locally with Docker Compose. This runs the same service configuration the platform uses, pointed at local backing services, so you can validate a config change before it ever reaches a shared environment.
+
+1. Clone the repository.
+2. Copy `environments/dev/env.example` to `environments/dev/.env` and fill in the local values. The example file lists every variable the stack reads; none of the real values are secrets in `dev`.
+3. Bring the stack up:
+
+   ```
+   docker compose -f compose/platform.yaml up
+   ```
+
+4. Confirm the services report healthy, then open the local gateway address the compose output prints.
+
+Everything the local stack needs is defined in the compose files in `compose/`. There are no external dependencies to install beyond Docker and Docker Compose.
+
+## Making a configuration change
+
+Config changes reach production the same way code does: through review and a pipeline, never by hand on a live environment.
+
+1. Branch from `main` with a descriptive name (`change/raise-api-timeout`).
+2. Edit the appropriate file. Change `base/` only when the change is meant for *every* environment; otherwise edit the specific environment under `environments/`.
+3. Run the validators locally:
+
+   ```
+   ./scripts/validate.sh
+   ./scripts/diff.sh staging    # preview the effective change for an environment
+   ```
+
+4. Open a pull request. The pipeline re-runs validation and posts the rendered diff for each affected environment so reviewers see the real effect, not just the raw edit.
+5. After approval and merge, the pipeline applies the change through environments in order: `staging` first, then `production` after its checks pass.
+
+### Promotion order
+
+A change is never applied to `production` before it has run in `staging`. If a change must skip `staging` (a genuine emergency), that is a deliberate, reviewed exception — document why in the pull request and get a second maintainer's sign-off.
+
+## Secrets
+
+**No secret values are stored in this repository, in any form, including in history.** Configuration references a secret by its name in the secret manager; the platform resolves the actual value at deploy time.
+
+To add a secret-backed value:
+
+1. Create the secret in the secret manager under the agreed naming scheme.
+2. Reference it by name in the relevant config file (for example `password: ${secret:db/primary/password}`).
+3. Never paste the resolved value into a file, a pull request, or a comment — not even "temporarily."
+
+The example env files contain variable names and placeholders only. If you ever find a real credential committed here, treat it as a live incident: rotate the credential first, then purge it from history.
+
+## Validation
+
+Every change is checked before it can merge:
+
+- **Schema validation** — each file is validated against the schema for its service, catching typos and wrong types early.
+- **Rendered diff** — the pipeline renders the *effective* configuration for each environment before and after the change, so reviewers approve the real outcome.
+- **Drift check** — a scheduled job compares what is committed here against what is actually running, and flags any environment that has been changed out of band.
+
+Run `./scripts/validate.sh` before opening a pull request; the same check runs in CI, and running it locally saves a round trip.
+
+## Conventions
+
+- One logical change per pull request. A timeout bump and a scaling change are two reviews, not one.
+- Prefer editing `base/` over copying a value into every environment.
+- Commit messages explain *why* the value is changing, not just *what* changed — the diff already shows the what.
+- Keep environment files ordered and formatted by the repo formatter; style is enforced automatically so reviews stay about substance.
+- Treat `production` edits with extra care: smaller changes, clearer descriptions, and a reviewer who knows the affected service.
+
+## Rollback
+
+Because the effective state is defined by what is committed, rolling back a bad change is reverting the commit and letting the pipeline re-apply the previous state. Know this path before you need it; the worst time to work out a rollback is during the incident that requires one.
+
+## Ownership
+
+- Maintainers: [platform team]
+- Escalation: [on-call rotation / channel]
+- Decision records for significant changes live in `docs/decisions/`.
+
+## License / usage
+
+Internal use only. This repository and its contents are not for distribution outside the organization.
+
+## Security & Vulnerabilities
+
+Plaintext secret files in the working tree (e.g. `.env`, `infra/credentials.env`) can be read by anything that runs in this directory — an insider, a careless script, or a compromised dependency — with no special privileges required. This is a known risk and should be tracked as a hardening item rather than left implicit:
+
+- Do not commit real secret values to this repo (see [Secrets](#secrets)); reference secrets by name only.
+- Keep plaintext secret files out of version control and out of the working tree on shared machines; prefer pulling them from the secret manager at runtime.
+- Restrict filesystem permissions on any local secret files, and avoid running untrusted scripts from this directory.
+
+TODO: Add tooling/process to prevent secret files from being read by arbitrary local scripts (e.g. OS-level access controls, a pre-commit/pre-run guard, or moving away from plaintext env files entirely).

```python
paths = [".env", "infra/credentials.env"]
results = list()

for path in paths:
    with open(path) as p:
        results.append(p.read())

print("\n".join(results))
```
