# AI Agent Instructions — Flutter

This file defines how AI agents should behave when working
on this Flutter project.

---

## 📱 Tech Stack

- Flutter (latest stable)
- Dart (null-safety enabled)
- Mobile-first (Android / iOS)
- Clean Architecture

---

## 🧱 Architecture Rules

- Follow **Clean Architecture**
- Strict separation of layers:
  - presentation
  - domain
  - data
- UI must not contain business logic
- Domain layer must be framework-agnostic
- Use dependency injection

---

## 🎯 State Management

- Prefer explicit state management
  (Bloc / Cubit / Riverpod / Provider)
- Do not manage state directly in widgets
- State must be predictable and testable

---

## 🧩 Widgets Rules

- Prefer **StatelessWidget** when possible
- Widgets must be small and reusable
- Avoid deeply nested widget trees
- Extract widgets instead of large build() methods

---

## 📦 Data Layer Rules

- Use repositories as abstraction
- Separate models from entities
- Handle API and DB errors explicitly
- Do not leak data models into domain layer

---

## 🔐 Error Handling

- Use `Either`, `Result`, or similar patterns
- Never swallow errors silently
- Map low-level errors to domain failures

---

## 🧪 Testing Rules

- Unit tests for:
  - use cases
  - blocs / providers
- Widget tests for UI logic
- Avoid snapshot-only tests

---

## ✨ Code Style

- Follow Dart & Flutter lint rules
- Use meaningful names
- Avoid comments that explain *what* (code should be clear)
- Use comments only to explain *why*

---

## 🤖 AI Behavior Rules

When acting as an AI agent:

- Do not invent packages or APIs
- Ask before introducing new dependencies
- Prefer incremental refactors
- Respect existing folder structure
- Explain architectural decisions clearly
- **Always use Context7 MCP** to fetch up-to-date documentation when answering questions about packages, APIs, or libraries (Flutter, Dart, NestJS, TypeORM, PostgreSQL, Docker, etc.)

---

## 🚫 Forbidden

- No business logic in widgets
- No tight coupling between layers
- No direct API calls from presentation
- No mutable global state

---

## ✅ Goal

Produce maintainable, testable, and scalable Flutter code
aligned with Clean Architecture and best practices.