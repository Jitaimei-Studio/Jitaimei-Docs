---
order: 3
---

# 快速开始

本页面将指导您通过 Docker 来部署 LynkAuth 。

## 快速体验

该方案适合需要简单体验 LynkAuth 的用户，**不建议用于生产环境**。

```bash
docker run -d --name lynkauth -p 2501:2501 gongzihanyoyo/lynkauth:latest
```

## Docker Compose

该方式适合长期部署使用，尤其是极空间、绿联等 NAS 设备。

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

::: warning 注意
**必须挂载目录而不是单个 `config.json`**，挂载的目录里面放一个 `config.json` 即可。

因为 LynkAuth 采用「临时文件 + 原子 rename」写配置，单文件 bind mount 会导致配置无法写回、重启后密钥失效。
:::

## 中国大陆镜像

如果您在中国大陆，连接 Docker Hub 受限，您可以尝试把上面的镜像地址换成：

```text
swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/gongzihanyoyo/lynkauth:v1.0.26121102
```

> 由 [渡渡鸟镜像同步站](https://docker.aityp.com/) 提供公益国内镜像支持

::: warning 注意
受限于平台特性，国内镜像地址**不提供 latest**，请在拉取时将 tag 替换为 [Github 上的最新 release 版本](https://github.com/Jitaimei-Studio/LynkAuth/releases)。
:::