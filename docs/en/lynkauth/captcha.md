---
order: 9
---

# CAPTCHA

This page explains how to configure CAPTCHA for LynkAuth. Both [**Cap**](https://trycap.dev/) and [**Cloudflare Turnstile**](https://developers.cloudflare.com/turnstile) are supported.

## [Cap](https://trycap.dev)

### Deploy the Cap Backend

Deploy it with the Docker Compose configuration below, or consult the official Cap documentation.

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

### Configure Cap

Open the Cap admin console and create a site.

![](captcha-cap-1.jpg)
![](captcha-cap-2.jpg)

### Configure LynkAuth

In the LynkAuth admin console, open the **Human verification** page.

![](captcha-cap-3.jpg)

Select **Cap** as the provider, then enter the Cap instance URL and the two keys.

![](captcha-cap-4.jpg)


## [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile)

::: warning Note
After Turnstile is configured, you must access LynkAuth through a domain that was selected when setting up Turnstile; otherwise, verification may fail.
:::

### Configure Cloudflare

Open the Cloudflare dashboard and find **Turnstile**.

![](./captcha-cf-1.jpg)

Click **Add widget manually**.

![](./captcha-cf-2.jpg)

Enter the widget **name** and the **domain where LynkAuth is hosted**. For the widget mode, we recommend **Non-interactive** ~~(other modes should theoretically work, but may cause unexpected issues)~~.

![](./captcha-cf-3.jpg)

Save the widget to obtain two keys.

![](./captcha-cf-4.jpg)

### Configure LynkAuth

In the LynkAuth admin console, open the **Human verification** page.

![](captcha-cap-3.jpg)

Select **Cloudflare Turnstile** as the provider, then enter the two keys.

![](./captcha-cf-5.jpg)