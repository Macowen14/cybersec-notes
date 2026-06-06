# SSH / SFTP

## Table of Contents
1. [What SSH and SFTP Are](#what-ssh-and-sftp-are)
2. [Why SSH Matters](#why-ssh-matters)
3. [How SSH Works](#how-ssh-works)
4. [Authentication Methods](#authentication-methods)
5. [SFTP](#sftp)
6. [Common SSH Use Cases](#common-ssh-use-cases)
7. [Common Vulnerabilities](#common-vulnerabilities)
8. [Junior Cybersecurity Checklist](#junior-cybersecurity-checklist)
9. [Tools and Examples](#tools-and-examples)
10. [Summary](#summary)

## What SSH and SFTP Are

**SSH** stands for **Secure Shell**. It provides encrypted remote access to systems.

**SFTP** stands for **SSH File Transfer Protocol**. It transfers files over an SSH connection.

SSH commonly protects:
- Remote Linux administration
- Network device administration
- Git operations
- Tunnels and port forwarding
- Secure file transfer
- Automation and deployment pipelines

Related crypto notes:
- [Cryptography Fundamentals](../cryptography/symmetric%20and%20assymmetric%20cryptography.md)
- [Symmetric and Asymmetric Cryptography Top-Up Notes](../cryptography/symmetric%20and%20asymmetric%20cryptography%20topup.md)

## Why SSH Matters

SSH replaced insecure remote administration protocols such as Telnet and rlogin.

Telnet sends data in plaintext:

```text
Username: admin
Password: Password123
```

SSH encrypts the session so attackers on the network cannot read commands, passwords, or file contents.

Default SSH port:

```text
TCP 22
```

## How SSH Works

SSH has three major layers:

| Layer | Purpose |
|---|---|
| Transport layer | Key exchange, encryption, server authentication, integrity |
| Authentication layer | User authentication |
| Connection layer | Shell sessions, commands, port forwarding, SFTP channels |

### Simplified SSH Connection Flow

```text
1. Client connects to server on TCP 22.
2. Client and server exchange protocol versions.
3. They negotiate algorithms.
4. They perform key exchange.
5. Server proves identity using its host key.
6. Encrypted channel is established.
7. User authenticates with password, public key, certificate, or MFA.
8. Client opens shell, command, tunnel, or SFTP channel.
```

### Host Keys

An SSH server has a **host key**. This key identifies the server.

When connecting for the first time, the client may show:

```text
The authenticity of host 'server1' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting?
```

If accepted, the host key is stored in:

```text
~/.ssh/known_hosts
```

On later connections, the client checks whether the host key matches. If it changes unexpectedly, SSH warns about a possible man-in-the-middle attack.

### SSH Cryptography

SSH uses hybrid cryptography:

| Step | Crypto Used |
|---|---|
| Key exchange | Diffie-Hellman, ECDH, or Curve25519 |
| Server identity | Host key signature |
| Session encryption | Symmetric encryption such as AES or ChaCha20 |
| Integrity | MAC or authenticated encryption |
| User public key login | Digital signature with user's private key |

## Authentication Methods

### Password Authentication

The user enters a password. It is encrypted inside SSH, but it is still vulnerable to:
- Password spraying
- Brute force
- Credential reuse
- Phishing
- Weak passwords

### Public Key Authentication

The user has a private key and the server stores the matching public key.

Common files:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
~/.ssh/authorized_keys
```

Flow:

```text
1. Server sends a challenge.
2. Client signs the challenge with the private key.
3. Server verifies the signature using the public key in authorized_keys.
4. If valid, login succeeds.
```

The private key should be protected with:
- Strong passphrase
- Correct file permissions
- Secure storage
- Agent forwarding controls

### SSH Certificates

Large organizations may use SSH certificates instead of manually managing many keys.

Benefits:
- Short-lived access
- Centralized trust
- Easier key rotation
- Better automation

### MFA with SSH

SSH can support MFA through:
- PAM
- Duo
- TOTP
- Hardware security keys
- FIDO2/U2F-backed SSH keys

## SFTP

SFTP is not the same as FTPS.

| Protocol | Meaning |
|---|---|
| FTP | Old plaintext file transfer |
| FTPS | FTP protected by TLS |
| SFTP | File transfer subsystem over SSH |
| SCP | File copy over SSH, older and simpler |

SFTP uses the SSH connection, so it benefits from SSH encryption, server authentication, and user authentication.

Common SFTP use cases:
- Uploading backups
- Pulling logs
- File exchange with vendors
- Secure batch transfers
- Automation jobs

Example:

```bash
sftp user@example.com
```

Batch example:

```bash
sftp user@example.com
sftp> put report.csv
sftp> get logs.zip
sftp> exit
```

## Common SSH Use Cases

### Remote Shell

```bash
ssh admin@server1.example.com
```

### Run a Single Command

```bash
ssh admin@server1.example.com 'systemctl status nginx'
```

### Copy Files with SFTP

```bash
sftp admin@server1.example.com
```

### Local Port Forwarding

```bash
ssh -L 8080:internal-web:80 admin@jumpbox
```

This lets your local machine access `internal-web:80` through the SSH connection to `jumpbox`.

### Jump Host

```bash
ssh -J admin@jumpbox admin@internal-server
```

Jump hosts are common in segmented environments where internal servers are not directly reachable.

## Common Vulnerabilities

### Password Login Exposed to the Internet

Public SSH with password login is frequently attacked.

Risks:
- Brute force
- Password spraying
- Credential stuffing
- Botnet scanning

Better controls:
- Disable password login where possible
- Use keys or certificates
- Require MFA
- Restrict source IPs
- Use fail2ban or equivalent controls

### Root Login Allowed

Direct root login increases risk because attackers only need to guess one known username.

Better:

```text
PermitRootLogin no
```

Admins should log in with named accounts and use `sudo`.

### Weak or Old Algorithms

Avoid:
- SSHv1
- DSA keys
- Weak Diffie-Hellman groups
- CBC ciphers where avoidable
- MD5 fingerprints

Prefer:
- SSHv2
- Ed25519 keys
- ECDSA or RSA with strong sizes where Ed25519 is unavailable
- Curve25519 key exchange
- ChaCha20-Poly1305 or AES-GCM where supported

### Private Key Exposure

If a private key is stolen, attackers may log in without knowing the user's password.

Check for:
- Private keys committed to Git
- Keys without passphrases
- Keys copied across many systems
- Shared admin keys
- Old keys still present in `authorized_keys`

### Agent Forwarding Abuse

SSH agent forwarding can let a compromised remote host use your local agent to authenticate elsewhere.

Risk:

```text
Attacker compromises server A.
You SSH to server A with agent forwarding.
Attacker uses your forwarded agent to access server B.
```

Use agent forwarding only when needed.

### Overly Broad authorized_keys

The `authorized_keys` file can contain options to restrict keys.

Useful restrictions:
- `from=`
- `command=`
- `no-agent-forwarding`
- `no-port-forwarding`
- `no-pty`

Example:

```text
from="10.10.10.0/24",no-agent-forwarding ssh-ed25519 AAAA...
```

## Junior Cybersecurity Checklist

When reviewing SSH/SFTP, check:

- Is SSH exposed to the internet?
- Is password authentication enabled?
- Is root login disabled?
- Are users using unique accounts?
- Are old accounts removed?
- Are private keys protected with passphrases?
- Are shared SSH keys being used?
- Are stale keys present in `authorized_keys`?
- Is MFA required for administrative access?
- Are old algorithms disabled?
- Are SSH logs monitored?
- Are failed login spikes investigated?
- Are SFTP users chrooted or restricted where needed?
- Is agent forwarding disabled by default?
- Are jump hosts hardened and logged?
- Are file transfer directories permissioned correctly?

## Tools and Examples

### Check SSH Server Algorithms

```bash
nmap --script ssh2-enum-algos -p 22 example.com
```

### Verbose SSH Debug

```bash
ssh -vvv user@example.com
```

Useful for troubleshooting:
- Key offered
- Authentication method
- Host key negotiation
- Algorithm negotiation

### Check Login Logs

Common Linux logs:

```text
/var/log/auth.log
/var/log/secure
```

Look for:
- Failed password attempts
- Invalid users
- Accepted publickey events
- Logins from unusual IPs
- Repeated attempts against `root`

### Example Secure sshd_config Ideas

```text
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
X11Forwarding no
AllowUsers alice bob
```

Exact settings depend on the environment, but the goal is to reduce exposed authentication paths.

## Summary

SSH is the standard protocol for secure remote administration, tunneling, automation, and SFTP file transfer. For cybersecurity work, pay close attention to exposed SSH services, password login, root login, stale keys, weak algorithms, private key protection, MFA, logging, and jump host controls.
