---
order: 4
---

# Start from Source Code

This page walks you through deploying and starting LynkAuth from source code.

## Prerequisites

| Environment | Required | Version |
| --- | --- | --- |
| Python | Yes | ≥3.10 |
| MySQL | No | ≥5.7 / ≥8.0 |
| Redis | No | ≥2.8 |

## Download the Source Code

- **git**

```bash
git clone https://github.com/Jitaimei-Studio/LynkAuth
```

- [**GitHub release**](https://github.com/Jitaimei-Studio/LynkAuth/releases)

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

## Start the Service

```bash
python main.py
```