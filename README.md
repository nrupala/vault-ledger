# 🛡️ Vault Ledger v1.1.9

[![Licence](https://img.shields.io/badge/licence-AGPL--3.0-blue.svg)](LICENSE)

**Zero-Trust. Zero-Knowledge. 100% Private.**

Vault Ledger is a premium, local-first productivity suite designed for users who refuse to compromise on privacy. Built with a "Security-First" philosophy, it transforms your browser into a high-performance encryption engine where your notes, tasks, and habits are sealed with military-grade AES-256-GCM.

### 🌐 The Vault Ecosystem
Experience the full suite or use focused mini-apps for specific workflows:
- **[Vault Tracker](https://nrupala.github.io/vault-tracker/)** (Parent App)
- **[Vault Tasks](https://nrupala.github.io/vault-tasks/)** (Tasks & Calendar)
- **[Vault Notes](https://nrupala.github.io/vault-notes/)** (Notes & Research)
- **[Vault Habits](https://nrupala.github.io/vault-habits/)** (Habits & Streaks)
- **[Vault Ledger](https://nrupala.github.io/vault-ledger/)** (Finance & Budget)

![Vault Ledger Icon](public/icon-512.png)

## Getting started

**Use it:** open the web app at https://nrupala.github.io/vault-ledger/ — it runs
entirely in your browser; your data is encrypted locally (AES-256-GCM) and never
leaves your device. Android and desktop (Electron) builds are produced from this
repository's release workflows.

**Develop:**

```bash
npm install     # install dependencies
npm run dev     # Vite dev server
npm test        # vitest suite (src/tests/)
npm run build   # type-check + production build
```

Full help is in [HELP.md](HELP.md); deployment notes are in [Deploy.md](Deploy.md).

## ✨ New in v1.1.0
- **📱 Mobile Maturity**: High-fidelity PWA support with `viewport-fit=cover` for iOS/Android notch support and standalone native builds.
- **🔄 Universal Data Import**: Seamlessly import data from **JSON**, **Plain Text**, and **iCalendar (.ics)** formats directly into your encrypted vaults.
- **🔢 Version Tracking**: Official versioning now visible in-app (v1.1.0).

## 🛡️ The Trust Manifest: Why Vault Ledger?

In an era of "Privacy Theater," Vault Ledger is built on **Absolute Privacy by Architecture**. We don't ask for your trust; we make it mathematically irrelevant.

### 💎 Our USP: Unbreakable Sovereignty
1. **Zero-Knowledge by Default**: We never see your password, your keys, or your data. Encryption happens on *your* CPU, before storage.
2. **The "Unbreakable Blob" Philosophy**: At rest, your data is an **AES-256-GCM encrypted blob**—indistinguishable from random noise to outsiders. There is no cloud sync in this app: your data moves only when you export it yourself, and exports are plaintext files (see the export warning in [HELP.md](HELP.md)).
3. **No Account, No Tracking**: No sign-ups, no cookies, no analytics. Your identity is your Master Password.
4. **Local Mastery**: Your database is on your device. You own the hardware, the database, and the keys.

---

## 🔒 The Zero-Trust Model
Vault Ledger operates on a **Local-Only** data persistence model:
1. **No Backend**: Your data never touches a server.
2. **PBKDF2 Derivation**: Your master password is used to derive a local encryption key (PBKDF2-SHA-256, 600,000 iterations, 16-byte random salt per vault; the derived key is non-extractable).
3. **AES-GCM Encryption**: All item content (the payload of every note, task, habit and expense, including file attachments embedded in the payload, and every saved history version of it) is encrypted *before* it hits the storage layer.
4. **Local Storage**: Data is saved in your browser's IndexedDB, accessible only through your master key.

**What is not encrypted:** a small set of routing and UI metadata is stored in plaintext in IndexedDB so the app can list and filter without decrypting first: the vault name, each item's type, priority, tags, flagged state, colour, and creation/update timestamps, plus the vault's salt and password-verification challenge (the challenge is itself AES-GCM ciphertext). Your theme preference is kept in `localStorage`. None of this metadata includes item content.

**Storage standard (decided 2026-10-18):** This app is migrating from IndexedDB (Dexie.js) to SQLite with SQLCipher — the whole database file encrypted with AES-256, keys derived from your master password and never leaving your device. Until the migration lands, the app runs on Dexie/IndexedDB with all content AES-256-GCM encrypted before it reaches the storage layer. Zero-knowledge throughout: we never hold your keys or your data.

## 🌐 Surfaces, network and permissions (complete inventory)

- **Backend / API endpoints:** none. The app has no server, no HTTP routes and makes no network calls with your content.
- **Network requests the app itself makes:** loading the Inter typeface from Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) when the web build loads. That request carries standard network information (such as your IP address) and no vault content. The service worker precaches the app's own static files for offline use.
- **Outbound links (opened only when you click):** the project's GitHub page, GitHub Sponsors, and Buy Me a Coffee, from the lock screen and the About tab.
- **Voice input (optional, off until you tap the microphone):** uses your browser / operating system's speech-recognition service (`SpeechRecognition` / `webkitSpeechRecognition`), which processes audio under that provider's own policy; the returned text is parsed on your device into a task, note, expense or habit.
- **Sharing:** the per-item Share action uses the Web Share API (`navigator.share`) with that item's title and content, only when you invoke it.
- **Desktop (Electron):** the preload exposes a minimal read-only bridge, `window.vaultDesktop`, carrying only `{ platform, version }`. The window runs with `nodeIntegration: false`, `contextIsolation: true` and `sandbox: true`.
- **Android:** the manifest declares one permission, `android.permission.INTERNET` (required by the web-based runtime; not used to send your content anywhere), `android:allowBackup="false"`, and a non-exported `FileProvider`. No location, contacts, camera or storage permissions are declared.
- **Rescue snapshot:** before a database schema migration, the app copies the vault and item tables (in their stored, encrypted form) into a second local IndexedDB named `VaultRescueDB`.

## 🛠️ Tech Stack
- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Vanilla CSS, Framer Motion (Animations)
- **Engine**: Web Crypto API, SQLite + SQLCipher (family standard, migration in progress)
- **Tooling**: Capacitor (Mobile), Vitest (Tests)

---
Copyright © 2026 Nrupal Akolkar. Licensed under AGPL-3.0.

