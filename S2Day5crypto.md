
---

# 1. Introduction to Cryptography

### What is Cryptography?

Cryptography is the practice of protecting information by converting readable data into an unreadable format to prevent unauthorized access.

### Important Concepts

- **Plaintext:** Original readable message.
- **Ciphertext:** Encrypted message.
- **Encryption:** Converting plaintext into ciphertext.
- **Decryption:** Converting ciphertext back into plaintext.
- **Key:** A value used during encryption or decryption.
- **Cipher:** An algorithm used to encrypt or decrypt information.

### Example

Plaintext:
```text
HELLO
```

Ciphertext (Caesar cipher, shift 3):
```text
KHOOR
```

---

## 2. Types & Applications of Cryptography

There are three major categories of cryptographic techniques.

### A. Symmetric Encryption

Uses the same secret key for encryption and decryption.

Examples:
- AES
- DES (older and insecure)
- 3DES (deprecated)

Applications:
- File encryption
- Disk encryption
- Protecting stored data

### B. Asymmetric Encryption

Uses two related keys:

- Public key: Shared with others.
- Private key: Kept secret by its owner.

Examples:
- RSA
- ECC

Applications:
- Digital signatures
- Secure key exchange
- Digital certificates

### C. Hashing

Hashing converts data into a fixed-length digest.

Examples:
- SHA-256
- SHA-512
- SHA-3

Applications:
- File integrity verification
- Password storage (using password-specific hashing methods)
- Digital signatures

**Important:** Hashing is one-way. It is not encryption and cannot normally be reversed to retrieve the original message.

---

## 3. Key Cryptographic Terms

| Term | Meaning |
|---|---|
| Encryption | Protecting readable information |
| Decryption | Recovering the original message |
| Plaintext | Readable original data |
| Ciphertext | Encrypted data |
| Key | Value used by a cryptographic algorithm |
| Hash | Fixed-length digest of data |
| Salt | Random data added before password hashing |
| Algorithm | Mathematical procedure |
| Digital Signature | Verifies authenticity and integrity |
| Brute Force | Trying possible keys or passwords |
| Encoding | Changing data representation |
| Decoding | Reversing an encoding process |

### Important Security Properties

1. Confidentiality – Keeps information private.
2. Integrity – Protects information from unauthorized modification.
3. Authentication – Verifies identity.
4. Non-repudiation – Provides evidence of origin or action.

---

## 4. Security Wordlists

### What is a Security Wordlist?

A wordlist is a collection of words or passwords used in authorized security testing and password-strength evaluation.

Examples of wordlist filenames:

```text
common-passwords.txt
usernames.txt
dictionary.txt
```

### Applications

- Password security assessments.
- Security awareness training.
- Identifying weak password patterns.
- Authorized penetration testing.

### Important Security Tools

- John the Ripper
- Hashcat
- SecLists

**Note:** Only perform password testing on systems and accounts you own or have explicit permission to assess.

---

## 5. Cryptographic Tools & Applications

### 1. OpenSSL

A toolkit for cryptographic operations.

Applications:
- Certificate management.
- Hash generation.
- Encryption.
- Digital signatures.

Website: https://www.openssl.org/

### 2. CyberChef

A web-based tool for encoding, decoding, encryption, and data transformation.

Website: https://gchq.github.io/CyberChef/

### 3. Hashcat

A password recovery and security auditing tool.

Website: https://hashcat.net/

### 4. John the Ripper

A password security auditing tool.

Website: https://www.openwall.com/john/

### 5. Python

Python provides libraries for cryptographic programming.

---

## 6. Python for Cryptography

Python has built-in libraries for hashing and additional packages for encryption.

### A. Hashing Using SHA-256

```python
import hashlib

message = "Hello World"

result = hashlib.sha256(message.encode())

print(result.hexdigest())
```

Explanation:

- `hashlib` provides hashing algorithms.
- `sha256()` creates a SHA-256 hash.
- `encode()` converts text into bytes.
- `hexdigest()` displays the hash in hexadecimal.

### B. Caesar Cipher Encryption

```python
message = "HELLO"
shift = 3

result = ""

for letter in message:
    if letter.isupper():
        new_letter = chr((ord(letter) - 65 + shift) % 26 + 65)
        result += new_letter

print(result)
```

Output:

```text
KHOOR
```

### C. Caesar Cipher Decryption

```python
message = "KHOOR"
shift = 3

result = ""

for letter in message:
    if letter.isupper():
        new_letter = chr((ord(letter) - 65 - shift) % 26 + 65)
        result += new_letter

print(result)
```

Output:

```text
HELLO
```

**Remember:** Caesar cipher is an educational example, not secure modern encryption.

---

## 7. Obfuscation Techniques

### What is Obfuscation?

Obfuscation is the process of making code or information difficult to understand while keeping its basic functionality.

### Common Types

**1. Base64 Encoding**

Changes data into a text representation.

Example:
```text
Hello
```

Base64:
```text
SGVsbG8=
```

**2. Character Substitution**

Replaces characters with other characters.

**3. Code Obfuscation**

Changes source code to make it harder to read.

**4. Hexadecimal Encoding**

Represents data using hexadecimal characters.

Example:
```text
Hello
```

Hex:
```text
48656c6c6f
```

**Important:** Encoding and obfuscation are not the same as encryption. They do not provide strong confidentiality.

---

## 8. Lab Class – Practical Exercises

### Lab 1: Generate a SHA-256 Hash

Objective: Generate a hash from a text message.

```python
import hashlib

text = "Cybersecurity"

hash_value = hashlib.sha256(text.encode()).hexdigest()

print("SHA-256:", hash_value)
```

### Lab 2: Compare Two Hashes

Objective: Check whether two messages produce identical hashes.

```python
import hashlib

text1 = "Hello"
text2 = "Hello"

hash1 = hashlib.sha256(text1.encode()).hexdigest()
hash2 = hashlib.sha256(text2.encode()).hexdigest()

if hash1 == hash2:
    print("The hashes match")
else:
    print("The hashes are different")
```

### Lab 3: Base64 Encoding

```python
import base64

text = "Hello World"

encoded = base64.b64encode(text.encode())

print(encoded.decode())
```

### Lab 4: Base64 Decoding

```python
import base64

encoded = "SGVsbG8gV29ybGQ="

decoded = base64.b64decode(encoded)

print(decoded.decode())
```

### Lab 5: Caesar Cipher

Objective: Encrypt and decrypt a message using a shift of 3.

Try these messages:

```text
HELLO
CYBERSECURITY
PYTHON
```

---

## 9. Important Differences for Exams

| Concept | Purpose |
|---|---|
| Encryption | Protects confidentiality |
| Hashing | Creates a fixed-length digest |
| Encoding | Changes data representation |
| Obfuscation | Makes information harder to understand |
| Decryption | Recovers encrypted information |
| Digital Signature | Verifies authenticity and integrity |

---


Cryptography is an essential part of cybersecurity. It helps protect information, verify identities, maintain data integrity, and secure communication.

**End of Module 6 Notes
