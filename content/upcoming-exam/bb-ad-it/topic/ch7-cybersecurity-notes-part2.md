# ch07-Security - Part 2

# 🔐 Cybersecurity, Secure Programming and Data Security — Part 2

> **Target:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ | BCS | Govt IT Recruitment
> **Part 2 কভার করে:** Section 5 (Modern Cryptography) · Section 6 (Secure Communication Protocols) · Section 7 (Authentication ও Access Control) · Section 8 (Network Security Devices)
> **Source:** নিজের জ্ঞান থেকে। মতভেদ থাকলে ⚠️ চিহ্ন দেওয়া হয়েছে।
> **মনে রাখবে:** Key size, block size, round, port number — এই সংখ্যাগুলোই MCQ-তে সবচেয়ে বেশি আসে। 0.25 negative marking আছে, তাই সংখ্যা মুখস্থ রাখো।

---

## 📑 সূচিপত্র

1. [Section 5: Modern Cryptography](#section-5-modern-cryptography)
2. [Section 6: Secure Communication Protocols](#section-6-secure-communication-protocols)
3. [Section 7: Authentication ও Access Control](#section-7-authentication-ও-access-control)
4. [Section 8: Network Security Devices](#section-8-network-security-devices)
5. [Part 2 Important MCQs (20টি)](#part-2-important-mcqs)
6. [Part 2 Quick Revision](#part-2-quick-revision)

---

# Section 5: Modern Cryptography

## 5.1 Cryptography-র তিন শ্রেণি

| শ্রেণি                      | Key সংখ্যা                             | উদাহরণ                                 |
| --------------------------- | -------------------------------------- | -------------------------------------- |
| **Symmetric** (Secret-key)  | **১টি** shared key (encrypt = decrypt) | DES, 3DES, AES, Blowfish, RC4          |
| **Asymmetric** (Public-key) | **১ জোড়া** (public + private)         | RSA, ECC, Diffie-Hellman, ElGamal, DSA |
| **Hashing**                 | **কোনো key নেই** (one-way)             | MD5, SHA-1, SHA-2, SHA-3               |

---

## 5.2 Symmetric Encryption

### Block Cipher বনাম Stream Cipher

| বিষয়             | **Block Cipher**                          | **Stream Cipher**          |
| ----------------- | ----------------------------------------- | -------------------------- |
| কাজের একক         | **নির্দিষ্ট আকারের block** (যেমন 128 bit) | **bit/byte একটি একটি করে** |
| গতি               | তুলনামূলক ধীর                             | দ্রুত, real-time-এ উপযোগী  |
| Padding           | **লাগে**                                  | লাগে না                    |
| উদাহরণ            | **DES, 3DES, AES, Blowfish, IDEA**        | **RC4, ChaCha20, A5/1**    |
| Mode of operation | দরকার                                     | দরকার নেই                  |

> ⚠️ **RC4** একসময় বহুল ব্যবহৃত stream cipher (WEP, SSL) হলেও এখন **দুর্বল/নিষিদ্ধ** (TLS-এ RC4 নিষিদ্ধ)।

### DES, 3DES, AES — সবচেয়ে গুরুত্বপূর্ণ তুলনা

| বৈশিষ্ট্য  | **DES**                                           | **3DES (TDEA)**                     | **AES (Rijndael)**                                       |
| ---------- | ------------------------------------------------- | ----------------------------------- | -------------------------------------------------------- |
| Block size | **64 bit**                                        | **64 bit**                          | **128 bit**                                              |
| Key size   | **56 bit** (কার্যকর; মোট 64, ৮ bit parity)        | **112 / 168 bit** (2-key / 3-key)   | **128 / 192 / 256 bit**                                  |
| Round      | **16**                                            | 48 (16×3)                           | **10 / 12 / 14** (key 128/192/256 অনুযায়ী)              |
| গঠন        | **Feistel network**                               | Feistel (DES ×3)                    | **Substitution-Permutation Network (SPN)** — Feistel নয় |
| অবস্থা     | **দুর্বল, অচল** (1998-এ EFF "DES Cracker"-এ ভাঙা) | পর্যায়ক্রমে বাতিল (NIST phase-out) | **বর্তমান standard** (FIPS 197, 2001)                    |
| নকশাকার    | IBM (Horst Feistel দল)                            | —                                   | **Joan Daemen ও Vincent Rijmen** (বেলজিয়াম)             |

```
3DES (EDE mode):   C = E_K3( D_K2( E_K1(P) ) )
                   (Encrypt → Decrypt → Encrypt)
```

- 3DES-এর **কার্যকর নিরাপত্তা** meet-in-the-middle আক্রমণের কারণে 3-key-তে ~**112 bit** (168 নয়)।
- 64-bit block-এর কারণে **Sweet32** (birthday) আক্রমণে ঝুঁকি।

### AES-এর ধাপ (প্রতি round)

```
SubBytes → ShiftRows → MixColumns → AddRoundKey
(শেষ round-এ MixColumns থাকে না)
```

- Data একটি **4×4 byte state matrix**-এ প্রক্রিয়া হয়।
- **Round সংখ্যা:** AES-128 → **10**, AES-192 → **12**, AES-256 → **14**।
- মনে রাখার কৌশল: **128→10, 192→12, 256→14** (প্রতি ধাপে +২)।

### অন্যান্য Symmetric Cipher

| Cipher       | Block       | Key         | মন্তব্য                   |
| ------------ | ----------- | ----------- | ------------------------- |
| **Blowfish** | 64 bit      | 32–448 bit  | Bruce Schneier            |
| **Twofish**  | 128 bit     | 128/192/256 | AES-এর finalist           |
| **IDEA**     | 64 bit      | 128 bit     | PGP-তে ব্যবহৃত            |
| **RC5**      | পরিবর্তনশীল | পরিবর্তনশীল | Ron Rivest                |
| **ChaCha20** | stream      | 256 bit     | আধুনিক, TLS 1.3-এ ব্যবহৃত |

### Block Cipher Mode of Operation

| Mode                            | IV লাগে?      | বৈশিষ্ট্য                                         | নিরাপত্তা মন্তব্য                                             |
| ------------------------------- | ------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| **ECB** (Electronic Codebook)   | ❌ না         | প্রতিটি block স্বাধীনভাবে encrypt                 | একই plaintext → একই ciphertext; **pattern ফাঁস**, **অনিরাপদ** |
| **CBC** (Cipher Block Chaining) | ✅ হ্যাঁ      | আগের ciphertext block-এর সাথে XOR করে encrypt     | **Encryption parallel হয় না**; padding লাগে                  |
| **CFB**                         | ✅            | Stream-এর মতো আচরণ                                | Error propagation আছে                                         |
| **OFB**                         | ✅            | Keystream আলাদাভাবে তৈরি                          | Error propagation নেই                                         |
| **CTR** (Counter)               | Nonce/counter | Counter encrypt করে keystream; **parallel সম্ভব** | দ্রুত, random access                                          |
| **GCM**                         | ✅            | CTR + authentication (**AEAD**)                   | Confidentiality **+ Integrity** একসাথে; TLS 1.2/1.3-এ ব্যাপক  |

> **IV (Initialization Vector):** একই key-তে একই plaintext-এর ফল ভিন্ন করতে ব্যবহৃত random মান; **গোপন রাখা জরুরি নয়, কিন্তু অনন্য/অনুমানের অযোগ্য হতে হবে।**

### Symmetric-এর সুবিধা-অসুবিধা

- ✅ দ্রুত, bulk data encryption-এ উপযোগী।
- ❌ **Key distribution সমস্যা**; **n জন ব্যবহারকারীর জন্য n(n−1)/2 টি key** লাগে।
- ❌ Non-repudiation দেয় না।

**উদাহরণ:** ১০ জনের মধ্যে পরস্পর গোপন যোগাযোগে

- Symmetric: 10×9/2 = **45 key**
- Asymmetric: 2×10 = **20 key** (প্রত্যেকের একজোড়া)

---

## 5.3 Asymmetric Encryption

> **Public key** সবাইকে দেওয়া যায়, **private key** শুধু মালিকের কাছে গোপন।

| উদ্দেশ্য                                           | কোন key দিয়ে encrypt/sign | কোন key দিয়ে decrypt/verify |
| -------------------------------------------------- | -------------------------- | ---------------------------- |
| **Confidentiality** (গোপনীয়তা)                    | **Receiver-এর Public key** | **Receiver-এর Private key**  |
| **Digital Signature** (অথেনটিসিটি/Non-repudiation) | **Sender-এর Private key**  | **Sender-এর Public key**     |

### (ক) RSA

- নির্মাতা: **Rivest, Shamir, Adleman (1977)**।
- নিরাপত্তার ভিত্তি: **বড় সংখ্যার factorization কঠিন**।
- সাধারণ key size: **2048 bit** (ন্যূনতম সুপারিশ), 3072/4096 বেশি নিরাপদ।
- ব্যবহার: Encryption (ছোট data, key transport), **Digital signature**, Key exchange।

**Key generation (ধাপে ধাপে):**

```
১. দুটি বড় মৌলিক সংখ্যা p, q বাছাই
২. n = p × q
৩. φ(n) = (p−1)(q−1)
৪. e বাছাই: 1 < e < φ(n), gcd(e, φ(n)) = 1
৫. d নির্ণয়: e × d ≡ 1 (mod φ(n))
৬. Public key = (e, n);  Private key = (d, n)

Encryption: C = M^e mod n
Decryption: M = C^d mod n
```

**উদাহরণ:** p = 3, q = 11, e = 7

- n = 3 × 11 = **33**
- φ(n) = 2 × 10 = **20**
- e = 7 (gcd(7,20)=1 ✔)
- d: 7×d ≡ 1 (mod 20) → d = **3** (7×3 = 21 = 20+1 ✔)
- Public = (7, 33), Private = (3, 33)

**Encrypt M = 2:**

- C = 2⁷ mod 33 = 128 mod 33 = 128 − 99 = **29**

**Decrypt C = 29:**

- M = 29³ mod 33 → 29 ≡ −4 (mod 33); (−4)³ = −64; −64 + 66 = **2** ✔

> **শর্ট-কাট:** ছোট সংখ্যায় প্রথমে `φ(n)` বের করো, তারপর `d`-এর জন্য `e×d = 1 + k×φ(n)` পরীক্ষা করো।

### (খ) ECC (Elliptic Curve Cryptography)

- ভিত্তি: **Elliptic Curve Discrete Logarithm Problem (ECDLP)**।
- **ছোট key-তে সমান নিরাপত্তা:** ~**256-bit ECC ≈ 3072-bit RSA** (128-bit security)।
- সুবিধা: কম computation, কম bandwidth/memory → **mobile, IoT, smart card, TLS**-এ উপযোগী।
- ECDH (key exchange), **ECDSA** (signature), **EdDSA/Ed25519**।
- Bitcoin-এ ECDSA (secp256k1) ব্যবহৃত।

### (গ) Diffie-Hellman (DH) Key Exchange

- **শুধু shared secret key তৈরি করে — encryption বা signature করে না।**
- নিরাপত্তার ভিত্তি: **Discrete Logarithm Problem**।
- ⚠️ **Authentication নেই → MITM আক্রমণে ঝুঁকিপূর্ণ**; তাই certificate/signature-এর সাথে ব্যবহার হয়।
- **DHE/ECDHE** (ephemeral) → **Perfect Forward Secrecy (PFS)**।

**উদাহরণ:** p = 23, g = 5; Alice-এর গোপন a = 6, Bob-এর গোপন b = 15

```
Alice পাঠায়: A = g^a mod p = 5^6 mod 23 = 15625 mod 23 = 8
Bob পাঠায়:   B = g^b mod p = 5^15 mod 23 = 19

Alice গণনা: K = B^a mod p = 19^6 mod 23 = 2
Bob গণনা:   K = A^b mod p = 8^15  mod 23 = 2     ✔ Shared key = 2
```

**যাচাই:** 19 ≡ −4 → (−4)⁶ = 4096; 4096 mod 23 = 4096 − 4094 = **2** ✔

### (ঘ) ElGamal

- ভিত্তি: **Discrete Logarithm**; encryption + signature দুটোই সম্ভব।
- **Ciphertext, plaintext-এর প্রায় দ্বিগুণ**; probabilistic (প্রতিবার ভিন্ন ciphertext)।
- DSA ElGamal signature-এর ধারণা থেকে উদ্ভূত।

### Asymmetric Algorithm-এর ভিত্তি-সমস্যা (MCQ প্রিয়)

| Algorithm                        | কঠিন গাণিতিক সমস্যা             |
| -------------------------------- | ------------------------------- |
| **RSA**                          | Integer **Factorization**       |
| **Diffie-Hellman, ElGamal, DSA** | **Discrete Logarithm**          |
| **ECC (ECDH, ECDSA)**            | **Elliptic Curve Discrete Log** |

### Hybrid Encryption (বাস্তবে যা ঘটে)

> Asymmetric দিয়ে **session key** বিনিময়, তারপর **Symmetric (AES)** দিয়ে আসল data encrypt → গতি + নিরাপদ key বিনিময়। (**TLS, PGP, IPsec** এভাবেই কাজ করে)

> 🔮 **Quantum হুমকি:** **Shor's algorithm** RSA/ECC/DH ভাঙতে পারে; **Grover's algorithm** symmetric key-এর কার্যকর শক্তি অর্ধেক করে (AES-256 তাই নিরাপদ ধরা হয়)। NIST **Post-Quantum Cryptography** standard (যেমন CRYSTALS-Kyber/ML-KEM, Dilithium/ML-DSA) প্রকাশ করেছে।

---

## 5.4 Hashing

> **Hash function:** যেকোনো দৈর্ঘ্যের input থেকে **নির্দিষ্ট দৈর্ঘ্যের output (digest)** তৈরি করে; **one-way** (উল্টানো যায় না)।

### Hash-এর বৈশিষ্ট্য

| Property                        | অর্থ                                                   |
| ------------------------------- | ------------------------------------------------------ |
| **Deterministic**               | একই input → সবসময় একই output                          |
| **Fixed output**                | Input যত বড়ই হোক, output নির্দিষ্ট দৈর্ঘ্য            |
| **Pre-image resistance**        | Hash থেকে মূল input বের করা অসম্ভব                     |
| **Second pre-image resistance** | একটি input জানলে একই hash-এর **অন্য input** খোঁজা কঠিন |
| **Collision resistance**        | একই hash দেয় এমন **যেকোনো দুটি input** খোঁজা কঠিন     |
| **Avalanche effect**            | ১ bit বদলালে hash সম্পূর্ণ বদলে যায়                   |

### Hash Algorithm তুলনা

| Algorithm         | Output            | Hex অক্ষর | অবস্থা                                                                                                  |
| ----------------- | ----------------- | --------- | ------------------------------------------------------------------------------------------------------- |
| **MD5**           | **128 bit**       | 32        | **ভাঙা** (collision সহজে পাওয়া যায়); password/signature-এ নিষিদ্ধ; শুধু checksum                      |
| **SHA-1**         | **160 bit**       | 40        | **Deprecated** (2017-এ Google-এর "SHAttered" collision)                                                 |
| **SHA-224 / 256** | 224 / **256** bit | 56 / 64   | নিরাপদ (SHA-2)                                                                                          |
| **SHA-384 / 512** | 384 / **512** bit | 96 / 128  | নিরাপদ (SHA-2)                                                                                          |
| **SHA-3**         | 224/256/384/512   | —         | **Keccak** (sponge গঠন), NIST 2015 (FIPS 202); SHA-2-এর বিকল্প (ভিন্ন নকশা), SHA-2 ভাঙার কারণে তৈরি নয় |
| **RIPEMD-160**    | 160 bit           | 40        | Bitcoin-এ ব্যবহৃত                                                                                       |

- **Birthday paradox:** n-bit hash-এ collision পেতে প্রায় **2^(n/2)** চেষ্টা লাগে (যেমন MD5-তে ~2⁶⁴)।
- SHA-1/SHA-2-এর ডিজাইন **Merkle–Damgård**; SHA-3 **Sponge**।

### Password Hashing-এর জন্য বিশেষ algorithm

সাধারণ দ্রুত hash (MD5/SHA-256) password-এর জন্য **ভালো নয়**। ব্যবহার করো: **bcrypt, scrypt, Argon2 (বিজয়ী PHC 2015), PBKDF2** — এগুলো **ইচ্ছাকৃতভাবে ধীর** এবং **salt** ব্যবহার করে।

| ধারণা              | অর্থ                                                                                      |
| ------------------ | ----------------------------------------------------------------------------------------- |
| **Salt**           | প্রতিটি password-এর সাথে যুক্ত random মান (গোপন নয়, কিন্তু অনন্য) → Rainbow table ব্যর্থ |
| **Pepper**         | সব password-এর জন্য **গোপন** global মান (database-এর বাইরে রাখা হয়)                      |
| **Key stretching** | বারবার hash চালিয়ে brute force ধীর করা (PBKDF2)                                          |

### Hash-এর ব্যবহার

Integrity যাচাই (file checksum) · Password সংরক্ষণ · Digital signature · Blockchain · Deduplication।

---

## 5.5 Digital Signature

> **লক্ষ্য:** **Integrity + Authentication + Non-repudiation** (⚠️ Confidentiality নয়)

```
SIGN (Sender):
  Message ──[Hash]──▶ Digest ──[Sender-এর PRIVATE key দিয়ে sign]──▶ Signature
  Message + Signature ──▶ পাঠানো হয়

VERIFY (Receiver):
  Signature ──[Sender-এর PUBLIC key দিয়ে decrypt]──▶ Digest₁
  Message   ──[Hash]──────────────────────────────▶ Digest₂
  Digest₁ == Digest₂ ?  → হ্যাঁ: বৈধ  |  না: বদলানো/জাল
```

- Algorithm: **RSA, DSA, ECDSA, EdDSA**।
- **Hash আগে করা হয়** কারণ বড় message সরাসরি sign করা ধীর।
- **Digital Signature ≠ Digital Certificate** (Signature = message-এর প্রমাণ; Certificate = public key-এর পরিচয় প্রমাণ)।
- **Digitized signature (স্ক্যান করা ছবি)** ≠ Digital signature।

### MAC ও HMAC

| ধারণা      | ব্যাখ্যা                                                           |
| ---------- | ------------------------------------------------------------------ |
| **MAC**    | Shared key দিয়ে তৈরি tag; **Integrity + Authentication**          |
| **HMAC**   | Hash-ভিত্তিক MAC: `HMAC(K, M) = H((K⊕opad) ‖ H((K⊕ipad) ‖ M))`     |
| সীমাবদ্ধতা | Shared key বলে **Non-repudiation নেই** (দুই পক্ষই tag বানাতে পারে) |

### তুলনা: Hash vs MAC/HMAC vs Digital Signature

| বিষয়           | Hash | HMAC              | Digital Signature       |
| --------------- | ---- | ----------------- | ----------------------- |
| Key             | নেই  | **Shared secret** | **Private/Public pair** |
| Integrity       | ✅   | ✅                | ✅                      |
| Authentication  | ❌   | ✅                | ✅                      |
| Non-repudiation | ❌   | ❌                | ✅                      |

---

## 5.6 Digital Certificate, CA ও PKI

> **Digital Certificate (X.509):** একটি public key-কে একটি পরিচয়ের (ব্যক্তি/সার্ভার/সংস্থা) সাথে **CA-এর digital signature** দিয়ে বেঁধে দেয়।

### X.509 Certificate-এর প্রধান ক্ষেত্র

Version · **Serial number** · Signature algorithm · **Issuer** (CA) · **Validity** (Not before/after) · **Subject** · **Subject Public Key** · Extensions (SAN, Key Usage) · **CA-এর signature**।

### PKI-এর উপাদান

| উপাদান                                | কাজ                                               |
| ------------------------------------- | ------------------------------------------------- |
| **CA (Certificate Authority)**        | Certificate ইস্যু ও সই করে (বিশ্বস্ত তৃতীয় পক্ষ) |
| **RA (Registration Authority)**       | আবেদনকারীর পরিচয় যাচাই (CA-র হয়ে)               |
| **Certificate Repository**            | Certificate সংরক্ষণ/প্রকাশ                        |
| **CRL** (Certificate Revocation List) | বাতিল certificate-এর **তালিকা** (periodic)        |
| **OCSP**                              | **একটি certificate-এর** অবস্থা **real-time** জানা |
| **VA** (Validation Authority)         | বৈধতা যাচাই সেবা                                  |

```
Root CA (self-signed, অফলাইনে সংরক্ষিত)
    └── Intermediate CA
            └── End-entity Certificate (website/user)
        (Chain of Trust: নিচের certificate উপরের CA সই করে)
```

| তুলনা   | CRL                      | OCSP                                     |
| ------- | ------------------------ | ---------------------------------------- |
| পদ্ধতি  | পুরো **তালিকা** ডাউনলোড  | **একটি** certificate-এর অবস্থা **query** |
| সময়    | দেরি হতে পারে (periodic) | **Real-time**                            |
| ওভারহেড | তালিকা বড় হলে বেশি      | কম (OCSP stapling-এ আরও কম)              |

- **Certificate-এর ধরন (validation):** **DV** (Domain), **OV** (Organization), **EV** (Extended) — EV সবচেয়ে কড়া যাচাই।
- **Self-signed certificate:** নিজেই নিজেকে সই করে → browser বিশ্বাস করে না (testing-এ ব্যবহার)।
- **Wildcard certificate:** `*.example.com`।
- **Certificate chain, Key usage, Expiry** — যেকোনো একটি ভাঙলে browser সতর্কতা দেখায়।

### 🏦 বাংলাদেশ প্রেক্ষাপট

**ICT Act 2006** অনুযায়ী Digital Signature ও Certifying Authority (CA)-এর কাঠামো আছে; **Controller of Certifying Authorities (CCA)** CA-দের licence দেওয়া ও তদারকি করেন। (বিস্তারিত আইনি তথ্য Part 3-এ যাচাই করে দেওয়া হবে; এখানে নিশ্চিত নই এমন খুঁটিনাটি দেওয়া হয়নি।)
ব্যাংকিংয়ে PKI ব্যবহৃত হয় — internet banking-এর TLS certificate, SWIFT/পেমেন্ট message-এ digital signature, এবং key সুরক্ষায় **HSM**।

---

## 5.7 গুরুত্বপূর্ণ তুলনা

### Symmetric vs Asymmetric

| বিষয়                     | Symmetric      | Asymmetric                 |
| ------------------------- | -------------- | -------------------------- |
| Key                       | **১টি shared** | **জোড়া** (public/private) |
| গতি                       | **দ্রুত**      | ধীর (~১০০–১০০০× ধীর)       |
| Key distribution          | **সমস্যা**     | সহজ (public key প্রকাশ্য)  |
| Key সংখ্যা (n জন)         | **n(n−1)/2**   | **2n**                     |
| Non-repudiation           | ❌             | ✅ (signature-এ)           |
| Key size (সমান নিরাপত্তা) | ছোট (AES-128)  | বড় (RSA-3072)             |
| ব্যবহার                   | **Bulk data**  | Key exchange, signature    |
| উদাহরণ                    | AES, DES       | RSA, ECC                   |

### Encryption vs Hashing vs Encoding

| বিষয়       | Encryption     | Hashing        | Encoding                        |
| ----------- | -------------- | -------------- | ------------------------------- |
| উদ্দেশ্য    | **গোপনীয়তা**  | **Integrity**  | **ডেটা ফরম্যাট রূপান্তর**       |
| Reversible? | ✅ (key দিয়ে) | ❌ **One-way** | ✅ (কোনো key ছাড়াই)            |
| Key লাগে?   | ✅             | ❌             | ❌                              |
| Output size | ≈ input        | **নির্দিষ্ট**  | বাড়ে                           |
| উদাহরণ      | AES, RSA       | SHA-256, MD5   | **Base64, ASCII, URL encoding** |

### ⚠️ Exam Traps — Cryptography

- **AES = Feistel নয়** (SPN); **DES = Feistel**।
- **DES key 64 bit নয় — কার্যকর 56 bit** (প্রশ্নে "key size 64 bit" থাকলে সাবধান; ⚠️ কিছু বইয়ে 64 bit লেখা, কিন্তু "effective" 56)।
- **Digital signature-এ sender-এর PRIVATE key দিয়ে sign**, receiver-এর key দিয়ে নয়।
- **Confidentiality-র জন্য receiver-এর PUBLIC key দিয়ে encrypt**।
- **Diffie-Hellman encrypt করে না** — শুধু key exchange করে।
- **MD5/SHA-1 collision-এ ভাঙা**, তাই signature/password-এ ব্যবহার করা উচিত নয়।
- **Base64 encryption নয়।**
- **HMAC-এ non-repudiation নেই।**
- **ECB** mode-এ pattern ফাঁস হয় — তাই এড়িয়ে চলা হয়।
- **RSA = factoring**; **DH/ElGamal = discrete log**।

---

# Section 6: Secure Communication Protocols

## 6.1 SSL/TLS

> **SSL (Secure Sockets Layer)** — Netscape; **TLS (Transport Layer Security)** — IETF-এর উন্নত উত্তরসূরি। **SSL এখন সম্পূর্ণ অচল**; আজ যা ব্যবহৃত হয় তা **TLS** (যদিও মানুষ "SSL" বলে)।

| Version     | সাল                 | অবস্থা                                   |
| ----------- | ------------------- | ---------------------------------------- |
| SSL 2.0     | 1995                | **নিষিদ্ধ**                              |
| SSL 3.0     | 1996                | **নিষিদ্ধ** (POODLE আক্রমণ)              |
| TLS 1.0     | 1999                | বাতিল (deprecated)                       |
| TLS 1.1     | 2006                | বাতিল                                    |
| **TLS 1.2** | 2008                | ব্যাপক ব্যবহৃত, নিরাপদ (সঠিক cipher হলে) |
| **TLS 1.3** | **2018 (RFC 8446)** | **সর্বশেষ ও সবচেয়ে নিরাপদ**             |

**TLS যা দেয়:** Confidentiality (symmetric encryption) · Integrity (MAC/AEAD) · Authentication (certificate)।

### TLS-এর স্তর ও প্রোটোকল

- Transport layer-এর ওপরে, application layer-এর নিচে (সাধারণত "**Transport layer security**"; OSI-তে session/presentation অঞ্চল বলা হয়)।
- **Handshake Protocol** · **Record Protocol** (data খণ্ড, encrypt, MAC) · **Alert Protocol** · **Change Cipher Spec**।

### TLS 1.2 Handshake (সংক্ষেপে)

```
Client                                       Server
  │ ── ClientHello (versions, ciphers, random) ──▶ │
  │ ◀── ServerHello (chosen cipher, random) ────── │
  │ ◀── Certificate (X.509) ────────────────────── │
  │ ◀── ServerKeyExchange / ServerHelloDone ────── │
  │ ── ClientKeyExchange (pre-master secret) ────▶ │
  │ ── ChangeCipherSpec + Finished ──────────────▶ │
  │ ◀── ChangeCipherSpec + Finished ────────────── │
  │ ═══════ Encrypted data (symmetric key) ═══════ │
```

- **Asymmetric** → certificate যাচাই ও key বিনিময়; **Symmetric (AES)** → আসল data (**Hybrid**)।
- Browser server certificate-এর **chain, expiry, domain নাম, revocation** যাচাই করে।

### TLS 1.3-এর মূল পরিবর্তন

- **Handshake 1-RTT** (পুনঃসংযোগে 0-RTT সম্ভব)।
- **শুধু (EC)DHE key exchange** → **Perfect Forward Secrecy বাধ্যতামূলক**; **RSA key exchange সরানো**।
- **দুর্বল cipher বাদ:** RC4, 3DES, MD5, SHA-1, CBC mode, compression, renegotiation।
- শুধু **AEAD cipher** (AES-GCM, ChaCha20-Poly1305)।

> **Perfect Forward Secrecy (PFS):** ভবিষ্যতে server-এর private key ফাঁস হলেও **অতীতের session** decrypt করা যায় না (কারণ প্রতি session-এ ephemeral key)।

### পরিচিত TLS/SSL দুর্বলতা

| নাম                   | কী                                                                     |
| --------------------- | ---------------------------------------------------------------------- |
| **Heartbleed** (2014) | **OpenSSL**-এর Heartbeat extension-এ bug → memory ফাঁস (CVE-2014-0160) |
| **POODLE**            | **SSL 3.0**-এর padding oracle                                          |
| **BEAST**             | TLS 1.0 CBC                                                            |
| **CRIME/BREACH**      | Compression-ভিত্তিক                                                    |
| **FREAK / Logjam**    | দুর্বল (export-grade) key-তে downgrade                                 |
| **SSL stripping**     | HTTPS → HTTP-তে নামানো (**HSTS** দিয়ে প্রতিরোধ)                       |

## 6.2 HTTPS

- **HTTPS = HTTP over TLS**; default **port 443** (HTTP = **80**)।
- **HSTS (HTTP Strict Transport Security):** browser-কে সবসময় HTTPS ব্যবহারে বাধ্য করে।
- Browser-এ **তালা চিহ্ন** = connection encrypted ও certificate বৈধ — **কিন্তু সাইট নিরাপদ/বিশ্বস্ত তার গ্যারান্টি নয়** (ফিশিং সাইটেও HTTPS থাকতে পারে)।
- HTTPS **URL-এর path/query** encrypt করে, তবে **domain নাম (SNI) ও IP** সাধারণত দৃশ্যমান থাকে।

## 6.3 VPN (Virtual Private Network)

> সর্বজনীন নেটওয়ার্কে (Internet) **encrypted tunnel** তৈরি করে ব্যক্তিগত নেটওয়ার্কের মতো নিরাপদ সংযোগ দেয়।

| ধরন                   | বর্ণনা                                           | উদাহরণ                        |
| --------------------- | ------------------------------------------------ | ----------------------------- |
| **Remote-access VPN** | একজন ব্যবহারকারী ↔ সংস্থার নেটওয়ার্ক            | Work-from-home employee       |
| **Site-to-Site VPN**  | দুই **নেটওয়ার্ক/অফিস** ↔ (gateway থেকে gateway) | ব্যাংকের head office ↔ branch |
| **SSL/TLS VPN**       | Browser/client-ভিত্তিক, port 443                 | OpenConnect, Cisco AnyConnect |
| **Split tunneling**   | কিছু ট্রাফিক VPN-এ, বাকি সরাসরি ইন্টারনেটে       | নিরাপত্তা ঝুঁকি বাড়ায়       |

### VPN Protocol তুলনা

| Protocol        | Layer/Port              | নিরাপত্তা                                            |
| --------------- | ----------------------- | ---------------------------------------------------- |
| **PPTP**        | TCP **1723** + GRE      | **দুর্বল**, অচল                                      |
| **L2TP**        | UDP **1701**            | **নিজে encryption দেয় না** → সাধারণত **L2TP/IPsec** |
| **IPsec**       | Network layer (L3)      | শক্তিশালী                                            |
| **OpenVPN**     | UDP **1194** (default)  | শক্তিশালী (TLS-ভিত্তিক)                              |
| **WireGuard**   | UDP **51820** (default) | আধুনিক, দ্রুত                                        |
| **IKEv2/IPsec** | UDP 500/4500            | মোবাইলে ভালো (reconnect)                             |

> **VPN ≠ সম্পূর্ণ নিরাপত্তা:** VPN গন্তব্য সার্ভার বা malware থেকে রক্ষা করে না; এটি **tunnel-এর ভেতরের ট্রাফিক** সুরক্ষিত রাখে।

## 6.4 IPsec

> **IPsec (Internet Protocol Security):** **Network layer (Layer 3)**-এ IP packet সুরক্ষিত করে। **IPv6-এ built-in**, IPv4-এ ঐচ্ছিক।

### প্রধান Protocol

| Protocol                                 | IP Protocol No.               | Integrity                | Authentication | **Encryption** |
| ---------------------------------------- | ----------------------------- | ------------------------ | -------------- | -------------- |
| **AH** (Authentication Header)           | **51**                        | ✅                       | ✅             | ❌ **নেই**     |
| **ESP** (Encapsulating Security Payload) | **50**                        | ✅                       | ✅             | ✅ **আছে**     |
| **IKE** (Internet Key Exchange)          | UDP **500** (NAT-T: **4500**) | key negotiation, SA তৈরি |                |                |

### Mode

| Mode          | কী সুরক্ষিত             | নতুন IP header             | ব্যবহার                                   |
| ------------- | ----------------------- | -------------------------- | ----------------------------------------- |
| **Transport** | শুধু **payload** (data) | ❌ না (মূল header থাকে)    | **Host-to-Host**                          |
| **Tunnel**    | **পুরো মূল IP packet**  | ✅ **হ্যাঁ** (নতুন header) | **Gateway-to-Gateway (Site-to-Site VPN)** |

```
Transport mode:  [IP Hdr][ESP Hdr][TCP/Data (encrypted)][ESP Trailer]
Tunnel mode:     [New IP Hdr][ESP Hdr][ Original IP Hdr + Data (encrypted) ][ESP Trailer]
```

- **SA (Security Association):** দুই পক্ষের সম্মত parameter-এর একমুখী চুক্তি; **SPI** দিয়ে চেনা যায়।
- **IKE Phase 1:** নিরাপদ channel (ISAKMP SA) তৈরি → **Phase 2:** IPsec SA তৈরি।
- **AH NAT-এর সাথে কাজ করে না** (header-এর IP বদলালে integrity ব্যর্থ); ESP + **NAT-T** চলে।

### ⚠️ Exam Traps — IPsec

- **AH-এ encryption নেই**; Encryption চাইলে **ESP**।
- **Tunnel mode = নতুন IP header + site-to-site**; **Transport = host-to-host**।
- IPsec **Layer 3**; TLS **Layer 4 এর ওপর**; SSH **application layer**।

## 6.5 SSH, SFTP, FTPS

> **SSH (Secure Shell):** নিরাপদ remote login ও command execution; **Telnet/rlogin/rsh**-এর নিরাপদ বিকল্প। Default **TCP port 22**।

- **Authentication:** Password বা **Public-key** (পছন্দের)।
- **SSH-2** বর্তমান standard (SSH-1 দুর্বল)।
- **Port forwarding / SSH tunneling** সম্ভব।
- **SCP** ও **SFTP** SSH-এর ওপর চলে।

| তুলনা      | **SFTP**                   | **FTPS**                           | **FTP**                     |
| ---------- | -------------------------- | ---------------------------------- | --------------------------- |
| পূর্ণরূপ   | SSH File Transfer Protocol | **FTP over SSL/TLS**               | File Transfer Protocol      |
| ভিত্তি     | **SSH**                    | **TLS** (certificate লাগে)         | কিছুই না                    |
| Port       | **22**                     | 21 (explicit) / **990** (implicit) | **20 (data), 21 (control)** |
| Encrypted? | ✅                         | ✅                                 | ❌ (plaintext)              |

> **ফাঁদ:** **SFTP = FTP + SSH নয়**, এটি **সম্পূর্ণ আলাদা protocol (SSH-ভিত্তিক)**। **FTPS = FTP + SSL/TLS।**

### Secure বনাম Insecure Protocol ও Port (অবশ্যই মুখস্থ)

| Insecure   | Port      | Secure বিকল্প         | Port          |
| ---------- | --------- | --------------------- | ------------- |
| HTTP       | **80**    | **HTTPS**             | **443**       |
| Telnet     | **23**    | **SSH**               | **22**        |
| FTP        | 20/21     | **SFTP / FTPS**       | 22 / 990      |
| SMTP       | **25**    | SMTPS / SMTP+STARTTLS | **465 / 587** |
| POP3       | **110**   | POP3S                 | **995**       |
| IMAP       | **143**   | IMAPS                 | **993**       |
| LDAP       | **389**   | LDAPS                 | **636**       |
| DNS        | **53**    | DNS over TLS (DoT)    | **853**       |
| SNMP v1/v2 | 161       | SNMPv3 (secure)       | 161           |
| TFTP       | 69 (UDP)  | —                     | —             |
| RDP        | **3389**  | —                     | —             |
| Kerberos   | **88**    | —                     | —             |
| RADIUS     | 1812/1813 | —                     | —             |

> ⚠️ SMTP submission-এ **587** (STARTTLS, আধুনিক), **465** (implicit TLS); দুটোই "secure SMTP" হিসেবে আসে — প্রশ্নে "SMTPS" থাকলে সাধারণত **465**।

### Wi-Fi নিরাপত্তা (সংক্ষেপে — প্রায়ই আসে)

| Standard | Encryption                         | অবস্থা            |
| -------- | ---------------------------------- | ----------------- |
| **WEP**  | RC4                                | **ভাঙা**, নিষিদ্ধ |
| **WPA**  | RC4 + **TKIP**                     | দুর্বল            |
| **WPA2** | **AES-CCMP**                       | বহুল ব্যবহৃত      |
| **WPA3** | **SAE** (Dragonfly), আরও শক্তিশালী | সর্বশেষ           |

---

# Section 7: Authentication ও Access Control

## 7.1 Password ও Password Policy

**ভালো password নীতি (NIST SP 800-63B অনুযায়ী আধুনিক ধারণা):**

- **দৈর্ঘ্য** জটিলতার চেয়ে গুরুত্বপূর্ণ (কমপক্ষে ৮, পছন্দ ১২+; **passphrase** ভালো)।
- ফাঁস হওয়া/সাধারণ password-এর তালিকার সাথে মিলিয়ে **নিষিদ্ধ** করা।
- **বাধ্যতামূলক পর্যায়ক্রমিক বদল** আর প্রস্তাবিত নয় (শুধু ফাঁসের সন্দেহে বদল) — ⚠️ পুরনো বই/নীতিতে "৯০ দিনে বদল" আছে; সেটি পরীক্ষার প্রশ্নে এলে বইয়ের উত্তর অনুসরণ করো।
- Password সবসময় **salt সহ শক্ত hash (bcrypt/Argon2)** করে সংরক্ষণ; **plaintext বা reversible encryption নয়**।
- Account lockout / rate limiting · Password manager · **MFA**।

## 7.2 Multi-Factor Authentication (MFA)

| Factor                 | অর্থ               | উদাহরণ                                          |
| ---------------------- | ------------------ | ----------------------------------------------- |
| **Something you know** | জ্ঞান              | Password, PIN, নিরাপত্তা-প্রশ্নের উত্তর         |
| **Something you have** | অধিকারে থাকা বস্তু | Smart card, OTP token, মোবাইল ফোন, **FIDO key** |
| **Something you are**  | জৈবিক বৈশিষ্ট্য    | Fingerprint, Iris, Face                         |
| **Somewhere you are**  | অবস্থান            | GPS, IP location                                |
| **Something you do**   | আচরণ               | Typing pattern, gait                            |

> **ফাঁদ:** **Password + PIN = MFA নয়** (দুটোই "know" — একই factor)। **Password + OTP (ফোনে)** = ২-factor (Know + Have)।
> ব্যাংকিংয়ে **2FA** (Password + OTP) বহুল প্রচলিত — bKash/Nagad-এও PIN + OTP।

## 7.3 Biometrics

| মেট্রিক                                    | অর্থ                                  | নিরাপত্তায় প্রভাব                        |
| ------------------------------------------ | ------------------------------------- | ----------------------------------------- |
| **FAR** (False Acceptance Rate) / **FMR**  | **অবৈধ ব্যক্তি ভুলক্রমে গৃহীত**       | **নিরাপত্তা ঝুঁকি** (Type II error)       |
| **FRR** (False Rejection Rate) / **FNMR**  | **বৈধ ব্যক্তি ভুলক্রমে প্রত্যাখ্যাত** | **অসুবিধা/ব্যবহারযোগ্যতা** (Type I error) |
| **EER / CER** (Equal/Crossover Error Rate) | **FAR = FRR** যে বিন্দুতে             | **EER যত কম, সিস্টেম তত নির্ভুল**         |

- Threshold (সংবেদনশীলতা) **বাড়ালে FAR কমে, FRR বাড়ে**; কমালে উল্টো।
- **উচ্চ নিরাপত্তায়** FAR কম রাখা হয়।

| Biometric            | মন্তব্য                                            |
| -------------------- | -------------------------------------------------- |
| **Fingerprint**      | বহুল ব্যবহৃত, সস্তা                                |
| **Iris**             | **খুব নির্ভুল**, অ-আক্রমণাত্মক                     |
| **Retina**           | অত্যন্ত নির্ভুল, কিন্তু **অস্বস্তিকর/আক্রমণাত্মক** |
| **Face recognition** | সুবিধাজনক, ছবি/deepfake-এ spoofing ঝুঁকি           |
| **Voice**            | গোলমাল ও রোগে প্রভাবিত                             |
| **Palm vein**        | নির্ভুল, জাল করা কঠিন                              |

> **Biometric-এর বড় সমস্যা:** বদলানো যায় না (password-এর মতো reset নয়) → ফাঁস হলে স্থায়ী ঝুঁকি। Bangladesh-এ **NID-ভিত্তিক বায়োমেট্রিক (আঙুলের ছাপ/মুখ)** e-KYC-এ ব্যবহৃত হয়।

## 7.4 OTP

| ধরন      | পূর্ণরূপ                      | ভিত্তি                                   | বৈধতা                 |
| -------- | ----------------------------- | ---------------------------------------- | --------------------- |
| **HOTP** | HMAC-based OTP (**RFC 4226**) | **Counter**                              | যতক্ষণ না ব্যবহার হয় |
| **TOTP** | Time-based OTP (**RFC 6238**) | **সময়** (সাধারণত **৩০ সেকেন্ড** window) | সীমিত সময়            |

- উদাহরণ: **Google Authenticator** (TOTP)।
- **SMS OTP-এর দুর্বলতা:** **SIM swap**, SS7 আক্রমণ, ফিশিং; তাই authenticator app/hardware key বেশি নিরাপদ।
- **FIDO2/WebAuthn/Passkeys:** **Public-key ভিত্তিক**, **phishing-প্রতিরোধী**, password ছাড়াই।

## 7.5 Kerberos

> **Kerberos:** **MIT** (Project Athena) তৈরি, **ticket-ভিত্তিক**, **symmetric key** ব্যবহার করে **mutual authentication** দেয়; **port 88 (UDP/TCP)**; **Windows Active Directory**-র default। Password নেটওয়ার্কে পাঠানো হয় না।

**উপাদান:** **Client · KDC (Key Distribution Center) = AS (Authentication Server) + TGS (Ticket Granting Server) · Service Server**; **TGT (Ticket Granting Ticket)**।

```
১. Client ──(AS-REQ: আমি Alice)──────────────▶ AS (KDC)
২. Client ◀──(AS-REP: TGT + session key)────── AS
৩. Client ──(TGS-REQ: TGT + কোন service?)────▶ TGS (KDC)
৪. Client ◀──(TGS-REP: Service Ticket)──────── TGS
৫. Client ──(AP-REQ: Service Ticket)─────────▶ Service Server
৬. Client ◀──(AP-REP: mutual auth)──────────── Service Server
```

- **TGT পাওয়ার পর** আবার password না দিয়ে একাধিক service ব্যবহার → **SSO**।
- **Timestamp** ব্যবহারের কারণে **ঘড়ি সমন্বয় (clock skew সাধারণত ≤ 5 মিনিট)** জরুরি → **Replay** প্রতিরোধ।
- **দুর্বলতা:** KDC **single point of failure/target**; **Golden/Silver ticket**, Pass-the-ticket আক্রমণ।

## 7.6 SSO, OAuth, OIDC, SAML, LDAP

| Term                      | মূল বিষয়                                                                                 | Format/Token                   | ব্যবহার                          |
| ------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------ | -------------------------------- |
| **SSO**                   | একবার login → একাধিক সিস্টেমে প্রবেশ                                                      | —                              | Enterprise, Google account       |
| **OAuth 2.0**             | **Authorization** (delegated access); "Facebook-এ লগইন করে অন্য অ্যাপকে ফটো দেখার অনুমতি" | **Access token** (প্রায়ই JWT) | API access                       |
| **OpenID Connect (OIDC)** | **Authentication** — **OAuth 2.0-এর ওপর বসানো identity layer**                            | **ID Token (JWT)**             | "Sign in with Google"            |
| **SAML 2.0**              | **XML-ভিত্তিক** federation/SSO                                                            | **XML assertion**              | Enterprise web SSO               |
| **LDAP**                  | Directory service access protocol                                                         | —                              | Active Directory query (389/636) |

- **SAML ভূমিকা:** **IdP (Identity Provider)** পরিচয় যাচাই করে; **SP (Service Provider)** সেবা দেয়।
- **OAuth ≠ Authentication protocol** (মূলত authorization); authentication-এর জন্য **OIDC**।
- **JWT (JSON Web Token):** Header.Payload.Signature (Base64URL); **Base64 মানে encrypted নয়** — payload পড়া যায়, তাই সংবেদনশীল তথ্য রাখা উচিত নয়।
- **Federation:** ভিন্ন organization-এর মধ্যে identity বিশ্বাস।

| বিষয়          | OAuth 2.0     | OIDC                    | SAML                                 |
| -------------- | ------------- | ----------------------- | ------------------------------------ |
| উদ্দেশ্য       | Authorization | **Authentication**      | Authentication + Authorization (SSO) |
| Data format    | JSON/token    | **JSON (JWT)**          | **XML**                              |
| সাধারণ ব্যবহার | API, mobile   | Modern web/mobile login | Enterprise SSO                       |

## 7.7 Authentication বনাম Authorization (পুনরাবৃত্তি)

| বিষয়    | Authentication                                | Authorization              |
| -------- | --------------------------------------------- | -------------------------- |
| প্রশ্ন   | **কে তুমি?**                                  | **তুমি কী করতে পারো?**     |
| ক্রম     | **আগে**                                       | **পরে**                    |
| উদাহরণ   | Login                                         | File read/write permission |
| HTTP কোড | **401 Unauthorized** (আসলে "unauthenticated") | **403 Forbidden**          |

## 7.8 Access Control Model

| Model                      | সিদ্ধান্ত কে নেয়?                                           | ভিত্তি                                               | বৈশিষ্ট্য                                                      | ব্যবহার                                      |
| -------------------------- | ------------------------------------------------------------ | ---------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------- |
| **DAC** (Discretionary)    | **Resource-এর মালিক**                                        | Owner-এর বিবেচনা, **ACL**                            | **নমনীয়**, কিন্তু কম নিরাপদ (Trojan ঝুঁকি)                    | Windows NTFS, **Unix/Linux file permission** |
| **MAC** (Mandatory)        | **সিস্টেম/Security policy** (**admin/owner বদলাতে পারে না**) | **Security label ও Clearance** (Top Secret, Secret…) | **সবচেয়ে কড়া**                                               | **সামরিক/সরকারি**, SELinux                   |
| **RBAC** (Role-Based)      | **Role**                                                     | ব্যবহারকারীকে **role** দেওয়া, role-এ permission     | বড় সংস্থায় সহজ ব্যবস্থাপনা, **Least privilege ও SoD** সহায়ক | **ব্যাংক, ERP**, Corporate                   |
| **ABAC** (Attribute-Based) | **Policy + attribute** (user, resource, environment)         | সময়, অবস্থান, ডিভাইস ইত্যাদি                        | **সবচেয়ে সূক্ষ্ম/dynamic**                                    | Cloud, Zero Trust                            |
| **Rule-Based**             | Rule (যেমন সময়/IP)                                          | Firewall ACL-এর মতো                                  | —                                                              | Firewall                                     |

> **একলাইনে:** DAC = **মালিক**, MAC = **label**, RBAC = **role**, ABAC = **attribute**।

**Unix permission:** `chmod 755` → owner **rwx(7)**, group **r-x(5)**, others **r-x(5)**; r=4, w=2, x=1।

### Formal Security Model

| Model                          | লক্ষ্য                             | নিয়ম                                                             |
| ------------------------------ | ---------------------------------- | ----------------------------------------------------------------- |
| **Bell–LaPadula (BLP)**        | **Confidentiality**                | **No Read Up** (Simple Security), **No Write Down** (\*-property) |
| **Biba**                       | **Integrity**                      | **No Read Down**, **No Write Up** (BLP-র উল্টো)                   |
| **Clark–Wilson**               | **Integrity** (বাণিজ্যিক/ব্যাংকিং) | Well-formed transaction, **Separation of Duties**, auditing       |
| **Brewer–Nash (Chinese Wall)** | **Conflict of interest** এড়ানো    | প্রতিদ্বন্দ্বী কোম্পানির তথ্যে একই ব্যবহারকারীর access বন্ধ       |

> **মনে রাখার কৌশল:** BLP = "**গোপন** তথ্য ফাঁস না হওয়া" (সামরিক); Biba = "**বিশ্বাসযোগ্য** তথ্য নষ্ট না হওয়া"।

### ⚠️ Exam Traps — AuthN/AuthZ

- **FAR = নিরাপত্তা ঝুঁকি**, **FRR = অসুবিধা**।
- **EER কম = ভালো biometric।**
- **Password + Security question = দুটোই "know"**, তাই MFA নয়।
- **OAuth authorization**, **OIDC authentication**, **SAML XML**।
- **Kerberos ticket দেয় TGS**, TGT দেয় **AS**।
- **DAC → owner**, **MAC → system label**।
- **BLP confidentiality; Biba integrity।**
- **Clark-Wilson ও Separation of Duties = ব্যাংকিং/ব্যবসায়িক integrity।**

---

# Section 8: Network Security Devices

## 8.1 Firewall

> **Firewall:** নির্ধারিত **নিয়ম (rule/ACL)** অনুযায়ী network traffic **অনুমোদন বা প্রত্যাখ্যান** করে নেটওয়ার্ক সীমানা রক্ষা করে।

### Firewall-এর ধরন

| ধরন                                            | OSI Layer       | কীভাবে কাজ করে                                                                                                        | বৈশিষ্ট্য                                                    |
| ---------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Packet Filtering (Stateless)**               | **3–4**         | প্রতিটি packet-এর **header** (src/dst IP, port, protocol) **আলাদাভাবে** যাচাই                                         | **দ্রুত**, সহজ; **state/payload বোঝে না**, spoofing-এ দুর্বল |
| **Stateful Inspection**                        | **3–4**         | **Connection state table** রাখে; শুধু বৈধ connection-এর অংশ packet অনুমোদন                                            | বেশি নিরাপদ; আজকের সাধারণ firewall                           |
| **Circuit-Level Gateway**                      | **5 (Session)** | TCP handshake বৈধ কিনা যাচাই; **payload দেখে না**                                                                     | SOCKS                                                        |
| **Application-Level Gateway (Proxy Firewall)** | **7**           | **Application data** বুঝে, **client ও server-এর মাঝে মধ্যস্থতা** (প্রকৃত IP লুকায়)                                   | সবচেয়ে গভীর পরীক্ষা, **ধীর**                                |
| **NGFW** (Next-Gen Firewall)                   | **3–7**         | Stateful + **Deep Packet Inspection (DPI)** + **Application awareness** + **IPS** + user identity + malware filtering | আধুনিক                                                       |
| **WAF**                                        | **7 (HTTP)**    | Web application-এর ট্রাফিক                                                                                            | SQLi/XSS ঠেকায় (নিচে দেখো)                                  |
| **UTM**                                        | বহু             | Firewall + AV + IDS/IPS + VPN + filtering এক ডিভাইসে                                                                  | ছোট/মাঝারি সংস্থা                                            |

| বিষয়   | **Network firewall**                     | **Host-based firewall**                     |
| ------- | ---------------------------------------- | ------------------------------------------- |
| অবস্থান | নেটওয়ার্কের সীমানায় (hardware/virtual) | একক কম্পিউটারে (software)                   |
| উদাহরণ  | Cisco ASA, Fortinet                      | **Windows Defender Firewall, iptables/ufw** |

**Firewall rule-এর মূল নীতি:**

- **Implicit Deny / Default Deny** — স্পষ্টভাবে অনুমোদিত না হলে বন্ধ (সবচেয়ে নিরাপদ নীতি)।
- Rule **উপর থেকে নিচে** পরীক্ষা হয়, **প্রথম মিল (first match)** কার্যকর।
- **Allow-list (whitelist)** নিরাপদ; **Block-list (blacklist)** অসম্পূর্ণ।

**Firewall যা পারে না:** ভেতরের (insider) হুমকি · নেটওয়ার্ক বাইপাস করা সংযোগ (যেমন নিজের মডেম) · **অনুমোদিত পোর্টে আসা malware/social engineering** · সবসময় encrypted ট্রাফিকের ভেতর দেখা (SSL inspection ছাড়া)।

**NAT (Network Address Translation):** ভেতরের private IP লুকিয়ে একটি public IP ব্যবহার; **firewall নয়, কিন্তু আংশিক সুরক্ষা** দেয়।

## 8.2 IDS বনাম IPS

| বৈশিষ্ট্য       | **IDS** (Intrusion Detection System)                    | **IPS** (Intrusion Prevention System)                 |
| --------------- | ------------------------------------------------------- | ----------------------------------------------------- |
| কাজ             | **শনাক্ত ও সতর্কতা (alert)**                            | **শনাক্ত + স্বয়ংক্রিয় প্রতিরোধ/block**              |
| অবস্থান         | **Out-of-band** (SPAN/mirror port বা TAP) — **passive** | **Inline** (ট্রাফিকের পথে) — **active**               |
| ট্রাফিকে প্রভাব | নেই (ধীর করে না)                                        | **হ্যাঁ** (latency; ব্যর্থ হলে ট্রাফিক বন্ধ হতে পারে) |
| ধরন             | Detective control                                       | **Preventive** control                                |
| উদাহরণ          | Snort (IDS মোড), Zeek                                   | Snort/Suricata (inline), NGFW-এর IPS                  |

### HIDS বনাম NIDS

|                   | **HIDS** (Host-based)                       | **NIDS** (Network-based) |
| ----------------- | ------------------------------------------- | ------------------------ |
| অবস্থান           | একটি **host/server**-এ                      | **নেটওয়ার্ক segment**-এ |
| দেখে              | System log, ফাইল পরিবর্তন, process          | Network packet           |
| Encrypted traffic | host-এ decrypt-পরবর্তী ডেটা দেখতে পারে      | দেখতে পারে না            |
| উদাহরণ            | **OSSEC, Wazuh, Tripwire** (file integrity) | Snort, Suricata, Zeek    |

### Detection পদ্ধতি

| পদ্ধতি                         | কীভাবে                                      | সুবিধা                         | অসুবিধা                                             |
| ------------------------------ | ------------------------------------------- | ------------------------------ | --------------------------------------------------- |
| **Signature-based** (Misuse)   | জানা আক্রমণের **signature/pattern** মেলায়  | **কম false positive**, নির্ভুল | **Zero-day ধরতে পারে না**, signature হালনাগাদ দরকার |
| **Anomaly-based**              | স্বাভাবিক আচরণের **baseline** থেকে বিচ্যুতি | **নতুন/zero-day** ধরতে পারে    | **বেশি false positive**, training দরকার             |
| **Heuristic / Behavior-based** | নিয়ম ও আচরণ বিশ্লেষণ                       | নমনীয়                         | জটিল                                                |
| **Stateful Protocol Analysis** | Protocol-এর স্বাভাবিক আচরণের সাথে তুলনা     | —                              | —                                                   |

**Alert-এর ফলাফল:**
| | আক্রমণ **আছে** | আক্রমণ **নেই** |
|---|---|---|
| **Alert দিল** | **True Positive** ✅ | **False Positive** (মিথ্যা সতর্কতা) |
| **Alert দিল না** | **False Negative** ⚠️ (**সবচেয়ে বিপজ্জনক** — আক্রমণ মিস) | **True Negative** ✅ |

## 8.3 DMZ (Demilitarized Zone / Screened Subnet)

> **DMZ:** ইন্টারনেট ও অভ্যন্তরীণ (LAN) নেটওয়ার্কের **মাঝের আলাদা সাবনেট**, যেখানে **public-facing server** (Web, Mail, DNS, FTP) রাখা হয়; ফলে সেগুলো আক্রান্ত হলেও **অভ্যন্তরীণ নেটওয়ার্কে সরাসরি প্রবেশ করা যায় না।**

```
Internet ──[Firewall 1]──── DMZ (Web, Mail, DNS server) ────[Firewall 2]──── Internal LAN
                                                                           (Database, HR, Core)
```

| Architecture                       | বর্ণনা                                                 |
| ---------------------------------- | ------------------------------------------------------ |
| **Single firewall (Three-legged)** | একটি firewall-এ তিনটি interface: Internet / DMZ / LAN  |
| **Dual firewall (Back-to-back)**   | দুটি firewall (সাধারণত ভিন্ন vendor) — **বেশি নিরাপদ** |

- DMZ-এ **database/অভ্যন্তরীণ সংবেদনশীল ডেটা রাখা উচিত নয়**।
- **Bastion host:** DMZ-এ শক্ত করা (hardened) সার্ভার, যা সরাসরি আক্রমণের মুখে পড়ে।
- **Jump server (Jump host):** নিরাপদ অঞ্চলে প্রবেশের নিয়ন্ত্রিত প্রবেশদ্বার।

## 8.4 Honeypot ও Honeynet

| Term                 | ব্যাখ্যা                                                                                             |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **Honeypot**         | **ইচ্ছাকৃতভাবে দুর্বল decoy** সিস্টেম — আক্রমণকারীকে প্রলুব্ধ করে তার কৌশল **পর্যবেক্ষণ ও বিশ্লেষণ** |
| **Honeynet**         | একাধিক honeypot নিয়ে **পুরো decoy নেটওয়ার্ক**                                                      |
| **Honeytoken**       | ভুয়া ডেটা/credential (alert দেয় ব্যবহার হলে)                                                       |
| **Low-interaction**  | সীমিত সেবা অনুকরণ — নিরাপদ, কম তথ্য                                                                  |
| **High-interaction** | সত্যিকার সিস্টেম — বেশি তথ্য, **ঝুঁকিও বেশি**                                                        |

- **Production honeypot:** সংস্থার নিরাপত্তা বাড়াতে; **Research honeypot:** আক্রমণ গবেষণায়।
- **Honeypot-এ কোনো বৈধ ট্রাফিক আসার কথা নয় — তাই যেকোনো ট্রাফিকই সন্দেহজনক।**
- **Enticement** (বৈধ) বনাম **Entrapment** (আইনত ঝুঁকিপূর্ণ — আক্রমণে প্ররোচিত করা)।

## 8.5 Proxy Server

| ধরন                      | অবস্থান/কাজ                                         | সুবিধা                                                                                  |
| ------------------------ | --------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Forward Proxy**        | **Client-এর পক্ষে** ইন্টারনেটে যায়                 | **Client-এর পরিচয় লুকায়**, content filtering, caching, access control                 |
| **Reverse Proxy**        | **Server-এর সামনে** (client থেকে আসা request গ্রহণ) | **Server-এর পরিচয় লুকায়**, **Load balancing**, **SSL termination**, caching, DDoS ঢাল |
| **Transparent Proxy**    | Client কনফিগার ছাড়াই ট্রাফিক আটকায়                | সংস্থায় filtering                                                                      |
| **Anonymous/Open proxy** | পরিচয় গোপন                                         | ঝুঁকিপূর্ণ হতে পারে                                                                     |

> **ফাঁদ:** **Forward proxy → client রক্ষা**, **Reverse proxy → server রক্ষা।** Proxy ≠ VPN (VPN পুরো নেটওয়ার্ক ট্রাফিক encrypt করে; proxy সাধারণত নির্দিষ্ট application)।

## 8.6 WAF (Web Application Firewall)

- **Layer 7 (HTTP/HTTPS)**-এ web application-কে রক্ষা করে।
- ঠেকায়: **SQL Injection, XSS, CSRF, file inclusion, bot/DDoS (L7)** — OWASP Top 10 ধরনের আক্রমণ।
- **Reverse proxy হিসেবে** বা cloud service হিসেবে বসে; উদাহরণ: **ModSecurity, Cloudflare WAF, AWS WAF**।

| তুলনা           | **Network Firewall** | **WAF**                                      |
| --------------- | -------------------- | -------------------------------------------- |
| Layer           | 3–4 (NGFW 7 পর্যন্ত) | **7 (HTTP)**                                 |
| বোঝে            | IP, Port, Protocol   | **HTTP request, parameter, cookie, payload** |
| লক্ষ্য          | নেটওয়ার্ক সীমানা    | **Web application**                          |
| SQLi/XSS ঠেকায় | ❌ (সাধারণ firewall) | ✅                                           |

> ⚠️ WAF **secure coding-এর বিকল্প নয়** — অতিরিক্ত স্তর মাত্র (Defense in Depth)।

## 8.7 SIEM

> **SIEM (Security Information and Event Management)** = **SIM** (Security Information Management — log সংরক্ষণ/বিশ্লেষণ) + **SEM** (Security Event Management — real-time পর্যবেক্ষণ/সতর্কতা)।

**কাজ:**

1. বিভিন্ন উৎস (firewall, server, IDS, application) থেকে **Log collection ও aggregation**
2. **Normalization** (একই ফরম্যাটে আনা)
3. **Correlation** (বিভিন্ন event যোগ করে আক্রমণের প্যাটার্ন ধরা)
4. **Real-time alerting**
5. **Dashboard, Reporting, Compliance** (PCI DSS, ISO 27001, ইত্যাদি)
6. **Forensic investigation** সহায়তা

- উদাহরণ: **Splunk, IBM QRadar, ArcSight, Microsoft Sentinel, Elastic/ELK, Wazuh**।
- **SOC (Security Operations Center):** SIEM ব্যবহার করে ২৪×৭ নিরাপত্তা পর্যবেক্ষণকারী দল।
- **SOAR:** Security Orchestration, Automation and Response — প্রতিক্রিয়া স্বয়ংক্রিয় করে।
- **Time synchronization (NTP)** জরুরি — নইলে log correlation ব্যর্থ।

## 8.8 অন্যান্য সংশ্লিষ্ট ধারণা

| Term                             | সংজ্ঞা                                                        |
| -------------------------------- | ------------------------------------------------------------- |
| **NAC** (Network Access Control) | নেটওয়ার্কে যুক্ত হওয়ার আগে device-এর নিরাপত্তা অবস্থা যাচাই |
| **VLAN / Network segmentation**  | নেটওয়ার্ক ভাগ করে ক্ষতি সীমিত রাখা                           |
| **Port security**                | Switch port-এ MAC সংখ্যা/নির্দিষ্ট MAC সীমিত                  |
| **DLP**                          | Data Loss Prevention (Part 3-এ বিস্তারিত)                     |
| **EDR / XDR**                    | Endpoint/Extended Detection & Response                        |
| **Sandbox**                      | বিচ্ছিন্ন পরিবেশে সন্দেহজনক ফাইল চালিয়ে পরীক্ষা              |

### 🏦 ব্যাংকিং প্রেক্ষাপট

ব্যাংকের Data Centre-এ সাধারণত **Perimeter firewall → DMZ (Internet banking web server, Mail) → Internal firewall → Core Banking (CBS) database** — এ ধরনের **layered/segmented** স্থাপত্য। **SIEM/SOC** ২৪×৭ পর্যবেক্ষণে, **WAF** internet banking portal-এ, **HSM** PIN/key সুরক্ষায়, **IPS/NGFW** সীমানায়। (Bangladesh Bank-এর নিজস্ব ICT Security Guideline-এর নির্দিষ্ট ধারা Part 3-এ আলোচিত হবে; এখানে নিশ্চিত নই এমন খুঁটিনাটি দেওয়া হয়নি।)

### ⚠️ Exam Traps — Network Security Devices

- **IDS = শুধু detect/alert (passive)**, **IPS = block (inline)।**
- **Signature = জানা আক্রমণ, কম false positive**; **Anomaly = নতুন আক্রমণ, বেশি false positive।**
- **False Negative সবচেয়ে বিপজ্জনক।**
- **Stateless = প্রতি packet আলাদা**, **Stateful = connection মনে রাখে**।
- **Forward proxy = client-এর পক্ষে**, **Reverse proxy = server-এর পক্ষে।**
- **DMZ-এ public server**, **অভ্যন্তরীণ database নয়।**
- **WAF = Layer 7 web আক্রমণ**; সাধারণ firewall SQLi বোঝে না।
- **SIEM = log collection + correlation + alert**।
- **Honeypot-এর উদ্দেশ্য প্রলুব্ধ করে শেখা/শনাক্ত করা**, সুরক্ষা দেওয়া নয়।

---

# Part 2 Important MCQs

> **মোট ২০টি** | Difficulty: Easy 6 · Medium 8 · Tricky 6 | উত্তর বিতরণ: ক=5, খ=5, গ=5, ঘ=5

### প্রশ্ন ১ _(Easy · Section 5)_

AES-এর block size কত?

- ক) 64 bit
- খ) 128 bit
- গ) 256 bit
- ঘ) 56 bit

**✅ উত্তর: খ) 128 bit**
**ব্যাখ্যা:** AES-এর block সবসময় 128 bit; key 128/192/256 bit।
**ভুল option:** ক) DES/3DES-এর block; গ) AES-এর সর্বোচ্চ key size, block নয়; ঘ) DES-এর কার্যকর key size।

