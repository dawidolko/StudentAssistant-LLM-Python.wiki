# Student Assistant

![Student Assistant: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/StudentAssistant-LLM-Python/images/banner.jpg)

A student assistant in Polish on Bielik 11B. It answers questions about exams, grants and the dormitory from the documents of a (fictional) university and names the paragraph every answer comes from. When no paragraph supports an answer, it says so instead of inventing one.

It is a team project of the *Introduction to Large Language Models* course. Everything runs locally in Ollama with no paid API. There is no hosted demo; the web app runs on your machine on port 7880. Screenshots are in [`docs/screenshots/`](https://github.com/dawidolko/StudentAssistant-LLM-Python/tree/main/docs/screenshots).

## Features

- Answers from 36 paragraphs of four documents, with the paragraph in brackets (`[§3.2]`)
- Hybrid search: BM25 on Polish word stems and `bge-m3` embeddings, joined with Reciprocal Rank Fusion
- Checks in code: an answer without a source, or one that cites a paragraph that was not retrieved, is withheld
- Photos and scans: `gemma3:4b` writes out the text, Bielik answers the question about it
- A folder of notes in, summaries and PL ↔ EN translations out, with a `summary.csv`
- Chat about uploaded text files, with a `.txt` report and an `.svg` chart
- An evaluation on 32 labelled questions, with and without the documents
- A command line (Typer, Rich) and a web app (Gradio) with six views, Polish and English, light and dark

![The Ask view: a conversation with numbered footnotes under each answer and the cited paragraph of the grant rules unfolded under Sources](https://raw.githubusercontent.com/dawidolko/StudentAssistant-LLM-Python/main/docs/screenshots/01_ask.png)

![Image view: the text read from a grant poster and the answer about the amount and the deadline](https://raw.githubusercontent.com/dawidolko/StudentAssistant-LLM-Python/main/docs/screenshots/02_image.png)

## Results

| Variant | Facts correct | Right paragraph | Declined out of scope |
| --- | --- | --- | --- |
| Bielik alone | 0.393 | – | 0.250 |
| Bielik with the documents | 1.000 | 1.000 | 1.000 |

The documents and the questions were written together for this project, so these numbers are optimistic. Every answer of both runs is in [`examples/evaluation/`](https://github.com/dawidolko/StudentAssistant-LLM-Python/tree/main/examples/evaluation).

![Evaluation view: the chart and the tables of the last run](https://raw.githubusercontent.com/dawidolko/StudentAssistant-LLM-Python/main/docs/screenshots/06_evaluation.png)

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Deployment|Deployment]]
- [[FAQ|FAQ]]
- [[Support|Support]]

Licence: [MIT](https://github.com/dawidolko/StudentAssistant-LLM-Python/blob/main/LICENSE)
