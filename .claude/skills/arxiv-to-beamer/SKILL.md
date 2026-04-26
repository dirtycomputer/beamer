---
name: arxiv-to-beamer
description: Given an arxiv identifier or arxiv abs/pdf URL, download the LaTeX source (if available), ask an OpenRouter model to generate a Beamer presentation introducing the work, and package the result as an Overleaf-uploadable .zip. Use when the user provides an arxiv link/id and asks for a beamer / slides / 演示文稿 / 介绍 derived from the paper.
---

# arxiv-to-beamer

Turn an arxiv paper into an Overleaf-ready Beamer project, using an OpenRouter
model to draft the slides from the paper's own LaTeX source.

## Prerequisites

- Env var `OPENROUTER_API_KEY` must be exported in the shell.
- Python 3.9+ on PATH (only stdlib is used — no `pip install` needed).

If `OPENROUTER_API_KEY` is not set, stop and ask the user to export it before
running anything.

## Usage

Invoke the bundled script with the arxiv id (e.g. `2603.19835`) or any
arxiv URL (`abs/`, `pdf/`, `e-print/`). Always prefer the
`${CLAUDE_PROJECT_DIR}` variable so the path resolves regardless of cwd:

```bash
python "${CLAUDE_PROJECT_DIR:-.}/.claude/skills/arxiv-to-beamer/scripts/arxiv_to_beamer.py" <arxiv_id_or_url>
```

Optional flags:

- `--output <path>` — output zip path (default `<id>-beamer.zip` in cwd).
- `--model <name>` — OpenRouter model id (default `anthropic/claude-sonnet-4.5`).
- `--language <lang>` — slide language hint passed to the model (default `中文`).
- `--keep-source` — also copy the extracted arxiv source next to the zip.
- `--max-chars <n>` — cap source bytes sent to the model (default 200000).

## What the script does

1. Parses the arxiv id from the input (supports `2603.19835`, `2603.19835v2`,
   the legacy `hep-th/9901001` form, and full URLs).
2. Downloads `https://arxiv.org/e-print/<id>`. Detects PDF-only submissions
   via magic bytes and exits with code `2` if there is no TeX source.
3. Extracts the archive (gzipped tar, plain tar, or a single gzipped `.tex`)
   into a temp dir and gathers every `.tex` / `.bib` file.
4. Builds a prompt containing the source files (truncated to `--max-chars`)
   and asks the model: "帮我做一个 beamer 来介绍一下这个研究工作", with
   formatting instructions so the response is parseable.
5. Parses files from the response. Recognised forms, in order:
   - `===== FILE: <relpath> =====` blocks (preferred, multi-file).
   - Fenced code blocks with a filename hint (`` ```latex main.tex ``).
   - A single fenced LaTeX block → `main.tex`.
   - Anything else → dumped verbatim into `main.tex`.
6. Writes everything into `<id>-beamer.zip`. Upload that zip via
   Overleaf → New Project → Upload Project.

## When invoked

- Run the script in the foreground; do not background it.
- Surface the script's stdout/stderr to the user.
- Report the absolute path of the produced `.zip`.
- If the script exits with code `2`, tell the user the paper has no TeX
  source on arxiv (PDF-only) — do not retry.
- If OpenRouter returns an HTTP error, surface the message; do not retry
  silently more than once.
