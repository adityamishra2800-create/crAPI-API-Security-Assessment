# 🔐 crAPI API Security Assessment

A manual API penetration test of **OWASP crAPI** (Completely Ridiculous API) — an intentionally vulnerable application built to demonstrate real-world API security flaws. This assessment was performed in an isolated local lab environment, following a structured methodology aligned with the **OWASP API Security Top 10**.

---

## 📋 Overview

| | |
|---|---|
| **Target Application** | OWASP crAPI (local Docker deployment) |
| **Testing Type** | Manual, Black-box / Gray-box |
| **Tools Used** | Burp Suite Community Edition, Docker, Kali Linux |
| **Methodology** | OWASP API Security Top 10 |
| **Report** | [📄 Full VAPT Report (PDF)](crAPI_API_Security_Assessment_Report.pdf) |

---

## 🎯 Key Findings

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | Broken Object Level Authorization (BOLA) — Vehicle Location Endpoint | 🔴 High | Vulnerable |
| 2 | Broken Object Level Authorization (BOLA) — Mechanic Report Endpoint (Sequential ID Enumeration) | 🔴 High | Vulnerable |
| 3 | Lack of Rate Limiting — Contact Mechanic Endpoint | 🟠 Medium | Vulnerable |
| 4 | Mass Assignment — Role Field via Phone Number Change | 🟡 Medium | Tested, Not Vulnerable |
| 5 | Mass Assignment — Role Field via Signup | 🟡 Medium | Tested, Not Vulnerable |
| 6 | Excessive Data Exposure — Available Credit Field | 🟢 Low | Tested, Not Vulnerable |

---

## 🛠️ Methodology

1. **Reconnaissance** — Mapped API endpoints by interacting with the application's core features while intercepting traffic via Burp Suite.
2. **Authorization Testing** — Compared responses across two separate test accounts to identify BOLA vulnerabilities.
3. **Input Manipulation** — Injected unauthorized fields (e.g., `role`) into requests to test for Mass Assignment.
4. **Resource Consumption Testing** — Sent repeated requests to assess rate-limiting controls.
5. **Data Exposure Review** — Analyzed API responses for fields not reflected in the UI.

---

## 📂 Repository Structure

```
├── crAPI_Security_Assessment_Report.pdf   # Full detailed report
├── screenshots/                           # Proof-of-concept evidence for each finding
└── README.md
```

---

## ⚠️ Disclaimer

All testing was conducted exclusively against a **local, isolated instance** of OWASP crAPI, an application intentionally designed to be vulnerable for educational and security training purposes. No external or production systems were accessed.

---

## 👤 Author

**Aditya Mishra**
Cybersecurity Student | Aspiring Penetration Tester
[LinkedIn](#) • [Freelancer.com](#)
