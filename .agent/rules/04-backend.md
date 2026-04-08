---
trigger: model_decision
description: This document establishes a mandatory 5x5 framework for 3DMS backend development. It focuses on modular scalability, standardized API delivery, and efficient testing patterns.
---

# 04 - Backend Standards for 3DMS

## 1. Modular Architecture & Domain Logic
Implementing a scalable modular monolith that can evolve into microservices.

### 1.1 Domain-Driven Directory Structure
- Organise logic into domain-based modules (e.g., `Apps/Modules/Orders`) instead of bloating standard MVC folders.
- Ensure that each module encapsulates its own routes, models, and migrations to facilitate future microservice extraction.

### 1.2 Service Layer Pattern
- Move complex business logic out of Controllers and into dedicated **Service** classes for better reusability and testability.
- Use dependency injection to resolve Services within Controllers, maintaining a clean and decoupled execution flow.

### 1.3 Single-Action Isolation
- Utilize the **Action Pattern** for discrete, repeatable tasks that can be triggered across different parts of the application.
- Ensure each Action class has a single `execute()` or `handle()` method to strictly adhere to the Single Responsibility Principle.

### 1.4 Event-Driven Communication
- Use Laravel's **Events and Listeners** for cross-module communication to prevent tight coupling between distinct domains.
- Prefer asynchronous listeners via queues for non-critical operations to improve system responsiveness and scalability.

### 1.5 Contract & Interface Usage
- Define strict **Interfaces (Contracts)** for shared services to ensure modules interact through defined boundaries rather than implementation details.
- Leverage Laravel's Service Container to bind implementations to interfaces, allowing for seamless swapping of service providers.

## 2. API Design & Standardization
Ensuring consistent, versioned, and predictable API delivery.

### 2.1 Unified Response Wrapper
- Force all API responses through a standardized JSON wrapper containing `success`, `data`, `message`, and `meta` fields.
- Utilize a base Controller or Global Helper to ensure consistent status codes and response structures across the entire API suite.

### 2.2 Eloquent API Resources
- Mandate the use of **API Resources** for all model transformations to prevent exposing sensitive internal database structures.
- Ensure that resources explicitly define all returned fields and their types, including nested relationships and computed attributes.

### 2.3 Strict Route Versioning
- Implement mandatory URL versioning (e.g., `/api/v1/...`) to manage breaking changes and support legacy client integrations.
- Maintain separate controller namespaces and route files for different versions to keep the codebase clean and manageable.

### 2.4 Request & Response Type Hinting
- Utilize strict type hinting for all method parameters and return types across controllers and service layers.
- Complement type hints with comprehensive DocBlocks where complex return structures (like collections) are involved.

### 2.5 Standardized Error Codes
- Implement a global enum-based error code system that provides specific, machine-readable identifiers for common failure scenarios.
- Ensure the API returns appropriate HTTP status codes (422 for validation, 403 for authorization) alongside localized error messages.

## 3. Database & Eloquent Mastery
Optimizing data persistence, relationships, and performance.

### 3.1 Strict Relationship Eager Loading
- Prohibit the default use of "lazy loading" to eliminate N+1 query performance issues in API responses and views.
- Explicitly define `with()` or `load()` requirements within Service layers or API resources for all relational data.

### 3.2 Mandatory Factory Usage
- Require a dedicated **Model Factory** for every database table to facilitate reliable and rapid test data generation.
- Ensure that factories define realistic default states while allowing for attribute overrides during testing and seeding.

### 3.3 Relational naming & Indexing
- Follow strict Laravel naming conventions for foreign keys (`model_id`) and relationship methods (`hasMany`, `belongsTo`).
- Mandate database-level indexing for all foreign keys and frequently searched columns to ensure high-performance query execution.

### 3.4 Migration Integrity & Rollback Safety
- Always include a functional `down()` method in migrations to permit safe rollbacks and directory schema versioning.
- Utilize strict column types and mandatory foreign key constraints to enforce database-level data integrity and cascading rules.

### 3.5 Query Builder & Bound SQL
- Prioritize Eloquent or Fluent Query Builder for all database interactions to ensure protection against SQL injection.
- strictly prohibit unbinded raw SQL strings, ensuring any complex query logic utilizes the `DB::select` bindings pattern.

## 4. Error Handling & Logging
Hardening the system against failures with clear traceability.

### 4.1 Global Exception Handling
- Customize the central `Handler.php` to catch and transform system exceptions into standardized, client-friendly JSON responses.
- Implement specialized catching for common Laravel exceptions like `ModelNotFound` and `ValidationException` for unified API error output.

### 4.2 custom Domain Exceptions
- Create and throw localized, descriptive **Domain Exceptions** (e.g., `InsufficientStockException`) rather than generic system errors.
- Ensure domain exceptions include relevant context and appropriate HTTP status codes for precise client-side error handling.

### 4.3 Contextual Logging Strategies
- Utilize contextual data (User ID, Request ID) in all log entries to facilitate easier debugging and traceability across distributed events.
- Configure different log channels for critical errors, audit trails, and debug messages to keep the management logs organized.

### 4.4 Validation Fail-Forward Logic
- Use Laravel's validator to automatically stop execution and return descriptive field-level error messages directly to the client.
- Ensure that validation logic is kept within **FormRequests** to keep controllers lean and focused only on execution flow.

### 4.5 Monitoring & Health Checks
- Implement custom health check endpoints to monitor the status of critical infrastructure like Database, Redis, and Mail.
- Log periodic heartbeat events for long-running background jobs to detect and resolve hung processes or queue failures.

## 5. Testing Strategy with Pest
Efficiency-focused verification for "less code, more work".

### 5.1 Pest-Driven Workflow
- Standardize on **Pest** as the primary testing framework for its expressive syntax and minimal boilerplate requirements.
- Leverage Pest features like `describe`, `it`, and `dataset` to write highly readable and concise test suites.

### 5.2 Feature-First Testing Approach
- Prioritize **Feature Tests** that simulate real user interactions and API requests to ensure end-to-end functionality coverage.
- Focus on testing the "happy path" and common edge cases for every new API endpoint before proceeding to unit testing.

### 5.3 Mocking & Dependency Isolation
- Utilize Laravel's built-in mocking utilities (e.g., `Bus::fake()`, `Mail::fake()`) to isolate tests from external side effects.
- Mock complex service dependencies to ensure tests remain fast and focused on the logic of the component under inspection.

### 5.4 Architecture & Integrity Testing
- Use Pest's architecture testing capabilities to enforce system-wide rules, such as prohibiting `dump()` in production folders.
- Verify that every controller and service adheres to the modular boundary rules and naming conventions defined in these standards.

### 5.5 Automated Test Suite Execution
- Maintain a test suite that can be fully executed in a pre-commit hook or CI pipeline with a single command.
- Ensure that every merge request includes updated or new tests that cover at least the modified business logic paths.
