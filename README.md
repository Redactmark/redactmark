# Redactmark

Redact PDFs, Word and Excel files and photos, and check files someone else redacted.
Everything runs on your own computer: your files are not uploaded anywhere.

**Website:** https://redactmark.app

This repository holds Redactmark's public documentation, release notes and issue tracker.
The source code is not published here.

## The products

| | What it is | Where |
| --- | --- | --- |
| **Redactor** | Find and remove personal data in PDFs, Word and Excel files and photos, in your browser. Black bars are burned in and hidden data is removed, then the file is checked for leaks before you download it. | [redactmark.app/app](https://redactmark.app/app/) |
| **Checker** | Free. Shows what a "redacted" file still gives away: text under black boxes, hidden text, notes, tracked changes, document details and photo GPS. | [redactmark.app/check](https://redactmark.app/check/) |
| **CLI** | `check`, `find`, `redact`, `mask`, `run` and `verify` from the command line, for folders and automated jobs, on macOS, Windows and Linux. | [cli/](cli/README.md), `npm install -g redactmark` |
| **AI tools** | A local MCP server that lets Claude, Cursor, VS Code, Codex and Gemini CLI read and redact your files without seeing the personal data in them. | [Redactmark/redactmark-mcp](https://github.com/Redactmark/redactmark-mcp), `@redactmark/mcp` |

## What stays private

- The redactor and checker run inside your browser tab. Your file is opened, searched and
  redacted there, and is not sent to a server. See [how we prove it](https://redactmark.app/privacy/).
- The CLI and AI tools run on your computer. The only network call they make about you is a
  license key check with Polar, our payment provider, for paid features.

## Plans

The checker, and the CLI's `check`, `find`, `mask`, `run` and `verify` commands, are free. So is letting AI apps
read files with the private details hidden. The redactor has a free plan for small files. Pro (monthly or
yearly) unlocks everything, including redacted copies from the CLI and the AI tools. See [pricing](https://redactmark.app/pricing/).

## Help

- Questions and problems: open an [issue](https://github.com/Redactmark/redactmark/issues),
  or email support@redactmark.app.
- Security problems: see [SECURITY.md](SECURITY.md). Please do not open a public issue.
- What changed: [CHANGELOG.md](CHANGELOG.md).

When you report a problem, please do not attach a file with real personal data in it.
