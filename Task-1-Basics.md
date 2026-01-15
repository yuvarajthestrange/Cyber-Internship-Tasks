
---

# Cybersecurity Architecture & Threat Landscape Analysis

**Intern Name:** [Cyber Security Internship]
**Date:** [15 January 2026]
**Task ID:** Task 1 - Fundamentals & Attack Surface Mapping

---

## 1. The Core Framework: Deep Dive into the CIA Triad

The CIA Triad is the "North Star" of information security. Every security control, policy, or software patch is implemented to preserve one of these three pillars.

### **A. Confidentiality (The Privacy Pillar)**

Confidentiality ensures that sensitive information is not disclosed to unauthorized individuals, entities, or processes. It is about **access control** and **secrecy**.

* **Key Concepts:**
* **Data Encryption:** Transforming readable data (plaintext) into unreadable data (ciphertext). We secure **Data in Transit** (moving over the internet) using **TLS 1.3** and **Data at Rest** (on a hard drive) using **AES-256**.
* **Least Privilege Principle:** Users should only have the bare minimum access necessary to perform their job.


* **Real-World Example (Banking):** When you log into a banking app, the bank uses **Multi-Factor Authentication (MFA)** (a password + an OTP). This ensures that even if a hacker steals your password (a breach of confidentiality), they cannot access the account without the second factor.
* **Consequence of Failure:** Identity theft, corporate espionage, and regulatory fines (e.g., GDPR violations).

### **B. Integrity (The Trust Pillar)**

Integrity involves maintaining the consistency, accuracy, and trustworthiness of data over its entire lifecycle. Data must not be changed in transit or altered by unauthorized people.

* **Key Concepts:**
* **Hashing:** Creating a unique "digital fingerprint" of a file (e.g., SHA-256). If even one bit of the file changes, the fingerprint changes completely.
* **Version Control:** Systems like Git track every change made to code, ensuring no malicious code is injected without a record.


* **Real-World Example (Healthcare):** A doctor prescribes 10mg of medication. If a hacker intercepts that data and changes it to 100mg, the integrity is compromised, leading to life-threatening consequences. Digital signatures prevent this by validating the sender's identity and the message content.
* **Consequence of Failure:** Financial fraud, corrupted databases, and loss of reputation.

### **C. Availability (The Uptime Pillar)**

Availability ensures that information and resources are accessible to authorized users when needed. Security is useless if the system is down.

* **Key Concepts:**
* **Redundancy:** Having backup servers. If Server A fails, Server B takes over immediately (Failover).
* **DDoS Mitigation:** Using services like Cloudflare to absorb massive traffic spikes intended to crash a site.


* **Real-World Example (E-Commerce):** During a "Big Billion Day" sale, Amazon expects millions of users. If their servers crash due to traffic (or an attack), they lose millions of dollars per minute. They use **Load Balancers** to distribute traffic evenly across thousands of servers to ensure availability.
* **Consequence of Failure:** Business downtime, revenue loss, and customer dissatisfaction.

---

## 2. Threat Actor Classification (Who is attacking?)

Understanding the enemy is crucial. We categorize them based on **motivation** and **capability**.

### **1. Script Kiddies (The Opportunists)**

* **Profile:** Unskilled individuals who use existing scripts or hacking tools written by others.
* **Motivation:** Thrill-seeking, curiosity, bragging rights, or minor vandalism.
* **TTPs (Tactics):** They scan the internet for known, easy vulnerabilities (e.g., unpatched Windows XP systems) using automated tools.
* **Risk:** Low individually, but dangerous in high numbers due to the "noise" they create.

### **2. Insiders (The Trusted Threat)**

* **Profile:** Current or former employees, contractors, or business partners with legitimate access.
* **Motivation:** Disgruntlement (revenge for being fired), financial gain (bribed by competitors), or simple negligence (clicking a phishing link).
* **TTPs:** Abuse of privileged access. They don't need to "hack" the firewall; they are already behind it.
* **Risk:** **High.** Hardest to detect because their activity looks like normal work traffic.

### **3. Hacktivists (The Ideologues)**

* **Profile:** Groups like *Anonymous* or *Killnet*.
* **Motivation:** Political, social, or religious causes. They want to send a message, not necessarily steal money.
* **TTPs:** Website defacement (changing the homepage to a protest message), DDoS attacks to silence organizations, and "Doxing" (leaking private info of public figures).
* **Risk:** Medium to High (Reputational damage).

