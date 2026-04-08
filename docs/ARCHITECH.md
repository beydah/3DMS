# 🏛️ System Architecture & Workflow (3DMS)

<img src="../assets/logo.png" alt="3DMS Logo" width="200">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![PHP Version](https://img.shields.io/badge/php-%3E%3D%208.2-8892bf.svg)](https://www.php.net/)
[![Laravel Version](https://img.shields.io/badge/laravel-%3E%3D%2011.x-ff2d20.svg)](https://laravel.com/)
[![Next.js Version](https://img.shields.io/badge/next.js-%3E%3D%2015.x-black.svg)](https://nextjs.org/)

> **The blueprint of the 3DMS Ecosystem.** This document outlines the monorepo structure, modular server patterns, and client user experiences.

---

## 🏗 1. System Structure

3DMS utilizes a **Monorepo** approach to ensure synchronization between the client, server, and shared utilities.

```bash
project-root/
├── apps/
│   ├── server/          # Laravel (Modular Monolith)
│   ├── client/          # Next.js (Hybrid Rendering)
│   ├── packages/        # Common Types, Shared Utilities
│   └── infra/           # Infrastructure & Orchestration
├── assets/              # Static Assets (Logo, Icons)
├── docs/                # Project Documentation
├── docker/              # Dockerfiles & Configurations
└── .agent/              # AI Agent Rules & Workflows
```

### 🧱 Server: Modular Clean Architecture
Every feature in 3DMS is an isolated module, making it horizontal-scale ready.
- **Pattern:** `Modules/{ModuleName}` containing its own Models, Controllers, and Services.
- **Goal:** Easy migration to microservices if needed while maintaining monolith simplicity.

### ⚡ Client: Hybrid UI Structure
Next.js provides a clean separation between routing and business logic.
- **(public):** SEO-optimized catalog and landing pages.
- **(dashboard):** Secure environments for Admins and Customers.
- **features/:** Modular business logic (hooks, api-clients).

---

## 🎛 2. Client Experiences (UI/UX)

The platform is divided into three distinct zones, each tailored to a specific user group.

### 👑 Admin Panel
*   **Purpose:** Operational control center.
*   **Key Views:** Dashboard, Order Lifecycle (Funnel), 3D Model Management, Customer CRM, CMS.
*   **Must-Have:** Stats cards, complex tables, system-wide search.

### 👤 Customer Panel
*   **Purpose:** Personalized order management.
*   **Key Views:** Order tracking, Quote requests, Profile history.
*   **UX Focus:** Clarity of order status and ease of communication.

### 🌐 Public Branding Site
*   **Purpose:** Lead generation and SEO.
*   **Key Views:** 3D Showcase (Landing), Product Catalog, Lead Forms, Blog.
*   **Wow Factor:** 3D Previews (Three.js) in the browser.

---

## 🔁 3. Interaction & Logic Flows

How the architectural components talk to each other.

### 🛠 Product-Order interaction
1.  **Client:** Single request containing items and optional pre-uploaded files.
2.  **Server:** Calculates price → Takes Data Snapshots → Triggers Queue Job.
3.  **Real-time:** Updates status via WebSocket (Redis → Laravel Event).

### 📁 File Management
- **Centralized Service:** All uploads go through `/FileService`.
- **Optimization:** Images are automatically compressed/resized via Redis jobs.
- **Viewer:** .stl and .glb files are rendered using `react-three-fiber` on the client.

---

## 🚀 Scaling Strategy

- **Shared Package:** `packages/shared` acts as the single source of truth for types and statuses.
- **Scale-Ready:** Monolith start → Module growth → Microservice split capability.
- **Cloud-Ready:** Multi-disk support for Local beginning and S3/MinIO growth.

---

---

<p align="center">
  <a href="./STACK.md">← Back: Technology Stack</a> | 
  <a href="./CONTRIBUTING.md">Next: Contributing Guide →</a>
</p>

<p align="center">See <a href="./STACK.md">Stack Guide</a> for technology and data details.</p>