---

### প্রশ্ন ২ _(Easy · Section 5)_

DES algorithm-এর **কার্যকর key length** কত?

- ক) 64 bit
- খ) 128 bit
- গ) 168 bit
- ঘ) 56 bit

**✅ উত্তর: ঘ) 56 bit**
**ব্যাখ্যা:** DES-এ মোট 64 bit key দেওয়া হয়, তার ৮ bit parity; কার্যকর 56 bit।
**ভুল option:** ক) মোট key (কার্যকর নয়); খ) 128 AES-এর সর্বনিম্ন key; গ) 3DES-এর 3-key সংস্করণ।

---

### প্রশ্ন ৩ _(Medium · Section 5)_

**Digital signature** তৈরির সময় message-এর hash কোন key দিয়ে sign করা হয়?

- ক) Sender-এর private key
- খ) Receiver-এর public key
- গ) Receiver-এর private key
- ঘ) Shared secret key

**✅ উত্তর: ক) Sender-এর private key**
**ব্যাখ্যা:** শুধু sender-এর কাছে private key থাকে, তাই প্রমাণ হয় সে-ই পাঠিয়েছে (Non-repudiation); receiver sender-এর **public key** দিয়ে verify করে।
**ভুল option:** খ) এটি confidentiality-র জন্য encryption-এ ব্যবহার হয়; গ) receiver-এর private key sender-এর জানার কথা নয়; ঘ) shared key দিয়ে হলে এটি HMAC।

