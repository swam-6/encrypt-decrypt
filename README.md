# CryptoLab — Encryption & Hashing Tool

## Overview

CryptoLab is a desktop GUI application built using Python and Tkinter that demonstrates core cryptographic operations including encryption, decryption, digital signatures, and key generation.

The application integrates RSA, DSA, and AES algorithms using the `cryptography` library, providing an interactive interface for learning and experimentation.

---

## Features

### 1. RSA (Asymmetric Encryption)

* Generate RSA public and private keys
* Encrypt plaintext using public key
* Decrypt ciphertext using private key
* Supports Base64 encoding for safe display

### 2. DSA (Digital Signature Algorithm)

* Generate DSA key pairs
* Sign messages
* Verify digital signatures
* Ensures message authenticity and integrity

### 3. AES (Symmetric Encryption)

* Generate 256-bit AES key
* Encrypt plaintext using AES-CBC mode
* Decrypt ciphertext with IV handling
* Uses PKCS7-style padding

---

## Technologies Used

* Python
* Tkinter (GUI)
* Cryptography Library
* Base64 Encoding

---

## File Structure

* Main application file containing:

  * GUI components (Tkinter)
  * CryptoEngine class handling encryption logic
  * Tabs for RSA, DSA, and AES operations


---

## Installation

1. Clone the repository:

```
git clone https://github.com/swam-6/encrypt-decrypt.git
cd encrypt-decrypt
```

2. Install dependencies:

```
pip install cryptography
```

3. Run the application:

```
python your_file_name.py
```

---

## Usage

* Launch the application
* Select a tab (RSA, DSA, or AES)
* Generate keys
* Perform encryption/decryption or signing/verification
* View results in the text fields

---

## Notes

* RSA and DSA operations require key generation before use
* AES encryption uses a randomly generated key and IV
* Ciphertext is encoded in Base64 for readability

---

## Version

v1.0

---

## License

This project is for educational purposes.
