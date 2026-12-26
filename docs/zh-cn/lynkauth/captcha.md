---
order: 9
---

# 人机验证

本页将指导您为 LynkAuth 配置人机验证，支持 [**Cap**](https://trycap.dev/) 和 [**Cloudflare Turnstile**](https://developers.cloudflare.com/turnstile) 两种方式。

## [Cap](https://trycap.dev/)

### 部署 Cap 后端

使用下面的 Docker Compose 部署，或前往其官方文档自行学习。

```docker compose
services:
  cap:
    image: tiago2/cap:latest
    container_name: cap
    ports:
      - "3000:3000"
    environment:
      ADMIN_KEY: "replace-me-with-a-long-random-secret"
      REDIS_URL: redis://valkey:6379
    depends_on:
      valkey:
        condition: service_healthy
    restart: unless-stopped

  valkey:
    image: valkey/valkey:9-alpine
    container_name: cap-valkey
    volumes:
      - valkey-data:/data
    command: valkey-server --save 60 1 --loglevel warning --maxmemory-policy noeviction
    healthcheck:
      test: ["CMD", "valkey-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  valkey-data:
```

### 在 Cap 进行配置

进入 Cap 后台，创建站点

![](captcha-cap-1.jpg)
![](captcha-cap-2.jpg)

### 在 LynkAuth 进行配置

在管理后台，找到**人机验证**页面

![](captcha-cap-3.jpg)

服务提供方选择 **Cap**，然后填入 Cap 实例地址和两个 Key

![](captcha-cap-4.jpg)


## [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile)

::: warning 注意
配置好 Turnstile 验证后，访问 LynkAuth 时的域名必须在设置 Turnstile 时所选的域名中，否则可能会验证失败。
:::

### 在 Cloudflare 进行配置

打开 Cloudflare 面板，找到 **Turnstile**

![](./captcha-cf-1.jpg)

点击 **手动添加小部件**

![](./captcha-cf-2.jpg)

填写小部件的**名称**、**LynkAuth 所在的域名**，小部件模式推荐选择“非交互式”~~（理论上选别的也行，但是可能有奇怪的问题）~~

![](./captcha-cf-3.jpg)

保存，获得两个 Key

![](./captcha-cf-4.jpg)

### 在 LynkAuth 进行配置

在管理后台，找到**人机验证**页面

![](captcha-cap-3.jpg)

服务提供方选择 **Cloudflare Turnstile**，然后填入两个 Key

![](./captcha-cf-5.jpg)