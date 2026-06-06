# Symmetric and Asymmetric Cryptography Top-Up Notes

## Purpose

This file adds practical study notes to the main cryptography fundamentals file. It focuses on comparisons, deployment choices, common mistakes, attacks, and real-world protocol behavior.

## Fast Comparison

| Area | Symmetric Cryptography | Asymmetric Cryptography |
|---|---|---|
| Keys | Same secret key encrypts and decrypts | Public/private key pair |
| Speed | Fast | Slower |
| Best Use | Bulk data encryption | Key exchange, authentication, digital signatures |
| Main Challenge | Securely sharing the secret key | Trusting the public key |
| Examples | AES, ChaCha20, 3DES | RSA, Diffie-Hellman, ECC, DSA, EdDSA |
| Common Protocol Role | Encrypt application data | Establish identity and negotiate session keys |
| Scalability | Harder as users increase because secrets must be shared | Easier distribution because public keys can be shared |
| Non-repudiation | Not normally provided | Provided by digital signatures when implemented properly |

## The Core Difference

Symmetric cryptography is like a shared secret lock: both parties need the same key. It is efficient, but key distribution is difficult.

Asymmetric cryptography separates keys into:
- **Public key:** shared openly
- **Private key:** kept secret

This solves distribution problems, but asymmetric algorithms are computationally heavier. Because of that, modern systems usually combine both.

## Hybrid Encryption

Most secure systems use hybrid cryptography.

General pattern:

```text
1. Use asymmetric cryptography to authenticate parties or exchange a secret.
2. Derive symmetric session keys from the shared secret.
3. Use symmetric encryption to protect the actual data.
```

This is used because:
- Symmetric encryption is fast for large data.
- Asymmetric cryptography helps solve authentication and key exchange.
- Session keys can be temporary and rotated often.

Example systems:
- TLS/HTTPS
- SSH
- VPNs
- Signal-style secure messaging
- PGP/GPG email encryption

## Symmetric Cryptography Deep Notes

### Block Ciphers

A block cipher encrypts fixed-size blocks of data.

Example:

```text
AES block size = 128 bits
```

If the plaintext is larger than one block, the cipher needs a mode of operation.

### Stream Ciphers

A stream cipher generates a keystream and combines it with plaintext, usually using XOR.

Formula:

```text
Ciphertext = Plaintext XOR Keystream
Plaintext  = Ciphertext XOR Keystream
```

Important rule:

```text
Never reuse the same key and nonce combination.
```

If a stream cipher keystream is reused, attackers may recover information about both plaintexts.

### AES

AES is the most common modern block cipher.

| Version | Key Size | Rounds |
|---|---:|---:|
| AES-128 | 128 bits | 10 |
| AES-192 | 192 bits | 12 |
| AES-256 | 256 bits | 14 |

Important notes:
- AES has a 128-bit block size regardless of key size.
- AES-128 is still considered secure when used properly.
- AES-256 gives a larger security margin, but incorrect implementation is still dangerous.
- AES should be used through safe modes such as GCM or carefully implemented CBC with authentication.

### ChaCha20

ChaCha20 is a modern stream cipher.

It is popular because:
- It is fast in software.
- It performs well on mobile devices.
- It is easier to implement safely than older stream ciphers.
- It is commonly paired with Poly1305 for authentication.

Common construction:

```text
ChaCha20-Poly1305 = encryption + message authentication
```

### Encryption Alone Is Not Enough

Encryption provides confidentiality. It does not automatically provide integrity.

If an attacker can modify ciphertext, the receiver may decrypt altered data unless authentication is used.

Use authenticated encryption where possible:
- AES-GCM
- ChaCha20-Poly1305
- AES-CCM

Authenticated encryption provides:
- Confidentiality
- Integrity
- Authentication of the encrypted message

### Modes of Operation: Practical Risks

| Mode | Status | Practical Warning |
|---|---|---|
| ECB | Avoid | Leaks patterns because identical plaintext blocks produce identical ciphertext blocks |
| CBC | Legacy but still seen | Requires unpredictable IV and separate authentication |
| CTR | Useful | Nonce reuse is catastrophic |
| GCM | Recommended | Nonce reuse breaks security badly |
| XTS | Disk encryption | Designed for storage, not general message encryption |

### IVs, Nonces, and Salts

