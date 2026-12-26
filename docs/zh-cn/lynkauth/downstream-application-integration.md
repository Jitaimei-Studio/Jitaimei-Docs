---
order: 7
---

# 下游应用接入

本页将指导您将 LynkAuth 作为身份提供方，将其他应用作为下游应用接入 LynkAuth 。

## 创建 OAuth 客户端

后台 → 下游应用 → 新建，填写：

- 名称、描述、可选 Logo；
- 回调地址（可多个，必须精确匹配），例如 `http://localhost:8000/callback`；
- 登出后回跳地址（可选），例如 `http://localhost:8000/`；
- 允许的 scope，至少勾选 `openid`，需要邮箱再加 `email`，需要长期访问加 `offline_access`；
- 前后端通道登出地址（可选）：前端通道用隐藏 iframe 加载，后端通道接收签名的 `logout_token`；
- 客户端认证方式：有后端选 `client_secret_post` 或 `client_secret_basic`；纯前端 SPA 选 `none`（此时强制 PKCE）；
- 是否强制 PKCE（默认开启）。

保存后会得到 `client_id`（形如 `lk_...`）与一次性展示的 `client_secret`。密钥只显示一次，丢失只能在列表里轮换。

## 端点一览

| 端点 | 方法 |
| --- | --- |
| `{issuer}/.well-known/openid-configuration` | GET |
| `{issuer}/oauth/jwks` | GET |
| `{issuer}/oauth/authorize` | GET |
| `{issuer}/oauth/token` | POST（`application/x-www-form-urlencoded`） |
| `{issuer}/oauth/device_authorization` | POST |
| `{issuer}/device` | GET（用户在浏览器里批准设备代码） |
| `{issuer}/oauth/userinfo` | GET / POST |
| `{issuer}/oauth/revoke` | POST |
| `{issuer}/oauth/introspect` | POST |
| `{issuer}/oauth/logout` | GET |

## 授权码 + PKCE 全流程（curl 示例）

### 第一步：生成 PKCE 参数

```bash
# code_verifier：43–128 位随机字符串
CODE_VERIFIER=$(python -c "import secrets;print(secrets.token_urlsafe(64))")

# code_challenge = base64url(sha256(code_verifier))，去掉 padding
CODE_CHALLENGE=$(python -c "
import base64,hashlib,sys
v=sys.argv[1].encode()
print(base64.urlsafe_b64encode(hashlib.sha256(v).digest()).rstrip(b'=').decode())
" "$CODE_VERIFIER")

echo "$CODE_VERIFIER"
echo "$CODE_CHALLENGE"
```

### 第二步：让浏览器打开授权地址

```bash
open "http://127.0.0.1:2501/oauth/authorize?\
response_type=code&\
client_id=lk_xxxxxxxx&\
redirect_uri=http%3A%2F%2Flocalhost%3A8000%2Fcallback&\
scope=openid%20profile%20email&\
state=STATE_RANDOM&\
nonce=NONCE_RANDOM&\
code_challenge=${CODE_CHALLENGE}&\
code_challenge_method=S256"
```

未登录会先跳登录页；登录后进入授权确认页（若该用户此前已登录过且勾选了信任此应用，会直接静默放行）。确认后浏览器被重定向到：

```
http://localhost:8000/callback?code=AUTH_CODE&state=STATE_RANDOM
```

请务必校验 `state` 与发起时一致。

**第三步：用授权码换令牌**

```bash
curl -s -X POST http://127.0.0.1:2501/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=AUTH_CODE" \
  -d "redirect_uri=http://localhost:8000/callback" \
  -d "client_id=lk_xxxxxxxx" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "code_verifier=${CODE_VERIFIER}"
```

响应示例：

```json
{
  "access_token": "at_...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_...",
  "scope": "openid profile email",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ii4uLiJ9..."
}
```

授权码是一次性的，重复兑换会返回 `invalid_grant`；`redirect_uri` 必须与授权请求中的值完全相同。

### 第四步：读取用户信息

```bash
curl -s http://127.0.0.1:2501/oauth/userinfo \
  -H "Authorization: Bearer at_..."
```

```json
{
  "sub": "1",
  "name": "Alice",
  "preferred_username": "alice",
  "nickname": "Alice",
  "picture": "http://127.0.0.1:2501/avatar/1?v=...",
  "locale": "zh-CN",
  "email": "alice@example.com",
  "email_verified": true
}
```

### 第五步：刷新令牌

```bash
curl -s -X POST http://127.0.0.1:2501/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=rt_..." \
  -d "client_id=lk_xxxxxxxx" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

每次刷新都会轮换 Refresh Token，旧值立即失效，请保存响应中的新值。若旧值在宽限期后再次出现，服务端会判定为令牌泄露并撤销同一 family 的全部令牌。

### 第六步：撤销与登出

```bash
# 撤销令牌
curl -s -X POST http://127.0.0.1:2501/oauth/revoke \
  -d "token=at_..." -d "token_type_hint=access_token" \
  -d "client_id=lk_xxxxxxxx" -d "client_secret=YOUR_CLIENT_SECRET"

