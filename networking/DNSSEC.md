# DNSSEC

## Table of Contents
1. [What DNSSEC Is](#what-dnssec-is)
2. [Why DNSSEC Matters](#why-dnssec-matters)
3. [What DNSSEC Protects and Does Not Protect](#what-dnssec-protects-and-does-not-protect)
4. [Core DNSSEC Records](#core-dnssec-records)
5. [Chain of Trust](#chain-of-trust)
6. [Validation Flow](#validation-flow)
7. [Operational Concepts](#operational-concepts)
8. [Common Vulnerabilities and Misconfigurations](#common-vulnerabilities-and-misconfigurations)
9. [Junior Cybersecurity Checklist](#junior-cybersecurity-checklist)
10. [Tools and Examples](#tools-and-examples)
11. [Summary](#summary)

## What DNSSEC Is

**DNSSEC** stands for **Domain Name System Security Extensions**. It adds cryptographic integrity and authenticity to DNS responses.

DNS answers normally tell clients things like:

```text
example.com -> 93.184.216.34
```

DNSSEC helps prove that the answer came from the legitimate DNS zone and was not modified.

Related notes:
- [Cryptography Fundamentals](../cryptography/symmetric%20and%20assymmetric%20cryptography.md)
- [Symmetric and Asymmetric Cryptography Top-Up Notes](../cryptography/symmetric%20and%20asymmetric%20cryptography%20topup.md)
- [TLS / HTTPS](TLS%20HTTPS.md)

## Why DNSSEC Matters

DNS is core internet infrastructure. If attackers can poison or spoof DNS, they can redirect users to malicious systems.

Attack examples:
- Redirect `bank.com` to a phishing server
- Redirect software updates to malware
- Redirect email records to attacker-controlled mail servers
- Interfere with certificate issuance validation

DNSSEC helps prevent forged DNS data from being accepted by validating resolvers.

## What DNSSEC Protects and Does Not Protect

### DNSSEC Protects

DNSSEC provides:
- Origin authentication of DNS data
- Integrity of DNS data
- Authenticated denial of existence

Meaning:

```text
The resolver can verify that a DNS answer was signed by the legitimate zone.
```

### DNSSEC Does Not Protect

DNSSEC does not provide:
- Confidentiality
- Encryption of DNS queries
- Protection from traffic observation
- Protection if the legitimate zone publishes malicious records
- Automatic protection for the web session after DNS resolution

For DNS privacy, look at:
- DNS over HTTPS
- DNS over TLS

For web traffic protection, use:
- [TLS / HTTPS](TLS%20HTTPS.md)

## Core DNSSEC Records

### DNSKEY

The DNSKEY record contains a public key for the zone.

Used to verify DNSSEC signatures.

### RRSIG

The RRSIG record is a digital signature over a DNS record set.

Example concept:

```text
A record set for example.com is signed.
Resolver verifies signature using DNSKEY.
```

### DS

The Delegation Signer record connects a child zone to its parent zone.

Example:

```text
.com zone contains DS record for example.com
```

This lets the parent prove which key should be trusted for the child.

### NSEC and NSEC3

These records prove that a DNS name or record type does not exist.

Problem:
- NSEC can allow zone walking.

NSEC3 reduces easy zone walking by using hashed names, though it does not solve every privacy concern.

## Chain of Trust

DNSSEC works through a chain of trust from the DNS root.

```text
Root zone
   |
.com
   |
example.com
   |
www.example.com A record
```

Each parent signs or points to the child zone's key using DS records. A validating resolver starts from a trust anchor, usually the root key, and validates downward.

### Trust Anchor

A trust anchor is a known trusted public key.

For public DNSSEC validation, the root zone key is the main trust anchor.

## Validation Flow

Example: validating `www.example.com`.

```text
1. Resolver asks root for .com information.
2. Resolver validates root signature using root trust anchor.
3. Resolver gets DS record for .com.
4. Resolver validates .com DNSKEY using DS and signatures.
5. Resolver gets DS record for example.com from .com.
6. Resolver validates example.com DNSKEY.
7. Resolver validates RRSIG over www.example.com A record.
8. If all checks pass, answer is secure.
```

If validation fails, a validating resolver should return an error instead of the suspicious answer.

Common failure result:

```text
SERVFAIL
```

## Operational Concepts

### Zone Signing Key and Key Signing Key

Many DNSSEC deployments separate keys:

| Key | Purpose |
|---|---|
| ZSK | Signs DNS record sets |
| KSK | Signs DNSKEY records and connects to DS record |

The ZSK may rotate more often. The KSK is more sensitive because it anchors trust from the parent.

### Key Rollover

DNSSEC keys need periodic rollover or emergency replacement.

Rollover must be planned carefully because DNS caching can cause validation failures if records are changed too quickly.

### TTL and Caching

DNSSEC records are cached like normal DNS records. TTLs affect how quickly changes propagate.

Poorly planned changes can cause:
- Broken validation
- SERVFAIL responses
- Domain outage

### Signed Zone but Missing Parent DS

A zone may be signed internally but not linked from the parent zone. In that case, public resolvers may not have a complete chain of trust.

## Common Vulnerabilities and Misconfigurations

### Broken Chain of Trust

If DS records do not match the child zone keys, validation fails.

Common causes:
- Key rollover mistake
- Wrong DS record at registrar
- Old DS record left in parent zone
- DNS provider migration error

### Expired Signatures

RRSIG records have validity periods.

If signatures expire, validating resolvers reject the zone data.

### Weak Algorithms

Older algorithms may be deprecated or discouraged.

Review:
- DNSKEY algorithm
- DS digest type
- Key size
- Provider recommendations

### NSEC Zone Walking

If NSEC is used, attackers may enumerate zone names.

Risk depends on the zone:
- Public website records may not matter much
- Internal-like names exposed publicly can leak useful recon information

### No DNSSEC Where It Matters

Not every organization deploys DNSSEC, but high-value domains should consider it.

Important zones:
- Main public domain
- Email domains
- Software update domains
- Login and identity domains
- Financial or government domains

### Assuming DNSSEC Encrypts DNS

DNSSEC does not hide queries.

If confidentiality is required, use encrypted DNS transports such as DoT or DoH.

## Junior Cybersecurity Checklist

When reviewing DNSSEC, check:

- Is the domain signed?
- Does the parent zone have a DS record?
- Does the chain of trust validate?
- Are signatures expired?
- Are algorithms modern and accepted?
- Is key rollover documented?
- Are DNS provider and registrar responsibilities clear?
- Are important subdomains covered?
- Are validation failures monitored?
- Are DNS changes tested before rollout?
- Is NSEC exposing sensitive hostnames?
- Are email-related records protected where possible?
- Are DNSSEC failures included in incident response plans?

## Tools and Examples

### dig DNSSEC Query

```bash
dig example.com A +dnssec
```

Look for:
- `RRSIG` records
- `ad` flag if using a validating resolver

### Check DNSKEY

```bash
dig example.com DNSKEY +dnssec
```

### Check DS at Parent

```bash
dig example.com DS +dnssec
```

### Trace Validation Path

```bash
dig example.com A +trace +dnssec
```

### delv

`delv` performs DNSSEC validation checks.

```bash
delv example.com
```

Useful result:

```text
fully validated
```

Problem result:

```text
validation failure
```

## Context Example

Imagine an attacker poisons a resolver and tries to make:

```text
login.example.com -> attacker IP
```

Without DNSSEC, a resolver might cache the forged answer if the attack succeeds.

With DNSSEC validation:

```text
1. Attacker sends forged A record.
2. Resolver asks for valid DNSSEC signature.
3. Attacker cannot create valid RRSIG without the zone private key.
4. Resolver rejects the forged answer.
```

## Summary

DNSSEC protects DNS integrity and authenticity by signing DNS data and validating a chain of trust from the root. It does not encrypt DNS traffic, but it helps prevent spoofed or poisoned DNS records from being trusted. For cybersecurity review, focus on chain validation, DS records, key rollover, expired signatures, algorithms, monitoring, and whether sensitive zones are properly signed.
