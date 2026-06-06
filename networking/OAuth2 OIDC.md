# OAuth 2.0 / OpenID Connect

## Table of Contents
1. [What OAuth 2.0 and OIDC Are](#what-oauth-20-and-oidc-are)
2. [OAuth Roles](#oauth-roles)
3. [Tokens](#tokens)
4. [Common OAuth Flows](#common-oauth-flows)
5. [OpenID Connect](#openid-connect)
6. [Real-World Example](#real-world-example)
7. [Common Vulnerabilities](#common-vulnerabilities)
8. [Junior Cybersecurity Checklist](#junior-cybersecurity-checklist)
9. [Tools and Examples](#tools-and-examples)
10. [Summary](#summary)

## What OAuth 2.0 and OIDC Are

**OAuth 2.0** is an authorization framework. It lets one application access resources on behalf of a user without giving that application the user's password.

**OpenID Connect**, often called **OIDC**, is an identity layer built on top of OAuth 2.0. It adds login and user identity.

Simple difference:

```text
OAuth 2.0 = delegated authorization
OIDC      = authentication/login + user identity on top of OAuth 2.0
```

Example:

```text
OAuth: Let a calendar app read my Google Calendar.
OIDC: Let me sign in to an app using my Google account.
```

Related notes:
- [TLS / HTTPS](TLS%20HTTPS.md)
- [Cryptography Fundamentals](../cryptography/symmetric%20and%20assymmetric%20cryptography.md)
- [Symmetric and Asymmetric Cryptography Top-Up Notes](../cryptography/symmetric%20and%20asymmetric%20cryptography%20topup.md)

OAuth and OIDC should always be protected by HTTPS because tokens are bearer credentials.

## OAuth Roles

| Role | Meaning |
|---|---|
| Resource Owner | The user who owns the data |
| Client | The app requesting access |
| Authorization Server | Server that authenticates user and issues tokens |
| Resource Server | API that accepts access tokens |
| User Agent | Browser or mobile web view used by the user |

Example:

```text
User = resource owner
Photo printing app = client
Google authorization server = authorization server
Google Photos API = resource server
Browser = user agent
```

## Tokens

### Access Token

An access token is presented to an API to access protected resources.

Example:

```http
GET /api/invoices HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
```

If an attacker steals a bearer access token, they may be able to use it until it expires.

### Refresh Token

A refresh token is used to obtain new access tokens.

Refresh tokens are more sensitive because they often live longer.

Protect refresh tokens with:
- Secure storage
- Rotation
- Reuse detection
- Short reasonable lifetime
- Client binding where possible

### ID Token

An ID token is specific to OIDC. It tells the client information about the authenticated user.

Typical claims:
- `iss`: issuer
- `sub`: subject/user ID
- `aud`: intended audience/client
- `exp`: expiration time
- `iat`: issued-at time
- `nonce`: replay protection
- `email`: user email if scope allows

Important:

```text
Access tokens are for APIs.
ID tokens are for clients to understand user login identity.
```

Do not use an ID token as an API authorization token unless the system is explicitly designed that way.

### JWT

Many OAuth/OIDC systems use JSON Web Tokens.

JWT structure:

```text
header.payload.signature
```

The payload is usually Base64URL-encoded, not encrypted. Anyone with the token can decode and read the claims unless JWE encryption is used.

## Common OAuth Flows

### Authorization Code Flow with PKCE

This is the recommended flow for most modern apps, including browser-based and mobile apps.

PKCE stands for **Proof Key for Code Exchange**. It protects against authorization code interception.

Flow:

```text
1. Client creates code_verifier and code_challenge.
2. User is redirected to authorization server.
3. User authenticates and consents.
4. Authorization server redirects back with authorization code.
5. Client sends authorization code and code_verifier to token endpoint.
6. Authorization server validates PKCE.
7. Client receives access token, and possibly refresh token and ID token.
```

Visual:

```text
User Browser -> Client App -> Authorization Server
      |              |                |
      | login/consent|                |
      |<-------------|                |
      | authorization code            |
      |--------------> Token request  |
      |              |--------------->|
      |              | access token   |
      |              |<---------------|
```

### Client Credentials Flow

Used for machine-to-machine access where no user is involved.

Example:

```text
Backup service calls monitoring API using its own client credentials.
```

Risk:
- Client secret exposure
- Overly broad scopes
- Lack of token audience validation

### Device Authorization Flow

Used for devices with limited input, such as TVs or CLI tools.

Flow:

```text
1. Device shows a code.
2. User opens a URL on another device.
3. User logs in and enters code.
4. Device polls token endpoint.
5. Device receives token after approval.
```

### Deprecated or Risky Flow: Implicit Flow

The implicit flow returns tokens directly in the browser redirect.

It is generally discouraged for modern applications because tokens can leak through:
- Browser history
- Referrer headers
- Logs
- Malicious scripts

Use Authorization Code with PKCE instead.

## OpenID Connect

OIDC adds identity features to OAuth 2.0.

Key OIDC additions:
- ID token
- UserInfo endpoint
- Standard identity scopes
- Discovery document
- Standard claims

Common scopes:

| Scope | Meaning |
|---|---|
| openid | Required for OIDC |
| profile | Basic profile claims |
| email | Email claims |
| offline_access | Request refresh token |

OIDC discovery URL pattern:

```text
https://issuer.example.com/.well-known/openid-configuration
```

This document includes:
- Authorization endpoint
- Token endpoint
- JWKS URI
- Supported signing algorithms
- Issuer value

### JWKS

JWKS stands for **JSON Web Key Set**. It publishes public keys used to verify token signatures.

The application must verify:
- Token signature
- Issuer
- Audience
- Expiration
- Not-before time if present
- Nonce for OIDC login flows
- Algorithm is expected

## Real-World Example

Scenario:

```text
You use "Sign in with Google" to access a project management app.
```

What happens:

```text
1. Project app redirects browser to Google authorization endpoint.
2. You authenticate with Google.
3. Google asks for consent if needed.
4. Google redirects back to the project app with an authorization code.
5. Project app exchanges the code for tokens.
6. Project app validates the ID token.
7. Project app creates its own local session cookie.
8. Project app may use access token to call Google APIs if permission was granted.
```

Important context:

```text
OAuth/OIDC login does not automatically mean the app should trust every user from that identity provider.
```

The app still needs authorization rules such as:
- Allowed email domains
- Required groups
- User provisioning status
- Role mapping
- Tenant restrictions

## Common Vulnerabilities

### Redirect URI Manipulation

If the authorization server accepts weak redirect URIs, attackers may steal authorization codes or tokens.

Bad pattern:

```text
https://client.example.com/*
```

Better:

```text
https://client.example.com/oauth/callback
```

### Missing State Parameter

The `state` parameter helps prevent CSRF in OAuth flows.

If missing or predictable, attackers may force a victim into a flow controlled by the attacker.

### Missing PKCE

Without PKCE, intercepted authorization codes may be exchanged by attackers.

Modern public clients should use PKCE.

### Token Stored Insecurely

Risky places:
- localStorage for browser apps
- URL fragments
- Logs
- Git repos
- Mobile storage without platform protection
- Plaintext config files

### JWT Validation Mistakes

Common mistakes:
- Not validating signature
- Accepting `alg: none`
- Not validating `aud`
- Not validating `iss`
- Ignoring expiration
- Trusting decoded claims before verification
- Confusing ID tokens and access tokens

### Overly Broad Scopes

Example:

```text
App asks for full mailbox access when it only needs email address.
```

Use least privilege scopes.

### Long-Lived Tokens

Long token lifetimes increase damage if tokens are stolen.

Better:
- Short-lived access tokens
- Refresh token rotation
- Revocation support
- Device/session monitoring

### Broken Logout

OIDC systems often have multiple sessions:
- Local application session
- Identity provider session
- Refresh token/session at authorization server

Logging out of one does not always log out of the others.

## Junior Cybersecurity Checklist

When reviewing OAuth/OIDC, check:

- Is HTTPS enforced for all OAuth endpoints?
- Is Authorization Code with PKCE used?
- Is the implicit flow avoided?
- Are redirect URIs exact and pre-registered?
- Is `state` used and validated?
- Is `nonce` used for OIDC login?
- Are JWT signatures verified?
- Are `iss`, `aud`, and `exp` validated?
- Are tokens kept out of URLs and logs?
- Are scopes least privilege?
- Are refresh tokens rotated?
- Are client secrets protected?
- Are public clients treated as unable to keep secrets?
- Is logout behavior understood and tested?
- Are users mapped to roles securely after login?
- Are admin APIs protected by proper scopes and authorization checks?

## Tools and Examples

### Decode JWT Without Trusting It

You can decode a JWT to inspect claims, but decoding is not validation.

```text
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

Check:
- `alg`
- `iss`
- `aud`
- `exp`
- `scope`
- `sub`
- `client_id`

### curl Token Request Example

```bash
curl -X POST https://auth.example.com/oauth/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=authorization_code' \
  -d 'code=AUTH_CODE_HERE' \
  -d 'redirect_uri=https://client.example.com/oauth/callback' \
  -d 'client_id=CLIENT_ID' \
  -d 'code_verifier=CODE_VERIFIER'
```

### Discovery Document

```bash
curl https://auth.example.com/.well-known/openid-configuration
```

Look for:
- Issuer
- Authorization endpoint
- Token endpoint
- JWKS URI
- Supported algorithms

## Summary

OAuth 2.0 handles delegated authorization, while OIDC adds authentication and identity. The most important security checks are correct HTTPS usage, exact redirect URIs, PKCE, `state`, `nonce`, token validation, least privilege scopes, secure token storage, and strong role mapping after login.
