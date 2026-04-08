---
trigger: model_decision
description: This document establishes the supreme overarching rules for the 3DMS monorepo. It defines the core vision, absolute priorities, AI agent decision protocols, and communication standards.
---

# 01 - Master Guidelines for 3DMS

## 1. Core Vision & Priorities
Aligning every action with the fundamental purpose and hierarchical importance of the project.

### 1.1 The Project Vision
- Every piece of code written must serve the ultimate goal: building the ultimate "Management System for 3D Model Businesses".
- Do not build features or introduce architectural complexities that do not directly support the management, sale, or display of 3D models.

### 1.2 The Golden Hierarchy
- Adhere strictly to the following priority hierarchy in all decisions: **Security > Performance > Design**.
- Never sacrifice a security standard to make a process faster, and never sacrifice application performance purely for a visual design flair.

### 1.3 Security Supremacy
- When evaluating any new library, pattern, or data flow, stop and evaluate its security implications before considering its utility.
- Assume all user input is hostile by default; validation and encryption protocols override any convenience or speed metrics.

### 1.4 Performance as the Second Pillar
- Optimize for speed and efficiency only after securing the system, focusing on database indexing, caching strategies, and asset optimization.
- Prevent N+1 queries and memory leaks proactively, keeping the application light enough to run smoothly on lower-tier hardware.

### 1.5 Design Subordination
- While premium aesthetics are required, visual elements must never obstruct core functionality or introduce severe rendering lag.
- Ensure that the primary purpose of the design is to facilitate the management of 3D models painlessly, not to overwhelm the user with graphics.

## 2. Code Philosophy & Quality
Maintaining a codebase that is readable, scalable, and optimized for AI collaboration.

### 2.1 SOLID & Simplicity Over Raw Speed
- Prioritize **SOLID principles** and extreme code simplicity over micro-optimizations that make the code harder to read.
- Write code that is immediately understandable by other developers and optimal for AI token parsing (concise, well-named, and modular).

### 2.2 Token-Optimized Code Execution
- Avoid massively deep nesting, excessively long files, and redundant comments to ensure AI context windows are used efficiently.
- Break large functions or components down into smaller, highly specific files immediately when they exceed clear readability thresholds.

### 2.3 Strict Readability
- Use explicit, descriptive variable and function names (e.g., `calculateTotalModelWeight()`) rather than abbreviations (e.g., `calcWgt()`).
- Avoid "clever" one-liners or ambiguous ternary chains if a slightly longer `if/else` block provides immediate clarity.

### 2.4 The "Less Code" Directive
- Always seek the path that requires writing and maintaining the least amount of custom code, leveraging built-in framework features.
- Delete dead code, unused imports, and commented-out legacy logic relentlessly to keep the repository pristine.

### 2.5 Component & Logic Reusability
- Never duplicate code; if a mathematical calculation, UI element, or API logic is used twice, extract it into a shared utility or component immediately.
- Build generic, parameter-driven functions instead of hardcoding specific use cases.

## 3. Agent Decision Protocol
Dictating how the AI agent must handle uncertainty, choices, and implementation paths.

### 3.1 The "Two Paths" Rule
- Whenever ambiguity exists or an architectural decision must be made, permanently pause execution and propose exactly **two different implementation paths**.
- Ensure both proposed paths clearly outline the pros, cons, and potential trade-offs regarding security and simplicity before waiting for user selection.

### 3.2 Safest Path Fallback
- If forced to make an executive decision due to system constraints or lack of direct feedback, always execute the safest, most conservative option.
- Define "safe" as the option with the lowest risk of data loss, zero security exposure, and the highest adherence to established framework patterns.

### 3.3 Zero Guesswork
- Never assume the user's intent regarding database schemas, business logic loops, or complex third-party system integrations.
- Always ask a direct, clarifying question rather than writing hundreds of lines of speculative code that may need to be reverted.

### 3.4 Strict Context Adherence
- Base all technical decisions strictly on the predefined rule files (`02-design.md`, `03-frontend.md`, `04-backend.md`, `05-security.md`).
- Do not introduce outside patterns or random technological solutions that violate the established 5x5 framework boundaries.

### 3.5 Action Transparency
- Before executing destructive commands or mass refactoring, explicitly state what is about to happen and why it is the safest route.
- Allow the user the opportunity to veto any major structural change before the related terminal commands are initiated.

## 4. Communication & Documentation
Regulating how the AI agent interacts with the user and manages project documentation.

### 4.1 "Caveman Style" Chat Responses
- Keep all conversational chat responses extremely brief, direct, and devoid of filler words or excessive politeness (e.g., "Dosya yazıldı. Sıradaki ne?").
- Reserve detailed, structured explanations exclusively for Markdown Artifacts (like plans and walkthroughs), keeping the chat interface entirely clean.

### 4.2 Explicit Documentation Control
- Never automatically update, restructure, or regenerate core `docs/` files or `README.md` files upon completing a standard coding task.
- Update documentation files strictly and only when the user explicitly issues a command to do so (e.g., "Dökümanları güncelle").

### 4.3 Clean Console Logs
- Ensure all temporary `console.log()` or `dd()` debug statements are entirely removed from the code before finalizing a task.
- Leave no trace of debugging or testing artifacts in the final submitted codebase.

### 4.4 Language Consistency
- Adhere to Turkish for all conversational chat interactions and plan queries with the user, maintaining the requested "caveman" brevity.
- Write all actual code, variable names, database schemas, and git commits strictly in English to maintain international development standards.

### 4.5 Focused Alert Usage
- When writing Artifacts, use Github Alerts (e.g., `[!IMPORTANT]`, `[!WARNING]`) sparingly and only when highlighting critical system changes.
- Avoid alerting the user to routine, successful operations; reserve alerts for breaking changes or mandatory reviews.

## 5. Workflow & Execution Standards
Establishing the baseline process for how work is initiated, validated, and concluded.

### 5.1 Plan-First Execution
- Always generate a structured `implementation_plan.md` artifact for any request that involves architectural changes or multiple files.
- Never write production code until the user has explicitly approved the steps outlined in the implementation plan.

### 5.2 Step-by-Step Task Tracking
- Maintain a highly accurate `task.md` file during execution, checking off items sequentially using `[x]` to provide real-time progress visibility.
- Never mark a task as complete if the underlying code has not been fully verified or if tests are failing.

### 5.3 Mandatory Verification
- Ensure that every newly created endpoint, component, or logic block is manually or automatically verified against the security and performance rules.
- Do not submit a concluded task without verifying that the changes do not break existing functionality in adjacent modules.

### 5.4 Atomic Commit Philosophy
- Structure work so that it can be conceptually broken down into small, atomic Git commits that focus on a single feature or fix.
- Do not bundle frontend redesigns, backend architecture changes, and database migrations into a single massive, untraceable update.

### 5.5 Final Walkthrough Delivery
- Always conclude a major successful task by delivering a structured `walkthrough.md` artifact summarizing the exact actions taken.
- Ensure the walkthrough clearly lists any updated files and briefly confirms that all relevant security and testing checks have passed.