---

### প্রশ্ন ৪ _(Medium · Section 5 · Calculation)_

RSA-তে p = 3, q = 11 এবং public exponent e = 7 হলে private exponent **d** কত?

- ক) 2
- খ) 5
- গ) 3
- ঘ) 7

**✅ উত্তর: গ) 3**
**ব্যাখ্যা:** n = 33, φ(n) = 2×10 = 20; 7×d ≡ 1 (mod 20) → 7×3 = 21 ≡ 1 ✔। d = 3।
**ভুল option:** ক) 7×2 = 14 ≢ 1; খ) 7×5 = 35 ≡ 15 ≢ 1; ঘ) 7×7 = 49 ≡ 9 ≢ 1।

---

### প্রশ্ন ৫ _(Tricky · Section 5 · Calculation)_

p = 3, q = 11, e = 7 হলে plaintext **M = 2**-এর RSA ciphertext কত?

- ক) 14
- খ) 18
- গ) 24
- ঘ) 29

**✅ উত্তর: ঘ) 29**
**ব্যাখ্যা:** C = M^e mod n = 2⁷ mod 33 = 128 mod 33 = 128 − 99 = **29**। (Decrypt যাচাই: 29³ mod 33 = 2 ✔)
**ভুল option:** ক) 2×7 = 14 (ঘাতের বদলে গুণ করার ভুল); খ), গ) ভুল গণনা — 128 mod 33 নয়।

