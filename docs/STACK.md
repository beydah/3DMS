# 🛠️ Technology & Data Stack (3DMS)

<img src="../assets/logo.png" alt="3DMS Logo" width="200">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![PHP Version](https://img.shields.io/badge/php-%3E%3D%208.2-8892bf.svg)](https://www.php.net/)
[![Laravel Version](https://img.shields.io/badge/laravel-%3E%3D%2011.x-ff2d20.svg)](https://laravel.com/)
[![Next.js Version](https://img.shields.io/badge/next.js-%3E%3D%2015.x-black.svg)](https://nextjs.org/)

> **The technical engine powering 3DMS.** This document provides a deep dive into our stack, database schema, and API standards.

---

## 🚀 1. Technology Stack

3DMS utilizes a modern **Modular Monolith** architecture for the server and a **Hybrid Rendering** client to ensure peak performance and maintainability.

### 🧠 Server (Laravel)
*   **Role:** Core API, Business Logic, Auth, Order Lifecycle.
*   **Methodology:** API-first development.
*   **Key Features:** Laravel Events, Policies, and Native Notifications.

### ⚡ Client (Next.js)
*   **Role:** Admin Panel, Customer Dashboard, Public Catalog.
*   **Rendering:** ISR for Catalog (SEO), CSR for Dashboards (Speed).
*   **UI System:** Tailwind CSS + shadcn/ui.

### 🗄️ Database & Cache
*   **MySQL:** Primary relational storage for users, orders, and metadata.
*   **Redis:** High-speed cache, job queue management, and real-time events.

---

## 🧱 2. Data Architecture

Our database is designed for **Commercial Integrity**—ensuring that historical orders remain accurate even as products evolve.

### 🗄️ Core Tables (15)
- **Identity:** `users`, `roles`, `companies`.
- **Product:** `categories`, `catalogs`, `products`, `product_variants`, `models`.
- **Commerce:** `orders`, `order_items`, `order_files`, `order_notes`.
- **Resources:** `filaments`, `files` (polymorphic).

### 🧠 Strategic Data Decisions
*   **JSON Fields:** Used for `product_variants.attributes` and `models.metadata` for schema flexibility.
*   **Snapshots:** `orders.price_snapshot` and `order_items.snapshot` preserve historical data.
*   **Polymorphism:** A central `files` table handles models, images, and documents using Laravel Morph relations.

---

## 🔐 3. API Standards & Endpoints

All communication between the client and server is handled via a secure REST API.

*   **Auth:** JWT (Bearer Token)
*   **Base URL:** `/api/v1`
*   **Format:** JSON Requests/Responses.

### 🔑 Critical Endpoints
| Area | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | POST | `/auth/login` | System access. |
| **Orders** | POST | `/orders` | Place a customer order. |
| **Management** | PATCH | `/orders/{id}/status` | Update order lifecycle. |
| **Catalog** | GET | `/products` | Public SEO catalog. |
| **Files** | POST | `/files/upload` | Polymorphic file handler. |

---

## ⚙️ Performance & Scaling

1.  **Cache:** Optimized Redis caching for high-traffic endpoints (`/products`).
2.  **Queues:** Heavy lifting (Image optimization, Mail, 3D Thumbnails) are pushed to Redis jobs.
3.  **Optimization:** Composite indexing for files and orders, pagination for all list views.

---

---

<p align="center">
  <a href="./README.md">← Back: Home</a> | 
  <a href="./ARCHITECH.md">Next: System Architecture →</a>
</p>

<p align="center">See <a href="./ARCHITECH.md">Architecture Guide</a> for system structure details.</p>
