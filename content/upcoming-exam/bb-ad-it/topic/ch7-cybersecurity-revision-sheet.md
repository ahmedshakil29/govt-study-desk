# ch07-Security - Part 4

# 🔐 Cybersecurity — এক পাতার Revision Sheet

> Bangladesh Bank AD (ICT) Preliminary | পরীক্ষার আগের রাতে পড়ার জন্য। বিস্তারিত: Part 1–3 Notes। ⚠️ = পরীক্ষার আগে যাচাই করো।

---

## ১. Fundamentals

- **CIA:** Confidentiality · Integrity · Availability | **DAD:** Disclosure · Alteration · Denial
- **AAA:** Identification → **Authentication** → **Authorization** → **Accounting** | RADIUS UDP 1812/1813 · TACACS+ TCP 49
- **Risk** = Likelihood × Impact | **SLE = AV × EF** · **ALE = SLE × ARO** | Treatment: Avoid · Mitigate · Transfer · Accept
- **CVSS:** Low 0.1–3.9 · Medium 4–6.9 · High 7–8.9 · **Critical 9–10**
- **Policy** (mandatory, কেন) · Standard · Procedure (কীভাবে) · **Guideline (ঐচ্ছিক)**
- **Least privilege · Separation of Duties (Maker–Checker) · Defense in depth · Zero trust**

## ২. Malware ও Social Engineering

|             | Virus | Worm         | Trojan |
| ----------- | ----- | ------------ | ------ |
| Host লাগে   | ✅    | ❌           | ❌     |
| নিজে ছড়ায় | ✅    | ✅ (network) | ❌     |

- **Rootkit** = লুকায় · **Ransomware** = Availability আক্রমণ · **Logic bomb** = শর্তে সক্রিয় · **Botnet** = C&C + zombie
- **Polymorphic** = decryptor বদলায় | **Metamorphic** = code পুনর্লিখন
- **Phishing** (ব্যাপক) · **Spear** (নির্দিষ্ট) · **Whaling** (CEO) · **Vishing** (Voice) · **Smishing** (SMS) · **Pharming** (DNS)
- WannaCry = ransomware + **EternalBlue (SMB)** | Mirai = IoT botnet

## ৩. Network Attacks

- **Passive:** sniffing, traffic analysis | **Active:** replay, masquerade, MITM, DoS
- **SYN flood** (ACK দেয় না, half-open) · **Smurf** (ICMP + broadcast + spoofed IP) · **Fraggle** (UDP) · **Ping of Death** (>65,535 B) · **Teardrop** (overlapping fragments) · **LAND** (src=dst)
- **ARP poisoning → MITM** (প্রতিরোধ: DAI) | **DNS poisoning** → DNSSEC | **Email spoofing** → SPF/DKIM/DMARC
- **Brute force** (১ user, বহু pass) vs **Spraying** (১ pass, বহু user) | **Rainbow table → Salt** | **Replay → Nonce/Timestamp**
- **SYN scan** = half-open/stealth | **Xmas** = FIN+PSH+URG

## ৪. Classical Cipher

- **Caesar:** C = (P+k) mod 26 (key space 25) | **Affine:** gcd(a,26)=1 → ১২×২৬ = **৩১২** | Monoalphabetic = **26!**
- **Substitution** (অক্ষর বদলে): Caesar, Vigenère, Playfair (5×5, I/J), Hill | **Transposition** (অবস্থান): Rail Fence, Columnar
- **OTP:** random + সমান দৈর্ঘ্য + একবার ব্যবহার = perfect secrecy
- **Kerckhoffs:** শুধু key গোপন | **Confusion** (substitution) · **Diffusion** (permutation)
- **Steganography** = অস্তিত্ব লুকায় | **Cryptography** = অর্থ লুকায় | Base64 ≠ encryption

## ৫. Modern Crypto — সংখ্যা মুখস্থ

|                                                                   | Block                             | Key                                      | Round              |
| ----------------------------------------------------------------- | --------------------------------- | ---------------------------------------- | ------------------ |
| **DES**                                                           | 64                                | **56** (কার্যকর)                         | 16 (Feistel)       |
| **3DES**                                                          | 64                                | 112/168 (কার্যকর ~112)                   | 48                 |
| **AES**                                                           | **128**                           | 128/192/256                              | **10/12/14** (SPN) |
| - **MD5** 128 · **SHA-1** 160 · **SHA-256** 256 · **SHA-512** 512 | MD5/SHA-1 ভাঙা                    | SHA-3 = Keccak                           |
| - **RSA** = factoring (≥2048)                                     | **DH/ElGamal/DSA** = discrete log | **ECC** = ECDLP (256-bit ECC ≈ RSA-3072) |
| - **DH শুধু key exchange** (MITM-এ দুর্বল)                        | **PFS = ECDHE/DHE**               |

