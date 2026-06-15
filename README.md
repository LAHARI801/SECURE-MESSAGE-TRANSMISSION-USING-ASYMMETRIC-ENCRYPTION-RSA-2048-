# 🔐 Secure Message Transmission Using Asymmetric Encryption (RSA-2048)

## 📌 Project Overview

This project demonstrates secure message transmission using the RSA-2048 asymmetric encryption algorithm. The system enables confidential communication over an untrusted network by utilizing a public-private key pair. A sender encrypts a message using the recipient's public key, and only the recipient can decrypt it using their private key.

The implementation is performed using OpenSSL on Kali Linux, showcasing the practical application of public-key cryptography in securing sensitive information.

---

## 🎯 Objectives

* Understand the concept of asymmetric cryptography.
* Generate RSA-2048 public and private keys using OpenSSL.
* Encrypt confidential data using a public key.
* Decrypt encrypted data using a private key.
* Demonstrate secure communication over an untrusted network.
* Understand the importance of protecting private keys.

---

## 🛠️ Technologies Used

| Component            | Details                 |
| -------------------- | ----------------------- |
| Operating System     | Kali Linux              |
| Cryptographic Tool   | OpenSSL                 |
| Encryption Algorithm | RSA-2048                |
| Security Model       | Public Key Cryptography |

---

## 📖 Theory

Asymmetric cryptography uses two different keys:

* **Public Key** – Shared openly and used for encryption.
* **Private Key** – Kept secret and used for decryption.

RSA (Rivest-Shamir-Adleman) is one of the most widely used asymmetric encryption algorithms. Data encrypted with the public key can only be decrypted using the corresponding private key.

This ensures confidentiality, authenticity, and secure communication without the need to share secret passwords.

---

## 🏗️ Project Workflow

1. Generate RSA-2048 private key.
2. Generate public key from the private key.
3. Create a confidential message.
4. Encrypt the message using the public key.
5. Transmit the encrypted message.
6. Decrypt the message using the private key.
7. Verify the original message.

---

## ⚙️ Implementation

### Step 1: Generate RSA Private Key

```bash
openssl genpkey -algorithm RSA -out rajesh_private.pem -pkeyopt rsa_keygen_bits:2048
```

### Step 2: Generate RSA Public Key

```bash
openssl rsa -pubout -in rajesh_private.pem -out rajesh_public.pem
```

### Step 3: Create a Confidential Message

```bash
nano secret.txt
```

Example Content:

```text
Confidential Company Data:
Project Budget = 500000 INR
Meeting Date = 10 June 2026
```

### Step 4: Encrypt Message Using Public Key

```bash
openssl pkeyutl -encrypt -pubin -inkey rajesh_public.pem -in secret.txt -out encrypted.bin
```

### Step 5: View Encrypted Data

```bash
xxd encrypted.bin
```

The output appears as unreadable hexadecimal data, protecting the message from attackers.

### Step 6: Simulate Transmission

```bash
cp encrypted.bin received.bin
```

### Step 7: Decrypt Message Using Private Key

```bash
openssl pkeyutl -decrypt -inkey rajesh_private.pem -in received.bin -out decrypted.txt
```

### Step 8: Display Decrypted Message

```bash
cat decrypted.txt
```

Output:

```text
Confidential Company Data:
Project Budget = 500000 INR
Meeting Date = 10 June 2026
```

---

## 📊 Results

* RSA-2048 key pair generated successfully.
* Public key distributed securely.
* Message encrypted successfully.
* Encrypted data appeared unreadable.
* Secure transmission achieved over an untrusted network.
* Original message recovered successfully using the private key.
* Only the private key holder could access the confidential information.

---

## ✅ Advantages

* Strong confidentiality and security.
* No need to share secret passwords.
* Public key can be distributed openly.
* Suitable for secure communication over insecure networks.
* Industry-standard encryption mechanism.

---

## 🔒 Security Features

* RSA-2048 asymmetric encryption.
* Secure public key distribution.
* Private key confidentiality.
* Protection against unauthorized message access.
* Secure communication over untrusted networks.

---

## 🌍 Applications

* Secure Email Communication
* SSL/TLS Certificates
* Digital Signatures
* Secure File Transfer
* Online Banking Systems
* Government Communications
* Military Communications
* Enterprise Data Protection

---

## 🚀 Future Enhancements

* Hybrid Encryption (RSA + AES)
* Digital Signature Implementation
* Secure Chat Application
* Secure File Sharing System
* Web-Based Encryption Portal
* Multi-User Key Management

---

## 📚 References

1. OpenSSL Documentation
2. RSA Cryptography Standards
3. Cryptography and Network Security – William Stallings
4. NIST Cryptographic Guidelines
5. OpenSSL Official Documentation

---

## 👩‍💻 Author

**Kondakamarla Lahari**
Roll No: 23691A3757
Department: CSC-A
Course: Cryptography and Network Security

---

## 📄 License

This project is intended for educational and academic purposes only.
