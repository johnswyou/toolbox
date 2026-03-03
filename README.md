# toolbox

A collection of standalone command-line utility scripts. Each tool lives in its own directory with a dedicated README.

All scripts are written in Python (stdlib only unless noted) and designed to be dropped into any `$PATH` directory with no installation ceremony.

## Tools

| Script | Description |
|--------|-------------|
| [mistral-ocr](./mistral-ocr/) | OCR PDFs and images via the Mistral OCR API — outputs clean Markdown with resolved images and tables |

## Structure

```
toolbox/
└── <tool-name>/
    ├── <tool-name>    ← executable script
    └── README.md      ← usage, options, design notes
```

## Usage Pattern

Each script is self-contained. To install any of them:

```bash
ln -sf /path/to/toolbox/<tool-name>/<tool-name> ~/.local/bin/<tool-name>
chmod +x ~/.local/bin/<tool-name>
```

Or just copy the script directly — no dependencies to install.