---

### প্রশ্ন ৬ _(Easy · Section 5)_

MD5 hash-এর output দৈর্ঘ্য কত?

- ক) 160 bit
- খ) 128 bit
- গ) 256 bit
- ঘ) 512 bit

**✅ উত্তর: খ) 128 bit**
**ব্যাখ্যা:** MD5 = 128 bit (32 hex অক্ষর)।
**ভুল option:** ক) SHA-1; গ) SHA-256; ঘ) SHA-512।

---

### প্রশ্ন ৭ _(Tricky · Section 5 · Calculation)_

Diffie-Hellman-এ p = 23, g = 5; Alice-এর গোপন a = 6, Bob-এর গোপন b = 15 হলে **shared secret key** কত?

- ক) 8
- খ) 19
- গ) 2
- ঘ) 15

**✅ উত্তর: গ) 2**
**ব্যাখ্যা:** A = 5⁶ mod 23 = 8; B = 5¹⁵ mod 23 = 19; K = B^a = 19⁶ mod 23 = 2 (এবং A^b = 8¹⁵ mod 23 = 2 ✔)।
**ভুল option:** ক) 8 = Alice-এর public মান A; খ) 19 = Bob-এর public মান B; ঘ) 15 = Bob-এর গোপন b।

---

### প্রশ্ন ৮ _(Easy · Section 8)_

