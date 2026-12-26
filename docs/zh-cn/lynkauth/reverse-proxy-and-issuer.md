---
order: 6
---

# 反向代理与 issuer 设置

本页面将为您提供反向代理部署与 issuer 相关配置指导。

## 关键原则

1. **issuer 必须等于用户在浏览器里看到的地址**，例如 `https://auth.example.com`。它参与 discovery、ID Token 的 `iss`、所有端点 URL 拼接，一旦不一致，下游会报 `issuer mismatch`。
2. issuer 不允许带路径（不能是 `https://example.com/auth`），不允许带查询串或结尾斜杠。
3. 用 HTTPS 时把 `server.cookie_secure` 设为 `true`。
4. 让应用能拿到真实客户端 IP：`ip.mode=auto` + 把反代地址加入 `trusted_proxies`（本机反代保持默认即可）。

## Nginx 示例

```nginx
server {
    listen 443 ssl http2;
    server_name auth.example.com;

    ssl_certificate     /etc/letsencrypt/live/auth.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.example.com/privkey.pem;

    client_max_body_size 10m;   # 与后端 MAX_BODY 保持一致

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

对应配置：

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

## Caddy 示例

```caddyfile
auth.example.com {
    reverse_proxy 127.0.0.1:2501
}
```

Caddy 默认会设置 `X-Forwarded-For` 与 `X-Forwarded-Proto`，同样需要把 `issuer` 改为 `https://auth.example.com`、`cookie_secure` 改为 `true`。