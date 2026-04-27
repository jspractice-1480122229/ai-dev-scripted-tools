# ai-dev-scripted-tools

![banner](banner.png)

A suite of bash scripts that wire local [Ollama](https://ollama.com) models into your dev workflow — AI-powered code review, commit messages, PR summaries, image description, README generation, and document Q&A. No cloud APIs. No keys. Runs entirely on your local hardware.
#### Inspiration from the cloud-friendlier [AI-Dev-Scripts](https://github.com/ikramhasan/AI-Dev-Scripts) project by [Ikramul Hasan](https://github.com/ikramhasan). Thanks!
---

## Scripts

| Script | What it does | Default model |
|---|---|---|
| `ai_review` | Code review for file patterns (`*.py`, `*.js`, etc.) | `qwen2.5-coder:7b` |
| `ai_commit` | Conventional commit message from staged diff | `qwen2.5-coder:7b` |
| `ai_pr` | Review a GitHub PR by URL or number | `qwen2.5-coder:7b` |
| `ai_describe` | Describe an image using a local vision model | `qwen3.5:4b` |
| `ai_readme` | Generate a README for the current/specified dir | `qwen2.5-coder:3b` |
| `ai_chat` | RAG Q&A over a local file (md, pdf) or URL | `qwen3:8b` |

---

## Prerequisites

- [Ollama](https://ollama.com) running locally
- The models listed above pulled via `ollama pull <model>`
- `jq` and `curl` (required by the bash scripts)
- Python 3.11+ (required by `ai_chat`)
- [uv](https://github.com/astral-sh/uv) (recommended for Python env management)
- `gh` CLI (required by `ai_pr`)

---

## Installation

```bash
git clone https://github.com/jspractice-1480122229/ai-dev-scripted-tools.git
cd ai-dev-scripted-tools
chmod +x ai_chat ai_commit ai_describe ai_pr ai_readme ai_review
```

Pull the models you need:

```bash
ollama pull qwen2.5-coder:7b
ollama pull qwen3.5:4b
ollama pull qwen2.5-coder:3b
ollama pull qwen3:8b
```

### Python backend (ai_chat only)

```bash
uv venv --python 3,12 --seed
uv pip install langchain \
               langchain-community \
               langchain-text-splitters \
               chromadb \
               gpt4all \
               pypdf \
               unstructured
```

---

## OLLAMA_HOST

All scripts respect the `OLLAMA_HOST` environment variable. Default is `http://127.0.0.1:11434`.

```bash
# Use a specific instance
OLLAMA_HOST=http://127.0.0.1:11435 ./ai_review *.py
```

If you're running a split GPU/CPU Ollama setup (separate instances on different ports), set `OLLAMA_HOST` accordingly before calling any script, or export it in your shell config.

> **Split setup:** A companion project (`ollama-split`) handles segregating models across GPU and CPU Ollama instances via hardlinks and separate systemd services. Documentation forthcoming.

---

## Usage

### ai_review
```bash
./ai_review *.py *.js
```
Outputs a markdown report per file with AI feedback on code quality, suggestions, and best practices.

### ai_commit
```bash
git add -p
./ai_commit
```
Reads your staged diff and generates a conventional commit message. Truncates diffs over 8000 chars automatically.

### ai_pr
```bash
./ai_pr <pr_url_or_number>
./ai_pr <pr_url_or_number> -m qwen3:8b   # override model
```

### ai_describe
```bash
./ai_describe                    # interactive file picker
./ai_describe path/to/image.png  # direct
```

### ai_readme
```bash
./ai_readme           # current directory
./ai_readme ./myproject
```

### ai_chat
```bash
./ai_chat -t md  -f ./notes.md      -q "What are the action items?"
./ai_chat -t pdf -f ./report.pdf    -q "Summarize section 3"
./ai_chat -t web -f https://...     -q "What does this page say about X?"
```

Arguments are prompted interactively if omitted.

---

## Model overrides

All scripts use env vars for model selection, so you can override without editing files:

```bash
AI_CODE_MODEL=qwen3:8b ./ai_commit
AI_CODE_MODEL=qwen3:8b ./ai_review *.py
AI_README_MODEL=qwen2.5-coder:7b ./ai_readme
```

---

## Project structure

```
ai-dev-scripted-tools/
├── ai_chat           # Shell wrapper → backend/ai_chat.py
├── ai_commit
├── ai_describe
├── ai_pr
├── ai_readme
├── ai_review
├── backend/
│   └── ai_chat.py    # LangChain RAG backend
└── LICENSE
```

---

## License

MIT