### **4. Nation State Actors (The APTs)**

* **Profile:** Government-funded cyber warfare units (e.g., APT28, Lazarus Group).
* **Motivation:** Espionage, intellectual property theft, sabotaging critical infrastructure (power grids, nuclear plants).
* **TTPs:** Advanced Persistent Threats (APTs). They use **Zero-Day Exploits** (unknown vulnerabilities) and can remain hidden in a network for years exfiltrating data.
* **Risk:** **Critical.** Threat to National Security.

---

## 3. Attack Surface Mapping

The **Attack Surface** is the sum of all "doors and windows" an attacker can try to open.

1. **Network Attack Surface:**
* **Components:** Routers, firewalls, switches, Wi-Fi.
* **Risks:** Open ports (leaving Port 3389 RDP open to the world), weak Wi-Fi passwords (WEP/WPA), unpatched firmware.


2. **Software/Application Attack Surface:**
* **Components:** Web apps, mobile apps, operating systems.
* **Risks:** Coding errors allowing SQL Injection, Cross-Site Scripting (XSS), or buffer overflows.


3. **Human Attack Surface (Social Engineering):**
* **Components:** Employees, vendors, customers.
* **Risks:** Humans are often the "weakest link." Attackers exploit trust via Phishing emails, Vishing (voice phishing), or physical tailgating (following someone into a secure building).



---

## 4. The Significance of OWASP Top 10

The **Open Web Application Security Project (OWASP)** Top 10 is a standard awareness document for developers and web application security. It represents the most critical security risks to web applications.

**Why is it Critical?**
It provides a prioritized list. Organizations cannot fix every bug instantly. The OWASP Top 10 tells them: *"Fix these first, because these are how 90% of breaches happen."*

**Key Examples from the List:**

1. **Broken Access Control:** Users acting outside of their intended permissions (e.g., a standard user accessing `admin/dashboard`).
2. **Cryptographic Failures:** Storing passwords in plain text or using weak encryption.
3. **Injection:** Sending hostile data to an interpreter (SQL Injection).

---

## 5. Daily Application Threat Analysis

| Application | Attack Surface Components | Potential Vulnerabilities & Attacks |
| --- | --- | --- |
| **Email (Gmail/Outlook)** | Attachments, Links, Login Page | **Phishing:** Deceptive emails mimicking legitimate companies to steal credentials.<br>

<br>**Malware:** Attachments (.exe, .pdf with macros) that install ransomware. |
| **WhatsApp** | Media Handling, Chat Backup, Endpoint (The Phone) | **Pegasus Spyware:** Zero-click exploits that infect the phone via a call.<br>

<br>**Backup Theft:** While chats are encrypted (E2EE), backups stored on Drive/iCloud may not be. |
| **Banking Apps** | API Endpoints, Authentication Screens | **Man-in-the-Middle (MitM):** Attackers intercepting data on public Wi-Fi.<br>

<br>**Overlay Attacks:** Malware creates a fake login window over the real banking app to capture the PIN. |

---

## 6. Data Flow & Vulnerability Injection Map

Understanding the journey of a data packet reveals where security controls must be placed.

### **The Flow: User → Application → Server → Database**

1. **User Layer (The Browser/Device)**
* *Action:* User types "password123" into the login box.
* *Vulnerability:* **Keyloggers** (malware recording keystrokes) or **Shoulder Surfing**.


2. **Transmission Layer (The Internet)**
* *Action:* Data travels via Wi-Fi/ISP to the server.
* *Vulnerability:* **Sniffing/MitM Attacks.** If the data is sent via HTTP (port 80) instead of HTTPS (port 443), anyone on the network can read it in plain text.


3. **Application Layer (The Web Server)**
* *Action:* The server processes the request logic.
* *Vulnerability:* **Cross-Site Scripting (XSS).** The server might accept malicious scripts from a hacker and serve them to other users.


4. **Storage Layer (The Database)**
* *Action:* The server queries the database: `SELECT * FROM users WHERE user='admin'`.
* *Vulnerability:* **SQL Injection.** An attacker inputs specific characters to trick the database into dumping the entire user table.



---








