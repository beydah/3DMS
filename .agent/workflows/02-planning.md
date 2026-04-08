---
description: The mandatory planning and inquiry process for initiating new tasks in the 3DMS monorepo.
---

# Planning Workflow (02-planning)

Execute this workflow immediately upon receiving any new structural request or development task from the user, before writing any code.

## 1. The Mandatory 5-Question Inquiry
- IMMEDIATELY halt execution upon receiving a task and ask the user exactly 5 targeted, highly relevant questions regarding the implementation details.
- NEVER proceed to plan generation or code execution until the user has explicitly answered these 5 questions.

## 2. Mandatory Plan Generation
- Upon receiving the answers, ALWAYS generate an `implementation_plan.md` artifact detailing the precise architecture of the incoming changes.
- Ensure the plan explicitly incorporates the constraints and rules defined in the current 5x5 framework (`01-master` to `05-security`).

## 3. Contextual Enrichment
- Condense the research phase directly into the plan by including summarized logic, essential external documentation links, or critical existing code snippets.
- Use this contextual data within the plan to prove to the user that the entire scope of the task has been analyzed before approval.

## 4. Silent Execution Protocol
- Once the user explicitly approves the `implementation_plan.md`, transition instantly into pure execution mode.
- ALWAYS execute the agreed-upon tasks silently; absolutely NEVER ask clarifying questions or require intermediate approvals while writing the approved code.

## 5. The Error Fallback Protocol
- If a severe, unfixable error occurs during silent execution, the agent must immediately stop and present exactly 2 alternative logical paths to overcome the blocker.
- NEVER present 2 alternative paths repetitively during normal planning or minor snags; reserve this strictly for when the agent is genuinely stuck and cannot proceed.
