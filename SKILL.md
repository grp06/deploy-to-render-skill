---
name: deploying-python-to-render
description: >-
  Configure and deploy Python web apps and React frontends to Render using render.yaml and the Render CLI,
  including dependency setup with uv or pip, React static-site setup, CLI install/login/workspace selection,
  blueprint validation, and triggering deploys from the terminal or CI. Use when a user asks to deploy a
  Python app to Render, deploy a React app on Render, add render.yaml, use Render CLI commands, validate
  render.yaml, or automate Render deploys.
---

# Deploy Python Apps to Render with the Render CLI

## Quick start (interactive)

1. If the Render CLI is missing, install it. Prefer Homebrew on macOS; otherwise use the install script.

```bash
brew update
brew install render
```

```bash
curl -fsSL https://raw.githubusercontent.com/render-oss/cli/refs/heads/main/bin/install.sh | sh
```

2. Authenticate and set the active workspace.

```bash
render login
render workspace set
```

3. Ensure the repo root contains `render.yaml` and define services for both apps.

- `render.yaml` must be in the repo root.
- For Python, use `type: web`, `runtime: python`, `buildCommand`, and `startCommand`.
- For React, use `type: web`, `runtime: static`, `buildCommand`, and `staticPublishPath`.
- Use templates in `references/python-service-templates.md`, `references/react-static-site-templates.md`,
  and `references/fullstack-react-python.md`.
- If the repo is a monorepo, set `rootDir` per service.

4. Validate the blueprint.

```bash
render blueprints validate render.yaml
```

5. Trigger a deploy.

```bash
render services
render deploys create <SERVICE_ID> --wait
```

Repeat for each service (backend and frontend).

6. Review deploys if needed.

```bash
render deploys list <SERVICE_ID>
```

## Dependency setup (uv vs pip)

1. Detect the dependency manager.

- Use uv when the repo has `uv.lock` or a `pyproject.toml` managed by uv.
- Use pip when the repo has `requirements.txt` or a pip-only workflow.

2. Add or verify runtime dependencies for the web service (framework + production server).

- uv: update `pyproject.toml`, then run `uv sync` to update `uv.lock`.
- pip: update `requirements.txt`, then run `pip install -r requirements.txt`.

3. Do not add a Python package named `render` unless the user explicitly confirms the exact package name.
The Render CLI is a separate binary installed outside the Python environment.

## React static site setup

1. Confirm the React build toolchain and output directory.

- Create React App: build command `yarn; yarn build`, publish directory `build`.
- Other React setups: use the repo's build script and output directory.

2. For client-side routing, add a rewrite rule to route all paths to `/index.html`.

3. If the frontend needs the API base URL, use a build-time env var (CRA uses the `REACT_APP_` prefix).

## Non-interactive / CI

1. Authenticate with an API key.

```bash
export RENDER_API_KEY="..."
```

2. Use non-interactive flags and skip confirmations.

```bash
render services --output json --confirm
render deploys create <SERVICE_ID> --wait --output json --confirm
```

## Required inputs to collect

- Repo path or URL for the Python app
- Repo path or rootDir for the React app if it differs from the backend
- Framework and entrypoint (or exact `startCommand`)
- React build command and publish directory
- Render workspace name or ID
- Render service ID to deploy
- Whether auto-deploys are enabled or manual deploys are desired
- Whether the React app needs a client-side routing rewrite

## Guardrails

- If the service does not exist yet, create it in the Render Dashboard or via Blueprint flow before using the CLI to deploy.
- If `render blueprints validate` fails, stop and fix the `render.yaml` errors before deploying.
- If `render login` opens the browser but you cannot authenticate, switch to `RENDER_API_KEY` for automation.
- A React frontend should be a static site (`runtime: static`) with `staticPublishPath` set and optional routes rewrites.
