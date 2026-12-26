---
order: 3
---

# Quick Start

This page walks you through deploying LynkAuth with Docker.

## Quick Trial

This option is intended for users who want a simple way to try LynkAuth. It is **not recommended for production environments**.

```bash
docker run -d --name lynkauth -p 2501:2501 gongzihanyoyo/lynkauth:latest
```

## Docker Compose

This approach is suitable for long-term deployments, especially on NAS devices such as Zspace and UGREEN.

```docker compose
services:
  lynkauth:
    image: gongzihanyoyo/lynkauth:latest
    container_name: lynkauth
    restart: unless-stopped
    ports:
      - "2501:2501"
    environment:
      LYNKAUTH_CONFIG: /app/conf/config.json
      LYNKAUTH_HOST: 0.0.0.0
      LYNKAUTH_PORT: "2501"
      TZ: Asia/Shanghai
    volumes:
      # conf/ holds config.json (and nothing else is required).
      - ./conf:/app/conf
      # data/ holds SQLite, uploads, the IP database and backups.
      - ./data:/app/data
    healthcheck:
      test:
        [
          "CMD",
          "python",
          "-c",
          "import os,urllib.request; port=os.environ.get('LYNKAUTH_PORT','2501'); urllib.request.urlopen('http://127.0.0.1:'+port+'/api/public/health', timeout=3)",
        ]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```

::: warning Note
**You must mount a directory rather than a single `config.json` file.** Place a `config.json` inside the mounted directory.

Because LynkAuth writes configuration using a "temporary file + atomic rename" strategy, a single-file bind mount prevents configuration changes from being written back and causes keys to become invalid after a restart.
:::