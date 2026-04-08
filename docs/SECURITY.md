# 🛡️ Security Policy (3DMS)

<img src="../assets/logo.png" alt="3DMS Logo" width="200">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![PHP Version](https://img.shields.io/badge/php-%3E%3D%208.2-8892bf.svg)](https://www.php.net/)
[![Laravel Version](https://img.shields.io/badge/laravel-%3E%3D%2011.x-ff2d20.svg)](https://laravel.com/)
[![Next.js Version](https://img.shields.io/badge/next.js-%3E%3D%2015.x-black.svg)](https://nextjs.org/)

> **Integrity and Reliability are at the core of the 3D Management System.** We are committed to ensuring the safety of your 3D assets, customer data, and manufacturing workflows.

---

## 🚀 Supported Versions

The following versions of **3DMS** are currently being supported with security updates:

| Version | Supported | Notes |
| :--- | :---: | :--- |
| **1.x** | ✅ | Current Stable Release (Active) |
| **0.x** | ❌ | EOL (End of Life) |

---

## ⚡ Reporting a Vulnerability

We strongly encourage researchers and users to report any potential security issues. Your contributions help make the 3D printing ecosystem safer for everyone.

### Reporting Channels
Please do **not** open a public GitHub issue for security vulnerabilities. Instead, send a detailed report to:

📧 **[info.beydahsaglam@gmail.com](mailto:info.beydahsaglam@gmail.com)**

### What to include in your report:
1.  **Summary:** A brief description of the vulnerability.
2.  **Impact:** The potential risk if the vulnerability is exploited.
3.  **Reproduction Steps:** A clear, step-by-step guide to reproducing the issue (PoC).
4.  **Proposed Fix:** (Optional) If you have a suggestion for remediation.

---

## 🔐 Security Features

3DMS is built on industrial-strength foundations to ensure your environment is secure by design.

- **JWT Authentication:** Secure, token-based authentication for all API interactions.
- **CSRF & XSS Protection:** Built-in Laravel middleware and Next.js security headers.
- **Data Snapshots:** Immutable order snapshots prevent tampering with historical commerce data.
- **Role-Based Access Control (RBAC):** Granular permissions ensuring users only access what they need.
- **Encrypted Storage:** Support for S3/MinIO disk encryption for sensitive 3D models.

---

## ⚠️ Disclosure Policy

Once a vulnerability is reported:
1.  We will acknowledge receipt of your report within **48 hours**.
2.  Our engineering team will investigate and aim to provide a fix within **7-14 days**.
3.  A security advisory will be published along with the patch.

---

## 📞 Security Contacts

If you have general security questions or concerns, please contact our lead engineer:

- **Beydah Sağlam:** [beydahsaglam.com](https://beydahsaglam.com)
- **Email:** [info.beydahsaglam@gmail.com](mailto:info.beydahsaglam@gmail.com)

---

---

<p align="center">
  <a href="./CONTRIBUTING.md">← Back: Contributing Guide</a> | 
  <a href="./README.md">Home: Getting Started →</a>
</p>

<p align="center">Thank you for helping us keep 3DMS secure.</p>
