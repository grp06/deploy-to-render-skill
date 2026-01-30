# React + Python fullstack templates (render.yaml)

Each example assumes `render.yaml` is in the repo root and deploys two services.

## Monorepo (frontend/ + backend/)

```yaml
services:
  - type: web
    name: example-api
    runtime: python
    rootDir: backend
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn app:app

  - type: web
    name: example-web
    runtime: static
    rootDir: frontend
    buildCommand: yarn; yarn build
    staticPublishPath: build
    routes:
      - type: rewrite
        source: /*
        destination: /index.html
```
