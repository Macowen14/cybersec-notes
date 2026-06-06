# Cryptography Fundamentals

## Table of Contents
1. [Introduction to Cryptography](#introduction-to-cryptography)
2. [Symmetric Cryptography](#symmetric-cryptography)
3. [Asymmetric Cryptography](#asymmetric-cryptography)
4. [Hybrid Cryptographic Systems](#hybrid-cryptographic-systems)
5. [Real-World Applications](#real-world-applications)
6. [Advanced Concepts and Considerations](#advanced-concepts-and-considerations)
7. [Career Progression Path](#career-progression-path)

## Introduction to Cryptography

Cryptography is the practice and study of techniques for secure communication in the 
presence of adversaries. It transforms readable data (plaintext) into an unreadable 
format (ciphertext) using mathematical algorithms and keys.

### Core Concepts

**Confidentiality**: Ensuring information is accessible only to authorized parties.
**Integrity**: Guaranteeing data hasn't been tampered with.
**Authentication**: Verifying the identity of communicating parties.
**Non-repudiation**: Preventing denial of actions or transactions.

### Mathematical Foundations

#### Modular Arithmetic
The foundation of modern cryptography relies heavily on modular arithmetic:

```
a ≡ b (mod n) means n divides (a - b)
Example: 17 ≡ 2 (mod 5) because 5 divides (17 - 2) = 15
```

#### Prime Numbers and Number Theory
- **Prime**: A number > 1 divisible only by 1 and itself
- **GCD**: Greatest Common Divisor
- **Euler's Totient Function**: φ(n) = count of integers ≤ n coprime to n

## Symmetric Cryptography

Symmetric cryptography uses the same key for both encryption and decryption. The sender 
and receiver must share this secret key securely.

### Core Principles

```
Encryption: C = E(K, P)
Decryption: P = D(K, C)
Where:
- K = Secret Key
- P = Plaintext
- C = Ciphertext
- E = Encryption function
- D = Decryption function
```

### Classical Ciphers

#### 1. Caesar Cipher
**Mathematical Formula**:
```
E(x) = (x + k) mod 26
D(x) = (x - k) mod 26
```

**Example**:
```
Plaintext: "HELLO" (H=7, E=4, L=11, L=11, O=14)
Key: k = 3
Ciphertext: KHOOR (K=10, H=7, O=14, O=14, R=17)
```

#### 2. Substitution Cipher
Each letter is replaced by another letter according to a fixed system.

#### 3. Transposition Cipher
The positions of letters are changed according to a system.

### Modern Symmetric Algorithms

#### Block Ciphers vs Stream Ciphers

**Block Ciphers**: Process data in fixed-size blocks (e.g., 64-bit, 128-bit)
**Stream Ciphers**: Process data bit by bit or byte by byte

#### 1. Advanced Encryption Standard (AES)

**Structure**: Substitution-Permutation Network (SPN)
**Key Sizes**: 128, 192, or 256 bits
**Block Size**: 128 bits
**Rounds**: 10, 12, or 14 (depending on key size)

**Mathematical Operations**:
1. **SubBytes**: Non-linear substitution using S-box
2. **ShiftRows**: Cyclic shift of rows
3. **MixColumns**: Linear transformation
4. **AddRoundKey**: XOR with round key

```
AES Round Function:
State = AddRoundKey(State, RoundKey)
State = SubBytes(State)
State = ShiftRows(State)
State = MixColumns(State)  // Except last round
State = AddRoundKey(State, RoundKey)
```

**Example AES-128 Encryption**:
```
Plaintext: 32333435363738393a3b3c3d3e3f4041 (128 bits)
Key: 2b7e151628aed2a6abf7158809cf4f3c (128 bits)
Ciphertext: 3925841d02dc09fbdc118597196a0b32 (128 bits)
```

#### 2. Data Encryption Standard (DES)

**Structure**: Feistel Network
**Key Size**: 56 bits (64 bits with parity)
**Block Size**: 64 bits
**Rounds**: 16

**Feistel Structure**:
```
L[i] = R[i-1]
R[i] = L[i-1] ⊕ F(R[i-1], K[i])
```

Where F is the Feistel function involving:
- Expansion permutation
- XOR with round key
- S-box substitution
- Permutation

#### 3. Triple DES (3DES)

**Keying Options**:
- Option 1: Three distinct keys (168-bit security)
- Option 2: Two keys (K1 = K3) (112-bit security)
- Option 3: Three identical keys (DEPRECATED - equivalent to DES)

**Formula**:
```
C = E(K3, D(K2, E(K1, P)))
```

### Stream Ciphers

#### 1. RC4 (Rivest Cipher 4)

**Key Scheduling Algorithm (KSA)**:
```
for i from 0 to 255
    S[i] := i
endfor
j := 0
for i from 0 to 255
    j := (j + S[i] + key[i mod keylength]) mod 256
    swap values of S[i] and S[j]
endfor
```

**Pseudo-Random Generation Algorithm (PRGA)**:
```
i := 0
j := 0
while GeneratingOutput:
    i := (i + 1) mod 256
    j := (j + S[i]) mod 256
    swap values of S[i] and S[j]
    K := S[(S[i] + S[j]) mod 256]
    output K
endwhile
```

#### 2. ChaCha20

**Core Function**:
```
quarterround(a, b, c, d):
    a += b; d ^= a; d <<<= 16
    c += d; b ^= c; b <<<= 12
    a += b; d ^= a; d <<<= 8
    c += d; b ^= c; b <<<= 7
```

### Modes of Operation

#### 1. Electronic Codebook (ECB)
```
C[i] = E(K, P[i])
```
**Pros**: Simple, parallelizable
**Cons**: Patterns visible, no diffusion

#### 2. Cipher Block Chaining (CBC)
```
C[0] = IV
C[i] = E(K, P[i] ⊕ C[i-1])
```
**Pros**: Diffusion, secure
**Cons**: Sequential, requires padding

#### 3. Counter Mode (CTR)
```
C[i] = P[i] ⊕ E(K, Nonce || Counter[i])
```
**Pros**: Parallelizable, no padding
**Cons**: Nonce reuse is catastrophic

#### 4. Galois/Counter Mode (GCM)
Combines CTR mode with Galois field multiplication for authentication.

### Key Management in Symmetric Cryptography

#### Key Distribution Challenges
1. **Key Exchange Problem**: How to securely share the secret key
2. **Key Storage**: Secure storage of keys
3. **Key Rotation**: Regular key changes
4. **Key Escrow**: Backup and recovery

#### Key Derivation Functions (KDFs)

**PBKDF2**:
```
DK = PBKDF2(PRF, Password, Salt, c, dkLen)
Where:
- PRF = Pseudo-Random Function
- c = iteration count
- dkLen = derived key length
```

**HKDF**:
```
HKDF-Extract(salt, IKM) → PRK
HKDF-Expand(PRK, info, L) → OKM
```

## Asymmetric Cryptography

Asymmetric cryptography uses a pair of keys: a public key (freely distributed) and a 
private key (kept secret). What one key encrypts, only the other can decrypt.

### Mathematical Foundations

#### 1. Integer Factorization Problem

Used in RSA algorithm:
- Given n = p × q (where p, q are large primes)
- Finding p and q from n is computationally hard

#### 2. Discrete Logarithm Problem

Used in Diffie-Hellman and DSA:
- Given g, g^x mod p, find x
- Computationally hard for large primes

#### 3. Elliptic Curve Discrete Logarithm Problem

Used in ECC:
- Given points P and Q on an elliptic curve where Q = kP
- Finding k is computationally hard

### Key Generation Process

```
1. Generate large random numbers
2. Test for primality or specific properties
3. Compute mathematical relationships
4. Derive public/private key pair
5. Verify key pair correctness
```

### Major Asymmetric Algorithms

#### 1. RSA (Rivest-Shamir-Adleman)

**Key Generation**:
```
1. Choose two large primes p and q
2. Compute n = p × q
3. Compute φ(n) = (p-1)(q-1)
4. Choose e such that 1 < e < φ(n) and gcd(e, φ(n)) = 1
5. Compute d such that (d × e) ≡ 1 (mod φ(n))
6. Public key: (n, e)
7. Private key: (n, d)
```

**Encryption/Decryption**:
```
Encryption: C = M^e mod n
Decryption: M = C^d mod n
```

**Example**:
```
p = 61, q = 53
n = 3233
φ(n) = 3120
e = 17 (gcd(17, 3120) = 1)
d = 2753 (17 × 2753 ≡ 1 (mod 3120))

Public key: (3233, 17)
Private key: (3233, 2753)

Message M = 65
C = 65^17 mod 3233 = 2790
M = 2790^2753 mod 3233 = 65
```

**Security Considerations**:
- Key size: Minimum 2048 bits (3072+ recommended)
- Padding schemes: PKCS#1 v1.5, OAEP
- Vulnerable to timing attacks, chosen ciphertext attacks

#### 2. Diffie-Hellman Key Exchange

**Protocol**:
```
1. Agree on public parameters: prime p, generator g
2. Alice chooses private a, computes A = g^a mod p
3. Bob chooses private b, computes B = g^b mod p
4. Exchange A and B publicly
5. Alice computes shared secret: s = B^a mod p = g^(ab) mod p
6. Bob computes shared secret: s = A^b mod p = g^(ab) mod p
```

**Example**:
```
p = 23, g = 5
Alice's private key: a = 6
Alice's public key: A = 5^6 mod 23 = 8
Bob's private key: b = 15
Bob's public key: B = 5^15 mod 23 = 19

Shared secret:
Alice: s = 19^6 mod 23 = 2
Bob: s = 8^15 mod 23 = 2
```

**Security**: Based on discrete logarithm problem
**Vulnerability**: Man-in-the-middle attacks (requires authentication)

#### 3. Elliptic Curve Cryptography (ECC)

**Elliptic Curve Equation**:
```
y² = x³ + ax + b (mod p)
```

**Point Addition**:
```
For points P = (x₁, y₁) and Q = (x₂, y₂):

If P ≠ Q:
λ = (y₂ - y₁) / (x₂ - x₁)
x₃ = λ² - x₁ - x₂
y₃ = λ(x₁ - x₃) - y₁

If P = Q:
λ = (3x₁² + a) / (2y₁)
x₃ = λ² - 2x₁
y₃ = λ(x₁ - x₃) - y₁
```

**ECDH Example**:
```
Curve: y² = x³ + 2x + 2 (mod 17)
Base point G = (5, 1)
Order n = 19

Alice's private key: d_A = 3
Alice's public key: Q_A = 3G = (10, 6)

Bob's private key: d_B = 7
Bob's public key: Q_B = 7G = (7, 11)

Shared secret: d_A × Q_B = 3(7, 11) = (13, 10)
                d_B × Q_A = 7(10, 6) = (13, 10)
```

**Advantages of ECC**:
- Smaller key sizes (256-bit ECC ≈ 3072-bit RSA)
- Faster computations
- Lower bandwidth requirements

#### 4. Digital Signature Algorithm (DSA)

**Key Generation**:
```
1. Choose prime q (160 bits)
2. Choose prime p such that q divides (p-1)
3. Choose g = h^((p-1)/q) mod p where h generates GF(p)*
4. Choose private key x (0 < x < q)
5. Compute public key y = g^x mod p
```

**Signature Generation**:
```
1. Choose random k (0 < k < q)
2. Compute r = (g^k mod p) mod q
3. Compute s = k^(-1)(H(m) + xr) mod q
4. Signature: (r, s)
```

**Signature Verification**:
```
1. Compute w = s^(-1) mod q
2. Compute u₁ = H(m)w mod q
3. Compute u₂ = rw mod q
4. Compute v = ((g^u₁ y^u₂) mod p) mod q
5. Accept if v = r
```

### Digital Certificates and PKI

#### X.509 Certificate Structure
```
Certificate:
- Version
- Serial Number
- Signature Algorithm
- Issuer Name
- Validity Period
- Subject Name
- Subject Public Key Info
- Extensions
- Signature
```

#### Certificate Authorities (CAs)
1. **Root CA**: Top-level trusted authority
2. **Intermediate CA**: Delegated signing authority
3. **End-Entity Certificate**: For users/applications

### Advanced Asymmetric Schemes

#### 1. Elliptic Curve Digital Signature Algorithm (ECDSA)

**Key Generation**:
```
1. Choose elliptic curve E and base point G
2. Choose private key d (random integer)
3. Compute public key Q = dG
```

**Signature Generation**:
```
1. Choose random k
2. Compute (x₁, y₁) = kG
3. Compute r = x₁ mod n
4. Compute s = k^(-1)(H(m) + dr) mod n
5. Signature: (r, s)
```

#### 2. EdDSA (Edwards-curve Digital Signature Algorithm)

**Curve**: Twisted Edwards curve (e.g., Curve25519)
**Advantages**: Deterministic, fast, secure against side-channel attacks

#### 3. Post-Quantum Cryptography

**Lattice-based Cryptography**:
- Learning With Errors (LWE)
- Ring-LWE
- NTRU

**Hash-based Signatures**:
- Lamport signatures
- Merkle signature scheme

## Hybrid Cryptographic Systems

Modern systems combine symmetric and asymmetric cryptography for optimal security and 
performance.

### SSL/TLS Protocol Example

```
1. Client Hello (supported cipher suites, random values)
2. Server Hello (chosen cipher suite, random values)
3. Server Certificate
4. Server Key Exchange (if needed)
5. Server Hello Done
6. Client Key Exchange (encrypted pre-master secret)
7. Change Cipher Spec
8. Finished (encrypted with session keys)
9. Application Data (symmetric encryption)
```

### Key Exchange and Session Management

```
Asymmetric: Used for key exchange/authentication
Symmetric: Used for bulk data encryption
```

## Real-World Applications

### 1. Web Security (HTTPS)

**Components**:
- TLS/SSL protocols
- X.509 certificates
- RSA/ECC for key exchange
- AES for data encryption

**Process**:
```
Browser → Server: Client Hello
Server → Browser: Server Hello + Certificate
Browser: Verifies certificate, generates pre-master secret
Browser → Server: Encrypted pre-master secret
Both: Derive session keys using PRF
Both: Switch to symmetric encryption (AES)
```

### 2. Email Security (PGP/GPG)

**Hybrid Approach**:
```
1. Generate random session key
2. Encrypt message with session key (symmetric)
3. Encrypt session key with recipient's public key (asymmetric)
4. Send both encrypted message and encrypted session key
```

### 3. Disk Encryption

**Full Disk Encryption**:
- **BitLocker**: AES-128/256 with XTS mode
- **FileVault**: AES-128/256 with XTS mode
- **LUKS**: AES with various modes

**Key Management**:
```
Master Key → Key Encryption Key (KEK) → User Password/TPM
```

### 4. Blockchain and Cryptocurrencies

**Bitcoin Example**:
- **ECDSA**: Digital signatures for transactions
- **SHA-256**: Proof of work, address generation
- **RIPEMD-160**: Address generation

**Transaction Signing**:
```
1. Hash transaction data
2. Sign hash with private key
3. Verify signature with public key
```

### 5. VPN and Secure Communications

**IPsec**:
- **IKE**: Internet Key Exchange (asymmetric)
- **ESP**: Encapsulating Security Payload (symmetric)

**WireGuard**:
- **Curve25519**: Key exchange
- **ChaCha20-Poly1305**: Data encryption and authentication

## Advanced Concepts and Considerations

### Cryptographic Hash Functions

#### Properties
1. **Pre-image resistance**: Given h, hard to find m such that H(m) = h
2. **Second pre-image resistance**: Given m₁, hard to find m₂ such that H(m₁) = H(m₂)
3. **Collision resistance**: Hard to find m₁ ≠ m₂ such that H(m₁) = H(m₂)

#### SHA-256 Example
```
Input: "hello world"
Output: b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9
```

### Message Authentication Codes (MACs)

#### HMAC Construction
```
HMAC(K, m) = H((K ⊕ opad) || H((K ⊕ ipad) || m))
Where:
- H = Hash function
- K = Secret key
- m = Message
- ipad = 0x36 repeated
- opad = 0x5C repeated
```

### Authenticated Encryption

#### AEAD (Authenticated Encryption with Associated Data)
- **GCM**: Galois/Counter Mode
- **CCM**: Counter with CBC-MAC
- **ChaCha20-Poly1305**: Stream cipher with polynomial authentication

### Side-Channel Attacks

#### Types
1. **Timing Attacks**: Exploit execution time variations
2. **Power Analysis**: Monitor power consumption
3. **Electromagnetic Analysis**: Monitor EM emissions
4. **Cache Attacks**: Exploit cache behavior

#### Countermeasures
- Constant-time implementations
- Randomization
- Physical shielding
- Secure hardware modules

### Quantum Computing Impact

#### Grover's Algorithm
- Quadratic speedup for symmetric key search
- Effect: 128-bit key → 64-bit security equivalent
- Solution: Increase key sizes (256-bit)

#### Shor's Algorithm
- Polynomial time factoring and discrete logarithm
- Effect: RSA, DH, ECC become insecure
- Solution: Post-quantum cryptography

## Career Progression Path

### Junior Level (0-2 years)
**Focus Areas**:
- Understand basic cryptographic concepts
- Learn common algorithms and their applications
- Implement basic encryption/decryption
- Follow established security protocols

**Key Skills**:
```
✓ Symmetric encryption (AES)
✓ Hash functions (SHA-256)
✓ Basic key management
✓ Certificate validation
✓ Secure coding practices
```

### Mid-Level (2-5 years)
**Focus Areas**:
- Design secure cryptographic implementations
- Key management systems
- Protocol analysis and implementation
- Vulnerability assessment

**Key Skills**:
```
✓ Hybrid cryptographic systems
✓ PKI implementation
✓ Secure key exchange protocols
✓ Cryptographic protocol design
✓ Attack analysis and mitigation
```

### Senior Level (5+ years)
**Focus Areas**:
- Cryptographic architecture design
- Advanced threat modeling
- Research and development
- Team leadership and mentoring
- Compliance and standards

**Key Skills**:
```
✓ Post-quantum cryptography
✓ Custom protocol development
✓ Cryptographic system architecture
✓ Advanced attack research
✓ Security standards leadership
✓ Risk assessment and mitigation
```

### Specialization Paths

#### 1. Applied Cryptography Engineer
- Implementation focus
- Performance optimization
- System integration

#### 2. Cryptographic Researcher
- Algorithm development
- Mathematical analysis
- Academic contributions

#### 3. Security Architect
- System design
- Compliance frameworks
- Enterprise security

#### 4. Cryptanalysis Specialist
- Vulnerability research
- Penetration testing
- Attack development

### Continuous Learning Resources

#### Books
- "Applied Cryptography" by Bruce Schneier
- "Cryptography Engineering" by Ferguson, Schneier, Kohno
- "Introduction to Modern Cryptography" by Katz & Lindell

#### Certifications
- **CISSP**: Certified Information Systems Security Professional
- **CEH**: Certified Ethical Hacker
- **Cryptography Certifications**: Various vendor-specific

#### Research Communities
- **IACR**: International Association for Cryptologic Research
- **NIST**: National Institute of Standards and Technology
- **Academic Conferences**: CRYPTO, EUROCRYPT, USENIX

## Conclusion

Cryptography is a fundamental pillar of cybersecurity that evolves continuously with 
technological advances. Understanding both symmetric and asymmetric cryptography, along 
with their mathematical foundations and real-world applications, is crucial for career 
advancement in cybersecurity.

As you progress from junior to senior levels, focus on:
1. **Deepening mathematical understanding**
2. **Practical implementation skills**
3. **System design capabilities**
4. **Research and innovation**
5. **Leadership and mentoring**

The field demands continuous learning due to emerging threats, quantum computing, and 
evolving standards. Stay current with research, participate in the community, and never 
stop questioning and improving security implementations.

Remember: **Security through obscurity is not security**. Good cryptography is open, 
well-analyzed, and mathematically sound. Your role is to implement and maintain these 
proven systems effectively.
