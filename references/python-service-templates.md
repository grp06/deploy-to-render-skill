# Python web service templates (render.yaml)

Each example assumes `render.yaml` is in the repo root and that the service is a web service on the Python runtime.

## Flask

```yaml
services:
  - type: web
    name: example-flask
    runtime: python
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn app:app
```

## FastAPI

```yaml
services:
  - type: web
    name: example-fastapi
    runtime: python
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn main:app --host 0.0.0.0 --port $PORT
```

## Django

```yaml
services:
  - type: web
    name: example-django
    runtime: python
    buildCommand: ./build.sh
    startCommand: python -m gunicorn mysite.asgi:application -k uvicorn.workers.UvicornWorker
```

Replace `app`, `main`, or `mysite` with your module/project name.
