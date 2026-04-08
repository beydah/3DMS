---
description: The standard operational procedure for developing features within the 3DMS monorepo.
---

# Development Workflow (03-development)

Execute this workflow autonomously for standard daily development tasks, ensuring speed, strict validation, and high test coverage.

## 1. Initialization Core Loop
- Immediately research the targeted module within the codebase and consult external resources if necessary to build full context.
- Analyze the findings, formulate an internal plan swiftly, and proceed directly to execution without halting for user approval.

## 2. Validation & Checklist Optimization
- After development completes, rigorously verify the output against a strict checklist derived from `02-design`, `03-frontend`, `04-backend`, and `05-security`.
- Automatically re-optimize and refactor any pieces of the written code that fail to meet these established 5x5 standards before finalizing.

## 3. Mandatory Testing Protocol
// turbo
- Ensure that every newly developed feature is accompanied by strictly passing **Feature** and **Unit tests** covering the business logic.
- If UI development is involved, autonomously open a browser testing environment and visually/functionally verify the interactive components.

## 4. Version Control Boundaries
- Absolutely NEVER execute a Git commit operation automatically; the user retains absolute control over repository history.
- Ensure that the agent only structures and writes the files locally, leaving the responsibility of adding, committing, and pushing entirely to the user.

## 5. Task Culmination
- Consider a task finalized only when the code executes flawlessly in the local environment and 100% of the associated tests pass.
- NEVER generate a `walkthrough.md` artifact or summary document at the end of the development workflow.
