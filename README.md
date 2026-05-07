# Vendease Handover Documentation

This repository builds the engineering handover site at **https://vendease.github.io/vendease-docs/**.

It is the home for handover-quality documentation across every Vendease backend, integration, and Odoo customisation currently in scope.

## Layout

```
vendease-docs/
├── .github/workflows/deploy.yml  Builds + publishes to GitHub Pages on push to main.
├── mkdocs.yml                    MkDocs Material config + nav.
├── index.md                      Landing page.
├── requirements.txt              Python build deps.
├── README.md                     This file.
├── .gitignore                    Excludes _site/ build output.
├── templates/
│   └── source-repo-deploy-docs.template.yml
│                                 Optional template that other source repos
│                                 can drop into their own .github/workflows/
│                                 if they want their own docs/ folder synced
│                                 into this repo on staging merges.
└── <project>/PROJECT_OVERVIEW.md
                                  One folder per Vendease repository in scope.
                                  Each contains the project's handover doc plus
                                  any supplementary pages
                                  (e.g. Odoo/RUNBOOK.md,
                                  discover_fresh/TIMELINE.md).
```

## How publishing works

1. The build workflow `.github/workflows/deploy.yml` triggers on push to `main` (and supports manual `workflow_dispatch` runs).
2. The workflow installs MkDocs Material, runs `mkdocs build --strict --site-dir _site`, then uploads the result to GitHub Pages via `actions/deploy-pages@v4`.
3. GitHub Pages serves the published site at `https://vendease.github.io/vendease-docs/`.

## One-time setup (admin)

1. In repo settings → **Pages**, set the **Source** to **GitHub Actions**. Without this, the deploy step fails with a configuration error on the first run.
2. The first push to `main` triggers the publish.

## Adding a new project section

1. Create a new folder named after the source repository (e.g. `new-service/`).
2. Add a `PROJECT_OVERVIEW.md` following the six-section skeleton documented under [Style](#style).
3. Open `mkdocs.yml` and add an entry to the appropriate group in the `nav:` block.
4. Open a PR. When it merges to `main`, the deploy workflow rebuilds and publishes.

## Updating an existing section

Two paths:

- **Edit in place.** From the published site, click the pencil icon in the top right of any page to edit the source Markdown directly on GitHub. Open a PR; the deploy workflow takes over once it lands on `main`.
- **Sync from another source repo.** If a project's documentation should be owned by *its* repo rather than this one, copy `templates/source-repo-deploy-docs.template.yml` into that repo's `.github/workflows/deploy-docs.yml`, set the `PROJECT_DIR` env var to the matching folder name here (e.g. `wms`, `vendease-payments-backend`), and configure the `HANDOVER_DOCS_TOKEN` org secret. Pushes to that repo's `staging` branch will then sync its `docs/` subtree into the matching folder here, which triggers the publish.

## Local preview

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>.

## Style

Each `PROJECT_OVERVIEW.md` follows the same six-section skeleton. Keep the headings; the consistency is what makes the site readable across multiple repositories.

1. **Overview** — what the service is, what it owns, who its users are.
2. **Architecture & Technology** — runtime, frameworks, persistence, queues, observability.
3. **How It Fits With Other Systems** — inbound surfaces, outbound integrations, message bus position, system-of-record claims.
4. **Repository Layout** — directory-by-directory tour with one-line descriptions.
5. **Running, Building & Deploying** — local setup, npm/yarn scripts, Docker, CI/CD, env vars.
6. **Operational Notes & Risks** — known production gotchas, follow-ups, version-EOL warnings, security notes.

Avoid:
- Live secrets, deploy keys, or `.env` values.
- Day-to-day ticket numbers or Slack threads (those decay; this site should not).
- Tutorials for general-purpose tools (NestJS, Express, Sequelize, Odoo); link to the upstream docs instead.
