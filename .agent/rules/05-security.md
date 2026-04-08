---
trigger: model_decision
description: This document establishes a mandatory 5x5 security framework for the 3DMS monorepo. It defines twenty-five critical protocols across five major domains (Authentication, Assets, Data, Dependencies, and Operations).
---

# 05 - Security Standards for 3DMS

## 1. Authentication & Identity Management
Implementing secure, multi-layered identity verification strategies.

### 1.1 Multi-Protocol Support (Cookie, JWT, OAuth2)
- Mandatory implementation of **Sanctum (Cookie)** for frontend SPA and **JWT** for stateless API service interactions.
- Integrate **OAuth2** for delegated authorization and secure third-party service integrations.

### 1.2 Session Security & CSRF Protection
- Enforce strict `SameSite=Lax` cookies and mandatory **CSRF tokens** for all state-changing requests.
- Implement automatic session invalidation and token revocation upon key security events or password updates.

### 1.3 Password Hashing & Storage Standards
- Securely hash all passwords using **Argon2** or **Bcrypt** with automatic salt management provided by the Laravel core.
- Strictly prohibit the logging of plain-text credentials and ensure sensitive user data is masked in debug outputs.

### 1.4 Rate Limiting & Brute Force Prevention
- Apply global rate limiting via Laravel throttle middleware and implement progressive delays for repeated authentication failures.
- Monitor for suspicious IP patterns and automatically block entities attempting brute-force or credential-stuffing attacks.

### 1.5 RBAC & Permission Enforcement
- Utilize a strict **RBAC** system where all controller methods are protected by Laravel Policies or Gates.
- Implement the "Principle of Least Privilege" by returning only minimal necessary scopes in tokens and API responses.

## 2. Asset & 3D File Security
Shielding the system against malicious payloads within 3D models and assets.

### 2.1 Strict Extension Whitelisting (.stl, .3mf)
- Rigidly permit ONLY `.stl` and `.3mf` extensions, rejecting any upload that does not strictly match the approved whitelist.
- Maintain an isolated, immutable registry of approved file formats to prevent extension spoofing.

### 2.2 MIME Type & Magic Byte Validation
- Perform deep inspection of Magic Bytes and cross-reference detected headers against the declared file extension.
- Reject any file that attempts to disguise its true content-type or contains contradictory MIME metadata.

### 2.3 File System Storage & Access Control
- Store all uploaded 3D assets outside the public web root using unique, non-guessable UUID filenames.
- Serve assets exclusively via secure download controllers that enforce strict user permission and ownership checks.

### 2.4 Sandbox & Sanitization Protocols
- Execute all 3D file parsing and metadata extraction in isolated, lower-privilege sandbox environments.
- Strip embedded scripts and harmful metadata from 3D headers while sanitizing filenames to prevent traversal attacks.

### 2.5 Upload Size & Resource Quotas
- Enforce strict file size limits in Nginx/PHP and implement granular per-user or per-organization storage quotas.
- Use asynchronous processing for large file handling to mitigate potential resource-exhaustion Denial of Service (DoS) attacks.

## 3. Data Integrity & Input Validation
Ensuring all system inputs are verified, sanitized, and type-safe.

### 3.1 Zod Schema Compliance (Next.js)
- Mandate **Zod schemas** for every API interaction and frontend prop validation to ensure strict data compliance.
- Configure development environments to fail loudly if incoming API responses or state transitions mismatch defined schemas.

### 3.2 Laravel FormRequest Enforcement
- Prohibit raw `$request->all()` usage and mandate a dedicated **FormRequest** class for every state-changing route.
- Use strictly typed `validated()` data for all subsequent business logic, service layers, and ORM operations.

### 3.3 XSS Prevention & Output Encoding
- Sanitize all user-generated content using Next.js default escaping and Laravel's Blade syntax while enforcing a strict system-wide CSP.
- Utilize context-aware output encoding to prevent script injection in both HTML and Javascript execution contexts.

### 3.4 SQL Injection Protection (ORM Usage)
- Exclusively use Eloquent ORM or Fluent Query Builder with mandatory parameter binding for all database interactions.
- Strictly prohibit unbinded raw SQL strings and perform regular audits on custom query logic for injection vectors.

### 3.5 End-to-End Type Safety (TS/Zod)
- Maintain shared TypeScript interfaces between Client and Server, synchronized with Zod schemas for compile-time safety.
- Utilize static analysis tools like ESLint and PHPStan to automatically detect and prevent type-mismatch vulnerabilities.

## 4. Dependency & Package Governance
Maintaining a secure and audited supply chain of third-party libraries.

### 4.1 Popularity & Maintenance Standards
- Prioritize packages with high community adoption and frequent updates, strictly avoiding obscure or "dead" libraries.
- Conduct a thorough architectural and logic review for any dependency that handles sensitive data or core security functions.

### 4.2 Automated Security Auditing (Audit)
- Mandate `npm/yarn audit` and `composer audit` for every dependency change to identify known vulnerabilities.
- Automatically reject any package or version that carries a "high" or "critical" vulnerability score from official advisories.

### 4.3 Lock File Consistency & Management
- Enforce strict lock file consistency across all environments, prohibiting installs without `package-lock.json` or `composer.lock`.
- Ensure CI/CD pipelines and all development environments utilize the exact versions pinned within the system lock files.

### 4.4 Vulnerability Response Protocol
- Establish a routine for monitoring security advisories and immediately patch or replace dependencies when flaws are discovered.
- Keep the core Next.js and Laravel frameworks updated to their latest stable and security-patched versions.

### 4.5 Third-Party Script Sandbox (Next.js)
- Explicitly govern external scripts using `next/script` while enforcing **Subresource Integrity (SRI)** for all CDN-hosted assets.
- Minimize the external script surface area by auditing and removing redundant tracking or third-party analytics scripts.

## 5. Secret Management & Operational Security
Protecting credentials and hardening the live execution environment.

### 5.1 Pre-Commit Credential Scanning
- Always scan code for hardcoded secrets and immediately rotate any credentials that are accidentally exposed to Git history.
- Implement automated pre-commit hooks or manual verification steps to block the push of API keys and tokens.

### 5.2 Environment Variable Segregation
- Maintain separate, secure `.env` files for all environments and strictly exclude them from the repository via `.gitignore`.
- Provide a non-sensitive `.env.example` that includes all required keys without any real production or development data.

### 5.3 Error Message & Trace Masking
- Disable `APP_DEBUG` and mask database connection traces in non-development environments to prevent information leakage.
- Log granular error details exclusively to secure internal logs while showing generic, safe messages to end-users.

### 5.4 HTTPS & Transport Layer Security
- Enforce system-wide HTTPS via Nginx redirection and implement **HSTS** to protect against protocol downgrade attacks.
- Utilize only secure, modern TLS protocols and cipher suites, regularly auditing the transport layer configuration.

### 5.5 Audit Logging & Security Tracking
- Maintain an immutable audit trail for all sensitive operations, including logins, data deletions, and permission changes.
- Utilize Laravel's logging facilities to track security-related anomalies and provide visibility into potential breach attempts.