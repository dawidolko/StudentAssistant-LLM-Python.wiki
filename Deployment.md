# Deployment

The project runs on your own machine. There is no hosted instance. Docker Compose is the packaged way to run it.

## Docker Compose

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/StudentAssistant-LLM-Python/blob/main/.tools/docker/docker-compose.yml) defines three services:

| Service | What it does |
| --- | --- |
| `ollama` | `ollama/ollama:0.32.6`, models kept in a volume, health check with `ollama list` |
| `models` | One-off container that pulls the models, then exits |
| `app` | Built from [`.tools/docker/Dockerfile`](https://github.com/dawidolko/StudentAssistant-LLM-Python/blob/main/.tools/docker/Dockerfile) (`python:3.12-slim`, non-root user), runs `assistant web --host 0.0.0.0 --port 7880`, mounts `out/` for results |

The app port is published on `127.0.0.1:7880`. The web app has no login, so set `APP_BIND=0.0.0.0` only behind a reverse proxy that asks for a password. Ollama is never published outside the Compose network.

## Environment variables

| Name | Purpose |
| --- | --- |
| `OLLAMA_HOST` | Address of Ollama |
| `CHAT_MODEL` | Model that answers (Bielik 11B v3.0) |
| `VISION_MODEL` | Model that reads images (`gemma3:4b`) |
| `EMBED_MODEL` | Embeddings for search (`bge-m3`) |
| `APP_BIND` | Address the app port is published on (default `127.0.0.1`) |
| `APP_PORT` | Host port of the web app (default `7880`) |
| `OLLAMA_DATA` | Volume or path for the Ollama models (default volume `ollama`) |

No secrets or API keys are needed.