# 结束 LynkAuth 侧会话（RP-Initiated Logout）
open "http://127.0.0.1:2501/oauth/logout?id_token_hint=eyJ...&post_logout_redirect_uri=http%3A%2F%2Flocalhost%3A8000%2F&state=LOGOUT_STATE"
```

`post_logout_redirect_uri` 必须在客户端里登记过，否则会被忽略并显示默认提示页。

## 设备码登录（CLI / 电视）

适合没有浏览器或输入困难的设备。客户端先申请设备码，再在浏览器里批准：

```bash
# 1. 申请设备码（公共客户端也允许，不带 secret）
curl -s -X POST http://127.0.0.1:2501/oauth/device_authorization \
  -d "client_id=lk_xxxxxxxx" -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "scope=openid profile email offline_access"
# => {"device_code":"lkd_...","user_code":"ABCD-EFGH","verification_uri":".../device",
#     "verification_uri_complete":".../device?user_code=ABCD-EFGH","expires_in":600,"interval":5}

# 2. 用户在浏览器打开 verification_uri_complete 并登录、点“允许”

# 3. 客户端按 interval 轮询令牌端点
curl -s -X POST http://127.0.0.1:2501/oauth/token \
  -d "grant_type=urn:ietf:params:oauth:grant-type:device_code" \
  -d "device_code=lkd_..." -d "client_id=lk_xxxxxxxx" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

轮询期间会依次得到 `authorization_pending`、`slow_down`（需要增大间隔）或令牌；用户拒绝得到 `access_denied`，超时得到 `expired_token`，设备码只能兑换一次。设备码有效期 10 分钟，初始轮询间隔 5 秒。

## 前后端通道登出

在客户端里填写两个可选地址后，用户在 LynkAuth 退出登录时：

- **前端通道**：LynkAuth 返回一个只包含隐藏 iframe 的过渡页，依次加载 `frontchannel_logout_uri?iss=...`，1.2 秒后跳转到 `post_logout_redirect_uri`（若登记过）。
- **后端通道**：向 `backchannel_logout_uri` POST `logout_token=<JWT>`，JWT 使用与 ID Token 相同的 RS256 密钥签名，包含 `iss`、`sub`、`aud`、`iat`、`exp`、`jti` 和 `events: {"http://schemas.openid.net/event/backchannel-logout": {}}`；接收方应校验签名、`iss`、`aud` 与 `events`。

Discovery 中 `frontchannel_logout_supported` 与 `backchannel_logout_supported` 均为 `true`，`*_session_supported` 为 `false`（本版本不签发 `sid`，通知粒度是账号级）。

## 校验 ID Token

- 从 `{issuer}/.well-known/openid-configuration` 读取 `jwks_uri`，拉取公钥并按 `kid` 选择。
- 校验签名算法为 `RS256`、`iss` 等于 issuer、`aud` 包含自己的 `client_id`、`exp` 未过期。
- 若授权请求带了 `nonce`，校验 ID Token 中的 `nonce` 一致。
- 需要“登录时间”时读取 `auth_time`。

## Python 伪代码

```python
import secrets, hashlib, base64
from urllib.parse import urlencode
import httpx

ISSUER = "https://auth.example.com"
CLIENT_ID = "lk_xxxxxxxx"
CLIENT_SECRET = "xxxxxxxx"
REDIRECT_URI = "http://localhost:8000/callback"

def build_login_url() -> tuple[str, str, str]:
    verifier = secrets.token_urlsafe(64)
    challenge = base64.urlsafe_b64encode(
        hashlib.sha256(verifier.encode()).digest()
    ).rstrip(b"=").decode()
    state = secrets.token_urlsafe(16)
    nonce = secrets.token_urlsafe(16)
    query = urlencode({
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope": "openid profile email",
        "state": state,
        "nonce": nonce,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    })
    return f"{ISSUER}/oauth/authorize?{query}", verifier, state

def exchange(code: str, verifier: str) -> dict:
    response = httpx.post(f"{ISSUER}/oauth/token", data={
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": REDIRECT_URI,
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "code_verifier": verifier,
    }, timeout=15)
    response.raise_for_status()
    return response.json()

def userinfo(access_token: str) -> dict:
    response = httpx.get(
        f"{ISSUER}/oauth/userinfo",
        headers={"Authorization": f"Bearer {access_token}"},
        timeout=15,
    )
    response.raise_for_status()
    return response.json()
```

实际项目建议直接使用成熟客户端库（如 `authlib`、`openid-client`、`next-auth`），把 `issuer` 填成 LynkAuth 地址即可自动完成 discovery。
