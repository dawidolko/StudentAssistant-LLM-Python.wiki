# Getting Started

You need about 11 GB of disk for the models and 16 GB of memory; Bielik 11B alone takes about 8 GB. Every step is described in [`docs/setup.md`](https://github.com/dawidolko/StudentAssistant-LLM-Python/blob/main/docs/setup.md).

## Run with Docker

```bash
git clone https://github.com/dawidolko/StudentAssistant-LLM-Python.git
cd StudentAssistant-LLM-Python
docker compose -f .tools/docker/docker-compose.yml up --build
```

This starts Ollama, pulls the three models on the first run (about 11 GB) and serves the app at http://localhost:7880. `start.bat` on Windows does the same and waits until the app answers.

On a Mac, Docker cannot use the Apple GPU. Install [Ollama](https://ollama.com/download) natively and run `./start.sh`; only the app then runs in a container:

```bash
OLLAMA_HOST=http://host.docker.internal:11434 \
  docker compose -f .tools/docker/docker-compose.yml up --build --no-deps app
```

## Run on the host

Python 3.11 or newer and Ollama:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
ollama pull hf.co/speakleash/Bielik-11B-v3.0-Instruct-GGUF:Q4_K_M
ollama pull gemma3:4b && ollama pull bge-m3
assistant check
```

## Commands

| Command | What it does |
| --- | --- |
| `assistant check` | Checks the connection to Ollama and the three models |
| `assistant ask "question" [--mode rag\|plain]` | One answer from the documents, or from the model alone |
| `assistant talk` | Console chat that keeps the history |
| `assistant image FILE -q "question"` | Reads an image, then answers |
| `assistant batch data/documents -o out/batch` | Summaries and translations of a folder |
| `assistant chat data/documents` | Chat about files with `/report`, `/chart`, `/save` |
| `assistant knowledge --query "..."` | Searches the paragraphs |
| `assistant evaluate` | Scores the retrievers and both variants |
| `assistant web` | The web app |

## Tests

```bash
pytest            # a fake model, no Ollama needed
ruff check .
```