DMZ-তে সাধারণত কোন ধরনের server রাখা হয়?

- ক) Public-facing server (Web, Mail, DNS)
- খ) অভ্যন্তরীণ HR/Customer database
- গ) Backup tape ও আর্কাইভ
- ঘ) Administrator-এর ব্যক্তিগত workstation

**✅ উত্তর: ক)**
**ব্যাখ্যা:** DMZ-এ বাইরে থেকে ব্যবহারযোগ্য server থাকে, যাতে আক্রান্ত হলেও অভ্যন্তরীণ LAN নিরাপদ থাকে।
**ভুল option:** খ), গ), ঘ) সংবেদনশীল/অভ্যন্তরীণ সম্পদ — এগুলো internal নেটওয়ার্কে থাকা উচিত।

---

### প্রশ্ন ৯ _(Medium · Section 5)_

**HMAC** সম্পর্কে কোন বিবৃতিটি সঠিক?

- ক) Integrity ও Authentication দেয়, কিন্তু Non-repudiation দেয় না
- খ) Non-repudiation নিশ্চিত করে
- গ) Message-এর Confidentiality নিশ্চিত করে
- ঘ) Public/Private key জোড়া ব্যবহার করে

**✅ উত্তর: ক)**
**ব্যাখ্যা:** HMAC-এ shared secret key থাকে, তাই দুই পক্ষই tag বানাতে পারে — Non-repudiation সম্ভব নয়।
**ভুল option:** খ) এটি Digital signature-এর বৈশিষ্ট্য; গ) HMAC data encrypt করে না; ঘ) এতে একটি shared key ব্যবহৃত হয়।

