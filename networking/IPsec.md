# IPsec

## Table of Contents
1. [What IPsec Is](#what-ipsec-is)
2. [Why IPsec Matters](#why-ipsec-matters)
3. [Core IPsec Components](#core-ipsec-components)
4. [Transport Mode vs Tunnel Mode](#transport-mode-vs-tunnel-mode)
5. [IKE and Security Associations](#ike-and-security-associations)
6. [Site-to-Site VPN Example](#site-to-site-vpn-example)
7. [Remote Access VPN Context](#remote-access-vpn-context)
8. [Common Vulnerabilities](#common-vulnerabilities)
9. [Junior Cybersecurity Checklist](#junior-cybersecurity-checklist)
10. [Tools and Troubleshooting](#tools-and-troubleshooting)
11. [Summary](#summary)

## What IPsec Is

**IPsec** stands for **Internet Protocol Security**. It is a suite of protocols that protects IP traffic at the network layer.

IPsec can provide:
- Confidentiality
- Integrity
- Authentication
- Anti-replay protection

Common uses:
- Site-to-site VPNs
- Remote access VPNs
- Cloud-to-office connectivity
- Data center interconnects
- Branch office connectivity
- Protecting traffic between sensitive hosts

Related notes:
- [TLS / HTTPS](TLS%20HTTPS.md)
- [Cryptography Fundamentals](../cryptography/symmetric%20and%20assymmetric%20cryptography.md)
- [Symmetric and Asymmetric Cryptography Top-Up Notes](../cryptography/symmetric%20and%20asymmetric%20cryptography%20topup.md)

## Why IPsec Matters

TLS protects application traffic. SSH protects remote administration. IPsec protects traffic at the IP layer.

That means IPsec can protect many applications without each application needing its own encryption.

Example:

```text
Branch Office LAN <==== IPsec Tunnel ====> Headquarters LAN
```

Users at the branch may access internal services as if they were connected privately, while traffic crossing the internet is encrypted.

## Core IPsec Components

### AH

**Authentication Header** provides integrity and authentication but not encryption.

AH protects packet integrity, but it is rarely used in many modern VPN deployments because it does not work well with NAT.

### ESP

**Encapsulating Security Payload** is the most common IPsec protocol.

ESP can provide:
- Encryption
- Integrity
- Authentication
- Anti-replay protection

Most people mean ESP when they talk about an IPsec VPN.

### IKE

**Internet Key Exchange** negotiates IPsec parameters and keys.

Versions:
- IKEv1
- IKEv2

IKEv2 is generally preferred for modern deployments because it is simpler, more reliable, and handles mobility better.

### Security Association

A **Security Association**, or SA, is an agreement about how traffic will be protected.

An SA includes:
- Encryption algorithm
- Integrity algorithm
- Keys
- Lifetime
- Peer identity
- Mode
- Traffic selectors

IPsec SAs are directional. One SA protects outbound traffic and another protects inbound traffic.

## Transport Mode vs Tunnel Mode

### Transport Mode

Transport mode protects the payload of an IP packet but keeps the original IP header.

Use case:

```text
Host-to-host protection
```

Visual:

```text
Original IP Header | Protected Payload
```

### Tunnel Mode

Tunnel mode encapsulates the entire original IP packet inside a new IP packet.

Use case:

```text
Site-to-site VPN
```

Visual:

```text
New IP Header | ESP | Original IP Header + Original Payload
```

Tunnel mode is common for VPNs between gateways.

## IKE and Security Associations

### IKE Phase Concept

IKEv1 is often explained as two phases:

```text
Phase 1: Build a secure management channel between peers.
Phase 2: Negotiate IPsec SAs for actual data traffic.
```

IKEv2 uses a cleaner exchange model, but the high-level idea is similar:

```text
First protect negotiation, then protect data traffic.
```

### IKE Authentication Methods

Common methods:
- Pre-shared key
- Certificates
- EAP for remote access users

Pre-shared keys are easy but risky at scale. Certificates are stronger for larger environments.

### NAT Traversal

IPsec can have trouble with NAT because NAT changes IP headers and ports.

NAT Traversal encapsulates ESP in UDP, commonly:

```text
UDP 4500
```

Common IPsec-related ports/protocols:

| Item | Port/Protocol |
|---|---|
| IKE | UDP 500 |
| NAT-T | UDP 4500 |
| ESP | IP protocol 50 |
| AH | IP protocol 51 |

## Site-to-Site VPN Example

Scenario:

```text
Branch LAN: 10.10.10.0/24
HQ LAN:     10.20.20.0/24
```

Goal:

```text
Traffic between 10.10.10.0/24 and 10.20.20.0/24 should be encrypted over the internet.
```

Simplified flow:

```text
1. Branch firewall sees traffic from 10.10.10.5 to 10.20.20.8.
2. Traffic matches IPsec policy.
3. Branch firewall starts IKE negotiation with HQ firewall.
4. Peers authenticate each other.
5. Peers negotiate encryption and integrity algorithms.
6. IPsec SAs are created.
7. Branch firewall encrypts packet using ESP tunnel mode.
8. HQ firewall decrypts and forwards packet to 10.20.20.8.
```

### Interesting Traffic

VPN devices use crypto ACLs, traffic selectors, or proxy IDs to decide what should enter the tunnel.

Example:

```text
Local subnet:  10.10.10.0/24
Remote subnet: 10.20.20.0/24
```

If selectors do not match on both sides, the tunnel may fail or only partially work.

## Remote Access VPN Context

Remote access IPsec VPNs let individual users connect securely to a network.

Common controls:
- User authentication
- Device posture check
- MFA
- Split tunneling policy
- DNS settings
- Route assignment
- Access control lists

Security question:

```text
After a user connects, what exactly can they reach?
```

VPN access should not automatically equal full internal network access.

## Common Vulnerabilities

### Weak Pre-Shared Keys

Weak PSKs can be brute-forced if attackers capture negotiation material.

Avoid:

```text
CompanyName123
vpnsharedkey
password
```

Use:
- Long random PSKs
- Unique PSKs per peer
- Certificates for scale

### Aggressive Mode in IKEv1

IKEv1 aggressive mode can expose information useful for offline attacks against PSKs.

Prefer:
- IKEv2
- IKEv1 main mode if IKEv1 is required
- Certificate authentication

### Weak Algorithms

Avoid:
- DES
- 3DES
- MD5
- SHA-1 where possible
- Weak DH groups

Prefer:
- AES-GCM
- AES-CBC with strong integrity if GCM is unavailable
- SHA-256 or stronger
- Strong Diffie-Hellman groups
- ECDH groups where supported

### Overly Broad Traffic Selectors

Risky:

```text
Local:  0.0.0.0/0
Remote: 0.0.0.0/0
```

Unless intentionally designed, broad selectors can expose more traffic than needed.

### Split Tunneling Risks

Split tunneling sends only some traffic through the VPN.

Benefits:
- Better performance
- Less bandwidth usage

Risks:
- User device connects to internal network and untrusted networks at the same time
- Internet traffic bypasses corporate inspection
- Compromised endpoint may bridge risk

### Missing Logging

VPN logs are important for:
- Incident response
- User activity review
- Failed login monitoring
- Tunnel instability detection
- Unusual source IP detection

## Junior Cybersecurity Checklist

When reviewing IPsec, check:

- Is IKEv2 used where possible?
- Are weak algorithms disabled?
- Are pre-shared keys strong and unique?
- Are certificates used for larger deployments?
- Is aggressive mode disabled?
- Are traffic selectors as narrow as practical?
- Is tunnel access restricted after connection?
- Is MFA enabled for remote access VPN?
- Is split tunneling intentional and documented?
- Are VPN logs sent to a SIEM?
- Are failed login attempts monitored?
- Are tunnel lifetimes and rekey settings sane?
- Are old unused tunnels removed?
- Are firewall rules limiting peer IPs?
- Are NAT-T requirements understood?

## Tools and Troubleshooting

### Common Symptoms

| Symptom | Possible Cause |
|---|---|
| IKE fails | Wrong PSK, peer IP mismatch, blocked UDP 500/4500 |
| Phase 1 up, traffic fails | Phase 2 selector mismatch, routing issue, firewall rule |
| Tunnel up but no traffic | NAT exemption issue, ACL issue, route missing |
| Intermittent drops | Rekey mismatch, unstable internet, lifetime mismatch |
| One-way traffic | Firewall policy, asymmetric routing, selector mismatch |

### Packet Capture Clues

Look for:
- UDP 500 for IKE
- UDP 4500 for NAT-T
- ESP protocol 50
- Repeated negotiation attempts
- No response from peer

### Useful Questions

- Are both peers using the same IKE version?
- Do encryption, integrity, and DH groups match?
- Are PSKs or certificates correct?
- Are local and remote traffic selectors mirrored?
- Is NAT involved?
- Are firewall rules allowing IPsec?
- Is routing sending traffic toward the tunnel?
- Is the remote subnet overlapping with a local subnet?

## Summary

IPsec protects IP traffic, especially for site-to-site and remote access VPNs. It commonly uses IKE for negotiation and ESP for data protection. For cybersecurity review, focus on IKE version, strong algorithms, PSK/certificate handling, traffic selectors, split tunneling, access control after VPN login, logging, and removal of stale tunnels.
