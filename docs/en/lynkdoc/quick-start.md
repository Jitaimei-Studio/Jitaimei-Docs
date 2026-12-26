---
order: 3
---

# Quick Start

This page explains how to use LynkDoc.

## Prerequisites

| Environment | Required | Version |
| --- | --- | --- |
| Python | Yes | ≥3.8 |

## Download the Source Code

- **git**

```bash
git clone https://github.com/Jitaimei-Studio/LynkDoc
```

- [**GitHub release**](https://github.com/Jitaimei-Studio/LynkDoc/releases)

## Virtual Environment (Optional)

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Virtual Environment

- **Windows**

```bash
.venv\Scripts\activate
```

- **macOS** / **Linux**

```bash
source .venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Build

```bash
python main.py
```

The command first prints a banner, then scans `docs/`, copies all source files to `dist/`, and renders HTML to the corresponding locations.

```text
----------
LynkDoc version 0.1.26120801
Copyright (c) 2026 Jitaimei Studio
https://github.com/Jitaimei-Studio/LynkDoc
----------
  source     /Users/you/LynkDoc/docs
  output     /Users/you/LynkDoc/dist

  building 10 page(s) in 2 locale(s) ...

  done in 0.18s  ->  dist
  10 page(s), generated at /Users/you/LynkDoc/dist
```


::: tip Live Preview While Writing
Add `--serve` to preview at `http://127.0.0.1:8080`. The preview server is optional; the build itself does not need it.
:::

## Command-Line Arguments

| Argument | Description |
| --- | --- |
| `python main.py` | Build using `config.json` in the current directory |
| `--src <dir>` | Override `srcDir` |
| `--out <dir>` | Override `outDir` |
| `--config <file>` | Use another configuration file |
| `--serve` | Start the preview server after building |
| `--port <n>` | Preview port, default `8080` |
| `--clean` | Clean the output directory before rebuilding (incremental overwrite by default) |
| `--version` | Print the version number |

## Directory Structure

```text
LynkDoc/
├── main.py              # Command-line entry point
├── config.json          # Site configuration
├── lynkdoc/             # Builder implementation
│   ├── config.py        # Defaults and configuration normalization
│   ├── markdown.py      # Markdown rendering pipeline
│   ├── highlight.py     # Syntax highlighting
│   ├── site.py          # Scanning, routing, and sidebar
│   ├── render.py        # HTML templates
│   └── assets/          # Theme CSS + JS
└── docs/                # Your content
    ├── logo.png
    ├── en/
    │   ├── index.md
    │   └── guide/
    │       ├── intro.md
    │       └── pic1.png
    └── zh-cn/
        └── guide/
            └── intro.md
```

## How Pages Are Built

1. All files under `docs/` are first copied to `dist/`, including `.md` files, so the "View Markdown" button always points to a file that actually exists.
2. Each Markdown file is rendered and written to `dist/<path>/<filename>.html`.
3. Navigation is generated automatically from the directory tree, so there is no need to write a sidebar by hand (though manual configuration is also supported).

::: warning Keep Directories Tidy
A directory becomes a sidebar group, and each Markdown file becomes an entry in that group. Files whose names begin with `_` or `.` are ignored and can be used for drafts.
:::