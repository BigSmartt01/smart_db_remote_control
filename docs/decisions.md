# Design decisions

Running log of design decisions. Newest entries first.

---

## 2026-08-14: Use snake_case for all project identifiers

**Decision:** All folders, files, and later firmware variables and functions use snake_case. No camelCase, kebab-case, or spaces.

**Reasoning:** One convention across hardware filenames, docs, and ESP-IDF C code reduces rename churn and matches common C / FreeRTOS style.

**Alternatives considered:** kebab-case (common in repos, awkward in C identifiers); camelCase / PascalCase (common in some CAD tools, inconsistent with firmware).
