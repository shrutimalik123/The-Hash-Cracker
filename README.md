# 🔐 The Hash-Cracker - Cybersecurity Logic Sim

A decryption puzzle that demonstrates the fundamentals of data security and one-way functions. You have intercepted a SHA-256 hash from a secure database. To breach the system, you must test a list of common passwords, hashing each one to see if its digital fingerprint matches the target. This project simulates the "Dictionary Attack" method used by security professionals to test password strength.

This project focuses on teaching:
* **Cryptographic Hashing:** Using the `hashlib` library to generate SHA-256 signatures.
* **One-Way Functions:** Understanding why you can't "reverse" a hash, only compare it.
* **Data Encoding:** Converting strings into `bytes` using `.encode()` so they can be processed by mathematical algorithms.
* **Hexadecimal Representation:** Using `.hexdigest()` to turn raw binary math into a readable 64-character string.

---

## ✨ Features

* **Real SHA-256 Encryption:** Uses the same industry-standard hashing algorithm found in Bitcoin and SSL certificates.
* **Dictionary Attack Simulation:** Provides a "Wordlist" of common passwords to mimic real-world brute-force scenarios.
* **Input Sanitization:** Automatically cleans user input (lowercase/stripping spaces) to ensure matching accuracy.
* **Limited Decryption Cycles:** Adds tension by limiting the number of attempts before the system "traces" the user and locks them out.

---

## 🚀 How to Run the Game

### 1. Prerequisites
You need **Python 3** installed. No external libraries are required as `hashlib` is built-in.

### 2. Setup and Execution
1.  **Save the Code:** Save the script as `hash_cracker.py`.
2.  **Open Terminal:** Navigate to the folder containing the file.
3.  **Run the Script:**
    ```bash
    python hash_cracker.py
    ```

### 3. Gameplay Instructions
1.  **Analyze the Hash:** Look at the 64-character string. This is the "Locked" password.
2.  **Review the Wordlist:** Look at the provided common passwords (admin, shadow, etc.).
3.  **Attempt Breach:** Type a word from the list. The computer will hash your word and compare it to the target.
4.  **Success:** If the hashes match, the system is breached!

[attachment_0](attachment)

---

## 🧠 Code Structure Highlights

### Converting Text to Math
Hashing algorithms don't work on letters; they work on bits and bytes. We use `.encode()` to turn our string into a byte-stream, and `.hexdigest()` to turn the resulting math into the long string of letters and numbers you see on screen.

```python
# The process of 'Hashing' a guess
guess_hash = hashlib.sha256(guess.encode()).hexdigest()

