---
description: How to execute a full module refactoring process within the 3DMS monorepo.
---

# Refactoring Workflow (05-refactor)

Execute this workflow **ONLY** when manually requested by the user, OR immediately following the completion of a major, complex feature. 

## 1. Initiate Impact Analysis (Plan Phase)
- Analyze the entire related **module** (not just a single file) before modifying any code.
- Generate an `implementation_plan.md` artifact detailing the current architecture and proposed token-optimized structure for user approval.

## 2. Token & Logic Optimization
- Rewrite the code to be strictly concise, favoring built-in framework features over verbose or complex custom abstractions.
- Relentlessly remove redundant comments, unused imports, and dead code to maximize AI token processing efficiency.

## 3. Module-Wide Execution
- Apply the refactored code across the entire isolated module boundary to guarantee that no dangling dependencies remain.
- Ensure all related controllers, services, actions, and tests within that specific domain are synchronized and updated simultaneously.

## 4. Mandatory 100% Testing
- Immediately utilize terminal commands (`php artisan test` or `npm run test`) to execute the full local test suite for the modified module.
- Immediately revert changes if even a single test fails; the refactor is only successful if 100% of previous tests pass.

## 5. Walkthrough Delivery
- Finalize the executed task by generating a structured `walkthrough.md` to document the exact before/after impact of the refactor.
- Explicitly note the total reduction in lines of code/tokens and legally confirm that 100% test coverage was maintained throughout the process.
