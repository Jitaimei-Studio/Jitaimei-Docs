---
order: 6
---

# Reverse Proxy and issuer Configuration

This page provides guidance on reverse proxy deployment and issuer-related settings.

## Key Principles

1. **The issuer must match the URL users see in their browser**, for example `https://auth.example.com`. It is used in discovery, the ID Token `iss` claim, and all endpoint URL construction. Any mismatch will cause downstream applications to report `issuer mismatch`.
2. The issuer must not include a path (for example, `https://example.com/auth`), query string, or trailing slash.
3. When using HTTPS, set `server.cookie_secure` to `true`.
4. Make sure the application can obtain the real client IP: use `ip.mode=auto` and add the reverse proxy address to `trusted_proxies` (the defaults are sufficient for a local reverse proxy).

## Nginx Example

```nginx
server {
    listen 443 ssl http2;
    server_name auth.example.com;

    ssl_certificate     /etc/letsencrypt/live/auth.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.example.com/privkey.pem;

    client_max_body_size 10m;   # Keep consistent with the backend MAX_BODY

    location / {
        proxy_pass         http://127.0.0.1:2501;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}

server {
    listen 80;
    server_name auth.example.com;
    return 301 https://$host$request_uri;
}
```

Corresponding configuration:

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 2501,
    "issuer": "https://auth.example.com",
    "cookie_secure": true,
    "ip": { "mode": "auto", "header": "X-Forwarded-For", "index": -1, "trusted_proxies": ["127.0.0.1/32", "::1/128"] }
  }
}
```

## Caddy Example

```caddyfile
auth.example.com {
    reverse_proxy 127.0.0.1:2501
}
```

Caddy sets `X-Forwarded-For` and `X-Forwarded-Proto` by default. You still need to change `issuer` to `https://auth.example.com` and set `cookie_secure` to `true`.