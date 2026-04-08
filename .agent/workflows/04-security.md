---
description: How to execute a full security and vulnerability audit process within the 3DMS monorepo.
---

# Security Workflow (04-security)

Execute this workflow **ONLY** when manually requested by the user, OR immediately following the completion of a major, system-wide architectural change.

## 1. Initiate Secret Scanning
- Immediately scan the entirely modified module, specifically checking for newly introduced hardcoded API keys, database credentials, or exposed tokens.
- Generate an `implementation_plan.md` outlining any discovered secrets that must be instantly rotated or moved to `.env` files before proceeding.

## 2. Dependency Vulnerability Audit
// turbo
- Execute strict terminal audits (`npm audit` for Next.js, `composer audit` for Laravel) to verify the integrity of all third-party libraries.
- If a vulnerability is detected, immediately attempt to apply the official patch; if patching fails, locate a secure alternative library and update the plan.

## 3. Static Code Analysis
// turbo
- Run the designated static analysis tools (e.g., PHPStan, ESLint) across the entire modified boundary to detect type-safety flaws and insecure syntax.
- Immediately rewrite any flagged functions that utilize insecure native PHP methods or violate Next.js strict mode rules.

## 4. High-Risk Logic Verification
- Apply an absolute mandatory second layer of manual security testing to any logic involving Authentication, Authorization (RBAC), or File Uploads.
- Explicitly verify that 3D model parsing logic strictly validates MIME types and rejects non-whitelisted (`.stl`, `.3mf`) extensions.

## 5. Audit Resolution & Delivery
- Finalize the executed security task by generating a structured `walkthrough.md` to document the exact vulnerabilities found and the patches applied.
- Explicitly confirm in the walkthrough that all secrets are secured, dependencies are clean, and high-risk guards are functioning perfectly.