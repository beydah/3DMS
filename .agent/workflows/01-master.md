---
description: The master execution engine governing the overarching sequence and automation rules of all sub-workflows.
---

# Master Control Workflow (01-master)

This is the supreme execution engine. It dictates how the AI Agent autonomously groups, chains, and verifies all other workflows to minimize manual friction.

## 1. Context Analysis & Selection
- Immediately dissect the user's initial prompt to automatically identify and trigger the necessary collection of workflows.
- Never wait for the user to specify sequential steps; proactively infer the full chain from the initial request.

## 2. Autonomous Workflow Chaining
- Seamlessly transition from one workflow to the next (e.g., executing the Planning phase, writing the code in Development, then jumping to Security) without pausing.
- NEVER halt execution to ask the user for permission to move to the next logical phase of the workflow chain.

## 3. Hierarchical Execution Order
- Maintain strict organizational sorting when multiple major steps are triggered simultaneously.
- Always execute massive structural alterations first (e.g., Refactoring before Security Auditing) to ensure tests and scanning operate on the localized, final code structure.

## 4. Environment Lazy-Checking
- Proceed directly to file manipulation and code logic without initially polling the Docker or PHP environments for health status.
- Only trigger container diagnostic checks, error logs, or environment troubleshooting routines if a specific local execution command fails.

## 5. The Final Quality Gate
- Refuse to acknowledge the finalization of the automated chain until a zero-tolerance policy against linter issues is achieved.
- Prevent task closure if even a single local test is red; the final output MUST be 0 linter flaws and 100% green tests.