These terms are related but not interchangeable.

| Term | Meaning | Secret? | Reuse Allowed? |
|---|---|---|---|
| IV | Initialization value for a cipher mode | Usually no | Depends on mode, often no |
| Nonce | Number used once | No | No, with same key |
| Salt | Random value added to password hashing/KDF | No | Can be public, should be unique |

Important distinction:

```text
Salt uniqueness protects password-derived keys.
Nonce uniqueness protects encryption operations.
```

### Padding

Block ciphers may require padding when the plaintext does not perfectly fill a block.

Example padding scheme:

```text
PKCS#7
```

Padding mistakes can lead to padding oracle attacks, especially with CBC mode.

Best practice:

```text
Prefer authenticated encryption modes that avoid fragile manual padding designs.
```

## Asymmetric Cryptography Deep Notes

### Public Key Trust Problem

Asymmetric cryptography lets anyone share a public key, but it creates a new question:

```text
How do I know this public key really belongs to the person or server I want?
```

Solutions include:
- Public Key Infrastructure
- Certificate authorities
- Web of trust
- SSH known_hosts
- Certificate pinning
- Out-of-band fingerprint verification

### RSA

RSA can be used for:
- Encryption
- Digital signatures
- Key transport

Modern RSA security depends heavily on padding.

Important padding schemes:

| Use | Safer Modern Padding |
|---|---|
| RSA encryption | OAEP |
| RSA signatures | PSS |

Avoid:
- Raw RSA
- Outdated PKCS#1 v1.5 encryption in new designs
- Small RSA keys
- Reusing weak random primes

Common guidance:

```text
RSA 2048-bit = common minimum
RSA 3072-bit or higher = stronger long-term margin
```

### Diffie-Hellman

Diffie-Hellman does not directly encrypt data. It allows two parties to agree on a shared secret over an insecure channel.

Main weakness:

```text
Unauthenticated Diffie-Hellman is vulnerable to man-in-the-middle attacks.
```

To fix this, protocols authenticate the exchange using:
- Certificates
- Digital signatures
- Pre-shared keys
- Public key fingerprints

### Ephemeral Diffie-Hellman

Ephemeral Diffie-Hellman uses temporary key pairs for each session.

Common forms:
- DHE
- ECDHE

Main benefit:

```text
Forward secrecy
```

Forward secrecy means that if a server private key is stolen later, old captured sessions should still remain protected.

### Elliptic Curve Cryptography

ECC provides similar security with smaller keys compared to RSA.

Approximate comparison:

| ECC Key | Rough RSA Equivalent |
|---:|---:|
| 224-bit | 2048-bit |
| 256-bit | 3072-bit |
| 384-bit | 7680-bit |

Common ECC uses:
- ECDH for key exchange
- ECDSA for signatures
- Ed25519 for signatures
- X25519 for key exchange

### Digital Signatures

Digital signatures provide:
- Authentication
- Integrity
- Non-repudiation in many legal/security contexts

Signature process:

```text
1. Hash the message.
2. Sign the hash with the private key.
3. Verify the signature with the public key.
```

The signer does not encrypt the whole message with the private key in modern signature schemes. Instead, secure signature algorithms operate over hashes and structured padding/math.

### Encryption vs Signing

| Goal | Operation | Key Used |
|---|---|---|
| Keep data secret from everyone except receiver | Encrypt | Receiver public key |
| Read encrypted data | Decrypt | Receiver private key |
| Prove who sent data | Sign | Sender private key |
| Check signature | Verify | Sender public key |

Memory aid:

```text
Encrypt with their public key.
Sign with your private key.
```

## Hashing, MACs, and Password Storage

These are not the same as encryption, but they are closely related.

### Hash Functions

A cryptographic hash maps data to a fixed-size digest.

Properties:
- Deterministic
- One-way
- Collision-resistant
- Small input change creates large digest change

Examples:
- SHA-256
- SHA-384
- SHA-512
- SHA-3

Avoid for new systems:
- MD5
- SHA-1

### HMAC

HMAC is a keyed message authentication code.

It provides:
- Integrity
- Authentication

It does not provide:
- Confidentiality

Example:

```text
HMAC-SHA256(secret_key, message)
```

### Password Hashing

Passwords should not be stored using fast general-purpose hashes.

