---
order: 8
---

# 第三方登录

本页将指导您将 LynkAuth 作为认证客户端，接入 GitHub 等其他身份提供方（上游）进行登录。

## GitHub

1. GitHub → Settings → Developer settings → OAuth Apps → New OAuth App

![](./third-gh-1.jpg)
![](./third-gh-2.jpg)
![](./third-gh-3.jpg)

2. Authorization callback URL 填 `https://auth.example.com/oauth/upstream/github/callback`，其他的自己写去。

![](./third-gh-4.jpg)

3. 把 Client ID / Client Secret 等信息填入 LynkAuth 后台“第三方登录 → GitHub”，启用渠道。

## Microsoft

1. Azure Portal → App registrations → 新建应用，账户类型按需选择。
2. Redirect URI 填 `https://auth.example.com/oauth/upstream/microsoft/callback`。
3. 在“证书和密码”中创建客户端密码。
4. 后台填入 Client ID / Secret，scope 默认 `openid profile email User.Read`。

## 其他渠道

任意符合 OAuth2 / OIDC 的服务都可以接入：

1. 新建第三方登录渠道，选择“自定义”，填写授权、令牌、用户信息端点。
2. 选择令牌端点的客户端认证方式（`post` 或 `basic`），必要时开启 PKCE。
3. 在 `mapping` 中把本地字段映射到上游返回 JSON 的字段名，例如 `sub`、`preferred_username`、`email`、`picture`。
4. OIDC 服务可点击“自动发现”，输入 issuer 后自动填入端点等信息。

上游回调地址统一为：

```
{issuer}/oauth/upstream/{key}/callback
```