- **Sign = Sender-এর Private key** · **Encrypt = Receiver-এর Public key**
- **Digital signature** = Integrity + Auth + Non-repudiation | **HMAC** = Integrity + Auth (non-repudiation ❌)
- **ECB ❌** (pattern leak) · CBC (IV) · CTR · **GCM = AEAD**
- **RSA ছক:** n=pq, φ=(p−1)(q−1), ed≡1 mod φ, C=Mᵉ mod n | **DH:** K = Bᵃ mod p
- **PKI:** CA · RA · **CRL (তালিকা)** · **OCSP (real-time)** | X.509 | Root → Intermediate → Leaf
- Key সংখ্যা (n জন): Symmetric **n(n−1)/2**, Asymmetric **2n**
- Password hash: **bcrypt/scrypt/Argon2/PBKDF2 + salt**

## ৬. Protocols ও Port

| 80 HTTP                                                                                | **443 HTTPS**                                                      | **22 SSH/SFTP**     | 23 Telnet           | 21/20 FTP           | 990 FTPS         |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------- | ------------------- | ------------------- | ---------------- |
| 25 SMTP                                                                                | 465/587 SMTPS                                                      | 110/**995** POP3(S) | 143/**993** IMAP(S) | 389/**636** LDAP(S) | 53 DNS · 853 DoT |
| 88 Kerberos                                                                            | 3389 RDP                                                           | 1723 PPTP           | 1701 L2TP           | 1194 OpenVPN        | 500/4500 IKE     |
| - **TLS 1.3 (2018):** 1-RTT, শুধু (EC)DHE → PFS, RC4/3DES/MD5/SHA-1/RSA-kex বাদ        | SSL 2.0/3.0 নিষিদ্ধ (POODLE)                                       |
| - **IPsec (L3):** **AH** (proto 51, encryption ❌) · **ESP** (proto 50, encryption ✅) | **Transport** (host-host) · **Tunnel** (site-site, নতুন IP header) |

- **SFTP = SSH-ভিত্তিক** ≠ **FTPS = FTP + TLS**
- Wi-Fi: WEP ❌ · WPA (TKIP) · **WPA2 (AES-CCMP)** · **WPA3 (SAE)**

## ৭. Authentication ও Access Control

- **MFA:** Know · Have · Are (+ Where, Do) | Password+PIN ≠ MFA
- **FAR** = অবৈধ ঢুকল (নিরাপত্তা ঝুঁকি) · **FRR** = বৈধ আটকাল · **EER কম = ভালো**
- **HOTP** (counter) · **TOTP** (time, ~30s) | SMS OTP → SIM swap ঝুঁকি | FIDO2/passkey = phishing-resistant
- **Kerberos (port 88):** Client → **AS** (TGT) → **TGS** (Service ticket) → Service | **ঘড়ি সমন্বয় জরুরি** | KDC = AS + TGS
- **OAuth 2.0 = Authorization** · **OIDC = Authentication (JWT)** · **SAML = XML SSO** | JWT ≠ encrypted
- **DAC** = owner · **MAC** = label · **RBAC** = role (ব্যাংক) · **ABAC** = attribute
- **Bell–LaPadula** = Confidentiality (no read up, no write down) | **Biba** = Integrity (no read down, no write up) | **Clark–Wilson** = ব্যাংকিং integrity | Brewer–Nash = Chinese wall

## ৮. Network Security Devices

- Firewall: **Packet filter** (stateless, L3-4) · **Stateful** · **Circuit-level** (L5) · **Proxy/App gateway** (L7) · **NGFW** (DPI + IPS) | Default = **implicit deny**, first match
- **IDS** = detect/alert (passive) | **IPS** = block (inline) | HIDS vs NIDS | **Signature** (জানা, কম FP) vs **Anomaly** (নতুন, বেশি FP) | **False negative = সবচেয়ে বিপজ্জনক**
- **DMZ** = public server (Web/Mail/DNS), internal DB নয় | **Honeypot** = decoy
- **Forward proxy** (client রক্ষা) · **Reverse proxy** (server রক্ষা, LB, SSL termination)
- **WAF** = L7 (SQLi/XSS) | **SIEM** = collect → normalize → correlate → alert | SOC · SOAR

## ৯. Secure Programming

- **Server-side validation বাধ্যতামূলক** | **Allow-list > Deny-list** | **Parameterized query = SQLi-র সেরা প্রতিরোধ**
- **SQLi** = Server DB | **XSS** (Stored/Reflected/DOM) = Victim browser → output encoding, CSP, HttpOnly
- **CSRF** = forged request → **anti-CSRF token, SameSite** | XSS: script injection লাগে; CSRF: লাগে না
- **Buffer overflow** → bounds check, **canary, DEP/NX, ASLR** | unsafe: gets, strcpy, sprintf
- **Cookie:** Secure · **HttpOnly** (XSS) · **SameSite** (CSRF) | Login-র পর নতুন session ID
- **STRIDE:** Spoofing · Tampering · Repudiation · Info disclosure · DoS · Elevation | SAST (code) · DAST (running) · IAST · RASP · SCA
- **OWASP Top 10:2025:** ১ Broken Access Control · ২ Security Misconfig · ৩ **Software Supply Chain Failures 🆕** · ৪ Cryptographic Failures · ৫ Injection · ৬ Insecure Design · ৭ Authentication Failures · ৮ Software/Data Integrity · ৯ Logging & **Alerting** · ১০ **Mishandling of Exceptional Conditions 🆕** | SSRF → A01-এ মিশেছে
- ২০২১ #১ = Broken Access Control, #২ Crypto, #৩ Injection, #১০ SSRF | **২০১৭ #১ = Injection**, XSS = A7

## ১০. Data Security

- **At rest:** FDE (BitLocker/LUKS), TDE | **In transit:** TLS/IPsec/SSH | **In use:** confidential computing
- **Key lifecycle:** Generate → Distribute → Store → Use → Rotate → Revoke → Archive → Destroy | **HSM** (key বাইরে বেরোয় না, FIPS 140 L3) | **DEK/KEK envelope**
- **Tokenization** (vault, PCI scope কমায়) ≠ Encryption | **Pseudonymized = এখনও personal data**, Anonymized = নয়
- **DLP:** Network (motion) · Endpoint (use) · Storage (rest) | Owner = শ্রেণি ঠিক করে, Custodian = বাস্তবায়ন
- **Sanitization (NIST 800-88):** Clear · Purge · Destroy | **Degaussing SSD-তে ❌**
- **Backup:** Full (ধীর, restore দ্রুত) · **Incremental** (শেষ backup-এর পর; restore = Full + সব incr) · **Differential** (শেষ Full-এর পর; restore = Full + শেষ diff) | **3-2-1** (3-2-1-1-0) | RAID ≠ backup
- **Uptime Tier:** I 99.671 · II 99.741 · **III 99.982** · **IV 99.995** | Cloud = **Shared responsibility**; misconfiguration = শীর্ষ ঝুঁকি

## ১১. Standards, IR, BCP/DR

- **ISO 27001:2022** = ISMS (certifiable), **Annex A: 93 control/4 theme** (২০১৩: 114/14) | 27002 = guideline | 22301 = BCMS
- **NIST CSF 2.0 (২০২৪):** **Govern** + Identify · Protect · Detect · Respond · Recover (৬টি) | 800-53 controls · 800-61 IR · 800-88 sanitization · 800-86 forensics · 800-115 pen test
- **PCI DSS:** ১২ requirement/৬ goal, v4.0.1 | **CVV/PIN সংরক্ষণ নিষিদ্ধ**, PAN masked
- **GDPR (২৫ মে ২০১৮):** ৭ নীতি · **breach নোটিফিকেশন ৭২ ঘণ্টা** · **€২০M / ৪%** (বেশি যেটি) · right to be forgotten · DPO
- **IR:** NIST = Preparation → Detection&Analysis → Containment/Eradication/Recovery → Post-incident | **SANS PICERL** = Preparation · Identification · Containment · Eradication · Recovery · Lessons learned
- **BCP** (পুরো ব্যবসা, প্রথম ধাপ **BIA**) ⊃ **DRP** (IT) | **RTO** = সময় · **RPO** = ডেটা হারানো · **MTD = RTO + WRT**
- **Hot** (দ্রুত/ব্যয়বহুল) · **Warm** · **Cold** (ধীর/সস্তা) | DR test: tabletop → simulation → parallel → **full interruption (সবচেয়ে ঝুঁকিপূর্ণ)**
- **BB ICT Security Guideline:** v1 (২০০৫) → v2 (২০১০) → v3 (২০১৫) → **v4 (২০২৩)** | BB **Cybersecurity Framework v1.0 (২০২৬)** | Partner Network Guideline (২০২৬)

## ১২. Ethical Hacking ও Forensics

- **White** (অনুমতি সহ) · **Black** (ক্ষতিকর) · **Grey** (অনুমতি ছাড়া, ক্ষতি-উদ্দেশ্য নেই — তবু অবৈধ)
- **৫ ধাপ:** Recon → Scanning → Gaining access → Maintaining access → Covering tracks | **Passive recon** = সরাসরি যোগাযোগ নেই
- **Kill Chain (৭):** Recon → **Weaponization** → Delivery → Exploitation → Installation → C2 → Actions
- **Black box** (জ্ঞান নেই) · **White box** (পূর্ণ) · **Grey box** (আংশিক) | **VA = শনাক্ত (Nessus/OpenVAS)** · **Pen test = exploit (Metasploit/Burp)** | Red (আক্রমণ) · Blue (প্রতিরক্ষা) · Purple
- **Forensics:** Collect → Examine → Analyze → Report | **Write blocker + bit-by-bit image + hash** | **Chain of custody** (কে, কখন, কোথায) | **Order of volatility:** Registers/cache → ARP/process → **RAM** → temp/swap → disk → remote logs → topology → archive

## ১৩. Bangladesh

- **ICT Act 2006:** ডিজিটাল স্বাক্ষর স্বীকৃতি · **CCA** · Cyber Tribunal | **২০১৩ সংশোধনী** (ধারা ৫৭: ৭–১৪ বছর, অজামিনযোগ্য) | ধারা ৫৭ **DSA 2018-এ রহিত**
- **কালক্রম:** ICT ২০০৬ → **ডিজিটাল নিরাপত্তা আইন ২০১৮** → **সাইবার নিরাপত্তা আইন ২০২৩** (১৮ সেপ্টেম্বর ২০২৩) → **সাইবার সুরক্ষা অধ্যাদেশ ২০২৫** (২১ মে ২০২৫; ২০২৩-এর আইন রহিত) → **সাইবার সুরক্ষা আইন ২০২৬** (সংসদে ১০ এপ্রিল ২০২৬, সংবাদ অনুযায়ী) ⚠️
- **নামের ফাঁদ:** ২০১৮ = ডিজিটাল **নিরাপত্তা** · ২০২৩ = সাইবার **নিরাপত্তা** · ২০২৫/২০২৬ = সাইবার **সুরক্ষা**
- **NCSA** (জাতীয় সাইবার সুরক্ষা এজেন্সি, DG) · **National Cyber Security Council** (গঠিত ২৬ আগস্ট ২০২৫) | CII ঘোষণা + বার্ষিক audit
- **BGD e-GOV CIRT:** **BCC**-র অধীনে, ICT Division | **N-CERT** | **FIRST full member (২২ মে ২০১৬)**, APCERT, OIC-CERT | LICT প্রকল্প (বিশ্বব্যাংক)
- **BB heist (ফেব্রুয়ারি ২০১৬):** **SWIFT** জাল বার্তা, NY Fed reserve, প্রায় **$৮১M → ফিলিপাইন (RCBC) → ক্যাসিনো**, ~$২০M শ্রীলঙ্কা (বানান "fandation" ধরা পড়ে), Lazarus attributed | শিক্ষা: segmentation, **SWIFT CSP**, Maker–Checker, ২৪×৭ SOC, IR drill
- **RTGS** (real-time gross, উচ্চমূল্য) · **BEFTN** (batch ACH, বেতন/বিল) · **NPSB** (আন্তঃব্যাংক switch: ATM/POS/IB) · **MFS** (bKash/Nagad/Rocket: PIN+OTP, eKYC, vishing/SIM-swap ঝুঁকি)

---

### 🚨 শেষ মুহূর্তের Top-১০ ফাঁদ

1. **Worm-এর host লাগে না; Virus-এর লাগে। Trojan replicate করে না।**
2. **AES = SPN (Feistel নয়); DES key কার্যকর ৫৬ bit।**
3. **Sign = Sender-এর Private; Encrypt = Receiver-এর Public।**
4. **DH encrypt করে না, key exchange করে।**
5. **AH-এ encryption নেই; ESP-এ আছে।** **SFTP ≠ FTPS।**
6. **OAuth = Authorization; OIDC = Authentication; SAML = XML।**
7. **IDS detect, IPS block। False negative সবচেয়ে বিপজ্জনক।**
8. **Differential = শেষ Full-এর পর; Incremental = শেষ যেকোনো backup-এর পর।**
9. **RTO = সময়, RPO = ডেটা; MTD = RTO + WRT; BCP ⊃ DRP।**
10. **আইনের নাম/সাল মিলিয়ে দেখো (নিরাপত্তা বনাম সুরক্ষা)।**

> **Negative marking মনে রাখো:** ২টি option বাদ দিতে পারলে অনুমান করা লাভজনক (+০.৩৮); কিছুই না জানলে ছেড়ে দাও।
