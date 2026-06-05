<h1 align="center">🏢 Enterprise Warehouse & Branch Management System</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Private_Repository-red.svg?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Architecture-3--Tier-blue.svg?style=for-the-badge" alt="Architecture" />
  <img src="https://img.shields.io/badge/Real--Time-Socket.IO-black.svg?style=for-the-badge" alt="Socket.IO" />
</p>

> **🔒 Security Note:** The source code is strictly private due to enterprise confidentiality, proprietary supply chain logic, and strict access control mechanisms. This repository serves as a technical architecture showcase.

## 📌 Project Overview
**Zaizafoon** is a comprehensive, multi-tenant web-based operational management platform[cite: 4]. It digitizes the entire supply chain cycle—from procurement and stock management to branch order fulfillment—replacing manual processes with a strict, auditable, and real-time digital workflow[cite: 4].

## 🚀 Engineering Achievements
* **Real-Time Event Engine:** Engineered a bi-directional WebSocket communication layer using `Socket.IO` to push live order tracking, SLA delay alerts, and state transitions to relevant users in under 1 second[cite: 4].
* **Workflow & Access Control:** Architected a strict 6-stage approval workflow governed by a centralized Role-Based Access Control (RBAC) middleware, ensuring absolute data integrity across 6 distinct user roles[cite: 4].
* **Immutable Audit & Accountability:** Developed an append-only audit logging system that tracks every transaction, automatically attributing SLA breaches to specific actors to enforce operational accountability[cite: 4].
* **Database & Integrity:** Designed a normalized `MySQL` relational schema enforcing strict referential integrity, ensuring no stock IN/OUT movement occurs without corresponding approved financial documentation[cite: 4].

## 🛠️ Technical Architecture & Stack
* **Architecture:** 3-Tier Pattern (Presentation, Application, Data)[cite: 4]
* **Frontend:** React.js, Tailwind CSS[cite: 4]
* **Backend:** Node.js, Express.js[cite: 4]
* **Database:** MySQL[cite: 4]
* **Real-Time Layer:** Socket.IO[cite: 4]
* **Authentication & Security:** JWT (JSON Web Tokens), Bcrypt, Centralized RBAC[cite: 4]
* **Reporting:** Server-side PDF Generation for invoices and analytics[cite: 4]

---
**Developed by:** [Basel Alhumaily](https://github.com/basil960) | Software Engineer
