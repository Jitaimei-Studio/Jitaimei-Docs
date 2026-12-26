---
order: 7
---

# Downstream Application Integration

This page explains how to use LynkAuth as an identity provider and connect other applications to it as downstream applications.

## Create an OAuth Client

Go to Admin → Downstream Applications → New, and fill in:

- Name, description, and an optional logo;
- Callback URIs (one or more; must match exactly), for example `http://localhost:8000/callback`;
- Post-logout redirect URI (optional), for example `http://localhost:8000/`;
- Allowed scopes: select at least `openid`; add `email` if needed and `offline_access` for long-term access;
- Front-channel and back-channel logout URIs (optional): the front-channel URI is loaded in a hidden iframe, while the back-channel URI receives a signed `logout_token`;
- Client authentication method: applications with a backend should select `client_secret_post` or `client_secret_basic`; pure frontend SPAs should select `none` (PKCE is enforced in this case);
- Whether to require PKCE (enabled by default).

After saving, you will receive a `client_id` (in the form `lk_...`) and a `client_secret` shown only once. The secret is displayed only once; if it is lost, you can only rotate it from the client list.

## Endpoints

| Endpoint | Method |
| --- | --- |
| `{issuer}/.well-known/openid-configuration` | GET |
| `{issuer}/oauth/jwks` | GET |
| `{issuer}/oauth/authorize` | GET |
| `{issuer}/oauth/token` | POST (`application/x-www-form-urlencoded`) |
| `{issuer}/oauth/device_authorization` | POST |
| `{issuer}/device` | GET (user approves the device code in a browser) |
| `{issuer}/oauth/userinfo` | GET / POST |
| `{issuer}/oauth/revoke` | POST |
| `{issuer}/oauth/introspect` | POST |
| `{issuer}/oauth/logout` | GET |

## Authorization Code + PKCE Flow (curl Example)

### Step 1: Generate PKCE Parameters

```bash
# code_verifier: a random string of 43–128 characters
CODE_VERIFIER=$(python -c "import secrets;print(secrets.token_urlsafe(64))")

# code_challenge = base64url(sha256(code_verifier)) without padding
CODE_CHALLENGE=$(python -c "
import base64,hashlib,sys
v=sys.argv[1].encode()
print(base64.urlsafe_b64encode(hashlib.sha256(v).digest()).rstrip(b'=').decode())
" "$CODE_VERIFIER")

echo "$CODE_VERIFIER"
echo "$CODE_CHALLENGE"
```

### Step 2: Open the Authorization URL in a Browser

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

If you are not signed in, you will first be redirected to the login page. After signing in, you will see the authorization consent page (if the user has previously signed in and selected the option to trust this application, authorization is granted silently). After confirmation, the browser is redirected to:

```
http://localhost:8000/callback?code=AUTH_CODE&state=STATE_RANDOM
```

Be sure to verify that `state` matches the value sent in the original request.

**Step 3: Exchange the Authorization Code for Tokens**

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

Example response:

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

Authorization codes are single-use; exchanging the same code again returns `invalid_grant`. The `redirect_uri` must exactly match the value used in the authorization request.

### Step 4: Retrieve User Information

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

### Step 5: Refresh Tokens

```bash
curl -s -X POST http://127.0.0.1:2501/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=rt_..." \
  -d "client_id=lk_xxxxxxxx" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

Each refresh rotates the Refresh Token, immediately invalidating the old value, so store the new value returned in the response. If an old value is presented again after the grace period, the server treats it as a token leak and revokes all tokens in the same family.

### Step 6: Revoke and Log Out

```bash
# Revoke a token
curl -s -X POST http://127.0.0.1:2501/oauth/revoke \
  -d "token=at_..." -d "token_type_hint=access_token" \
  -d "client_id=lk_xxxxxxxx" -d "client_secret=YOUR_CLIENT_SECRET"

# End the LynkAuth session (RP-Initiated Logout)
open "http://127.0.0.1:2501/oauth/logout?id_token_hint=eyJ...&post_logout_redirect_uri=http%3A%2F%2Flocalhost%3A8000%2F&state=LOGOUT_STATE"
```

`post_logout_redirect_uri` must be registered for the client; otherwise, it is ignored and a default notice page is displayed.

## Device Code Sign-In (CLI / TV)

This flow is suitable for devices without a browser or with limited input capabilities. The client first requests a device code, and the user then approves it in a browser:

```bash
# 1. Request a device code (allowed for public clients, with no secret)
curl -s -X POST http://127.0.0.1:2501/oauth/device_authorization \
  -d "client_id=lk_xxxxxxxx" -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "scope=openid profile email offline_access"
# => {"device_code":"lkd_...","user_code":"ABCD-EFGH","verification_uri":".../device",
#     "verification_uri_complete":".../device?user_code=ABCD-EFGH","expires_in":600,"interval":5}

# 2. The user opens verification_uri_complete in a browser, signs in, and clicks "Allow"

# 3. The client polls the token endpoint at the specified interval
curl -s -X POST http://127.0.0.1:2501/oauth/token \
  -d "grant_type=urn:ietf:params:oauth:grant-type:device_code" \
  -d "device_code=lkd_..." -d "client_id=lk_xxxxxxxx" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

During polling, the endpoint returns `authorization_pending`, `slow_down` (increase the polling interval), or a token. If the user denies the request, it returns `access_denied`; if it times out, it returns `expired_token`. A device code can be exchanged only once. Device codes are valid for 10 minutes, and the initial polling interval is 5 seconds.

## Front-Channel and Back-Channel Logout

After you configure the two optional URIs for a client, when a user signs out of LynkAuth:

- **Front-channel**: LynkAuth returns an intermediate page containing only hidden iframes, which load `frontchannel_logout_uri?iss=...` in sequence, then redirects to `post_logout_redirect_uri` (if registered) after 1.2 seconds.
- **Back-channel**: LynkAuth sends `POST` with `logout_token=<JWT>` to `backchannel_logout_uri`. The JWT is signed with the same RS256 key as the ID Token and contains `iss`, `sub`, `aud`, `iat`, `exp`, `jti`, and `events: {"http://schemas.openid.net/event/backchannel-logout": {}}`. The receiver should verify the signature, `iss`, `aud`, and `events`.

In discovery, both `frontchannel_logout_supported` and `backchannel_logout_supported` are `true`, while `*_session_supported` is `false` (this version does not issue a `sid`; logout notifications are account-level).

## Validate the ID Token

- Read `jwks_uri` from `{issuer}/.well-known/openid-configuration`, fetch the public keys, and select the key by `kid`.
- Verify that the signing algorithm is `RS256`, `iss` matches the issuer, `aud` contains your `client_id`, and `exp` has not expired.
- If the authorization request included a `nonce`, verify that the `nonce` in the ID Token matches.
- Read `auth_time` when you need the sign-in time.

## Python Pseudocode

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

For production projects, use a mature client library such as `authlib`, `openid-client`, or `next-auth`, and set `issuer` to the LynkAuth URL to handle discovery automatically.