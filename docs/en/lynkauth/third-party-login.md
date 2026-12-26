---
order: 8
---

# Third-Party Login

This page explains how to use LynkAuth as an authentication client and connect it to GitHub and other identity providers (upstreams) for sign-in.

## GitHub

1. GitHub → Settings → Developer settings → OAuth Apps → New OAuth App

![](./third-gh-1.jpg)
![](./third-gh-2.jpg)
![](./third-gh-3.jpg)

2. Set the Authorization callback URL to `https://auth.example.com/oauth/upstream/github/callback` and fill in the remaining fields as needed.

![](./third-gh-4.jpg)

3. Enter the Client ID, Client Secret, and other details under "Third-Party Login → GitHub" in the LynkAuth admin console, then enable the provider.

## Microsoft

1. In the Azure Portal, go to App registrations and create a new app. Choose the account type as needed.
2. Set the Redirect URI to `https://auth.example.com/oauth/upstream/microsoft/callback`.
3. Create a client secret under Certificates & secrets.
4. Enter the Client ID and Secret in the admin console. The default scope is `openid profile email User.Read`.

## Other Providers

Any service that supports OAuth2 / OIDC can be integrated:

1. Create a third-party login provider, select "Custom", and enter the authorization, token, and userinfo endpoints.
2. Select the client authentication method for the token endpoint (`post` or `basic`), and enable PKCE if needed.
3. In `mapping`, map local fields to the field names in the upstream JSON response, such as `sub`, `preferred_username`, `email`, and `picture`.
4. For OIDC services, click "Auto-discover" and enter the issuer to populate endpoints and other details automatically.

All upstream callback URLs use the following format:

```
{issuer}/oauth/upstream/{key}/callback
```