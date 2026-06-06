# TLS / HTTPS

## Table of Contents
1. [What TLS and HTTPS Are](#what-tls-and-https-are)
2. [Why TLS Matters](#why-tls-matters)
3. [Core Cryptography Concepts](#core-cryptography-concepts)
4. [TLS 1.3 Handshake](#tls-13-handshake)
5. [TLS 1.2 Handshake](#tls-12-handshake)
6. [Certificates and PKI](#certificates-and-pki)
7. [HTTPS in Practice](#https-in-practice)
8. [Common Vulnerabilities](#common-vulnerabilities)
9. [Junior Cybersecurity Checklist](#junior-cybersecurity-checklist)
10. [Tools and Examples](#tools-and-examples)
11. [Summary](#summary)

## What TLS and HTTPS Are

**TLS** stands for **Transport Layer Security**. It is the cryptographic protocol that protects data in transit between two systems.

**HTTPS** means **HTTP over TLS**. HTTP is the web application protocol; TLS is the secure tunnel protecting it.

```text
HTTP  = web request/response with no built-in encryption
TLS   = encrypted and authenticated transport channel
HTTPS = HTTP running inside TLS
```

When you visit:

```text
https://example.com
```

the browser first creates a TLS connection to the server. After that secure channel exists, normal HTTP requests and responses travel inside it.

Related crypto notes:
- [Cryptography Fundamentals](../cryptography/symmetric%20and%20assymmetric%20cryptography.md)
- [Symmetric and Asymmetric Cryptography Top-Up Notes](../cryptography/symmetric%20and%20asymmetric%20cryptography%20topup.md)

## Why TLS Matters

TLS provides three major protections.

| Protection | Meaning | Example |
|---|---|---|
| Confidentiality | Attackers cannot read traffic contents | Login passwords are encrypted |
| Integrity | Attackers cannot silently modify traffic | A bank transfer amount cannot be changed in transit |
| Authentication | Client can verify server identity | Browser confirms it is really talking to `bank.com` |

Without TLS, a person on the same network could observe or modify traffic.

Examples of exposed data over plain HTTP:
- Passwords
- Session cookies
- API tokens
- Search queries
- Personal information
- Internal application paths

## Core Cryptography Concepts

TLS combines several cryptographic building blocks.

| Concept | TLS Role |
|---|---|
| Asymmetric cryptography | Authenticates the server and signs handshake data |
| Diffie-Hellman/ECDHE | Establishes a shared secret |
| Symmetric encryption | Encrypts application data after the handshake |
| Hashing | Supports transcript integrity and key derivation |
| Digital certificates | Bind a public key to a domain name |
| Key derivation | Creates multiple traffic keys from the handshake secret |

TLS does not usually use public-key cryptography to encrypt all web traffic because that would be inefficient. Instead, it uses asymmetric cryptography during the handshake, then switches to fast symmetric encryption for the data.

## TLS 1.3 Handshake

TLS 1.3 is the modern TLS version. It is faster and safer than older versions because it removed many legacy algorithms and handshake options.

### Simple TLS 1.3 Flow

```text
1. ClientHello
   Client sends supported TLS versions, cipher suites, random value, and key share.

2. ServerHello
   Server chooses TLS version/cipher suite and sends its key share.

3. Shared Secret
   Client and server calculate the same shared secret using ECDHE.

4. Server Certificate
   Server sends certificate proving its public key belongs to the domain.

5. CertificateVerify
   Server signs handshake data to prove it owns the private key.

6. Finished
   Both sides verify handshake integrity.

7. Application Data
   HTTP traffic is encrypted using symmetric session keys.
```

### Visual Flow

```text
Browser                                      Web Server
   |  ClientHello + key share                     |
   |--------------------------------------------->|
   |  ServerHello + key share                     |
   |  Certificate + CertificateVerify + Finished |
   |<---------------------------------------------|
   |  Finished                                    |
   |--------------------------------------------->|
   |  Encrypted HTTP request/response             |
   |<============================================>|
```

### Forward Secrecy

TLS 1.3 uses ephemeral key exchange by default. This gives **forward secrecy**.

Forward secrecy means:

```text
If the server private key is stolen later, old captured TLS sessions should still remain protected.
```

This matters because attackers can capture encrypted traffic today and try to decrypt it later. Forward secrecy reduces that risk.

## TLS 1.2 Handshake

TLS 1.2 is still common, but it supports both strong and weak configurations.

Strong TLS 1.2 usually uses:
- ECDHE for key exchange
- RSA or ECDSA certificates for authentication
- AES-GCM or ChaCha20-Poly1305 for encryption

Weak or legacy TLS 1.2 may use:
- Static RSA key exchange
- CBC cipher suites without proper protections
- SHA-1 signatures
- Weak Diffie-Hellman groups

### Why TLS 1.2 Needs More Care

TLS 1.2 is not automatically bad, but it has more dangerous options. A server can support TLS 1.2 securely or insecurely depending on enabled ciphers and protocol settings.

## Certificates and PKI

TLS server authentication depends on certificates.

An X.509 certificate usually contains:
- Subject name
- Subject Alternative Names
- Public key
- Issuer
- Validity dates
- Signature algorithm
- Key usage extensions
- Certificate authority signature

### Certificate Chain

```text
Root CA
   |
Intermediate CA
   |
Server Certificate
```

The browser trusts the Root CA. The Root CA signs or delegates to an Intermediate CA. The Intermediate CA signs the server certificate.

### Subject Alternative Name

Modern browsers validate the domain using the **Subject Alternative Name** extension.

Example:

```text
DNS Name: example.com
DNS Name: www.example.com
```

If the certificate does not contain the requested domain, the browser should reject it.

## HTTPS in Practice

### Example HTTPS Request

After the TLS handshake:

```http
GET /account HTTP/1.1
Host: example.com
Cookie: sessionid=...
```

This HTTP request is encrypted inside TLS. A network observer can usually still see:
- Destination IP address
- Destination port
- Server Name Indication unless encrypted client hello is used
- Timing
- Approximate traffic size

The observer should not see:
- URL path
- Cookies
- Request body
- Response body
- Authorization headers

### SNI

**Server Name Indication** lets the client tell the server which hostname it wants during TLS setup.

This is needed because many websites can share one IP address.

Risk:
- Traditional SNI is visible to network observers.
- It can reveal which hostname a user is visiting.

## Common Vulnerabilities

### Expired or Invalid Certificates

An expired certificate breaks trust and may train users to ignore warnings.

Check for:
- Expired certificate
- Wrong hostname
- Missing intermediate certificate
- Self-signed certificate in production
- Weak signature algorithm

### Weak TLS Versions

Avoid:
- SSLv2
- SSLv3
- TLS 1.0
- TLS 1.1

Prefer:
- TLS 1.3
- TLS 1.2 with strong configuration

### Weak Cipher Suites

Risky cipher choices include:
- RC4
- DES
- 3DES
- Export-grade ciphers
- Anonymous Diffie-Hellman
- NULL encryption
- MD5-based suites

### Missing HSTS

**HTTP Strict Transport Security** tells browsers to use HTTPS automatically for future visits.

Example header:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Without HSTS, users may be exposed to SSL stripping attacks where an attacker forces the first connection to use HTTP.

### Mixed Content

Mixed content happens when an HTTPS page loads resources over plain HTTP.

Examples:
- Scripts over HTTP
- Images over HTTP
- CSS over HTTP
- API calls over HTTP

Active mixed content such as scripts is especially dangerous because attackers can modify it.

### Certificate Validation Disabled

Applications sometimes disable certificate validation during development and accidentally ship that behavior.

Dangerous examples:
- Accept all certificates
- Ignore hostname mismatch
- Disable chain validation
- Trust any self-signed certificate

This enables man-in-the-middle attacks.

### Insecure Cookies

HTTPS does not automatically protect cookies if cookie flags are wrong.

Important cookie flags:

| Flag | Purpose |
|---|---|
| Secure | Cookie is sent only over HTTPS |
| HttpOnly | JavaScript cannot read the cookie |
| SameSite | Helps reduce CSRF risk |

Example:

```http
Set-Cookie: sessionid=abc; Secure; HttpOnly; SameSite=Lax
```

## Junior Cybersecurity Checklist

When reviewing TLS/HTTPS, check:

- Is HTTPS enforced everywhere?
- Does HTTP redirect to HTTPS?
- Is HSTS enabled?
- Is TLS 1.0/1.1 disabled?
- Is SSL disabled?
- Are weak cipher suites disabled?
- Is the certificate valid and not expired?
- Does the certificate match the hostname?
- Is the certificate chain complete?
- Are private keys protected?
- Are cookies marked `Secure` and `HttpOnly`?
- Is mixed content present?
- Are API clients validating certificates?
- Are internal admin portals also using HTTPS?
- Are load balancers and reverse proxies configured securely?

## Tools and Examples

### OpenSSL

Check certificate and TLS connection:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Look for:
- Certificate chain
- Protocol version
- Cipher suite
- Verification result
- Expiry dates

### curl

Check headers:

```bash
curl -I https://example.com
```

Look for:
- Strict-Transport-Security
- Set-Cookie flags
- Redirect behavior

### nmap

Check TLS versions and ciphers:

```bash
nmap --script ssl-enum-ciphers -p 443 example.com
```

### Browser DevTools

Use the Security tab to inspect:
- Certificate
- TLS version
- Mixed content
- Secure context status

## Summary

TLS is the secure transport foundation used by HTTPS and many other protocols. It authenticates servers using certificates, negotiates shared secrets with key exchange, and protects application traffic using symmetric encryption. For cybersecurity work, focus on certificate validity, protocol versions, cipher suites, HSTS, cookie flags, and whether applications properly validate certificates.
