# React static site templates (render.yaml)

Each example assumes `render.yaml` is in the repo root and the frontend is deployed as a static site.

## Create React App (repo root)

```yaml
services:
  - type: web
    name: example-react
    runtime: static
    buildCommand: yarn; yarn build
    staticPublishPath: build
    routes:
      - type: rewrite
        source: /*
        destination: /index.html
```

## Create React App (monorepo frontend/)

```yaml
services:
  - type: web
    name: example-react
    runtime: static
    rootDir: frontend
    buildCommand: yarn; yarn build
    staticPublishPath: build
    routes:
      - type: rewrite
        source: /*
        destination: /index.html
```
