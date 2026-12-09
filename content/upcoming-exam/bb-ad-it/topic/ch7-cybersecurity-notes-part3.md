# ch07-Security - Part 3

# 🔐 Cybersecurity, Secure Programming and Data Security — Part 3

> **Target:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ | BCS | Govt IT Recruitment
> **Part 3 কভার করে:** Section 9 (Secure Programming) · Section 10 (Data Security) · Section 11 (Standards, Incident Response, BCP/DR) · Section 12 (Ethical Hacking, Pen Testing, Forensics) · Section 13 (Bangladesh Cyber Law ও Context)
> **Source:** নিজের জ্ঞান + **web search দিয়ে যাচাই** (OWASP Top 10:2025, বাংলাদেশের সাইবার আইন, BGD e-GOV CIRT, Bangladesh Bank guideline)। যাচাইকৃত তথ্য ও মতভেদ ⚠️ দিয়ে চিহ্নিত।
> **তথ্যের সময়কাল:** ডিসেম্বর ২০২৬ পর্যন্ত। আইন-সংক্রান্ত তথ্য দ্রুত বদলায়; পরীক্ষার আগে সরকারি সূত্রে আবার দেখে নিও।

---

## 📑 সূচিপত্র

1. [Section 9: Secure Programming](#section-9-secure-programming)
2. [Section 10: Data Security](#section-10-data-security)
3. [Section 11: Standards, Incident Response, BCP/DR](#section-11-standards-incident-response-bcpdr)
4. [Section 12: Ethical Hacking, Pen Testing, Digital Forensics](#section-12-ethical-hacking-pen-testing-digital-forensics)
5. [Section 13: Bangladesh Cyber Law ও Context](#section-13-bangladesh-cyber-law-ও-context)
6. [Part 3 Important MCQs (20টি)](#part-3-important-mcqs)
7. [Part 3 Quick Revision ও পুরো Chapter-এর Master Checklist](#part-3-quick-revision)

---

# Section 9: Secure Programming

## 9.1 মূল ধারণা

> **Secure programming (Secure coding):** Software তৈরির সময়ই নিরাপত্তা-দুর্বলতা এড়ানোর অনুশীলন। **সবচেয়ে বড় নীতি: "Never trust user input"** (ব্যবহারকারীর সব input অবিশ্বস্ত)।

### Input Validation ও Sanitization

| ধারণা                        | অর্থ                                                                 |
| ---------------------------- | -------------------------------------------------------------------- |
| **Input validation**         | Input প্রত্যাশিত ধরন, দৈর্ঘ্য, ফরম্যাট, পরিসরের সাথে মেলে কিনা যাচাই |
| **Sanitization**             | বিপজ্জনক অক্ষর/অংশ সরানো বা নিরপেক্ষ করা                             |
| **Output encoding/escaping** | Output-এ বিপজ্জনক অক্ষরকে নিরাপদ রূপে (যেমন `<` → `&lt;`) পাঠানো     |
| **Canonicalization**         | Input-কে একটি আদর্শ রূপে এনে তারপর যাচাই (encoding-এর কৌশল এড়াতে)   |

| পদ্ধতি                     | বর্ণনা                  | নিরাপত্তা                          |
| -------------------------- | ----------------------- | ---------------------------------- |
| **Allow-list (Whitelist)** | শুধু জানা বৈধ মান গ্রহণ | ✅ **সবচেয়ে নিরাপদ**              |
| **Deny-list (Blacklist)**  | জানা খারাপ মান বাদ      | ❌ দুর্বল (নতুন কৌশল এড়িয়ে যায়) |

> **সবচেয়ে গুরুত্বপূর্ণ ফাঁদ:** **Client-side (JavaScript) validation** শুধু ব্যবহারকারীর সুবিধার জন্য; আক্রমণকারী সহজে bypass করে। **নিরাপত্তার জন্য Server-side validation বাধ্যতামূলক।**

---

## 9.2 OWASP ও OWASP Top 10

> **OWASP (Open Worldwide Application Security Project):** অলাভজনক সংস্থা, web application security নিয়ে কাজ করে। **Top 10** = সবচেয়ে গুরুতর web application ঝুঁকির **awareness document** (compliance checklist নয়)।

### ✅ যাচাইকৃত তথ্য: OWASP Top 10:2025 (৮ম সংস্করণ)

- ২০২৫ সালের নভেম্বরে ঘোষিত (Global AppSec USA, Washington D.C.), **২০২১-এর পর প্রথম আপডেট**।
- ডেটা: **২৮ লক্ষ+ application**; ৫৮৯ CWE বিশ্লেষণ, ১০ category-তে মোট ২৪৮ CWE।
- **২টি নতুন category + ১টি consolidation।**

| #       | **OWASP Top 10:2025**                     | ২০২১-এর তুলনায়                                                                  |
| ------- | ----------------------------------------- | -------------------------------------------------------------------------------- |
| **A01** | **Broken Access Control**                 | #১ অপরিবর্তিত; **SSRF এর মধ্যে মিশে গেছে**                                       |
| **A02** | **Security Misconfiguration**             | #৫ থেকে **#২**-এ উঠেছে                                                           |
| **A03** | **Software Supply Chain Failures**        | 🆕 **নতুন/প্রসারিত** (আগের "Vulnerable and Outdated Components"-এর বিস্তৃত রূপ)  |
| **A04** | **Cryptographic Failures**                | #২ থেকে **#৪**-এ নেমেছে                                                          |
| **A05** | **Injection**                             | #৩ থেকে **#৫**-এ নেমেছে (XSS, SQLi এর অন্তর্ভুক্ত)                               |
| **A06** | **Insecure Design**                       | #৪ থেকে #৬                                                                       |
| **A07** | **Authentication Failures**               | #৭ অপরিবর্তিত; নাম ছোট হয়েছে (আগে "Identification and Authentication Failures") |
| **A08** | **Software or Data Integrity Failures**   | #৮ অপরিবর্তিত                                                                    |
| **A09** | **Security Logging & Alerting Failures**  | #৯; "Monitoring" → "**Alerting**"                                                |
| **A10** | **Mishandling of Exceptional Conditions** | 🆕 **একদম নতুন** (error handling, fail-open ইত্যাদি)                             |

### OWASP Top 10 — তিন সংস্করণ তুলনা (⚠️ পরীক্ষায় কোনটি আসবে নিশ্চিত নয়)

| #   | **2017**                                    | **2021**                                 | **2025**                                  |
| --- | ------------------------------------------- | ---------------------------------------- | ----------------------------------------- |
| 1   | Injection                                   | **Broken Access Control**                | **Broken Access Control**                 |
| 2   | Broken Authentication                       | **Cryptographic Failures**               | **Security Misconfiguration**             |
| 3   | Sensitive Data Exposure                     | Injection                                | **Software Supply Chain Failures**        |
| 4   | XML External Entities (XXE)                 | Insecure Design                          | Cryptographic Failures                    |
| 5   | Broken Access Control                       | Security Misconfiguration                | Injection                                 |
| 6   | Security Misconfiguration                   | Vulnerable & Outdated Components         | Insecure Design                           |
| 7   | **Cross-Site Scripting (XSS)**              | Identification & Authentication Failures | Authentication Failures                   |
| 8   | Insecure Deserialization                    | Software & Data Integrity Failures       | Software or Data Integrity Failures       |
| 9   | Using Components with Known Vulnerabilities | Security Logging & Monitoring Failures   | Security Logging & Alerting Failures      |
| 10  | Insufficient Logging & Monitoring           | **Server-Side Request Forgery (SSRF)**   | **Mishandling of Exceptional Conditions** |

**সংস্করণ-ভিত্তিক মূল পরিবর্তন (মনে রাখার সূত্র):**

- **2017→2021:** Broken Access Control **#১-এ ওঠে**; **Sensitive Data Exposure → Cryptographic Failures** (নাম বদল); **XSS ও XXE Injection/Misconfiguration-এ মিশে যায়**; নতুন: **Insecure Design, Software & Data Integrity Failures, SSRF**।
- **2021→2025:** নতুন: **Software Supply Chain Failures, Mishandling of Exceptional Conditions**; **SSRF → Broken Access Control-এ মিশেছে**; **Security Misconfiguration #২**।

> ⚠️ **পরীক্ষার কৌশল:** বাংলাদেশের নিয়োগ পরীক্ষার অনেক প্রশ্ন ২০২১ বা ২০১৭ সংস্করণ ধরে করা থাকে। প্রশ্নে সাল না থাকলে **"#১ = Broken Access Control"** (২০২১ ও ২০২৫ উভয়েই) নিরাপদ উত্তর; কিন্তু **২০১৭-র #১ = Injection।** সাল থাকলে সংস্করণ অনুযায়ী উত্তর দাও।

### অন্যান্য OWASP প্রকল্প

- **OWASP Top 10 for LLM/GenAI** (আলাদা তালিকা; **Prompt Injection** শীর্ষে)।
- **OWASP ZAP** (web vulnerability scanner), **ASVS** (verification standard), **SAMM** (maturity model), **Cheat Sheet Series**।

---

## 9.3 SQL Injection (SQLi)

> **SQL Injection:** ব্যবহারকারীর input-এর মাধ্যমে **ক্ষতিকর SQL কমান্ড** database-এ চালিয়ে দেওয়া। **লক্ষ্য: Server-side database।**

**ক্লাসিক উদাহরণ:**

```sql
-- অনিরাপদ code (string concatenation)
query = "SELECT * FROM users WHERE name='" + user + "' AND pass='" + pwd + "'";

-- আক্রমণকারী user-এর জায়গায় দেয়:  admin'--
-- ফলাফল:
SELECT * FROM users WHERE name='admin'--' AND pass=''
-- (-- এর পর সবকিছু comment → password যাচাই বাদ!)

-- অথবা:  ' OR '1'='1   → শর্ত সবসময় সত্য
```

### SQLi-র ধরন

| ধরন                       | বর্ণনা                                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **In-band (Classic)**     | একই channel-এ ফল পাওয়া যায় — **Error-based**, **UNION-based**                                                   |
| **Blind (Inferential)**   | সরাসরি ফল দেখা যায় না; **Boolean-based** (true/false প্রতিক্রিয়া) বা **Time-based** (`SLEEP()` দিয়ে দেরি দেখে) |
| **Out-of-band**           | ভিন্ন channel (DNS/HTTP) দিয়ে ডেটা বের করা                                                                       |
| **Second-order (Stored)** | ক্ষতিকর input আগে সংরক্ষিত হয়, পরে অন্য query-তে চলে                                                             |

### প্রতিরোধ (গুরুত্বক্রমে)

1. ✅ **Parameterized query / Prepared statement** (সবচেয়ে কার্যকর — data ও code আলাদা থাকে)
2. ✅ **ORM** (সঠিকভাবে ব্যবহার করলে) ও **Stored procedure** (dynamic SQL ছাড়া)
3. **Allow-list input validation**
4. **Least privilege DB account** (application-কে DROP/admin অধিকার না দেওয়া)
5. **বিস্তারিত error message না দেখানো** (generic message)
6. **WAF** (অতিরিক্ত স্তর, বিকল্প নয়)

```python
# নিরাপদ: parameterized query
cursor.execute("SELECT * FROM users WHERE name = %s AND pass = %s", (user, pwd))
```

---

## 9.4 Cross-Site Scripting (XSS)

> **XSS:** আক্রমণকারী web page-এ **ক্ষতিকর script (সাধারণত JavaScript)** ঢুকিয়ে দেয়, যা **victim-এর browser-এ** চলে। লক্ষ্য: **Client-side (ব্যবহারকারীর browser)**; session cookie চুরি, deface, redirect।

| ধরন                            | Script কোথায় থাকে                                                                     | উদাহরণ                             |
| ------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------- |
| **Stored (Persistent)**        | **Server-এ স্থায়ীভাবে** (database, comment, profile) → **প্রতিটি দর্শকের** কাছে চলে   | ব্লগ মন্তব্যে `<script>…</script>` |
| **Reflected (Non-persistent)** | **URL/request-এ**, সাথে সাথে response-এ প্রতিফলিত; victim-কে **লিংকে ক্লিক** করাতে হয় | ফিশিং লিংক `site.com/?q=<script>…` |
| **DOM-based**                  | **Client-side JavaScript** নিজেই DOM পরিবর্তন করে; **server-এ যায় না**                | `document.write(location.hash)`    |

**প্রতিরোধ:** ✅ **Output encoding/escaping** (প্রধান) · **Content Security Policy (CSP)** · **HttpOnly cookie** (JS cookie পড়তে পারে না) · Input validation · সুরক্ষিত framework (auto-escaping)।

---

## 9.5 CSRF (Cross-Site Request Forgery)

> **CSRF:** **লগইন করা ব্যবহারকারীর browser-কে ধোঁকা দিয়ে** তার অজান্তে ক্ষতিকর অনুরোধ (টাকা পাঠানো, password বদল) পাঠানো। কারণ **browser স্বয়ংক্রিয়ভাবে cookie পাঠায়, server সেই cookie-কেই বিশ্বাস করে।**

```
১. User ব্যাংকে লগইন করা আছে (session cookie আছে)
২. User ভুয়া সাইট/ইমেইলের লিংক খোলে:
   <img src="https://bank.com/transfer?to=attacker&amt=5000">
৩. Browser স্বয়ংক্রিয়ভাবে bank.com-এর cookie সহ অনুরোধ পাঠায়
৪. Bank মনে করে এটি বৈধ ব্যবহারকারীর অনুরোধ → টাকা চলে যায়
```

**প্রতিরোধ:** ✅ **Anti-CSRF token** (প্রতি form-এ অনন্য token) · ✅ **SameSite cookie** (`Lax`/`Strict`) · Origin/Referer header যাচাই · গুরুত্বপূর্ণ কাজে **re-authentication/OTP** · **GET দিয়ে state বদলানো নয়।**

### XSS বনাম CSRF — অবশ্যই মুখস্থ

| বিষয়                  | **XSS**                                           | **CSRF**                                                  |
| ---------------------- | ------------------------------------------------- | --------------------------------------------------------- |
| কী করে                 | **Victim-এর browser-এ attacker-এর script চালায়** | **Victim-এর browser দিয়ে অনুরোধ পাঠায়**                 |
| কাকে বিশ্বাস কাজে লাগে | **ব্যবহারকারীর বিশ্বাস সাইটের ওপর**               | **Server-এর বিশ্বাস ব্যবহারকারীর browser/session-এর ওপর** |
| Script injection লাগে? | **হ্যাঁ**                                         | **না** (শুধু forged request)                              |
| ফলাফল                  | Cookie/ডেটা চুরি, পুরো page নিয়ন্ত্রণ            | **State-changing** কাজ (টাকা পাঠানো)                      |
| প্রধান প্রতিরোধ        | **Output encoding, CSP**                          | **Anti-CSRF token, SameSite**                             |
| ডেটা পড়তে পারে?       | ✅                                                | ❌ (সাধারণত শুধু কাজ করায়)                               |

> **ফাঁদ:** XSS থাকলে CSRF token-ও চুরি হতে পারে — তাই XSS প্রতিরোধ আগে।

---

## 9.6 Buffer Overflow

> **Buffer overflow:** নির্ধারিত buffer-এর চেয়ে বেশি data লিখলে পাশের memory (যেমন **return address**) ওভাররাইট হয়ে যায় → crash বা **arbitrary code execution**।

```c
// ঝুঁকিপূর্ণ C code
char buf[8];
strcpy(buf, user_input);   // দৈর্ঘ্য যাচাই নেই → overflow

// নিরাপদ বিকল্প
strncpy(buf, user_input, sizeof(buf) - 1);
buf[sizeof(buf) - 1] = '\0';
```

| ধরন                  | বর্ণনা                                                       |
| -------------------- | ------------------------------------------------------------ |
| **Stack-based**      | Stack-এ return address ওভাররাইট (সবচেয়ে পরিচিত)             |
| **Heap-based**       | Heap memory নষ্ট                                             |
| **Integer overflow** | সংখ্যা সীমা ছাড়িয়ে বিভ্রান্তিকর আকার → পরে buffer overflow |
| **Format string**    | `printf(user_input)` — `%x`, `%n` ব্যবহার                    |

**ঝুঁকিপূর্ণ C function:** `gets()`, `strcpy()`, `strcat()`, `sprintf()`, `scanf("%s")`।
**ভাষা:** C/C++ ঝুঁকিপূর্ণ (manual memory); **Java, Python, Rust, C#** তুলনামূলক নিরাপদ (bounds checking/memory safety)।

**প্রতিরোধ/Mitigation:**

| প্রযুক্তি                                     | কাজ                                                          |
| --------------------------------------------- | ------------------------------------------------------------ |
| **Bounds checking / নিরাপদ function**         | সীমা যাচাই                                                   |
| **Stack canary**                              | Return address-এর আগে গোপন মান; বদলালে program বন্ধ          |
| **DEP/NX** (Data Execution Prevention)        | Data অঞ্চলে code চলা বন্ধ                                    |
| **ASLR** (Address Space Layout Randomization) | Memory ঠিকানা এলোমেলো, আক্রমণকারী ঠিকানা অনুমান করতে পারে না |
| **Code review, static analysis, fuzzing**     | দুর্বলতা আগে ধরা                                             |

---

## 9.7 Session Management

> **Session:** লগইনের পর server ব্যবহারকারীকে চেনে **Session ID (cookie/token)** দিয়ে।

**নিরাপদ session-এর নিয়ম:**

- Session ID **দীর্ঘ, random, অনুমানের অযোগ্য** (উচ্চ entropy, CSPRNG)।
- **Login-এর পর নতুন Session ID** তৈরি (Session Fixation প্রতিরোধ)।
- **Idle ও absolute timeout**; **Logout-এ server-side invalidate**।
- **URL-এ Session ID নয়**।
- সব সময় **HTTPS**।

| Cookie flag  | কাজ                                                        |
| ------------ | ---------------------------------------------------------- |
| **Secure**   | শুধু HTTPS-এ পাঠানো                                        |
| **HttpOnly** | JavaScript পড়তে পারে না → **XSS থেকে cookie চুরি ঠেকায়** |
| **SameSite** | Cross-site অনুরোধে cookie না পাঠানো → **CSRF ঠেকায়**      |

**আক্রমণ:** **Session Hijacking** (বৈধ ID চুরি) · **Session Fixation** (আগে থেকে ঠিক করা ID চাপানো) · **Session Prediction**।

---

## 9.8 অন্যান্য গুরুত্বপূর্ণ Application দুর্বলতা

| দুর্বলতা                                    | ব্যাখ্যা                                                             | প্রতিরোধ                                 |
| ------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------- |
| **Command Injection**                       | Input দিয়ে OS command চালানো                                        | Shell এড়ানো, allow-list                 |
| **Path/Directory Traversal**                | `../../etc/passwd` দিয়ে বাইরের ফাইল পড়া                            | Path canonicalization                    |
| **IDOR** (Insecure Direct Object Reference) | URL-এর `id=101` বদলে অন্যের ডেটা দেখা (Broken Access Control-এর অংশ) | প্রতি অনুরোধে অনুমতি যাচাই               |
| **SSRF**                                    | Server-কে দিয়ে অভ্যন্তরীণ resource-এ অনুরোধ পাঠানো                  | URL allow-list, network segmentation     |
| **XXE**                                     | XML parser-এর external entity অপব্যবহার                              | External entity বন্ধ                     |
| **Insecure Deserialization**                | অবিশ্বস্ত serialized object থেকে code execution                      | Integrity যাচাই                          |
| **Clickjacking**                            | লুকানো frame-এ ক্লিক করানো                                           | `X-Frame-Options`, CSP `frame-ancestors` |
| **Race condition / TOCTOU**                 | Check ও Use-এর মাঝে অবস্থা বদল                                       | Locking, atomic operation                |
| **Hardcoded credentials**                   | Code-এ password/API key                                              | Secret manager/vault                     |
| **Open redirect**                           | ভুয়া লিংকে redirect                                                 | Redirect allow-list                      |

---

## 9.9 Secure Coding Practices ও Secure SDLC

**মূল অনুশীলন:**

1. সব input **server-side validate** (allow-list)।
2. **Output encoding**।
3. **Parameterized query**।
4. **Least privilege**।
5. **Fail securely** (ব্যর্থ হলে নিরাপদ অবস্থা; fail-open নয়)।
6. **Generic error message** (stack trace ফাঁস নয়)।
7. **শক্ত authentication ও password hashing** (bcrypt/Argon2 + salt)।
8. **Secrets code-এ নয়**, vault-এ।
9. **Dependency management** (Software Composition Analysis, SBOM)।
10. **Logging ও Alerting** (সংবেদনশীল ডেটা log নয়)।
11. **Security headers:** `Content-Security-Policy`, `Strict-Transport-Security (HSTS)`, `X-Content-Type-Options`, `X-Frame-Options`।

| Testing ধরন                                    | অর্থ                                                          | কখন                       |
| ---------------------------------------------- | ------------------------------------------------------------- | ------------------------- |
| **SAST** (Static)                              | **Source code** বিশ্লেষণ (চালানো ছাড়া)                       | Development-এ (white-box) |
| **DAST** (Dynamic)                             | **চলন্ত application**-এ বাইরে থেকে আক্রমণ-পরীক্ষা (black-box) | Test/Staging              |
| **IAST** (Interactive)                         | চলার সময় ভেতর থেকে agent দিয়ে                               | Test                      |
| **RASP** (Runtime Application Self-Protection) | Runtime-এ আক্রমণ ঠেকায়                                       | Production                |
| **SCA**                                        | Third-party library-র দুর্বলতা                                | Build                     |
| **Fuzzing**                                    | এলোমেলো/বিকৃত input দিয়ে crash খোঁজা                         | Testing                   |

**Secure SDLC / DevSecOps:** নিরাপত্তা **"Shift Left"** — শুরু থেকেই (requirements, design, code, test, deploy, maintain)। **Threat modeling** নকশা পর্যায়ে।

### STRIDE Threat Model (Microsoft)

| অক্ষর                          | হুমকি          | লঙ্ঘিত নিরাপত্তা-বৈশিষ্ট্য |
| ------------------------------ | -------------- | -------------------------- |
| **S** — Spoofing               | পরিচয় জাল     | Authentication             |
| **T** — Tampering              | ডেটা বদল       | Integrity                  |
| **R** — Repudiation            | কাজ অস্বীকার   | Non-repudiation            |
| **I** — Information Disclosure | তথ্য ফাঁস      | Confidentiality            |
| **D** — Denial of Service      | সেবা বন্ধ      | Availability               |
| **E** — Elevation of Privilege | অনুমতি বাড়ানো | Authorization              |

> **DREAD** = ঝুঁকি স্কোরিং (Damage, Reproducibility, Exploitability, Affected users, Discoverability)।

### ⚠️ Exam Traps — Secure Programming

- **Client-side validation যথেষ্ট নয় — Server-side বাধ্যতামূলক।**
- **SQLi = Server database; XSS = Victim browser।**
- **Stored XSS server-এ থাকে; DOM XSS server-এ যায় না।**
- **CSRF-এ script injection লাগে না; XSS-এ লাগে।**
- **Parameterized query SQLi-র সেরা প্রতিরোধ**, WAF/blacklist নয়।
- **HttpOnly = XSS থেকে cookie চুরি; SameSite = CSRF।**
- **OWASP Top 10 = ঝুঁকির তালিকা, standard/checklist নয়।**
- **২০২১-এর পর XSS আলাদা category নয় (Injection-এ)।**

---

# Section 10: Data Security

## 10.1 Data-র তিন অবস্থা ও সুরক্ষা

| অবস্থা                     | অর্থ                              | প্রধান সুরক্ষা                                                             |
| -------------------------- | --------------------------------- | -------------------------------------------------------------------------- |
| **Data at rest**           | সংরক্ষিত (disk, database, backup) | **Encryption at rest:** FDE, TDE, file/column encryption                   |
| **Data in transit/motion** | নেটওয়ার্কে চলমান                 | **TLS/HTTPS, IPsec VPN, SSH, SFTP**                                        |
| **Data in use**            | Memory/CPU-তে প্রক্রিয়াধীন       | Access control, **confidential computing**, homomorphic encryption (উন্নত) |

| ধরন                                   | উদাহরণ                                                                                            |
| ------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Full Disk Encryption (FDE)**        | **BitLocker** (Windows), **FileVault** (macOS), **LUKS/dm-crypt** (Linux) — device হারালে সুরক্ষা |
| **TDE** (Transparent Data Encryption) | Database file-স্তরে (SQL Server, Oracle)                                                          |
| **Column/Field-level**                | নির্দিষ্ট কলাম (যেমন কার্ড নম্বর)                                                                 |
| **File/Folder (EFS)**                 | নির্দিষ্ট ফাইল                                                                                    |
| **Application-level**                 | App নিজেই encrypt                                                                                 |
| **End-to-End (E2EE)**                 | শুধু প্রেরক ও প্রাপক decrypt করতে পারে (মাঝের server নয়)                                         |

> **ফাঁদ:** **FDE শুধু device বন্ধ/চুরি হলে রক্ষা করে** — সিস্টেম চালু ও লগইন করা থাকলে data খোলা থাকে। **TLS শুধু transit-এ**, rest-এ নয়।

## 10.2 Key Management

> **Encryption-এর নিরাপত্তা নির্ভর করে key-এর নিরাপত্তার ওপর** (Kerckhoffs)।

**Key Lifecycle:**

```
Generation → Distribution → Storage → Use → Rotation → Revocation → Archival/Escrow → Destruction
(তৈরি)      (বিতরণ)        (সংরক্ষণ)  (ব্যবহার)  (পরিবর্তন)  (বাতিল)      (আর্কাইভ)        (ধ্বংস)
```

| ধারণা                              | ব্যাখ্যা                                                                                                                   |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **HSM** (Hardware Security Module) | **Tamper-resistant হার্ডওয়্যার**; key তৈরি/সংরক্ষণ/ব্যবহার; key **বাইরে বেরোয় না**; সাধারণত **FIPS 140-2/140-3 Level 3** |
| **KMS**                            | Key Management Service (cloud/software)                                                                                    |
| **Envelope encryption**            | **DEK** (Data Encryption Key) ডেটা encrypt করে; **KEK/Master key** DEK-কে encrypt করে                                      |
| **Key rotation**                   | নির্দিষ্ট সময় পর key বদল                                                                                                  |
| **Split knowledge / Dual control** | Key-এর অংশ ভাগ করে দুজনের হাতে (এক ব্যক্তি একা পারে না)                                                                    |
| **Key escrow**                     | Key নিরাপদ তৃতীয় পক্ষের কাছে জমা (recovery-র জন্য)                                                                        |
| **Crypto-shredding**               | Key নষ্ট করে ডেটা অপঠনযোগ্য করা                                                                                            |
| **BYOK / HYOK**                    | Bring/Hold Your Own Key (cloud-এ)                                                                                          |

**সর্বোত্তম অনুশীলন:** Key ও encrypted data **আলাদা স্থানে** রাখা · Key code/config-এ নয় · Key-র ব্যবহার **audit log** · **Compromise হলে সাথে সাথে revoke ও rotate**।

## 10.3 Data Masking, Tokenization, Anonymization

| Technique            | বর্ণনা                                                                           | Reversible?      | উদাহরণ                                   |
| -------------------- | -------------------------------------------------------------------------------- | ---------------- | ---------------------------------------- |
| **Data masking**     | সংবেদনশীল ডেটা আংশিক/সম্পূর্ণ আড়াল বা কাল্পনিক মান দিয়ে বদল (test/dev পরিবেশে) | সাধারণত **না**   | কার্ড `XXXX-XXXX-XXXX-1234`              |
| **Static masking**   | কপি করা ডেটাসেটে স্থায়ীভাবে                                                     | না               | Test DB                                  |
| **Dynamic masking**  | Query-র সময় অনুমতি অনুযায়ী real-time আড়াল                                     | মূল ডেটা অক্ষত   | কল-সেন্টার কর্মীকে আংশিক নম্বর           |
| **Tokenization**     | সংবেদনশীল মানকে **random token** দিয়ে বদল; আসল মান **নিরাপদ vault-এ**           | ✅ (vault দিয়ে) | কার্ড নম্বর → token; **PCI scope কমায়** |
| **Encryption**       | গাণিতিক রূপান্তর, key দিয়ে ফেরত                                                 | ✅ (key দিয়ে)   | AES                                      |
| **Pseudonymization** | সরাসরি পরিচয়ক বদলে ছদ্মনাম, আলাদা তথ্য দিয়ে ফেরত সম্ভব                         | ✅               | ID → কোড                                 |
| **Anonymization**    | **অপরিবর্তনীয়ভাবে** ব্যক্তি শনাক্ত অসম্ভব                                       | ❌               | সমষ্টিগত পরিসংখ্যান                      |

> **GDPR মূল কথা:** **Pseudonymized data এখনও personal data**; **সত্যিকার anonymized data GDPR-এর বাইরে।**
> **Tokenization বনাম Encryption:** Token-এর সাথে আসল মানের **গাণিতিক সম্পর্ক নেই** (mapping দিয়ে); Encryption-এ আছে (key দিয়ে ফেরত)। **Format-Preserving Encryption (FPE)** মূল ডেটার ফরম্যাট রাখে।

## 10.4 DLP (Data Loss/Leakage Prevention)

> সংবেদনশীল ডেটা **অননুমোদিতভাবে সংস্থার বাইরে যাওয়া** শনাক্ত ও ঠেকানো।

| DLP প্রকার                | কোথায়                                     | কী করে                            |
| ------------------------- | ------------------------------------------ | --------------------------------- |
| **Network DLP**           | নেটওয়ার্কের সীমানায় (**data in motion**) | Email, web upload পর্যবেক্ষণ/ব্লক |
| **Endpoint DLP**          | কম্পিউটার/ল্যাপটপ (**data in use**)        | USB copy, print, screenshot ব্লক  |
| **Storage/Discovery DLP** | সার্ভার/cloud (**data at rest**)           | সংবেদনশীল ডেটা খুঁজে বের করা      |

**শনাক্তকরণ কৌশল:** Pattern/Regex (কার্ড নম্বর, NID) · Keyword · **Document fingerprinting** · Classification label · Machine learning।
**প্রতিক্রিয়া:** Alert · Block · Quarantine · **Encrypt** · Log।

## 10.5 Data Classification

**বাণিজ্যিক (Commercial) স্তর:**

| স্তর                               | বর্ণনা                       |
| ---------------------------------- | ---------------------------- |
| **Public**                         | প্রকাশ্য, ক্ষতি নেই          |
| **Internal/Private**               | শুধু সংস্থার ভেতরে           |
| **Confidential**                   | প্রকাশ হলে উল্লেখযোগ্য ক্ষতি |
| **Restricted/Highly confidential** | সর্বোচ্চ সংবেদনশীল           |

**সামরিক/সরকারি স্তর:** **Unclassified → Confidential → Secret → Top Secret** (নিচ থেকে উপরে)।

| ভূমিকা                          | দায়িত্ব                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------ |
| **Data Owner**                  | শ্রেণিবিন্যাস ও অ্যাক্সেস নীতি **নির্ধারণ** (ব্যবসায়িক দায়িত্বশীল; সাধারণত ম্যানেজমেন্ট) |
| **Data Custodian**              | নীতি **বাস্তবায়ন** (backup, নিরাপত্তা নিয়ন্ত্রণ) — IT                                    |
| **Data Steward**                | ডেটার মান/ব্যবহারের তত্ত্বাবধান                                                            |
| **Data Controller / Processor** | (GDPR) ডেটা-ব্যবহারের উদ্দেশ্য নির্ধারক / পক্ষে প্রক্রিয়াকারী                             |

> **ফাঁদ:** **Owner শ্রেণি ঠিক করে; Custodian রক্ষণাবেক্ষণ করে।** Classification-এর পর প্রতিটি স্তরের জন্য handling নিয়ম।

**Data Sanitization (NIST SP 800-88):**

| স্তর        | পদ্ধতি                                                | মন্তব্য                 |
| ----------- | ----------------------------------------------------- | ----------------------- |
| **Clear**   | Overwrite (লজিক্যাল)                                  | পুনঃব্যবহারযোগ্য        |
| **Purge**   | **Degaussing**, Cryptographic Erase, ATA Secure Erase | ল্যাবেও পুনরুদ্ধার কঠিন |
| **Destroy** | **Shredding, incineration, pulverizing**              | মিডিয়া ধ্বংস           |

> **ফাঁদ:** **Degaussing শুধু চৌম্বকীয় media (HDD, tape)-এ কাজ করে; SSD/flash-এ নয়** (SSD-র জন্য crypto erase/secure erase/physical destruction)। **Data remanence** = মুছার পরও অবশিষ্ট ডেটা।

## 10.6 Backup

| ধরন                | কী ব্যাক-আপ হয়                                | Backup গতি        | Restore                                     | স্থান        |
| ------------------ | ---------------------------------------------- | ----------------- | ------------------------------------------- | ------------ |
| **Full**           | **সব ডেটা**                                    | সবচেয়ে ধীর       | **সবচেয়ে দ্রুত** (১টি সেট)                 | সবচেয়ে বেশি |
| **Incremental**    | **শেষ যেকোনো backup-এর পর** যা বদলেছে          | **সবচেয়ে দ্রুত** | **সবচেয়ে ধীর** (Full + **সব** incremental) | সবচেয়ে কম   |
| **Differential**   | **শেষ Full-এর পর** যা বদলেছে (**ক্রমবর্ধমান**) | মাঝারি            | মাঝারি (**Full + শুধু শেষ differential**)   | মাঝারি       |
| **Synthetic full** | পুরনো backup জুড়ে সার্ভারে full তৈরি          | —                 | দ্রুত                                       | —            |

**Restore উদাহরণ:** রবিবার Full; সোম–বৃহস্পতি প্রতিদিন backup; শুক্রবার সকালে ডেটা নষ্ট —

- **Incremental হলে:** Full + সোম + মঙ্গল + বুধ + বৃহস্পতি (**৫টি সেট**)
- **Differential হলে:** Full + **বৃহস্পতি** (**২টি সেট**)

### 3-2-1 নিয়ম

```
৩ কপি ডেটা  +  ২ ভিন্ন ধরনের media  +  ১ কপি অফসাইট (বা ভিন্ন লোকেশনে)
উন্নত: 3-2-1-1-0  →  +১টি অফলাইন/immutable (ransomware-প্রতিরোধী) + ০ ত্রুটি (restore test)
```

- **Backup নিয়মিত restore test** না করলে নির্ভরযোগ্য নয়।
- **Backup-ও encrypt** করতে হবে।
- **RAID backup নয়** (ডিস্ক ব্যর্থতা সহনীয়, কিন্তু ডেটা মুছে গেলে/ransomware-এ রক্ষা করে না)।
- **Snapshot ও Replication** — দ্রুত, কিন্তু আলাদা সুরক্ষা ছাড়া স্বতন্ত্র backup নয়।
- **Ransomware প্রতিরোধে:** Offline/**Immutable (WORM)** backup।

## 10.7 ব্যাংকিং ও Cloud প্রেক্ষাপট

### Data Centre

| Uptime Institute Tier | প্রাপ্যতা   | বৈশিষ্ট্য                                                |
| --------------------- | ----------- | -------------------------------------------------------- |
| **Tier I**            | 99.671%     | একক পথ, redundancy নেই                                   |
| **Tier II**           | 99.741%     | আংশিক redundancy                                         |
| **Tier III**          | **99.982%** | **Concurrently maintainable** (বন্ধ না করে রক্ষণাবেক্ষণ) |
| **Tier IV**           | **99.995%** | **Fault tolerant**                                       |

- ব্যাংকের Data Centre-এ: **Redundant power (UPS+Generator), cooling, fire suppression (FM-200/gas), biometric access, CCTV, N+1/2N redundancy**।
- **Primary DC + DR site** (ভিন্ন seismic/ভৌগোলিক অঞ্চলে) — Bangladesh Bank-এর guideline-এ DC/DR-এর প্রয়োজনীয়তা আছে; ⚠️ নির্দিষ্ট দূরত্ব/সংখ্যা নিশ্চিত নই।

### Cloud Security

| ধারণা                           | ব্যাখ্যা                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------ |
| **Shared Responsibility Model** | Cloud provider **cloud-এর নিরাপত্তা**; গ্রাহক **cloud-এ থাকা ডেটা/কনফিগারেশনের** নিরাপত্তা |
| **IaaS / PaaS / SaaS**          | গ্রাহকের দায়িত্ব **IaaS-এ সবচেয়ে বেশি**, **SaaS-এ সবচেয়ে কম**                           |
| **Data residency**              | ডেটা **ভৌগোলিকভাবে কোথায়** সংরক্ষিত                                                       |
| **Data sovereignty**            | ডেটা **যে দেশে আছে সেই দেশের আইনের অধীন**                                                  |
| **Data localization**           | আইন অনুযায়ী ডেটা দেশের ভেতরেই রাখা বাধ্যতামূলক                                            |
| **CASB**                        | Cloud Access Security Broker — cloud ব্যবহারের নীতি প্রয়োগ                                |
| **Multi-tenancy**               | একাধিক গ্রাহক একই অবকাঠামোয় (isolation জরুরি)                                             |
| **Misconfiguration**            | Cloud ঝুঁকির **শীর্ষ কারণ** (খোলা storage bucket)                                          |

> **Bangladesh প্রেক্ষাপট:** ব্যাংকের গ্রাহক-ডেটা/CBS ডেটা বিদেশে cloud-এ রাখা নিয়ে Bangladesh Bank-এর নির্দেশনা/outsourcing circular আছে; ⚠️ নির্দিষ্ট ধারা ও শর্ত নিশ্চিত নই — পরীক্ষায় নীতিগত ধারণা (data residency, shared responsibility) জানা যথেষ্ট।

### ⚠️ Exam Traps — Data Security

- **Differential = শেষ Full-এর পর; Incremental = শেষ যেকোনো backup-এর পর।**
- **Incremental backup দ্রুত, restore ধীর; Full ধীর, restore দ্রুত।**
- **Tokenization-এ গাণিতিক সম্পর্ক নেই; vault লাগে।**
- **Pseudonymization ≠ Anonymization** (প্রথমটি এখনও personal data)।
- **Degaussing SSD-তে কাজ করে না।**
- **Owner শ্রেণি ঠিক করে; Custodian বাস্তবায়ন করে।**
- **FDE চালু অবস্থায় রক্ষা করে না।**
- **RAID ≠ Backup।**
- **HSM-এর key বাইরে বেরোয় না।**

---

# Section 11: Standards, Incident Response, BCP/DR

## 11.1 ISO/IEC 27001

> **ISO/IEC 27001:** **ISMS (Information Security Management System)**-এর আন্তর্জাতিক standard; **certifiable** (সনদ পাওয়া যায়)। **ঝুঁকি-ভিত্তিক** দৃষ্টিভঙ্গি; **PDCA (Plan-Do-Check-Act)** চক্র।

| বিষয়                                | তথ্য                                                                                                                                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| বর্তমান সংস্করণ                      | **ISO/IEC 27001:2022** (প্রকাশ অক্টোবর ২০২২; ২০১৩ সংস্করণ থেকে transition শেষ)                                                                                                                             |
| বাধ্যতামূলক অংশ                      | **Clause 4–10** (Context, Leadership, Planning, Support, Operation, Performance evaluation, Improvement)                                                                                                   |
| **Annex A** (২০২২)                   | **৯৩টি control, ৪টি theme:** Organizational (**৩৭**), People (**৮**), Physical (**১৪**), Technological (**৩৪**)                                                                                            |
| Annex A (২০১৩)                       | **১১৪টি control, ১৪টি domain**                                                                                                                                                                             |
| **Statement of Applicability (SoA)** | কোন control প্রযোজ্য/অপ্রযোজ্য ও কারণ                                                                                                                                                                      |
| সহযোগী                               | **ISO 27002** (control-এর গাইড, certifiable নয়), **ISO 27005** (risk management), **ISO 27017** (cloud), **ISO 27018** (cloud-এ PII), **ISO 27701** (privacy), **ISO 22301** (BCMS — Business Continuity) |

> **ফাঁদ:** **27001 = requirement (certify করা যায়)**; **27002 = guideline (certify করা যায় না)**। ২০২২-এ control সংখ্যা **১১৪ → ৯৩**।

## 11.2 NIST Framework ও প্রকাশনা

### NIST Cybersecurity Framework (CSF)

| সংস্করণ                        | Function                                                                 |
| ------------------------------ | ------------------------------------------------------------------------ |
| **CSF 1.1** (২০১৮)             | **৫টি:** Identify, Protect, Detect, Respond, Recover                     |
| **CSF 2.0** (ফেব্রুয়ারি ২০২৪) | **৬টি:** **Govern** (নতুন) + Identify, Protect, Detect, Respond, Recover |

| Function      | মূল কাজ                                           |
| ------------- | ------------------------------------------------- |
| **Govern** 🆕 | কৌশল, ভূমিকা, নীতি, ঝুঁকি-ব্যবস্থাপনা তত্ত্বাবধান |
| **Identify**  | Asset ও ঝুঁকি চেনা                                |
| **Protect**   | সুরক্ষা নিয়ন্ত্রণ প্রয়োগ                        |
| **Detect**    | ঘটনা শনাক্ত                                       |
| **Respond**   | ঘটনার প্রতিক্রিয়া                                |
| **Recover**   | স্বাভাবিক অবস্থায় ফেরা                           |

- **Implementation Tiers (১–৪):** Partial, Risk Informed, Repeatable, Adaptive।
- **Profile:** Current vs Target।
- CSF **স্বেচ্ছামূলক (voluntary)**, **certification নয়**।

| NIST প্রকাশনা        | বিষয়                                         |
| -------------------- | --------------------------------------------- |
| **SP 800-53**        | Security ও privacy control catalog            |
| **SP 800-61**        | Computer Security **Incident Handling** Guide |
| **SP 800-63**        | Digital Identity Guidelines (Authentication)  |
| **SP 800-37**        | **Risk Management Framework (RMF)**           |
| **SP 800-88**        | Media Sanitization                            |
| **SP 800-86**        | Digital Forensics                             |
| **SP 800-115**       | Technical Security Testing (Pen test)         |
| **SP 800-171**       | Controlled Unclassified Information (CUI)     |
| **FIPS 140-2/140-3** | Cryptographic module (HSM)                    |
| **FIPS 197**         | AES                                           |

## 11.3 PCI DSS

> **PCI DSS (Payment Card Industry Data Security Standard):** **কার্ড ডেটা (cardholder data)** সংরক্ষণ, প্রক্রিয়াকরণ বা প্রেরণকারী সব প্রতিষ্ঠানের জন্য। PCI SSC (Visa, Mastercard, AmEx, JCB, Discover) তৈরি করেছে। **আইন নয়, চুক্তিভিত্তিক (contractual) standard।**

| বিষয়           | তথ্য                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------- |
| বর্তমান সংস্করণ | **v4.0.1** (v4.0 ২০২২-এ; v3.2.1 ২০২৪-এর মার্চে অবসরপ্রাপ্ত)                                  |
| কাঠামো          | **৬টি লক্ষ্য (goals), ১২টি মূল requirement**                                                 |
| Merchant Level  | **১–৪** (বার্ষিক লেনদেন সংখ্যা অনুযায়ী; **Level 1 সবচেয়ে বেশি**, সাধারণত ৬ মিলিয়নের বেশি) |

**১২ Requirement (সংক্ষেপে, ৬ goal অনুযায়ী):**
| Goal | Requirements |
|---|---|
| ১. নিরাপদ নেটওয়ার্ক | ১. Firewall/network controls ২. নিরাপদ কনফিগারেশন (default password বদল) |
| ২. Cardholder data সুরক্ষা | ৩. সংরক্ষিত ডেটা সুরক্ষা ৪. **Transit-এ encryption** (open network) |
| ৩. দুর্বলতা ব্যবস্থাপনা | ৫. Malware প্রতিরোধ ৬. নিরাপদ সিস্টেম/software |
| ৪. শক্ত access control | ৭. **Need-to-know**-ভিত্তিক access ৮. **শনাক্তকরণ ও প্রমাণীকরণ (MFA)** ৯. **Physical access** সীমিত |
| ৫. পর্যবেক্ষণ ও পরীক্ষা | ১০. **Log ও monitoring** ১১. নিয়মিত **নিরাপত্তা পরীক্ষা (scan, pen test)** |
| ৬. নীতি | ১২. **Information security policy** |

**গুরুত্বপূর্ণ নিয়ম:**

- **PAN (কার্ড নম্বর)** সংরক্ষণ করলে **অপঠনযোগ্য** করতে হবে (encryption/tokenization/truncation/hashing); প্রদর্শনে **masking** (সর্বোচ্চ প্রথম ৬ + শেষ ৪ অঙ্ক)।
- **Authorization-এর পর CVV/CVC, PIN, পূর্ণ magnetic stripe data সংরক্ষণ নিষিদ্ধ।**
- **Tokenization PCI scope কমায়।**

## 11.4 GDPR (বেসিক)

> **GDPR (General Data Protection Regulation):** **ইউরোপীয় ইউনিয়নের** ডেটা-সুরক্ষা আইন (Regulation 2016/679); **২৫ মে ২০১৮** থেকে কার্যকর। **Extraterritorial** — EU-র নাগরিকদের ডেটা প্রক্রিয়া করলে **EU-র বাইরের কোম্পানির** জন্যও প্রযোজ্য।

**সাত মূল নীতি:**

1. **Lawfulness, fairness, transparency**
2. **Purpose limitation** (নির্দিষ্ট উদ্দেশ্যে)
3. **Data minimisation** (যতটুকু প্রয়োজন)
4. **Accuracy**
5. **Storage limitation**
6. **Integrity & confidentiality** (নিরাপত্তা)
7. **Accountability**

**ডেটা-বিষয়ের (data subject) অধিকার:** অ্যাক্সেস · সংশোধন · **মুছে ফেলা (Right to be forgotten)** · প্রক্রিয়া সীমিতকরণ · **Data portability** · আপত্তি · স্বয়ংক্রিয় সিদ্ধান্তের বিরুদ্ধে অধিকার।

| বিষয়                         | তথ্য                                                              |
| ----------------------------- | ----------------------------------------------------------------- |
| **Controller**                | উদ্দেশ্য ও উপায় নির্ধারণ করে                                     |
| **Processor**                 | Controller-এর পক্ষে প্রক্রিয়া করে                                |
| **DPO**                       | Data Protection Officer (নির্দিষ্ট ক্ষেত্রে বাধ্যতামূলক)          |
| **Breach notification**       | **৭২ ঘণ্টার মধ্যে** তত্ত্বাবধায়ক কর্তৃপক্ষকে (সাধারণ ক্ষেত্রে)   |
| **সর্বোচ্চ জরিমানা**          | **€২০ মিলিয়ন বা বিশ্বব্যাপী বার্ষিক টার্নওভারের ৪% (যেটি বেশি)** |
| **Privacy by Design/Default** | নকশা থেকেই গোপনীয়তা                                              |
| **DPIA**                      | উচ্চ ঝুঁকির ক্ষেত্রে Data Protection Impact Assessment            |

> **অন্যান্য আইন (এক লাইনে):** **HIPAA** (মার্কিন স্বাস্থ্য তথ্য), **SOX** (মার্কিন আর্থিক প্রতিবেদন), **GLBA** (মার্কিন আর্থিক প্রতিষ্ঠান), **CCPA** (ক্যালিফোর্নিয়া privacy)।

## 11.5 Incident Response (IR)

> **Incident:** নিরাপত্তা নীতি লঙ্ঘন বা তার আসন্ন হুমকি। **Event ≠ Incident** (সব event incident নয়)। **Breach** = ডেটা ফাঁস নিশ্চিত।

### NIST SP 800-61 (ক্লাসিক ৪ ধাপ) বনাম SANS (৬ ধাপ)

| NIST (৪ ধাপ)                               | SANS PICERL (৬ ধাপ)               |
| ------------------------------------------ | --------------------------------- |
| **১. Preparation**                         | **১. Preparation** (প্রস্তুতি)    |
| **২. Detection & Analysis**                | **২. Identification** (শনাক্তকরণ) |
| **৩. Containment, Eradication & Recovery** | **৩. Containment** (সীমিতকরণ)     |
|                                            | **৪. Eradication** (নির্মূল)      |
|                                            | **৫. Recovery** (পুনরুদ্ধার)      |
| **৪. Post-Incident Activity**              | **৬. Lessons Learned** (শিক্ষা)   |

**স্মরণীয় সূত্র (SANS):** **PICERL** = **P**reparation, **I**dentification, **C**ontainment, **E**radication, **R**ecovery, **L**essons learned।

> ⚠️ NIST SP 800-61-এর নতুন revision (Rev. 3, ২০২৫) CSF 2.0-এর function অনুসারে সাজানো হয়েছে বলে জানা যায়; কিন্তু **পরীক্ষায় ক্লাসিক ৪-ধাপই** আসে। প্রশ্নে উভয় থাকলে প্রশ্নের শব্দ দেখো।

**মূল কথা:**

- **Containment:** **Short-term** (নেটওয়ার্ক থেকে বিচ্ছিন্ন) ও **Long-term**; **evidence সংরক্ষণ** আগে (পাওয়ার বন্ধ না করে মেমরি ইমেজ)।
- **Eradication:** মূল কারণ সরানো (malware, ক্ষতিকর account, patch)।
- **Recovery:** পরিষ্কার backup থেকে ফেরা, পর্যবেক্ষণ।
- **Lessons Learned:** **Post-incident review** (সাধারণত ঘটনার ২ সপ্তাহের মধ্যে), আবার যেন না ঘটে।
- **IR Team (CSIRT/CERT)**, **IR Plan/Playbook**, **Communication plan**, **Severity classification**।
- **MTTD/MTTR:** গড় শনাক্ত/পুনরুদ্ধার সময়।

## 11.6 BCP, DRP ও পরিভাষা

| বিষয়    | **BCP** (Business Continuity Plan)             | **DRP** (Disaster Recovery Plan) |
| -------- | ---------------------------------------------- | -------------------------------- |
| পরিসর    | **পুরো ব্যবসা** (মানুষ, প্রক্রিয়া, স্থান, IT) | **শুধু IT/প্রযুক্তি** পুনরুদ্ধার |
| লক্ষ্য   | **ব্যবসা চালু রাখা**                           | **IT সিস্টেম ফেরত আনা**          |
| সম্পর্ক  | **বড়** (DRP এর অংশ)                           | BCP-এর **উপসেট**                 |
| Standard | **ISO 22301**                                  | ISO 27031 / ISO 27001 (A.5.30)   |

**ধাপ:** **BIA (Business Impact Analysis)** → Risk assessment → Strategy → Plan → Testing → Maintenance।

> **BIA** BCP-এর **প্রথম ও সবচেয়ে গুরুত্বপূর্ণ ধাপ**: কোন প্রক্রিয়া কতটা জরুরি ও ক্ষতি কত তা নির্ণয়।

| পরিভাষা        | অর্থ                                   | ব্যাখ্যা                                                  |
| -------------- | -------------------------------------- | --------------------------------------------------------- |
| **RTO**        | **Recovery Time Objective**            | বিপর্যয়ের পর service **কত সময়ের মধ্যে ফিরতে হবে**       |
| **RPO**        | **Recovery Point Objective**           | **কতটুকু সময়ের ডেটা হারানো সহনীয়** (শেষ backup পর্যন্ত) |
| **MTD / MTPD** | Maximum Tolerable (Period of) Downtime | ব্যবসা **সর্বোচ্চ কত সময় বন্ধ সহ্য** করতে পারে           |
| **WRT**        | Work Recovery Time                     | সিস্টেম ফেরার পর যাচাই ও স্বাভাবিক কাজে ফেরার সময়        |
| **MTBF**       | Mean Time Between Failures             | ব্যর্থতার মধ্যবর্তী গড় সময়                              |
| **MTTR**       | Mean Time To Repair/Recover            | মেরামতের গড় সময়                                         |

```
MTD = RTO + WRT          (RTO < MTD হতে হবে)
RPO ছোট = বেশি ঘন ঘন backup/replication (যেমন RPO ১৫ মিনিট → প্রতি ১৫ মিনিটে backup)
```

**উদাহরণ:** ব্যাংকের Internet Banking-এ RPO = ০ (কোনো লেনদেন হারানো যাবে না → synchronous replication), RTO = কয়েক মিনিট (hot site)।

### Alternate Site (DR Site)

| Site                     | বর্ণনা                                                                 | Recovery সময়                   | খরচ                     |
| ------------------------ | ---------------------------------------------------------------------- | ------------------------------- | ----------------------- |
| **Hot site**             | **সম্পূর্ণ প্রস্তুত** (হার্ডওয়্যার + সফটওয়্যার + **real-time ডেটা**) | **মিনিট–ঘণ্টা** (সবচেয়ে দ্রুত) | **সবচেয়ে বেশি**        |
| **Warm site**            | হার্ডওয়্যার আছে, **ডেটা আংশিক/পুরনো**                                 | **ঘণ্টা–দিন**                   | মাঝারি                  |
| **Cold site**            | **শুধু স্থান, বিদ্যুৎ, cooling**; সরঞ্জাম নেই                          | **দিন–সপ্তাহ**                  | **সবচেয়ে কম**          |
| **Mobile site**          | ট্রেলারে স্থানান্তরযোগ্য                                               | —                               | —                       |
| **Reciprocal agreement** | অন্য সংস্থার সাথে পারস্পরিক ব্যবস্থা                                   | —                               | সস্তা কিন্তু ঝুঁকিপূর্ণ |
| **Cloud DR (DRaaS)**     | Cloud-এ পুনরুদ্ধার                                                     | নমনীয়                          | ব্যবহারভিত্তিক          |

**DR পরীক্ষার ধরন (কম থেকে বেশি ঝুঁকি/ব্যাপকতা):**
Read-through/Checklist → **Tabletop/Walk-through** → **Simulation** → **Parallel test** (মূল সিস্টেম চালু রেখে) → **Full interruption** (মূল সিস্টেম বন্ধ; **সবচেয়ে ঝুঁকিপূর্ণ**)।

### 🏦 Bangladesh Bank প্রেক্ষাপট (✅ যাচাইকৃত)

| নথি                                             | তথ্য                                                                                                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Guideline on ICT Security**                   | সংস্করণ: **v1.0 (অক্টোবর ২০০৫)** → **v2.0 (এপ্রিল ২০১০)** → **v3.0 (মে ২০১৫)** → **v4.0 (২০২৩; জুন ২০২৩-এর circular)**                            |
| প্রযোজ্য                                        | ব্যাংক, NBFI, **MFS প্রদানকারী, PSP, PSO** ইত্যাদি Bangladesh Bank-নিয়ন্ত্রিত প্রতিষ্ঠান                                                         |
| উদ্দেশ্য                                        | ICT Governance প্রতিষ্ঠা; প্রতিষ্ঠানকে নিজস্ব ICT Security Policy তৈরিতে সহায়তা; **ন্যূনতম নিয়ন্ত্রণ-প্রয়োজনীয়তা**                            |
| **Cybersecurity Framework, Version 1.0 (২০২৬)** | Bangladesh Bank-এর নতুন কাঠামো; তফসিলি ব্যাংক, আর্থিক প্রতিষ্ঠান, MFS, PSP, PSO-র জন্য **বাধ্যতামূলক বাস্তবায়ন** (প্রতিবেদন অনুযায়ী মার্চ ২০২৬) |
| **Guidelines on Partner Network, v1.0 (২০২৬)**  | Bangladesh Bank ও অংশীদার প্রতিষ্ঠানের **extranet-ভিত্তিক Partner Network**-এর নিরাপদ সংযোগ; **৩১ ডিসেম্বর ২০২৬**-এর মধ্যে মানার নির্দেশ          |

> ⚠️ Guideline-এর নির্দিষ্ট ধারা-নম্বর/সংখ্যাগত সীমা (যেমন DR drill কতবার) আমি নিশ্চিত নই; পরীক্ষার আগে মূল PDF (bb.org.bd) দেখে নাও। পরীক্ষায় সাধারণত **সংস্করণ-ক্রম** ও **প্রযোজ্য প্রতিষ্ঠান** আসতে পারে।

### ⚠️ Exam Traps — Standards/IR/BCP

- **RTO = সময় (service ফেরা); RPO = ডেটা (কত হারানো সহনীয়)।**
- **MTD > RTO** (MTD = RTO + WRT)।
- **BCP > DRP** (DRP BCP-এর অংশ)।
- **Hot = দ্রুত ও ব্যয়বহুল; Cold = ধীর ও সস্তা।**
- **ISO 27001 certifiable; 27002 নয়।**
- **CSF 2.0-এ Govern নতুন → ৬ function।**
- **NIST = ৪ ধাপ; SANS = ৬ ধাপ (PICERL)।**
- **GDPR breach = ৭২ ঘণ্টা।**
- **PCI DSS-এ CVV সংরক্ষণ নিষিদ্ধ।**
- **IR-এ আগে Containment, তারপর Eradication, তারপর Recovery।**

---

# Section 12: Ethical Hacking, Pen Testing, Digital Forensics

## 12.1 Hacker-এর ধরন

| ধরন                            | বৈশিষ্ট্য                                                                                                 |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| **White Hat** (Ethical hacker) | **অনুমতি নিয়ে**, নিরাপত্তা উন্নতির জন্য; আইনসম্মত                                                        |
| **Black Hat** (Cracker)        | **অনুমতি ছাড়া**, ক্ষতিকর/আর্থিক লাভের উদ্দেশ্যে; অবৈধ                                                    |
| **Grey Hat**                   | **অনুমতি ছাড়া** ঢোকে, কিন্তু ক্ষতির উদ্দেশ্য নেই; পরে জানাতে পারে — **তবু অবৈধ**                         |
| **Script Kiddie**              | তৈরি tool ব্যবহার, গভীর জ্ঞান নেই                                                                         |
| **Hacktivist**                 | রাজনৈতিক/সামাজিক উদ্দেশ্য                                                                                 |
| **State-sponsored / APT**      | রাষ্ট্রীয় পৃষ্ঠপোষকতায়, দীর্ঘমেয়াদি                                                                    |
| **Blue/Red Hat**               | Blue: চুক্তিতে পরীক্ষা (কিছু সংজ্ঞায়); Red: প্রতিশোধমূলক/সাইবার-নিরাপত্তায় আক্রমণকারী দল (প্রসঙ্গ ভেদে) |
| **Insider**                    | ভেতরের ব্যক্তি                                                                                            |

> ⚠️ Blue/Red/Green hat-এর সংজ্ঞা বই ভেদে ভিন্ন; মূল তিনটি (White/Black/Grey) নিশ্চিত।

**Ethical hacking-এর শর্ত:** **লিখিত অনুমতি (Authorization)**, **Scope ও Rules of Engagement**, **NDA**, ফলাফল গোপন রাখা।
**Responsible disclosure:** দুর্বলতা আবিষ্কারকারী প্রথমে **সংশ্লিষ্ট প্রতিষ্ঠানকে** জানায়, সময় দেয়, তারপর প্রকাশ। **Bug bounty** = পুরস্কারের বিনিময়ে দুর্বলতা জানানোর কর্মসূচি।

## 12.2 Hacking-এর পাঁচ ধাপ (CEH)

```
১. Reconnaissance (Footprinting)  →  তথ্য সংগ্রহ (Passive/Active)
২. Scanning & Enumeration          →  Port, service, দুর্বলতা খোঁজা
৩. Gaining Access                  →  Exploit করে প্রবেশ
৪. Maintaining Access              →  Backdoor, rootkit, persistence
৫. Covering Tracks                 →  Log মুছা, চিহ্ন গোপন
```

- **Passive recon:** লক্ষ্যের সাথে সরাসরি যোগাযোগ **নেই** (WHOIS, Google, social media, OSINT)।
- **Active recon:** সরাসরি যোগাযোগ (ping, port scan)।

### Cyber Kill Chain (Lockheed Martin — ৭ ধাপ)

**Reconnaissance → Weaponization → Delivery → Exploitation → Installation → Command & Control (C2) → Actions on Objectives**

> **MITRE ATT&CK:** বাস্তব আক্রমণকারীর **Tactics, Techniques, Procedures (TTP)**-এর জ্ঞানভাণ্ডার।

## 12.3 Penetration Testing

> **Penetration Test (Pen test):** **অনুমোদিত, নিয়ন্ত্রিত** সাইবার আক্রমণ সিমুলেশন — দুর্বলতা **exploit করে** বাস্তব ঝুঁকি প্রমাণ।

**Pen test-এর ধাপ (সাধারণ):**

1. **Planning/Pre-engagement** (scope, লিখিত অনুমতি, rules)
2. **Reconnaissance/Discovery** (তথ্য সংগ্রহ ও scanning)
3. **Attack/Exploitation** (প্রবেশ, **privilege escalation**, **lateral movement**, **pivoting**)
4. **Reporting** (দুর্বলতা, প্রভাব, সমাধান-সুপারিশ) + **Remediation retest**

(NIST SP 800-115 ও PTES এর কাছাকাছি।)

### ধরন — জ্ঞানের স্তর অনুযায়ী

| ধরন                               | tester-এর পূর্বজ্ঞান                                    | অনুকরণ করে                 | বৈশিষ্ট্য                           |
| --------------------------------- | ------------------------------------------------------- | -------------------------- | ----------------------------------- |
| **Black box**                     | **কিছুই না**                                            | **বাইরের আক্রমণকারী**      | বাস্তবসম্মত, সময়সাপেক্ষ, গভীরতা কম |
| **White box** (Crystal/Clear box) | **পূর্ণ জ্ঞান** (source code, architecture, credential) | **ভেতরের/সর্বজ্ঞ**         | **সবচেয়ে গভীর ও দ্রুত**            |
| **Grey box**                      | **আংশিক জ্ঞান** (সীমিত credential)                      | ভেতরের ব্যবহারকারী/অংশীদার | ভারসাম্য                            |

**অবস্থান অনুযায়ী:** External · Internal · Web application · Wireless · Social engineering · Physical · Mobile · Cloud।

| দল              | ভূমিকা                                     |
| --------------- | ------------------------------------------ |
| **Red Team**    | **আক্রমণকারী** (বাস্তবসম্মত আক্রমণ অনুকরণ) |
| **Blue Team**   | **প্রতিরক্ষাকারী** (শনাক্ত ও প্রতিক্রিয়া) |
| **Purple Team** | দুই দলের **সমন্বয়**                       |

### Vulnerability Assessment (VA) বনাম Penetration Test

| বিষয়         | **Vulnerability Assessment**                  | **Penetration Test**                              |
| ------------- | --------------------------------------------- | ------------------------------------------------- |
| উদ্দেশ্য      | দুর্বলতা **শনাক্ত, তালিকাভুক্ত ও অগ্রাধিকার** | দুর্বলতা **exploit** করে **প্রকৃত প্রভাব প্রমাণ** |
| পদ্ধতি        | প্রধানত **স্বয়ংক্রিয় scanner**              | **ম্যানুয়াল + tool**, সৃজনশীল                    |
| পরিসর         | **বিস্তৃত** (অনেক দুর্বলতা)                   | **গভীর** (নির্বাচিত লক্ষ্য)                       |
| exploit করে?  | **না**                                        | **হ্যাঁ**                                         |
| ফ্রিকোয়েন্সি | **নিয়মিত** (মাসিক/ত্রৈমাসিক)                 | **বার্ষিক/বড় পরিবর্তনের পর**                     |
| ফলাফল         | দুর্বলতার তালিকা (CVSS সহ)                    | আক্রমণ-পথ ও ব্যবসায়িক প্রভাবসহ রিপোর্ট           |
| উদাহরণ tool   | **Nessus, OpenVAS, Qualys**                   | **Metasploit, Burp Suite, Kali tools**            |

**জনপ্রিয় Tool:**
| Tool | কাজ |
|---|---|
| **Nmap** | Port scan, service/OS detection |
| **Nessus / OpenVAS** | Vulnerability scanner |
| **Metasploit** | Exploitation framework |
| **Burp Suite / OWASP ZAP** | Web application testing |
| **Wireshark / tcpdump** | Packet analysis |
| **Kali Linux** | Pen-testing Linux distro |
| **John the Ripper / Hashcat** | Password cracking |
| **Hydra** | Online brute force |
| **Aircrack-ng** | Wi-Fi আক্রমণ |
| **sqlmap** | SQLi automation |
| **Nikto** | Web server scanner |
| **Maltego / Shodan** | OSINT/Recon |

## 12.4 Digital Forensics

> **Digital Forensics:** ডিজিটাল প্রমাণ **শনাক্ত, সংরক্ষণ, সংগ্রহ, বিশ্লেষণ ও উপস্থাপন** — আদালতে **গ্রহণযোগ্য (admissible)** রাখার মতো পদ্ধতিতে।

**ধাপ (NIST SP 800-86):** **Collection → Examination → Analysis → Reporting।**
**বিস্তৃত মডেল:** Identification → **Preservation** → Collection → Examination → Analysis → Presentation।

**মূল নীতি:**

- **Locard's Exchange Principle:** প্রতিটি যোগাযোগে চিহ্ন বিনিময় হয়।
- **মূল প্রমাণে কাজ নয়** — **bit-by-bit forensic image (copy)** তৈরি করে সেই কপিতে বিশ্লেষণ।
- **Write blocker** (হার্ডওয়্যার/সফটওয়্যার) ব্যবহার — মূল ডিস্কে লেখা রোধ।
- **Hash যাচাই (MD5/SHA-256)** — ছবির সাথে মূলের হ্যাশ মিলিয়ে integrity প্রমাণ।
- **Chain of Custody** (নিচে)।
- **Live forensics** (চালু অবস্থায়, volatile data) বনাম **Dead forensics** (বন্ধ অবস্থায়)।

### Chain of Custody (হেফাজতের শৃঙ্খলা)

> প্রমাণ **সংগ্রহ থেকে আদালত পর্যন্ত** কে, কখন, কোথায়, কেন সেটি হাতে নিয়েছে — তার **সম্পূর্ণ, অবিচ্ছিন্ন লিখিত রেকর্ড**। এটি ভাঙলে প্রমাণ **আদালতে অগ্রহণযোগ্য** হতে পারে।

**যা থাকে:** প্রমাণের বিবরণ ও ক্রমিক নম্বর · সংগ্রহের তারিখ-সময়-স্থান · সংগ্রহকারীর নাম · প্রতিটি হস্তান্তরের রেকর্ড (স্বাক্ষর) · সংরক্ষণ-স্থান · Hash মান।

### Order of Volatility (RFC 3227) — **সবচেয়ে উদ্বায়ী (আগে সংগ্রহ) → কম উদ্বায়ী**

```
১. CPU registers, cache
২. Routing table, ARP cache, process table, kernel statistics
৩. RAM (memory)
৪. Temporary file systems / swap
৫. Hard disk / non-volatile storage
৬. Remote logging ও monitoring data
৭. Physical configuration, network topology
৮. Archival media (backup tape, optical)
```

> **সূত্র:** **"যা সবচেয়ে আগে হারায়, সেটা সবচেয়ে আগে সংগ্রহ।"**

| Tool                     | ব্যবহার                      |
| ------------------------ | ---------------------------- |
| **Autopsy / Sleuth Kit** | Disk forensics (open source) |
| **FTK, EnCase**          | বাণিজ্যিক forensic suite     |
| **Volatility**           | **Memory (RAM) forensics**   |
| **Wireshark**            | Network forensics            |
| **dd / FTK Imager**      | Forensic imaging             |

**অন্যান্য ধারণা:** **Slack space** (ক্লাস্টারের অব্যবহৃত অংশে অবশিষ্ট ডেটা) · **File carving** (header/footer থেকে মোছা ফাইল পুনরুদ্ধার) · **Metadata** (ফাইলের তৈরি/পরিবর্তনের সময়) · **Anti-forensics** (ডেটা মুছে/steganography/encryption দিয়ে গোপনীয়তা) · **E-discovery**।

### ⚠️ Exam Traps — Ethical Hacking/Forensics

- **Grey hat-ও অনুমতি ছাড়া ঢোকে — তাই অবৈধ।**
- **Black box = কোনো জ্ঞান নেই; White box = পূর্ণ জ্ঞান।**
- **VA = শনাক্ত (exploit নয়); Pen test = exploit করে প্রমাণ।**
- **মূল প্রমাণে সরাসরি কাজ নয় — কপিতে।**
- **Chain of custody ভাঙলে প্রমাণ দুর্বল।**
- **RAM disk-এর আগে সংগ্রহ হয়** (volatility)।
- **Passive recon-এ লক্ষ্যের সাথে সরাসরি যোগাযোগ নেই।**
- **Forensic-এ প্রথম কাজ প্রমাণ সংরক্ষণ (preserve), বিশ্লেষণ নয়।**

---

# Section 13: Bangladesh Cyber Law ও Context

> ⚠️ **সতর্কতা:** এই Section-এর আইনি তথ্য **web search দিয়ে যাচাই করা** (ডিসেম্বর ২০২৬ পর্যন্ত)। তবে আইন দ্রুত বদলায়, কিছু তারিখ সূত্রভেদে ভিন্ন। পরীক্ষার আগে সরকারি সূত্র (bdlaws.minlaw.gov.bd, ncsa.gov.bd) দেখে নাও।

## 13.1 আইনের কালানুক্রম (Timeline)

```
২০০৬ ──▶ ২০১৩ ──▶ ২০১৮ ──▶ ২০২৩ ──▶ মে ২০২৫ ──▶ এপ্রিল ২০২৬
ICT Act   ICT Act   Digital   Cyber       Cyber Security   Cyber Security
          সংশোধনী   Security  Security    Ordinance 2025   Act 2026
                    Act 2018  Act 2023    (অধ্যাদেশ)       (সংসদে পাস)
```

| আইন/অধ্যাদেশ                             | বাংলা নাম                                               | মূল তথ্য                                                                                                                                                                                                                                                                         | অবস্থা                                                                                 |
| ---------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **ICT Act, 2006**                        | তথ্য ও যোগাযোগ প্রযুক্তি আইন, ২০০৬                      | ই-রেকর্ড ও **ডিজিটাল স্বাক্ষরের আইনি স্বীকৃতি**; **Controller of Certifying Authorities (CCA)**; **Cyber Tribunal ও Cyber Appellate Tribunal**; সাইবার অপরাধের বিধান                                                                                                             | **২০১৩ সালে সংশোধিত**; বিতর্কিত ধারাগুলো (৫৪, ৫৫, ৫৬, ৫৭, ৬৬) **DSA 2018 দ্বারা রহিত** |
| **ICT (Amendment) Act, 2013**            | সংশোধনী                                                 | **ধারা ৫৭**-এর শাস্তি কঠোর (সর্বনিম্ন ৭, সর্বোচ্চ **১৪ বছর** কারাদণ্ড); অপরাধ **আমলযোগ্য ও অজামিনযোগ্য** (পুলিশ পরোয়ানা ছাড়া গ্রেপ্তার)                                                                                                                                        | রহিত (২০১৮)                                                                            |
| **Digital Security Act (DSA), 2018**     | ডিজিটাল নিরাপত্তা আইন, ২০১৮                             | **Digital Security Agency** ও **National Digital Security Council** গঠন; ICT Act-এর ধারা ৫৭ সহ কয়েকটি রহিত করলেও **মতপ্রকাশের স্বাধীনতা** নিয়ে ব্যাপক সমালোচনা                                                                                                                 | **২০২৩ সালে রহিত**                                                                     |
| **Cyber Security Act (CSA), 2023**       | সাইবার **নিরাপত্তা** আইন, ২০২৩                          | DSA 2018 রহিত করে (কার্যকর **১৮ সেপ্টেম্বর ২০২৩**); Agency ও Council-এর নাম **Cyber Security Agency / National Cyber Security Council**; কিছু শাস্তি লঘু, কিছু অপরাধ জামিনযোগ্য; তবে বহু বিতর্কিত ধারা বহাল                                                                      | **২০২৫ সালে রহিত**                                                                     |
| **Cyber Security Ordinance, 2025**       | সাইবার **সুরক্ষা** অধ্যাদেশ, ২০২৫ (অধ্যাদেশ নং ২৫/২০২৫) | অন্তর্বর্তী সরকার জারি করে **২১ মে ২০২৫**-এ; **CSA 2023 রহিত**; বিতর্কিত কয়েকটি ধারা বাদ; গঠিত **National Cyber Security Agency (NCSA)** ও **National Cyber Security Council** (পরিষদ আনুষ্ঠানিকভাবে **২৬ আগস্ট ২০২৫**)                                                         | **২০২৬ সালে আইনে রূপান্তরিত**                                                          |
| **Cyber Security Act, 2026**             | সাইবার **সুরক্ষা** আইন, ২০২৬ (আইন নং ৮১/২০২৬)           | **জাতীয় সংসদে ১০ এপ্রিল ২০২৬ পাস**; ২০২৫-এর অধ্যাদেশ রহিত ও পুনঃপ্রণীত; **২১ মে ২০২৫ থেকে কার্যকর গণ্য**; NCSA (মহাপরিচালকের নেতৃত্বে) ও Council; **CERT ও Digital Forensic Lab**-এর বিধান; **Critical Information Infrastructure (CII)** সরকার ঘোষণা করে, **বার্ষিক audit**-সহ | **বর্তমানে কার্যকর (আমার জানা সর্বশেষ)**                                               |
| **Cyber Security (Amendment) Act, 2026** | সাইবার সুরক্ষা (সংশোধন) আইন, ২০২৬                       | অনলাইন জুয়া সংক্রান্ত **ধারা ২০ বিলুপ্ত** (কারণ আলাদা **জুয়া প্রতিরোধ আইন, ২০২৬** পাস)                                                                                                                                                                                         | পাস হয়েছে ⚠️ (তারিখ সূত্রভেদে ভিন্ন — একটি সূত্রে জুন ২০২৬ নাগাদ)                     |

> ⚠️ **নামের ফাঁদ (খুব গুরুত্বপূর্ণ):**
>
> - ২০১৮ = **ডিজিটাল নিরাপত্তা** আইন (**Digital Security** Act)
> - ২০২৩ = সাইবার **নিরাপত্তা** আইন (**Cyber Security** Act)
> - ২০২৫ অধ্যাদেশ ও ২০২৬ আইন = সাইবার **সুরক্ষা** (বাংলায়), ইংরেজিতে **Cyber Security**
>   সুতরাং **"সাইবার নিরাপত্তা আইন ২০২৩"** ও **"সাইবার সুরক্ষা আইন ২০২৬"** আলাদা। প্রশ্নে বছর দেখে উত্তর দাও।

> ⚠️ **সূত্রভেদ (মতভেদ):**
>
> - ২০২৬ আইনের পাসের তারিখ: একাধিক সংবাদ অনুযায়ী **১০ এপ্রিল ২০২৬**।
> - একটি ইংরেজি সূত্র আইনটিকে "Cyber Security Act 2026 (Act No. 81 of 2026)" বলেছে; এক বাংলা সূত্রে কিছু ঘটনা **৩০ জুন** উল্লেখ — সম্ভবত সংশোধনী বিষয়ে। **নিশ্চিত নই** — সরকারি গেজেট দেখো।
> - সরকার আবার সংশোধনের উদ্যোগ নিয়েছে বলেও প্রতিবেদন আছে (বিতর্কিত); **চূড়ান্ত অবস্থা নিশ্চিত নই।**
> - যদি প্রশ্ন পুরনো বই থেকে হয় ("বর্তমানে কোন আইন কার্যকর?") এবং উত্তর **"Cyber Security Act 2023"** দেওয়া থাকে, তবে ২০২৫-এর পরের হালনাগাদ প্রশ্নে **২০২৫ অধ্যাদেশ/২০২৬ আইন** সঠিক। **প্রশ্নের সাল ও প্রেক্ষাপট দেখো।**

## 13.2 ICT Act 2006-এর মূল বৈশিষ্ট্য (পরীক্ষায় প্রিয়)

- **ইলেকট্রনিক রেকর্ড ও Digital Signature-এর আইনি স্বীকৃতি।**
- **CCA (Controller of Certifying Authorities)** — CA-দের licence ও তদারকি; **Certifying Authority** ডিজিটাল সার্টিফিকেট ইস্যু করে।
- **Cyber Tribunal ও Cyber Appellate Tribunal** (বিশেষ বিচার)।
- হ্যাকিং, কম্পিউটার সিস্টেমে অননুমোদিত প্রবেশ, তথ্য নষ্ট, ডিজিটাল জালিয়াতি ইত্যাদির বিধান।
- **২০১৩ সংশোধনী:** কঠোর শাস্তি, আমলযোগ্য ও অজামিনযোগ্য।
- **Section 57:** মিথ্যা, অশ্লীল, মানহানিকর তথ্য ইলেকট্রনিক মাধ্যমে প্রকাশ — **সবচেয়ে বিতর্কিত**; **DSA 2018-এ রহিত**।

## 13.3 জাতীয় সাইবার নিরাপত্তা কাঠামো

| প্রতিষ্ঠান                                                                | ভূমিকা                                                                                                                                    |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **National Cyber Security Agency (NCSA)** — জাতীয় সাইবার সুরক্ষা এজেন্সি | জাতীয় সাইবার নিরাপত্তা সমন্বয়, নীতি বাস্তবায়ন; মহাপরিচালক (DG)-এর নেতৃত্বে; পূর্বসূরি: Digital Security Agency → Cyber Security Agency |
| **National Cyber Security Council** — জাতীয় সাইবার সুরক্ষা কাউন্সিল      | সর্বোচ্চ উপদেষ্টা/নীতি-নির্ধারণী সংস্থা; **সরকারপ্রধান সভাপতি**; পূর্বসূরি: National Digital Security Council (DSA 2018)                  |
| **BGD e-GOV CIRT**                                                        | **জাতীয় CERT (N-CERT)**; **Bangladesh Computer Council (BCC)**-এর অধীনে (ICT Division)                                                   |
| **Digital Forensic Lab**                                                  | আইনে বিধান আছে; ডিজিটাল প্রমাণ বিশ্লেষণ                                                                                                   |
| **Critical Information Infrastructure (CII)**                             | সরকার গেজেটে ঘোষণা; **বার্ষিক audit** বাধ্যতামূলক (২০২৬ আইন অনুযায়ী)                                                                     |
| **BTRC**                                                                  | টেলিযোগাযোগ নিয়ন্ত্রক (Telecommunications Act 2001-এর অধীনে)                                                                             |
| **National Cybersecurity Strategy 2021–2025**                             | পূর্ববর্তী জাতীয় কৌশলপত্র                                                                                                                |

### BGD e-GOV CIRT (✅ যাচাইকৃত)

| তথ্য                 | বিবরণ                                                                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| পূর্ণরূপ             | **Bangladesh e-Government Computer Incident Response Team**                                                                                                 |
| প্রতিষ্ঠান           | **Bangladesh Computer Council (BCC)**, ICT Tower, আগারগাঁও, ঢাকা                                                                                            |
| প্রকল্প              | **LICT** (Leveraging ICT for Growth, Employment and Governance) — **বিশ্বব্যাংক অর্থায়িত**                                                                 |
| প্রযুক্তিগত সহায়তা  | Norway Registers Development (NRD)                                                                                                                          |
| সূচনা                | BCC-র অফিস আদেশ **১১ জানুয়ারি ২০১৫**; চুক্তি ২৭ জুলাই ২০১৫; কার্যক্রম শুরু **২০১৫-১৬**; সরকারি **Mandate ২৮ জুন ২০১৬** ⚠️ (সূত্রভেদে ২০১৫ বা ২০১৬ বলা হয়) |
| আন্তর্জাতিক সদস্যপদ  | **FIRST** (পূর্ণ সদস্য, **২২ মে ২০১৬**), **APCERT**, **OIC-CERT**; **Trusted Introducer** (ইউরোপ, ২০১৮)                                                     |
| সেবা                 | Incident handling, **Digital Forensic**, নিরাপত্তা বিজ্ঞপ্তি/advisory, সচেতনতা, **Cyber drill** (ব্যাংকের জন্যও)                                            |
| বর্তমান আইনি অবস্থান | **N-CERT** হিসেবে আইনি কাঠামোর অধীন (প্রতিষ্ঠানের নিজস্ব ওয়েবসাইট অনুযায়ী)                                                                                |

> **মনে রাখার কৌশল:** BGD e-GOV CIRT = **BCC**-এর অধীন, **ICT Division**; **FIRST member** = আন্তর্জাতিক CERT নেটওয়ার্ক।
> ⚠️ কোনো কোনো সূত্রে বলা হয় ২০১৬-এর Bangladesh Bank reserve heist-এর পর CIRT আনুষ্ঠানিক রূপ পেয়েছে — **নিশ্চিত নই**; CIRT-এর পরিকল্পনা ও BCC আদেশ heist-এর আগেই (২০১৫) ছিল।

## 13.4 Bangladesh Bank Reserve Heist (২০১৬) — শিক্ষা

> **ঘটনা (পরিচিত প্রতিবেদন অনুযায়ী):** **ফেব্রুয়ারি ২০১৬**-এ Bangladesh Bank-এর **New York Federal Reserve**-এ থাকা reserve account থেকে **SWIFT** বার্তার মাধ্যমে প্রায় **৩৫টি জাল payment instruction** পাঠানো হয় (মোট প্রায় **$৯৫১ মিলিয়ন**-এর অনুরোধ); কিছু আটকায়; প্রায় **$১০১ মিলিয়ন** চলে যায় — প্রায় **$৮১ মিলিয়ন ফিলিপাইনের** একটি ব্যাংক (RCBC) হয়ে ক্যাসিনোতে; প্রায় **$২০ মিলিয়ন শ্রীলঙ্কায়** (প্রাপকের নামে বানান-ভুল — "foundation" → "fandation" — সন্দেহ জাগায়; বেশিরভাগ উদ্ধার)। ⚠️ সংখ্যাগুলো প্রতিবেদনভেদে সামান্য ভিন্ন হতে পারে; সাধারণভাবে **"প্রায় $৮১ মিলিয়ন"** সবচেয়ে বেশি উল্লিখিত। আক্রমণ **Lazarus Group**-এর (উত্তর কোরিয়া-সংশ্লিষ্ট বলে একাধিক গবেষণা সংস্থা ও সরকার) কাজ বলে মনে করা হয়।

**কীভাবে ঘটল / প্রধান শিক্ষা:**

| দুর্বলতা (প্রতিবেদন অনুযায়ী)                                 | শিক্ষা/নিয়ন্ত্রণ                                                                       |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **দুর্বল নেটওয়ার্ক নিরাপত্তা** (firewall/segmentation ঘাটতি) | **Network segmentation, firewall, DMZ**                                                 |
| **SWIFT সিস্টেমে malware**, লেনদেনের প্রিন্ট/রিপোর্টে বাধা    | **SWIFT Customer Security Programme (CSP)**; message integrity ও reconciliation নজরদারি |
| **সপ্তাহান্ত/ছুটির সুযোগ নেওয়া** (৮ ঘণ্টার সময়ের পার্থক্য)  | **২৪×৭ SOC/monitoring**, ছুটিতেও আলার্ট                                                 |
| **Credential চুরি**                                           | **MFA, Privileged Access Management**                                                   |
| একক-ব্যক্তি নির্ভরতা                                          | **Maker–Checker (Four-eyes), Separation of Duties**                                     |
| দ্রুত প্রতিক্রিয়ার ঘাটতি                                     | **Incident Response plan, নিয়মিত drill (BGD e-GOV CIRT cyber drill)**                  |

**ফলাফল:** ব্যাংকিং খাতে **নিরাপত্তা সচেতনতা ও নিয়ন্ত্রণ-কাঠামো জোরদার** (ICT Security Guideline হালনাগাদ, CIRT, cyber drill)।

## 13.5 বাংলাদেশের Payment System ও নিরাপত্তা

| সিস্টেম                                                            | বর্ণনা                                                                                                  | নিরাপত্তা-প্রসঙ্গ                                                                                                                                 |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RTGS** (Real-Time Gross Settlement)                              | **উচ্চমূল্যের, জরুরি** লেনদেন; **রিয়েল-টাইমে ও আলাদাভাবে (gross)** নিষ্পত্তি; Bangladesh Bank পরিচালিত | **অপরিবর্তনীয় (irrevocable)**, তাই ভুল/জালিয়াতি ঝুঁকিপূর্ণ → শক্ত authentication, **digital signature/PKI, Maker-Checker**, VPN/Partner Network |
| **BEFTN** (Bangladesh Electronic Funds Transfer Network)           | **Batch**-ভিত্তিক **ACH** (Credit ও Debit transfer — বেতন, বিল, ডিভিডেন্ড)                              | Batch file integrity, digital signature, cut-off সময় নিয়ন্ত্রণ                                                                                  |
| **NPSB** (National Payment Switch Bangladesh)                      | **আন্তঃব্যাংক** ATM, POS, ইন্টারনেট ব্যাংকিং ও fund transfer-এর কেন্দ্রীয় **switch**                   | **HSM** (PIN/key), **EMV/tokenization**, **PCI DSS**, fraud monitoring                                                                            |
| **MFS** (Mobile Financial Services) — bKash, Nagad, Rocket ইত্যাদি | মোবাইল-ভিত্তিক আর্থিক সেবা                                                                              | **PIN+OTP (2FA)**, **eKYC (NID)**, SIM-swap ও vishing ঝুঁকি, ট্রান্সপোর্ট এনক্রিপশন                                                               |
| **Partner Network** ✅                                             | Bangladesh Bank ও লাইসেন্সপ্রাপ্ত প্রতিষ্ঠানের মধ্যে **extranet** (২০২৬ guideline)                      | নিরাপদ সংযোগ, compliance                                                                                                                          |
| **Bangla QR, Binimoy** (পরিচিত)                                    | আন্তঃকার্যকর QR/ডিজিটাল পেমেন্ট প্ল্যাটফর্ম                                                             | টোকেনাইজেশন, ডেটা সুরক্ষা                                                                                                                         |

> ⚠️ Payment system-এর অভ্যন্তরীণ প্রযুক্তি-বিবরণ (কোন protocol/ভেন্ডর) আমি নিশ্চিত নই; পরীক্ষার জন্য উপরের **ধারণাগত পার্থক্য** (RTGS = real-time gross, BEFTN = batch ACH, NPSB = interoperable switch) জানাই যথেষ্ট।

| তুলনা     | RTGS                          | BEFTN                     |
| --------- | ----------------------------- | ------------------------- |
| নিষ্পত্তি | **তাৎক্ষণিক, লেনদেন ধরে ধরে** | **ব্যাচ/নির্দিষ্ট সময়ে** |
| মূল্য     | **উচ্চমূল্য**                 | **কম/মাঝারি মূল্য**       |
| ব্যবহার   | বড় আন্তঃব্যাংক/জরুরি         | বেতন, বিল, ডিভিডেন্ড      |

### ⚠️ Exam Traps — Bangladesh Context

- **২০১৮ = ডিজিটাল নিরাপত্তা আইন; ২০২৩ = সাইবার নিরাপত্তা আইন; ২০২৫ = অধ্যাদেশ; ২০২৬ = সাইবার সুরক্ষা আইন।**
- **২০২৫-এর অধ্যাদেশ ২০২৩-এর আইন রহিত করেছে** (২০১৮-এর আইন ২০২৩-এ রহিত)।
- **ICT Act 2006-এ ডিজিটাল স্বাক্ষর ও CCA; ধারা ৫৭ বিতর্কিত।**
- **BGD e-GOV CIRT = BCC-এর অধীনে; FIRST member।**
- **Bangladesh Bank heist = SWIFT; reserve New York Fed-এ।**
- **RTGS = real-time gross; BEFTN = batch।**
- **Bangladesh Bank ICT Security Guideline-এর সর্বশেষ সংস্করণ v4.0 (২০২৩)।**
- নিশ্চিত না হলে আইনের **প্রশ্নে সাল দেখে** উত্তর দাও; সন্দেহে থাকলে negative marking এড়াতে ছেড়ে দেওয়া বুদ্ধিমানের কাজ।

---

# Part 3 Important MCQs

> **মোট ২০টি** | Difficulty: Easy 6 · Medium 8 · Tricky 6 | উত্তর বিতরণ: ক=5, খ=5, গ=5, ঘ=5

### প্রশ্ন ১ _(Easy · Section 9)_

SQL Injection প্রতিরোধের সবচেয়ে কার্যকর পদ্ধতি কোনটি?

- ক) শুধু Client-side JavaScript validation
- খ) Database error-এর বিস্তারিত বার্তা ব্যবহারকারীকে দেখানো
- গ) Parameterized query (Prepared statement) ব্যবহার
- ঘ) Password hash করা

**✅ উত্তর: গ) Parameterized query**
**ব্যাখ্যা:** Parameterized query-তে input কখনো SQL code হিসেবে ব্যাখ্যা হয় না।
**ভুল option:** ক) Client-side validation সহজে bypass হয়; খ) বিস্তারিত error আক্রমণকারীকে সাহায্য করে; ঘ) hashing সংরক্ষিত password রক্ষা করে, SQLi নয়।

---

### প্রশ্ন ২ _(Medium · Section 9)_

**Stored XSS**-এ ক্ষতিকর script কোথায় থাকে?

- ক) Server-এ (database/page-এ) স্থায়ীভাবে সংরক্ষিত, পরবর্তী প্রতিটি দর্শকের কাছে চলে
- খ) শুধু URL-এ, ক্লিক না করলে চলে না
- গ) শুধু browser-এর DOM-এ, server-এ কখনো যায় না
- ঘ) শুধু network packet-এ

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Stored (Persistent) XSS server-এ সংরক্ষিত থাকে, তাই একাধিক victim আক্রান্ত হয়।
**ভুল option:** খ) এটি Reflected XSS; গ) এটি DOM-based XSS; ঘ) অপ্রাসঙ্গিক।

---

### প্রশ্ন ৩ _(Medium · Section 9)_

**CSRF** প্রতিরোধে সবচেয়ে উপযুক্ত কৌশল কোনটি?

- ক) Output encoding
- খ) Parameterized query
- গ) Password-এ salt যোগ
- ঘ) Anti-CSRF token ও SameSite cookie

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Token থাকলে আক্রমণকারী বৈধ অনুরোধ জাল করতে পারে না; SameSite cross-site অনুরোধে cookie পাঠানো বন্ধ করে।
**ভুল option:** ক) এটি XSS-এর প্রতিরোধ; খ) এটি SQLi-র; গ) এটি rainbow table-এর।

---

### প্রশ্ন ৪ _(Easy · Section 9)_

OWASP Top 10:**2025** তালিকায় #১ ঝুঁকি কোনটি?

- ক) Injection
- খ) Broken Access Control
- গ) Cryptographic Failures
- ঘ) Security Misconfiguration

**✅ উত্তর: খ) Broken Access Control**
**ব্যাখ্যা:** ২০২১ ও ২০২৫ উভয় তালিকায় #১ = Broken Access Control (২০২৫-এ SSRF এর সাথে মিলেছে)।
**ভুল option:** ক) ২০১৭-র #১; গ) ২০২১-এ #২, ২০২৫-এ #৪; ঘ) ২০২৫-এ #২।

---

### প্রশ্ন ৫ _(Tricky · Section 9)_

OWASP Top 10:2025-এ **নতুন যুক্ত** দুটি category কোনগুলো?

- ক) Software Supply Chain Failures ও Mishandling of Exceptional Conditions
- খ) Insecure Design ও SSRF
- গ) Injection ও XSS
- ঘ) Cryptographic Failures ও Broken Authentication

**✅ উত্তর: ক)**
**ব্যাখ্যা:** ২০২৫-এ নতুন: A03 Software Supply Chain Failures (পূর্বের Vulnerable & Outdated Components-এর প্রসারিত রূপ) ও A10 Mishandling of Exceptional Conditions।
**ভুল option:** খ) Insecure Design ও SSRF ২০২১-এর নতুন category (ফাঁদ!); গ) Injection/XSS আগে থেকেই ছিল; ঘ) পুরনো category।

---

### প্রশ্ন ৬ _(Easy · Section 10)_

Backup-এর **3-2-1 নিয়ম** কোনটি?

- ক) ৩টি server, ২টি site, ১জন admin
- খ) ৩ কপি ডেটা, ২ ভিন্ন ধরনের media, ১ কপি অফসাইট
- গ) ৩ দিন, ২ সপ্তাহ, ১ মাস সংরক্ষণ
- ঘ) ৩টি পাসওয়ার্ড, ২টি key, ১টি token

**✅ উত্তর: খ)**
**ব্যাখ্যা:** ৩ কপি + ২ media + ১ অফসাইট (আধুনিক রূপ 3-2-1-1-0)।
**ভুল option:** ক), গ), ঘ) নিয়মের ভুল ব্যাখ্যা।

---

### প্রশ্ন ৭ _(Tricky · Section 10)_

রবিবার Full backup, সোম–বৃহস্পতি প্রতিদিন **Differential** backup। শুক্রবার সকালে ডেটা নষ্ট হলে restore-এ কোন সেট লাগবে?

- ক) শুধু বৃহস্পতিবারের differential
- খ) রবিবারের full + সোম থেকে বৃহস্পতি সব differential
- গ) রবিবারের full + শুধু সোমবারের differential
- ঘ) রবিবারের full + বৃহস্পতিবারের differential

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Differential শেষ Full-এর পর সব পরিবর্তন ধারণ করে, তাই Full + **শেষ** differential যথেষ্ট।
**ভুল option:** ক) Full ছাড়া মূল ডেটা নেই; খ) সব differential লাগে না (সবগুলো লাগে Incremental-এ); গ) সোমবারের differential পুরনো।

---

### প্রশ্ন ৮ _(Medium · Section 10)_

কার্ড নম্বরের বদলে **random surrogate মান** ব্যবহার করে আসল মান নিরাপদ vault-এ রেখে PCI DSS scope কমানো যায় — এই কৌশলের নাম কী?

- ক) Hashing
- খ) Base64 encoding
- গ) Tokenization
- ঘ) Compression

**✅ উত্তর: গ) Tokenization**
**ব্যাখ্যা:** Token-এর সাথে আসল মানের গাণিতিক সম্পর্ক নেই; mapping vault-এ থাকে।
**ভুল option:** ক) Hash one-way, বিশ্লেষণযোগ্য ডেটায় সীমিত; খ) Base64 গোপনীয়তা দেয় না; ঘ) Compression নিরাপত্তা-কৌশল নয়।

---

### প্রশ্ন ৯ _(Medium · Section 11)_

**RTO (Recovery Time Objective)** বলতে কী বোঝায়?

- ক) সর্বোচ্চ সহনীয় ডেটা-হারানোর পরিমাণ
- খ) নিয়মিত backup-এর সময়সূচি
- গ) বিপর্যয়ের পর সিস্টেম/সেবা পুনরুদ্ধারের লক্ষ্যমাত্রা সময়
- ঘ) Incident শনাক্ত করার গড় সময়

**✅ উত্তর: গ)**
**ব্যাখ্যা:** RTO = সেবা কত সময়ের মধ্যে ফিরতে হবে; MTD = RTO + WRT।
**ভুল option:** ক) এটি RPO; খ) backup schedule; ঘ) এটি MTTD।

---

### প্রশ্ন ১০ _(Easy · Section 11)_

কোন DR site-এ recovery সবচেয়ে দ্রুত কিন্তু খরচ সবচেয়ে বেশি?

- ক) Hot site
- খ) Warm site
- গ) Cold site
- ঘ) Reciprocal agreement

**✅ উত্তর: ক) Hot site**
**ব্যাখ্যা:** Hot site-এ সরঞ্জাম ও real-time ডেটা প্রস্তুত থাকে।
**ভুল option:** খ) আংশিক প্রস্তুত, মাঝারি; গ) শুধু স্থান, সবচেয়ে ধীর ও সস্তা; ঘ) সস্তা কিন্তু ঝুঁকিপূর্ণ ও ধীর।

---

### প্রশ্ন ১১ _(Medium · Section 11)_

GDPR অনুযায়ী personal data breach হলে সাধারণত তত্ত্বাবধায়ক কর্তৃপক্ষকে কত সময়ের মধ্যে জানাতে হয়?

- ক) ২৪ ঘণ্টা
- খ) ৭২ ঘণ্টা
- গ) ৭ দিন
- ঘ) ৩০ দিন

**✅ উত্তর: খ) ৭২ ঘণ্টা**
**ব্যাখ্যা:** Breach সম্পর্কে অবগত হওয়ার পর সম্ভব হলে ৭২ ঘণ্টার মধ্যে।
**ভুল option:** ক), গ), ঘ) GDPR-এ নির্ধারিত সময় নয়।

---

### প্রশ্ন ১২ _(Tricky · Section 11)_

**NIST CSF 2.0** (২০২৪) সম্পর্কে কোনটি সঠিক?

- ক) ৫টি function; Identify নতুন
- খ) ৪টি function; Respond নতুন
- গ) ৫টি function; Govern নতুন
- ঘ) ৬টি function; Govern নতুন যুক্ত

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** CSF 2.0 = Govern, Identify, Protect, Detect, Respond, Recover (৬টি)।
**ভুল option:** ক), গ) ৫টি ছিল CSF 1.1-এ; খ) সংখ্যা ও নতুন function ভুল।

---

### প্রশ্ন ১৩ _(Easy · Section 11)_

**ISO/IEC 27001** কী বিষয়ক standard?

- ক) Business continuity
- খ) Card payment security
- গ) Data privacy law
- ঘ) Information Security Management System (ISMS)

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** ISO 27001 = ISMS-এর requirement standard (certifiable)।
**ভুল option:** ক) ISO 22301; খ) PCI DSS; গ) GDPR (আইন)/ISO 27701 (privacy extension)।

---

### প্রশ্ন ১৪ _(Medium · Section 12)_

Tester-কে লক্ষ্য সিস্টেম সম্পর্কে **কোনো পূর্বজ্ঞান না দিয়ে** করা penetration test কোনটি?

- ক) White box
- খ) Black box
- গ) Grey box
- ঘ) Crystal box

**✅ উত্তর: খ) Black box**
**ব্যাখ্যা:** Black box বাইরের আক্রমণকারীর মতো, কিছু জানা ছাড়া।
**ভুল option:** ক) পূর্ণ জ্ঞান; গ) আংশিক জ্ঞান; ঘ) White box-এর অন্য নাম।

---

### প্রশ্ন ১৫ _(Tricky · Section 12)_

Digital forensics-এ **Order of Volatility** অনুযায়ী কোন ডেটা **সবার আগে** সংগ্রহ করতে হবে?

- ক) CPU register/cache ও RAM-এর মতো volatile data
- খ) Hard disk-এর ফাইল
- গ) Backup tape
- ঘ) Network topology-র নথি

**✅ উত্তর: ক)**
**ব্যাখ্যা:** সবচেয়ে উদ্বায়ী (power বন্ধে হারায়) ডেটা আগে সংগ্রহ করতে হয়।
**ভুল option:** খ) non-volatile, পরে; গ) archival, সবচেয়ে স্থিতিশীল; ঘ) physical config, কম উদ্বায়ী।

---

### প্রশ্ন ১৬ _(Medium · Section 12)_

**Vulnerability Assessment** ও **Penetration Test**-এর পার্থক্য কোনটি?

- ক) দুটিই সম্পূর্ণ একই
- খ) VA দুর্বলতা exploit করে, Pen test করে না
- গ) VA দুর্বলতা শনাক্ত ও তালিকাভুক্ত করে, Pen test সেগুলো exploit করে প্রকৃত প্রভাব প্রমাণ করে
- ঘ) Pen test শুধু স্বয়ংক্রিয় tool দিয়ে হয়

**✅ উত্তর: গ)**
**ব্যাখ্যা:** VA = বিস্তৃত, সাধারণত automated, exploit নয়; Pen test = গভীর, exploit সহ।
**ভুল option:** ক) আলাদা; খ) উল্টো; ঘ) Pen test-এ ম্যানুয়াল কাজ গুরুত্বপূর্ণ।

---

### প্রশ্ন ১৭ _(Medium · Section 13)_

**BGD e-GOV CIRT** কোন প্রতিষ্ঠানের অধীনে পরিচালিত?

- ক) Bangladesh Computer Council (BCC)
- খ) Bangladesh Bank
- গ) BTRC
- ঘ) National Board of Revenue

**✅ উত্তর: ক) BCC**
**ব্যাখ্যা:** BGD e-GOV CIRT BCC-র অধীনে (ICT Division), জাতীয় CERT।
**ভুল option:** খ) Bangladesh Bank-এর নিজস্ব ICT বিভাগ আছে, কিন্তু CIRT নয়; গ) টেলিকম নিয়ন্ত্রক; ঘ) রাজস্ব কর্তৃপক্ষ।

---

### প্রশ্ন ১৮ _(Tricky · Section 13)_

**Digital Security Act, 2018** কোন আইন দ্বারা রহিত হয়েছিল?

- ক) ICT Act, 2006
- খ) Cyber Security Ordinance, 2025
- গ) Telecommunications Act, 2001
- ঘ) Cyber Security Act, 2023

**✅ উত্তর: ঘ) Cyber Security Act, 2023**
**ব্যাখ্যা:** ২০২৩-এ সাইবার নিরাপত্তা আইন DSA 2018-কে রহিত করে। (পরে ২০২৫-এর অধ্যাদেশ আবার ২০২৩-এর আইন রহিত করে।)
**ভুল option:** ক) ICT Act ২০০৬ আগের; খ) ২০২৫-এর অধ্যাদেশ রহিত করেছে ২০২৩-এর আইন, ২০১৮-এর নয়; গ) সম্পর্কহীন।

---

### প্রশ্ন ১৯ _(Tricky · Section 13)_

২০২৫ সালের মে-তে জারি **Cyber Security Ordinance, 2025** কোন আইন রহিত করেছে?

- ক) Digital Security Act, 2018
- খ) Cyber Security Act, 2023
- গ) ICT Act, 2006
- ঘ) Telecommunications Act, 2001

**✅ উত্তর: খ) Cyber Security Act, 2023**
**ব্যাখ্যা:** অধ্যাদেশটি (২১ মে ২০২৫) ২০২৩-এর আইন রহিত করে; পরে ২০২৬ সালে সংসদে আইন হিসেবে পুনঃপ্রণীত।
**ভুল option:** ক) ২০২৩-এ আগেই রহিত; গ) ICT Act-এর কিছু ধারা ২০১৮-তে রহিত, আইন নিজে এখনও বিদ্যমান; ঘ) সম্পর্কহীন।

---

### প্রশ্ন ২০ _(Easy · Section 13)_

২০১৬ সালের Bangladesh Bank reserve heist-এ কোন আন্তর্জাতিক messaging system ব্যবহার করে জাল payment instruction পাঠানো হয়েছিল?

- ক) NPSB
- খ) BEFTN
- গ) SWIFT
- ঘ) RTGS

**✅ উত্তর: গ) SWIFT**
**ব্যাখ্যা:** জাল SWIFT বার্তার মাধ্যমে New York Fed-এর অ্যাকাউন্ট থেকে অর্থ সরানোর চেষ্টা হয়।
**ভুল option:** ক), খ), ঘ) Bangladesh-এর অভ্যন্তরীণ payment ব্যবস্থা, আন্তর্জাতিক messaging নয়।

---

## ✅ উত্তরমালা (Quick Key)

| ১   | ২   | ৩   | ৪   | ৫   | ৬   | ৭   | ৮   | ৯   | ১০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| গ   | ক   | ঘ   | খ   | ক   | খ   | ঘ   | গ   | গ   | ক   |

| ১১  | ১২  | ১৩  | ১৪  | ১৫  | ১৬  | ১৭  | ১৮  | ১৯  | ২০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| খ   | ঘ   | ঘ   | খ   | ক   | গ   | ক   | ঘ   | খ   | গ   |

---

# Part 3 Quick Revision

## 🧠 এক লাইনের পার্থক্য

| তুলনা                             | সারকথা                                                     |
| --------------------------------- | ---------------------------------------------------------- |
| SQLi vs XSS                       | **Server database** vs **Victim browser**                  |
| XSS vs CSRF                       | **Script চালায়** vs **জাল অনুরোধ পাঠায়**                 |
| Stored vs Reflected XSS           | **Server-এ থাকে** vs **URL/request-এ**                     |
| HttpOnly vs SameSite              | **XSS থেকে cookie চুরি রোধ** vs **CSRF রোধ**               |
| Allow-list vs Deny-list           | **নিরাপদ** vs **দুর্বল**                                   |
| SAST vs DAST                      | **Source code (static)** vs **চলন্ত app (dynamic)**        |
| Tokenization vs Encryption        | **Vault, গাণিতিক সম্পর্ক নেই** vs **Key দিয়ে ফেরত**       |
| Pseudonymization vs Anonymization | **ফেরত সম্ভব (personal data)** vs **অপরিবর্তনীয়**         |
| Incremental vs Differential       | **শেষ যেকোনো backup-এর পর** vs **শেষ Full-এর পর**          |
| RTO vs RPO                        | **সময় (service ফেরা)** vs **ডেটা (কতটুকু হারানো সহনীয়)** |
| BCP vs DRP                        | **পুরো ব্যবসা** vs **শুধু IT**                             |
| Hot vs Cold site                  | **দ্রুত/ব্যয়বহুল** vs **ধীর/সস্তা**                       |
| ISO 27001 vs 27002                | **Requirement (certifiable)** vs **Guideline**             |
| NIST vs SANS IR                   | **৪ ধাপ** vs **৬ ধাপ (PICERL)**                            |
| VA vs Pen test                    | **শনাক্ত** vs **Exploit করে প্রমাণ**                       |
| Black vs White box                | **জ্ঞান নেই** vs **পূর্ণ জ্ঞান**                           |
| Owner vs Custodian                | **শ্রেণি নির্ধারণ** vs **বাস্তবায়ন**                      |
| RTGS vs BEFTN                     | **Real-time gross, উচ্চমূল্য** vs **Batch ACH**            |

## 🎯 Memory Tricks

- **OWASP 2025 ক্রম:** ১. Access Control ২. Misconfiguration ৩. Supply Chain ৪. Crypto ৫. Injection ৬. Insecure Design ৭. Authentication ৮. Integrity ৯. Logging ১০. Exceptional Conditions।
- **PICERL** = Preparation, Identification, Containment, Eradication, Recovery, Lessons learned।
- **STRIDE** = Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation।
- **MTD = RTO + WRT।**
- **Hot = Hurry (দ্রুত), Cold = Cheap।**
- **Cyber Kill Chain (৭):** Recon → Weaponize → Deliver → Exploit → Install → C2 → Actions।
- **Chain of custody = "কে, কখন, কোথায়, কেন"** — ছেদ পড়লে প্রমাণ দুর্বল।
- **আইনের ক্রম:** ICT ২০০৬ → DSA ২০১৮ → CSA ২০২৩ → Ordinance ২০২৫ → Act ২০২৬।
- **GDPR:** ৭২ ঘণ্টা, €২০M/৪%, ৭ নীতি।

## 🔢 সংখ্যা Cheat-sheet

| বিষয়                                  | মান                                                 |
| -------------------------------------- | --------------------------------------------------- |
| OWASP Top 10:2025 নতুন category        | **২টি** (Supply Chain, Exceptional Conditions)      |
| ISO 27001:2022 Annex A                 | **৯৩ control, ৪ theme** (৩৭/৮/১৪/৩৪)                |
| ISO 27001:2013 Annex A                 | **১১৪ control, ১৪ domain**                          |
| NIST CSF 2.0                           | **৬ function** (Govern নতুন)                        |
| PCI DSS                                | **১২ requirement, ৬ goal**, v4.0.1                  |
| GDPR breach নোটিফিকেশন                 | **৭২ ঘণ্টা**                                        |
| GDPR সর্বোচ্চ জরিমানা                  | **€২০M / ৪%**                                       |
| Tier III / Tier IV uptime              | **99.982% / 99.995%**                               |
| Backup নিয়ম                           | **3-2-1**                                           |
| Bangladesh Bank ICT Security Guideline | v1 (২০০৫) → v2 (২০১০) → v3 (২০১৫) → **v4 (২০২৩)**   |
| Cyber Security Ordinance জারি          | **২১ মে ২০২৫**                                      |
| Cyber Security Act 2026 পাস            | **১০ এপ্রিল ২০২৬** (সংবাদ অনুযায়ী)                 |
| FIRST সদস্যপদ (BGD e-GOV CIRT)         | **২২ মে ২০১৬**                                      |
| Bangladesh Bank heist                  | **ফেব্রুয়ারি ২০১৬**, প্রায় **$৮১M** (Philippines) |

---

# 🏁 পুরো Chapter-এর Master Checklist (Part 1 + 2 + 3)

**Foundation ও Threats (Part 1)**

- [ ] CIA, DAD, AAA, Risk formula (ALE) ও Risk treatment
- [ ] Virus/Worm/Trojan, Ransomware, Rootkit, Botnet
- [ ] Phishing-এর ধরন (Smishing, Vishing, Whaling, Pharming)
- [ ] DoS/DDoS (SYN, Smurf, Ping of Death), MITM, ARP poisoning
- [ ] Caesar, Vigenère, OTP, Rail Fence calculation; Kerckhoffs

**Cryptography ও Protocols (Part 2)**

- [ ] DES/3DES/AES সংখ্যা; ECB/CBC/CTR/GCM
- [ ] RSA ও Diffie-Hellman calculation
- [ ] Hash (MD5/SHA), Digital signature, HMAC, PKI (CRL/OCSP)
- [ ] TLS 1.3, IPsec (AH/ESP), SSH, port তালিকা
- [ ] MFA, Biometric (FAR/FRR/EER), Kerberos, OAuth/OIDC/SAML
- [ ] DAC/MAC/RBAC/ABAC; BLP/Biba; Firewall, IDS/IPS, DMZ, WAF, SIEM

**Secure Programming ও Data (Part 3)**

- [ ] SQLi/XSS/CSRF/Buffer overflow ও প্রতিরোধ
- [ ] OWASP Top 10 (২০১৭/২০২১/২০২৫ পার্থক্য)
- [ ] Encryption at rest/transit, key lifecycle, HSM, Tokenization, DLP
- [ ] Backup (Full/Incr/Diff, 3-2-1), RTO/RPO/MTD, Hot/Warm/Cold site
- [ ] ISO 27001, NIST CSF 2.0, PCI DSS, GDPR
- [ ] IR (NIST ৪, SANS ৬), Pen test (Black/White/Grey), Forensics (chain of custody, order of volatility)
- [ ] বাংলাদেশের আইনের ক্রম, BGD e-GOV CIRT, NCSA, Bangladesh Bank ICT Guideline v4.0, RTGS/BEFTN/NPSB/MFS

---

> 📌 **সমাপ্তি:** তিনটি Part মিলিয়ে মোট **৬০টি MCQ**। ভুল হওয়া প্রশ্নগুলোর "Trap" অংশ আবার পড়ো। চাইলে আমি এই Chapter থেকে **Mixed Mock Test (৫০ প্রশ্ন, Negative marking সহ)** বা **ছোট Flashcard/Revision Sheet** বানিয়ে দিতে পারি।