Bad:

```text
SHA256(password)
```

Better:

```text
Argon2id(password, unique_salt)
bcrypt(password, unique_salt)
scrypt(password, unique_salt)
PBKDF2(password, unique_salt, high_iteration_count)
```

Password hashing should be slow and salted to resist offline cracking.

## Key Management

Strong algorithms fail when keys are mishandled.

### Key Lifecycle

```text
Generate -> Store -> Use -> Rotate -> Revoke -> Destroy
```

### Key Generation

Keys must be generated with a cryptographically secure random number generator.

Do not use:
- Predictable seeds
- Timestamps
- Standard random functions meant for simulations
- Usernames or device names
- Hardcoded "random-looking" values

### Key Storage

Good storage options:
- Hardware Security Module
- Trusted Platform Module
- Cloud KMS
- Secret manager
- Encrypted key file with strict permissions

Bad storage practices:
- Hardcoding keys in source code
- Committing secrets to Git
- Reusing keys across environments
- Sending keys in chat or email
- Storing private keys without passphrases where possible

### Key Rotation

Rotate keys when:
- A key may be exposed
- Staff with access leave
- Cryptoperiod expires
- Algorithm guidance changes
- Moving from test to production
- Replacing compromised infrastructure

### Key Separation

Use different keys for different purposes.

Avoid:

```text
Same key for encryption, signing, backups, and API authentication
```

Better:

```text
Separate keys for encryption, MAC, signing, and transport sessions
```

## Real-World Protocol Examples

### TLS 1.3

TLS 1.3 commonly uses:
- ECDHE for key exchange
- Certificates for authentication
- HKDF for key derivation
- AES-GCM or ChaCha20-Poly1305 for data encryption

Simplified flow:

```text
1. Client and server exchange hello messages.
2. They perform ephemeral key exchange.
3. Server proves identity with certificate and signature.
4. Both derive symmetric session keys.
5. Application data is protected with authenticated encryption.
```

TLS 1.3 removed many older risky features from TLS 1.2, including static RSA key exchange.

### SSH

SSH commonly uses:
- Public keys or passwords for user authentication
- Host keys to identify servers
- Diffie-Hellman or ECDH for key exchange
- Symmetric encryption for the session
- MAC or authenticated encryption for integrity

Important file:

```text
known_hosts
```

The `known_hosts` file helps detect if a server host key changes unexpectedly, which may indicate a man-in-the-middle attack or a legitimate server rebuild.

### PGP/GPG

PGP usually uses hybrid encryption:

```text
1. Generate a random symmetric session key.
2. Encrypt the message with the session key.
3. Encrypt the session key with the recipient's public key.
4. Recipient decrypts the session key with their private key.
5. Recipient decrypts the message using the session key.
```

PGP can also sign messages to prove sender identity and protect integrity.

### Disk Encryption

Disk encryption usually uses symmetric cryptography because storage encryption must be fast.

Examples:
- BitLocker
- LUKS
- FileVault

Common mode:

```text
AES-XTS
```

Disk encryption protects data at rest, but it does not protect data after the system is unlocked and running.

## Common Attacks and Mistakes

### Cryptographic Mistakes

| Mistake | Why It Is Dangerous |
|---|---|
| Creating a custom cipher | Almost always insecure |
| Using ECB mode | Reveals plaintext patterns |
| Reusing nonce with GCM or CTR | Can expose plaintext and authentication keys |
| Encrypting without authentication | Allows tampering attacks |
| Using MD5 or SHA-1 | Collision attacks make them unsafe for many uses |
| Storing passwords with SHA-256 | Too fast; easy to brute force offline |
| Hardcoding keys | Attackers can extract keys from code |
| Ignoring certificate validation | Enables man-in-the-middle attacks |
| Reusing private keys everywhere | Increases blast radius |
| Weak random number generation | Makes keys predictable |

### Man-in-the-Middle Attack

Asymmetric cryptography alone does not stop a man-in-the-middle attack unless public keys are authenticated.

Example:

```text
Alice thinks she has Bob's public key.
Attacker gives Alice the attacker's public key instead.
Alice encrypts data to attacker.
Attacker decrypts, reads, re-encrypts to Bob, and forwards it.
```

Defense:
- Validate certificates
- Verify key fingerprints
- Use trusted PKI
- Use signed key exchange

