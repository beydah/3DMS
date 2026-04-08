# 🤝 Contributing to 3DMS

<img src="../assets/logo.png" alt="3DMS Logo" width="200">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![PHP Version](https://img.shields.io/badge/php-%3E%3D%208.2-8892bf.svg)](https://www.php.net/)
[![Laravel Version](https://img.shields.io/badge/laravel-%3E%3D%2011.x-ff2d20.svg)](https://laravel.com/)
[![Next.js Version](https://img.shields.io/badge/next.js-%3E%3D%2015.x-black.svg)](https://nextjs.org/)

> **Welcome to the 3DMS Engineering Community!** We are thrilled that you’re interested in contributing to the most modular 3D Management System on the planet.

---

## 🌟 Our Philosophy

3DMS aims to be the **"WordPress of 3D Printing"**. We prioritize:
- **Modularity:** Isolation of features to prevent system bloat.
- **Reliability:** Commercial integrity through data snapshots.
- **Extensibility:** A developer-first kit ready for customization.

---

## 🏗 Understanding the Ecosystem

Before you start, please familiarize yourself with our core documentation:

1.  🛠 **[STACK.md](./STACK.md):** Deep dive into Laravel, Next.js, and our MySQL/Redis schema.
2.  🏛 **[ARCHITECH.md](./ARCHITECH.md):** Monorepo structure, Modular Monolith patterns, and UI patterns.
3.  🛡 **[SECURITY.md](./SECURITY.md):** Vulnerability reporting and security standards.

---

## 🚀 Setting Up Your Development Environment

### 1. Prerequisites
- Docker & Docker Compose
- Node.js (Latest LTS)
- PHP 8.2+ & Composer

### 2. Local Setup
We use the providing Docker infrastructure for a consistent environment.

```bash
# 1. Clone & Enter repo
git clone https://github.com/beydah/WP3D.git && cd WP3D

# 2. Setup Environment
cp .env.example .env

# 3. Spin up services
docker-compose up -d

# 4. Install dependencies
composer install
npm install
```

---

## 🛠 Coding Standards

### Server (Laravel)
- **Module-First:** Never place logic in the global `app/` folder if it belongs to a module. Use `app/Modules/{Feature}`.
- **Service Layer:** Controllers should be thin. Move complex logic to Services.
- **Type Safety:** Use DTOs (Data Transfer Objects) for complex request handling.

### Client (Next.js)
- **Component isolation:** Place reusable components in `components/ui` (shadcn).
- **Feature patterns:** Logic specific to a domain should live in `features/{domain}`.
- **Shared Types:** Always reference `packages/shared` for API types and enums.

---

## 📬 Interaction Guidelines

- **Pull Requests:** Ensure your branch is named `feature/your-feature` or `fix/your-fix`.
- **Commits:** We follow [Conventional Commits](https://www.conventionalcommits.org/).
- **Testing:** Always run existing tests (`php artisan test` & `npm test`) before submitting a PR.

---

## 📞 Need Help?

- 🌐 **Contact:** [beydahsaglam.com](https://beydahsaglam.com)
- 📧 **Email:** [info.beydahsaglam@gmail.com](mailto:info.beydahsaglam@gmail.com)

---

---

<p align="center">
  <a href="./ARCHITECH.md">← Back: System Architecture</a> | 
  <a href="./SECURITY.md">Next: Security Policy →</a>
</p>

<p align="center">Join us in shaping the future of 3D manufacturing.</p>