---

### প্রশ্ন ১০ _(Medium · Section 6)_

IPsec-এর কোন protocol **encryption এবং integrity** দুটিই প্রদান করে?

- ক) AH
- খ) IKE
- গ) GRE
- ঘ) ESP

**✅ উত্তর: ঘ) ESP**
**ব্যাখ্যা:** ESP (Protocol 50) encryption + integrity + authentication দেয়।
**ভুল option:** ক) AH শুধু integrity/authentication, encryption নেই; খ) IKE key negotiation করে; গ) GRE শুধু tunneling, নিরাপত্তা নেই।

---

### প্রশ্ন ১১ _(Easy · Section 6)_

SSH-এর default port কোনটি?

- ক) 21
- খ) 23
- গ) 22
- ঘ) 25

**✅ উত্তর: গ) 22**
**ব্যাখ্যা:** SSH, SFTP ও SCP default TCP port 22 ব্যবহার করে।
**ভুল option:** ক) FTP control; খ) Telnet; ঘ) SMTP।

---

### প্রশ্ন ১২ _(Tricky · Section 6)_

**SFTP** ও **FTPS** সম্পর্কে কোনটি সঠিক?

- ক) SFTP হলো FTP over SSL/TLS
- খ) SFTP SSH-ভিত্তিক (port 22), আর FTPS হলো FTP-এর ওপর TLS
- গ) দুটিই শুধু port 21 ব্যবহার করে
- ঘ) SFTP data encrypt করে না