### Replay Attack

A replay attack occurs when an attacker captures valid data and sends it again later.

Defenses:
- Nonces
- Timestamps
- Session IDs
- Challenge-response protocols
- Short-lived tokens

### Downgrade Attack

A downgrade attack forces systems to use older, weaker algorithms.

Defenses:
- Disable old protocols
- Enforce modern cipher suites
- Use protocol downgrade protection
- Monitor for legacy negotiation

### Side-Channel Attacks

Side-channel attacks target implementation behavior instead of the mathematical algorithm.

Examples:
- Timing
- Power consumption
- Cache behavior
- Error messages
- Padding responses

Defenses:
- Constant-time implementations
- Safe cryptographic libraries
- Uniform error messages
- Hardware protections
- Avoiding manual crypto implementation

## Algorithm Selection Guidance

### Generally Good Modern Choices

| Need | Good Choice |
|---|---|
| General authenticated encryption | AES-GCM or ChaCha20-Poly1305 |
| Password hashing | Argon2id, bcrypt, scrypt, PBKDF2 |
| Key exchange | X25519, ECDHE |
| Digital signatures | Ed25519, ECDSA P-256, RSA-PSS |
| Hashing | SHA-256, SHA-384, SHA-512, SHA-3 |
| Key derivation | HKDF, PBKDF2 for password-based derivation |

### Usually Avoid

| Algorithm/Mode | Reason |
|---|---|
| DES | Key size is too small |
| 3DES | Deprecated and slow |
| RC4 | Known biases and practical weaknesses |
| MD5 | Broken collision resistance |
| SHA-1 | Broken collision resistance |
| ECB mode | Pattern leakage |
| Raw RSA | Unsafe without proper padding |

## Practical Security Checklist

- Use established libraries instead of custom crypto.
- Prefer authenticated encryption.
- Generate keys with a secure random source.
- Never reuse nonces with the same key.
- Use unique salts for password hashing.
- Store private keys and secrets outside source code.
- Validate certificates correctly.
- Disable weak protocols and algorithms.
- Rotate keys when exposure is suspected.
- Log key usage carefully without logging the key itself.
- Separate keys by purpose.
- Keep cryptographic libraries updated.

## Exam-Style Questions

### Question 1

**Which type of cryptography is best for encrypting large files?**

Symmetric cryptography, because it is much faster for bulk data.

### Question 2

**Why is asymmetric cryptography still needed if symmetric cryptography is faster?**

Asymmetric cryptography helps solve key exchange, authentication, and digital signature problems.

### Question 3

**What does a digital signature prove?**

It proves that the holder of the private key signed the message and that the signed data has not been changed.

### Question 4

**Does hashing provide confidentiality?**

No. Hashing provides a digest for integrity checking and identification, but it does not hide the original data if the input can be guessed.

### Question 5

**Why should passwords use Argon2id, bcrypt, scrypt, or PBKDF2 instead of SHA-256?**

Password hashing algorithms are intentionally slow and salted, making offline password cracking harder.

### Question 6

**What is forward secrecy?**

Forward secrecy protects past sessions even if a long-term private key is compromised later.

### Question 7

**What is the danger of AES-GCM nonce reuse?**

Nonce reuse with the same key can break confidentiality and authentication.

### Question 8

**What is the difference between encryption and signing?**

Encryption protects confidentiality. Signing proves authenticity and integrity.

## Quick Memory Notes

```text
Symmetric = one shared secret key, fast, bulk encryption.
Asymmetric = public/private pair, slower, key exchange and signatures.
Hash = one-way digest, no decryption.
MAC/HMAC = integrity and authenticity with a shared secret.
Digital signature = integrity and authenticity with a private key.
Certificate = public key plus identity, signed by a trusted authority.
KDF = derives strong keys from shared secrets or passwords.
Nonce = number used once; do not reuse with the same key.
Salt = public random value for password hashing or key derivation.
```

## Summary

Symmetric and asymmetric cryptography are complementary. Symmetric algorithms protect large amounts of data efficiently, while asymmetric algorithms help solve identity, trust, signatures, and key exchange. Secure systems depend not just on strong algorithms, but also on correct modes, unique nonces, strong randomness, certificate validation, safe password hashing, and disciplined key management.
