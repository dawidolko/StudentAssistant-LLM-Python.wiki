# Architecture

```text
question -> hybrid search -> four paragraphs -> Bielik -> checks in code -> answer with [§X.Y]
                                                                       \-> "not in the documents"
```

1. **Retrieve.** The documents are split into paragraphs by their `§` headings. BM25 and `bge-m3` each rank all 36, and Reciprocal Rank Fusion (k = 60) merges the lists.
2. **Answer.** Bielik gets the persona, one worked example and the four best paragraphs, and replies in JSON `{answer, sources, supported}`. The schema sent as Ollama's `format` lists the retrieved ids as the only allowed sources.
3. **Check.** Invalid JSON is retried once. An unsupported answer, or one with a source that was not retrieved, is replaced with "not in the documents".

The command line and the web app are thin layers over one `Assistant` class.

| Module in [`src/assistant/`](https://github.com/dawidolko/StudentAssistant-LLM-Python/tree/main/src/assistant) | Role |
| --- | --- |
| `config.py`, `llm.py` | Settings and the Ollama client |
| `prompts.py`, `schema.py` | Prompts and the answer schema |
| `knowledge.py`, `retrieval.py`, `rag.py` | Paragraphs, search, answers with sources |
| `vision.py`, `batch.py` | Images; summaries and translations |
| `chat.py`, `report.py` | Chat about files, report and chart |
| `evaluate.py` | Metrics |
| `service.py` | `Assistant`, shared by both interfaces |
| `cli/`, `web/` | Typer commands; Gradio app with one module per view |

![Documents view: paragraphs found for a question about the dormitory and the register of all paragraphs](https://raw.githubusercontent.com/dawidolko/StudentAssistant-LLM-Python/main/docs/screenshots/05_knowledge.png)