**✅ উত্তর: খ)**
**ব্যাখ্যা:** SFTP সম্পূর্ণ আলাদা protocol যা SSH-এর ওপর চলে; FTP + TLS = FTPS।
**ভুল option:** ক) এটি FTPS-এর বর্ণনা (সবচেয়ে সাধারণ ফাঁদ); গ) SFTP 22, FTPS 21/990; ঘ) SFTP encrypted।

---

### প্রশ্ন ১৩ _(Tricky · Section 6)_

**TLS 1.3** সম্পর্কে কোন বিবৃতিটি সঠিক?

- ক) RSA key exchange সমর্থন করে
- খ) শুধু ephemeral (EC)DHE key exchange ব্যবহার করে, ফলে Perfect Forward Secrecy নিশ্চিত হয়
- গ) Handshake-এ সবসময় ৩ round trip লাগে
- ঘ) RC4 ও MD5 সমর্থন করে

**✅ উত্তর: খ)**
**ব্যাখ্যা:** TLS 1.3-এ static RSA key exchange সরানো হয়েছে; শুধু (EC)DHE → PFS।
**ভুল option:** ক) RSA key exchange বাদ; গ) Handshake 1-RTT; ঘ) RC4/MD5 বাদ দেওয়া হয়েছে।

---

### প্রশ্ন ১৪ _(Medium · Section 7)_

Biometric সিস্টেমে **FAR (False Acceptance Rate)** কী?

- ক) বৈধ ব্যবহারকারী ভুলক্রমে প্রত্যাখ্যাত হওয়ার হার
- খ) FAR ও FRR যে বিন্দুতে সমান হয়
- গ) অবৈধ ব্যক্তি ভুলক্রমে গৃহীত হওয়ার হার
- ঘ) Biometric template-এর আকার

**✅ উত্তর: গ)**
**ব্যাখ্যা:** FAR উচ্চ হলে অননুমোদিত ব্যক্তি ঢুকে পড়ে — এটিই নিরাপত্তা ঝুঁকি।
**ভুল option:** ক) এটি FRR; খ) এটি EER/CER; ঘ) অপ্রাসঙ্গিক।

---

### প্রশ্ন ১৫ _(Medium · Section 7)_

Kerberos-এ **service ticket** ইস্যু করে কে?

- ক) AS (Authentication Server)
- খ) Client নিজে
- গ) Service server নিজে
- ঘ) TGS (Ticket Granting Server)

**✅ উত্তর: ঘ) TGS**
**ব্যাখ্যা:** AS শুধু TGT দেয়; TGT দেখিয়ে TGS-এর কাছ থেকে নির্দিষ্ট service-এর ticket পাওয়া যায়।
**ভুল option:** ক) AS TGT ইস্যু করে; খ) client ticket বানাতে পারে না; গ) service server ticket যাচাই করে, ইস্যু করে না।

