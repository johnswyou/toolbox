# mistral-ocr

A command-line wrapper around the [Mistral OCR API](https://docs.mistral.ai/capabilities/document_ai/basic_ocr) (`mistral-ocr-latest`). Extracts text and structure from PDFs and images, producing clean Markdown output with full control over how tables and embedded images are handled.

## Requirements

- Python 3.8+ (stdlib only — no pip install needed)
- A [Mistral API key](https://console.mistral.ai/)

```bash
export MISTRAL_API_KEY="your-key-here"
```

## Installation

```bash
# Clone and symlink (or just copy the script to any directory in your PATH)
ln -sf /path/to/toolbox/mistral-ocr/mistral-ocr ~/.local/bin/mistral-ocr
chmod +x ~/.local/bin/mistral-ocr
```

## Usage

```bash
mistral-ocr <file_or_url> [options]
```

### Examples

```bash
# Basic: OCR a local PDF, print markdown to stdout
mistral-ocr document.pdf

# Save output to a file, with verbose progress
mistral-ocr scan.png -o output.md -v

# OCR a public URL
mistral-ocr https://example.com/report.pdf

# Extract only the first 10 pages
mistral-ocr thesis.pdf --pages 1-10 -o out.md

# Get the raw API JSON response
mistral-ocr invoice.pdf --json

# Save extracted images as sidecar files instead of embedding them
mistral-ocr brochure.pdf -o brochure.md --images save

# Use HTML tables instead of Markdown tables
mistral-ocr report.pdf --table-format html
```

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-o, --output <path>` | stdout | Write output to a file |
| `--json` | off | Output raw API JSON response |
| `--table-format` | `markdown` | Table format: `markdown`, `html`, or `none` |
| `--images` | `embed` | Image handling: `embed` (base64 data URI), `save` (sidecar files), or `strip` |
| `--include-header` | off | Emit page headers as separate labelled blocks |
| `--include-footer` | off | Emit page footers as separate labelled blocks |
| `--pages <range>` | all | Page range, e.g. `1-5` or `2,4,7` |
| `-v, --verbose` | off | Print progress and usage info to stderr |

## Design Notes

The Mistral OCR API returns a structured JSON response with one entry per page. Each page has:

- **`markdown`** — extracted text preserving headings, paragraphs, lists, and tables
- **`images[]`** — extracted images with bounding boxes and optional base64 data
- **`dimensions`** — page DPI, height, and width

A few non-obvious things this wrapper handles for you:

- **Image placeholders** — the API replaces images in the text with `![img-0.jpeg](img-0.jpeg)` placeholders. By default (`--images embed`), these are resolved against the `images[]` array and replaced with base64 data URIs, producing a fully self-contained Markdown file. Use `--images save` to write them as sidecar files instead.
- **Table placeholders** — similarly, tables become `[tbl-3.html](tbl-3.html)` unless you set `table_format`. This wrapper defaults to `table_format=markdown` so tables render inline and readably.
- **Multi-page concatenation** — pages are joined in index order, separated by `---`.
- **Headers/footers** — the API merges them into body content by default. Pass `--include-header`/`--include-footer` to extract them into clearly marked blocks so they don't blend into the main text.
