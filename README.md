# WEEK_4-MILESTONE-PENETRATION-TESTING-AND-PROJECT-WRITING
# 🏥 Web App Penetration Test — Mediroza Hospital (Week 4)

**SQL injection, authenticated data access, and offline password cracking against an assigned training target** 🧪🔑

**By SasTech** 🚀

![SQLi](https://img.shields.io/badge/SQL%20Injection-Auth%20Bypass-black?logo=hackaday&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94?logo=kalilinux&logoColor=white)
![John the Ripper](https://img.shields.io/badge/John%20the%20Ripper-Password%20Cracking-DC382D)
![Networkwalks](https://img.shields.io/badge/Networkwalks-Academy-2D2D2D)
![Status](https://img.shields.io/badge/Status-Week%204%20Completed-brightgreen)
![SasTech](https://img.shields.io/badge/By-SasTech-orange)

---

## 👤 Author

**ABDUL SAMED SEIDU**
Cybersecurity Professional

🔗 LinkedIn: [linkedin.com/in/abdul-samed-seidu-44678635a](https://www.linkedin.com/in/abdul-samed-seidu-44678635a/)

---

## ⚠️ Disclaimer

Every activity in this repository was performed only against `medirozahospital.com`, an **assigned training target** provided by Networkwalks Academy for Week 4 of this internship — not a real, independently-operated organization. All patient records, staff names, salary figures, and shareholder details referenced here are **synthetic data seeded into the lab environment** for students to discover; they do not belong to real people.

This repository is a learning log, not an invitation to attack anyone else's systems. Testing any website, account, or file you do not own or are not explicitly authorized to test is illegal in most countries, regardless of intent. The author, Networkwalks, and anyone else referenced here are not responsible for misuse of this information.

---

## 🎯 Project Milestones — Week 4

| Milestone | Title | Description |
|---|---|---|
| **M1** | Initial Access | Attack the assigned training site and retrieve 3 password-protected patient-record PDF files from the application. |
| **M2** | Data Extraction | Extract the hash from each retrieved PDF's file-level password protection. |
| **M3** | Attack (Cracking) | Crack the recovered hashes to remove the password protection on all 3 files, and locate the lab's staff/shareholder data export. |
| **M4** | Pentest Report | Write up every finding — initial access, data exposure, and cracking — as a professional, client-style penetration testing report. |

---

## 📌 Overview

This repository documents Week 4 of my internship: a full mini web-application penetration test against the assigned lab target, covering reconnaissance, exploitation, data extraction, offline cracking, and professional reporting. Over the week I:

- Enumerated the target with `whois`, `nmap`, `dnsrecon`, `subfinder`/`findomain`, `gobuster`, and `nikto`.
- Identified and exploited a SQL injection vulnerability in the login form to bypass authentication.
- Used the resulting access to retrieve password-protected PDF records from the application.
- Extracted and cracked the file-level password protecting those PDFs using `pdf2john` and John the Ripper.
- Located a staff/shareholder data export within the same environment as a secondary objective.
- Wrote up every finding in a client-style penetration testing report, including severity ratings and remediation guidance.

The goal of this repo is to document the methodology clearly enough that someone new to web app pentesting can follow the same workflow on their **own** authorized lab targets.

---

## 🧰 Tools Used

| Tool | Type | Purpose |
|---|---|---|
| `whois`, `nslookup`, `dnsrecon` | CLI | Domain, DNS, and mail-security record reconnaissance |
| `nmap` | CLI | Port and service enumeration |
| `whatweb`, `wafw00f` | CLI | Technology fingerprinting and WAF detection |
| `subfinder`, `findomain` | CLI | Subdomain enumeration (cross-checked across two tools) |
| `gobuster` | CLI | Directory/file brute-forcing |
| `nikto` | CLI | Automated web vulnerability scanning |
| Manual SQL injection testing | Manual | Authentication-bypass payload against the login form |
| `pdf2john` + John the Ripper | CLI (Kali, JtR suite) | Converts a protected PDF into a crackable hash and runs a dictionary attack against it |
| Custom wordlists | Text file | Dictionary source for the cracking stage |

---

## 🧠 Key Concepts Learned

### 1. SQL injection as an authentication bypass
When user input is concatenated directly into a SQL query instead of being parameterized, a crafted input (e.g. a boolean-logic payload in the username/password field) can change the query's logic so it always evaluates true — returning a valid session without a real credential. This is a different impact than injection used purely to dump a database: here it defeats the login gate itself.

### 2. Why directory/service enumeration matters before exploitation
Running `gobuster` and `nikto` against the target first builds the map of what's actually reachable (admin panels, backup folders, mail services) so exploitation is targeted rather than guesswork — and surfaces lower-severity issues (missing headers, exposed control panels) that belong in the report alongside the headline finding.

### 3. Hash extraction and dictionary attacks (carried over from Week 3)
A password-protected file's password is never stored directly — cracking tools attack an extracted hash of it. `pdf2john` converts a protected PDF into John the Ripper's hash format; JtR then hashes each candidate from a wordlist and compares it to the target hash until one matches. Weak, reused, or short passwords fall quickly; this stage practically demonstrates why file-level passwords are a weak control compared to proper encryption at rest.

### 4. Professional reporting
A finding is only as useful as its write-up: severity rating, evidence, business risk, and a concrete remediation step. A good report also separates confirmed findings from likely scanner false positives (e.g. a flood of unrelated signature matches caused by a server returning HTTP 200 for nonexistent paths) rather than reporting everything a tool outputs at face value.

---

## 🪜 Step-by-Step: Methodology

### A. Reconnaissance
```bash
whois medirozahospital.com
nslookup medirozahospital.com
dnsrecon -d medirozahospital.com
nmap -sV medirozahospital.com
whatweb https://medirozahospital.com
wafw00f https://medirozahospital.com
subfinder -d medirozahospital.com
findomain -t medirozahospital.com
```

### B. Enumeration
```bash
gobuster dir -u https://medirozahospital.com -w /usr/share/wordlists/dirb/common.txt
nikto -h https://medirozahospital.com
```

### C. Exploitation — SQL injection / authentication bypass
1. Tested the login form's credential field with boolean-based SQL injection payloads.
2. A crafted payload returned an authenticated session without valid credentials.
3. Used the resulting access to reach the application's records area and retrieve protected PDF files.

### D. Data extraction & cracking
```bash
# Convert the protected PDF into a crackable hash
pdf2john.pl protected.pdf > pdf_hash.txt

# Run John the Ripper with a wordlist against the hash
john --wordlist=my_wordlist.txt pdf_hash.txt

# Show the cracked password once found
john --show pdf_hash.txt
```

### E. Reporting
Documented every finding (critical through informational) in a single client-style report: severity table, evidence per finding, business risk, and remediation steps — see `report/`.

---

## 🏁 Results

| # | Finding | Severity | Result |
|---|---|---|---|
| 1 | SQL injection in login form | Critical | ✅ Authentication bypassed; protected records reached |
| 2 | File-level PDF password | Critical (chained) | ✅ Cracked via `pdf2john` + John the Ripper |
| 3 | Directory indexing on `/old/`, `/patient/`, `/staff/` | High | ✅ Confirmed via Nikto + gobuster |
| 4 | Exposed admin/webmail panels, weak DMARC, cleartext mail ports | Medium | ✅ Confirmed |
| 5 | Missing security headers, exposed `/wp-admin/`, legacy CGI paths | Low | ✅ Confirmed |
| 6 | Staff/shareholder data export reachable | Info (lab objective) | ✅ Located |

See `screenshots/` for evidence of each stage, and `report/` for the full write-up.

---

## 📸 Evidence

| Screenshot | Description |
|---|---|
| `01-sqli-login-auth-bypass.png` | SQL injection payload (`admin'--`) entered in the login form, bypassing authentication |
| `02-patient-portal-reports-list.png` | Post-bypass: the patient portal's report list, showing all 3 encrypted lab-report PDFs available for download |
| `03-exiftool-pdf-encryption-info.png` | `exiftool` output on a retrieved PDF, confirming Standard V2.3 128-bit encryption and that it's password protected |
| `04-qpdf-strings-pdf-metadata.png` | `qpdf --show-encryption` and `strings` output on the same PDF, showing encryption parameters and raw metadata |
| `05-patient1-password-cracked.png` | File password for patient report #1 recovered via dictionary attack |
| `06-patient1-report-unlocked.png` | Patient report #1 opened after the password was cracked |
| `07-patient2-password-cracked.png` | File password for patient report #2 recovered via dictionary attack |
| `08-patient2-report-unlocked.png` | Patient report #2 opened after the password was cracked |
| `09-patient3-john-cracked.png` | `pdf2john` + John the Ripper (rockyou.txt) cracking the password for patient report #3 |
| `10-patient3-report-unlocked.png` | Patient report #3 opened after the password was cracked |

---

## 💡 Key Takeaways

- Unparameterized SQL queries in a login form can bypass authentication entirely, not just leak data — a more severe impact than injection used only to read a database.
- A file-level password is a weak control once an attacker already has the file; it should never be the only thing standing between an attacker and sensitive records.
- Enumeration before exploitation produces a fuller, more defensible report, and helps separate real findings from scanner noise.
- A professional report ranks findings by actual risk and gives remediation that's specific enough to act on — not just a list of what a tool printed.

---

## 📂 Repository Structure

```
.
├── README.md
├── report/
│   └── Mediroza_Hospital_Pentest_Report.pdf
│   └── Mediroza_Staff_and_Shareholders.xlsx
└── screenshots/
    ├── 01-sqli-login-auth-bypass.png
    ├── 02-patient-portal-reports-list.png
    ├── 03-exiftool-pdf-encryption-info.png
    ├── 04-qpdf-strings-pdf-metadata.png
    ├── 05-patient1-password-cracked.png
    ├── 06-patient1-report-unlocked.png
    ├── 07-patient2-password-cracked.png
    ├── 08-patient2-report-unlocked.png
    ├── 09-patient3-john-cracked.png
    └── 10-patient3-report-unlocked.png
```

*(The employee/shareholder spreadsheet is lab-internal working material rather than a reporting deliverable — I'd keep it out of the public repo and reference its existence/finding in the report instead, the way F-09's underlying data is handled there.)*

---

