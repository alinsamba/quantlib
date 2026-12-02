# Changelog

All notable changes to **QuantLib** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed
- Updated the GitHub Releases workflow to surface beta status in release titles and release notes.

### Documentation
- Enriched [README.md](README.md) with status/tech badges, detailed feature guides, security architecture diagram, project structure, and developer scripts.
- Marked QuantLib v2.0 as beta with a status badge and warning callout.
- Added [CHANGELOG.md](CHANGELOG.md) and linked it from [README.md](README.md).

---

## [2.0.0] - 2026-11-27

> **Beta Release** — Complete migration to Tauri v2 + Rust native core, expanded library workflows, and the *Chalk & Ledger* UI theme.

### Added
- **Tauri v2 Native Backend (`src-tauri`)**: Replaced the Electron/Node runtime with a native Rust core powered by `rusqlite` (bundled SQLite in WAL mode) and ~50 typed Tauri IPC commands.
- **Circulation Desk**: Quick Issue form with one-click due date presets (Today / 3d / 7d / 14d / 30d), overdue notices, and Quick Return & Active Loans management.
- **Borrow & Return Log**: Full timestamped history of borrows, returns, and renewals with student/class/date filtering and CSV export.
- **Students & Staff Directory**: Borrower roster management with active loan inspection, borrowing history, and one-click end-of-term student promotions.
- **Stock Audit**: Physical shelf-by-shelf reconciliation workflow with discrepancy calculation and archived completed audits.
- **Clearance Reports**: Student and staff clearance verification with printable Clearance Slips and overdue fine inclusion.
- **Analytics Dashboard**: Visualisations for book condition health trends, per-checkout depreciation estimates, circulation frequency, and subject popularity.
- **Borrowing Rules, Backups & LAN Sync**: Configurable per-grade/role borrowing rules, automated encrypted backup scheduling, peer-to-peer TCP LAN sync (`X-QuantLib-Passcode` auth), and full-database CSV export.
- **UI & Design System**: Custom frameless `TitleBar`, *Chalk & Ledger* theme (`theme-chalk.css`), standardized `StatCard` KPI primitives, `ToastProvider`, and `ConfirmModal`.
- **Cross-Platform CI & Packaging**: GitHub Actions workflows for linting/testing (`node.js.yml`), CodeQL analysis, and cross-platform Tauri installers (`.msi`, `.exe`, `.deb`, `.rpm`, `.AppImage`, Universal `.dmg`) plus MIT `LICENSE`.
- **Automated Testing**: Frontend test suites with Vitest (`utils`, `exportUtils`, `ipc-client`) and Rust backend unit tests (`cargo test`).

### Changed
- Consolidated entirely on Tauri v2 and removed legacy Electron and Prisma runtime, schema, and build artifacts.
- Configured `bun run dev` to launch the Tauri desktop window directly and focus the main window on startup.
- Reworked Inventory calculations, KPI metrics, empty onboarding states, and subject stock ranking charts.

### Security
- Implemented pure-Rust AES-256-GCM vault encryption with PBKDF2-HMAC-SHA256 (600,000 iterations), 16-byte random salts, domain-separated 12-byte IVs, and dual master-key wrapping (Master Password + 16-character emergency Recovery Key).
- Enforced zero-byte `fsync` overwrite and deletion of temporary decrypted SQLite databases on every lock or exit.
- Hardened unlock rate-limiting, master password complexity rules (12+ characters with special symbols), date handling, and clock-skew tolerance for LAN sync.

### Fixed
- Fixed Inventory and Incident Log table clipping at 1280px, Stock Audit table layout, Dashboard KPI card truncation, and empty `autoBackupPath` fallback in Settings.
- Replaced native browser `alert()` / `confirm()` dialogs with accessible in-app toasts and confirmation modals.
- Resolved TypeScript strict-typing issues, `ErrorBoundary` in-place reset recovery, and `useAsync` unhandled promise rejections.

---

## [1.5.0] - 2026-07-06

### Added
- **Encrypted Database Vault**: Added AES-256-GCM database encryption (`electron/crypto.ts`) and password-protected `Login` authentication flow.
- **Overdue Books**: Added dedicated Overdue tracking page for past-due checkouts.
- **Resilience & Theming**: Added `ErrorBoundary` component and `ThemeContext` support.

---

## [1.0.0] - 2026-07-06

### Added
- Initial release of **QuantLib** built with Electron, React, TypeScript, Vite, and Prisma/SQLite.
- Core pages for **Dashboard**, subject-level **Inventory** tracking, **Incident Log**, and **Settings**.

---

[Unreleased]: https://github.com/alinsamba/quantlib/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/alinsamba/quantlib/compare/v1.5.0...v2.0.0
[1.5.0]: https://github.com/alinsamba/quantlib/compare/v1.0.0...v1.5.0
[1.0.0]: https://github.com/alinsamba/quantlib/releases/tag/v1.0.0