---

### প্রশ্ন ১৬ _(Tricky · Section 7)_

**OAuth 2.0** ও **OpenID Connect**-এর সঠিক সম্পর্ক কোনটি?

- ক) OAuth 2.0 মূলত Authorization-এর জন্য; Authentication-এর জন্য OIDC তার ওপর বসানো identity layer
- খ) OAuth 2.0 একটি Authentication protocol, OIDC Authorization-এর জন্য
- গ) OIDC XML-ভিত্তিক, OAuth JSON-ভিত্তিক
- ঘ) দুটিই একই জিনিস

**✅ উত্তর: ক)**
**ব্যাখ্যা:** OIDC = OAuth 2.0 + ID Token (JWT) → পরিচয় যাচাই।
**ভুল option:** খ) উল্টো; গ) XML-ভিত্তিক হলো SAML, OIDC JSON/JWT; ঘ) আলাদা উদ্দেশ্য।

---

### প্রশ্ন ১৭ _(Tricky · Section 7)_

**Bell–LaPadula model** কী নিশ্চিত করতে চায় এবং এর নিয়ম কী?

- ক) Integrity; No Read Down, No Write Up
- খ) Availability; No Read Up
- গ) Separation of Duties; Well-formed transaction
- ঘ) Confidentiality; No Read Up, No Write Down

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** BLP গোপনীয়তা রক্ষা করে — উচ্চ স্তরের তথ্য নিচে ফাঁস যেন না হয়।
**ভুল option:** ক) এটি Biba model; খ) BLP availability নিয়ে নয়; গ) এটি Clark–Wilson।

---

### প্রশ্ন ১৮ _(Easy · Section 7)_

**RBAC**-এ access permission কীসের ভিত্তিতে দেওয়া হয়?

- ক) Resource মালিকের ইচ্ছায়
- খ) Security label ও clearance-এ
- গ) ব্যবহারকারীর role-এর ভিত্তিতে
- ঘ) ব্যবহারকারীর IP address-এর ভিত্তিতে

**✅ উত্তর: গ) Role**
**ব্যাখ্যা:** Permission role-এ বরাদ্দ হয়, ব্যবহারকারীকে role দেওয়া হয় (ব্যাংকে সাধারণ)।
**ভুল option:** ক) DAC; খ) MAC; ঘ) rule-based/ABAC-এর অংশ।

---

### প্রশ্ন ১৯ _(Medium · Section 8)_

IDS ও IPS-এর মূল পার্থক্য কোনটি?

- ক) IPS inline থেকে ক্ষতিকর ট্রাফিক block করতে পারে, IDS সাধারণত শুধু শনাক্ত করে alert দেয়
- খ) IDS inline বসে block করে, IPS শুধু alert দেয়
- গ) দুটিই শুধু আক্রমণের log রাখে
- ঘ) IDS শুধু host-এ চলে, IPS শুধু network-এ

**✅ উত্তর: ক)**
**ব্যাখ্যা:** IDS = Detective (passive/out-of-band); IPS = Preventive (active/inline)।
**ভুল option:** খ) উল্টো; গ) IPS প্রতিরোধও করে; ঘ) উভয়ই host-based ও network-based হতে পারে।

---

### প্রশ্ন ২০ _(Medium · Section 8)_

**Stateless packet-filtering firewall** কীসের ভিত্তিতে সিদ্ধান্ত নেয়?

- ক) Connection state table-এর ইতিহাস
- খ) প্রতিটি packet-এর header (IP, port, protocol) আলাদাভাবে, connection state ছাড়া
- গ) HTTP payload-এর ভেতরের content
- ঘ) ব্যবহারকারীর পরিচয় ও application

**✅ উত্তর: খ)**
**ব্যাখ্যা:** Stateless firewall প্রতিটি packet-কে স্বতন্ত্রভাবে ACL-এর সাথে মেলায়।
**ভুল option:** ক) Stateful firewall; গ) Application-level/WAF/NGFW; ঘ) NGFW-এর identity-aware বৈশিষ্ট্য।

---

## ✅ উত্তরমালা (Quick Key)

| ১   | ২   | ৩   | ৪   | ৫   | ৬   | ৭   | ৮   | ৯   | ১০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| খ   | ঘ   | ক   | গ   | ঘ   | খ   | গ   | ক   | ক   | ঘ   |

| ১১  | ১২  | ১৩  | ১৪  | ১৫  | ১৬  | ১৭  | ১৮  | ১৯  | ২০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| গ   | খ   | খ   | গ   | ঘ   | ক   | ঘ   | গ   | ক   | খ   |

---

# Part 2 Quick Revision

## 🔢 সংখ্যা Cheat-sheet

| বিষয়                           | মান                                                             |
| ------------------------------- | --------------------------------------------------------------- |
| DES                             | Block **64**, Key **56** (কার্যকর), Round **16**, **Feistel**   |
| 3DES                            | Block 64, Key **112/168**, **EDE**                              |
| AES                             | Block **128**, Key **128/192/256**, Round **10/12/14**, **SPN** |
| MD5 / SHA-1 / SHA-256 / SHA-512 | **128 / 160 / 256 / 512 bit**                                   |
| RSA ন্যূনতম                     | **2048 bit**                                                    |
| ECC 256 bit ≈                   | **RSA 3072 bit**                                                |
| AH / ESP protocol no.           | **51 / 50**                                                     |
| IKE                             | **UDP 500** (NAT-T 4500)                                        |
| HTTPS / SSH / Telnet            | **443 / 22 / 23**                                               |
| LDAPS / IMAPS / POP3S           | **636 / 993 / 995**                                             |
| Kerberos / RADIUS / TACACS+     | **88 / 1812-1813 / TCP 49**                                     |
| TLS 1.3 সাল                     | **2018 (RFC 8446)**                                             |
| TOTP window                     | সাধারণত **৩০ সেকেন্ড**                                          |
| Symmetric key সংখ্যা (n জন)     | **n(n−1)/2**; Asymmetric **2n**                                 |

## 🧠 এক লাইনের পার্থক্য

| তুলনা                          | সারকথা                                                                   |
| ------------------------------ | ------------------------------------------------------------------------ |
| Symmetric vs Asymmetric        | **১ key, দ্রুত** vs **জোড়া key, ধীর**                                   |
| Encryption vs Hash vs Encoding | **Reversible+key** vs **One-way** vs **Reversible, key নেই**             |
| Digital Signature vs HMAC      | **Private key, non-repudiation** vs **shared key, non-repudiation নেই**  |
| CRL vs OCSP                    | **তালিকা** vs **real-time query**                                        |
| AH vs ESP                      | **Encryption নেই** vs **Encryption আছে**                                 |
| Transport vs Tunnel            | **Host-to-host, payload** vs **Site-to-site, পুরো packet + নতুন header** |
| SFTP vs FTPS                   | **SSH ভিত্তিক (22)** vs **TLS ভিত্তিক (990/21)**                         |
| OAuth vs OIDC vs SAML          | **Authorization** vs **Authentication (JSON)** vs **SSO (XML)**          |
| DAC vs MAC vs RBAC             | **Owner** vs **Label** vs **Role**                                       |
| BLP vs Biba                    | **Confidentiality** vs **Integrity**                                     |
| FAR vs FRR                     | **অবৈধ ঢুকল** vs **বৈধ আটকাল**                                           |
| IDS vs IPS                     | **Detect (passive)** vs **Prevent (inline)**                             |
| Signature vs Anomaly           | **জানা আক্রমণ** vs **নতুন আক্রমণ**                                       |
| Forward vs Reverse Proxy       | **Client রক্ষা** vs **Server রক্ষা**                                     |
| Firewall vs WAF                | **L3-4** vs **L7 web**                                                   |

## 🎯 Memory Tricks

- **AES রাউন্ড: ১২৮→১০, ১৯২→১২, ২৫৬→১৪** (+২ করে)।
- **RSA = Factoring; DH/ElGamal = Discrete log; ECC = Elliptic curve।**
- **Sign করি Private দিয়ে, Encrypt করি Public দিয়ে** (Sender sign, Receiver-এর public encrypt)।
- **AH = Authentic Header (encryption নেই); ESP = Encrypted Security Payload।**
- **Kerberos = "AS → TGT → TGS → Service Ticket"**।
- **BLP: "No Read Up, No Write Down"**; **Biba উল্টো: "No Read Down, No Write Up"**।
- **FAR = Fraud (অবৈধ ঢোকে); FRR = Frustration (বৈধ আটকায়)।**
- **SIEM = Collect → Normalize → Correlate → Alert।**
- **ECB = Easy but Cracked (Pattern leak)।**
- **SSH 22, Telnet 23, SMTP 25, DNS 53, HTTP 80, POP3 110, IMAP 143, LDAP 389, HTTPS 443** — ক্রমানুসারে মুখস্থ।

## 🔢 Calculation Cheat-sheet

```
RSA:  n = p·q ;  φ(n) = (p−1)(q−1) ;  e·d ≡ 1 (mod φ) ;  C = M^e mod n ;  M = C^d mod n
DH :  A = g^a mod p ;  B = g^b mod p ;  K = B^a mod p = A^b mod p
Key সংখ্যা:  Symmetric n(n−1)/2 ;  Asymmetric 2n
Collision (Birthday): ≈ 2^(n/2)
```

## ✔️ Part 2 শেষ করার Checklist

- [ ] DES/3DES/AES-এর block, key, round মুখস্থ
- [ ] ECB/CBC/CTR/GCM-এর পার্থক্য জানি
- [ ] RSA ও Diffie-Hellman হাতে calculate করতে পারি
- [ ] Digital signature-এর sign/verify ধাপ বলতে পারি
- [ ] Hash (MD5/SHA) size ও অবস্থা জানি
- [ ] CA, PKI, CRL, OCSP বুঝি
- [ ] TLS handshake ও TLS 1.3 পরিবর্তন জানি
- [ ] AH/ESP, Transport/Tunnel পার্থক্য পারি
- [ ] Secure/Insecure protocol port তালিকা মুখস্থ
- [ ] MFA factors, FAR/FRR/EER, Kerberos flow জানি
- [ ] DAC/MAC/RBAC/ABAC এবং BLP/Biba পার্থক্য পারি
- [ ] Firewall ধরন, IDS/IPS, DMZ, Proxy, WAF, SIEM পার্থক্য পারি

---

> 📌 **পরবর্তী:** Part 3 — Section 9 (Secure Programming, OWASP), Section 10 (Data Security), Section 11 (Standards, IR, BCP/DR), Section 12 (Ethical Hacking, Forensics), Section 13 (Bangladesh Cyber Law)। Part 3 লেখার আগে OWASP version ও বাংলাদেশের আইনের সর্বশেষ অবস্থা web search করে যাচাই করা হবে।
