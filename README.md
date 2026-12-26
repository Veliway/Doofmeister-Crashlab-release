# Velito CrashLab

**Find the Cause. Fix the Crash.**

Velito CrashLab is a native Windows 10 / Windows 11 universal crash detection, plain-English diagnostic analysis, file locator, and safe repair utility built on **.NET 8 (WPF + Windows Background Service + SQLite)**.

## Key Capabilities

1. **Universal Crash Detection** — Monitors Windows Application Error (Event ID 1000), Application Hang (1002), Windows Error Reporting (1001 & `Report.wer` archives), Windows Service Control Manager failures (7031 / 7034), and System Critical failures (Kernel-Power 41, BugCheck 1001, EventLog 6008).
2. **Persistent Background Monitoring Service (`VelitoCrashLabService`)** — Runs independently of the UI using event-driven `EventLogWatcher` subscriptions and `FileSystemWatcher` on WER folders with automatic Windows Service recovery and low CPU/RAM overhead.
3. **9-Part Universal Crash Analysis** — Identifies what crashed, when, executable location, faulting module role (explicitly distinguishing messenger modules like `ntdll.dll` from root causes), plain-English + technical error code explanations via an expandable local knowledge base (`assets/data/error-codes.json`), evidence confidence badges (`DETECTED FACT`, `CONFIRMED`, `POTENTIAL CAUSE`), and limitations transparency.
4. **Crash File Locator** — Resolves crashing executables, faulting DLLs, WER reports, crash dumps, app configs, and logs with direct Explorer open/copy actions.
5. **Safe & Verified Repair Engine** — Explains every repair before execution, requires explicit user approval, creates SHA-256 verified ZIP backups before resetting user config files, supports verified one-click backup restore, runs Microsoft VC++ verification, and launches elevated `sfc /scannow` or `DISM RestoreHealth` via UAC only when approved. Never downloads loose third-party DLLs or disables security protections.
6. **Full Theme Engine** — 7 built-in coordinated themes (**Velito Red**, **Obsidian**, **Crimson**, **Midnight**, **Emerald**, **Arctic**, **Graphite**) + **Custom Theme Studio** for all 17 palette tokens, persisted across restarts and upgrades.
7. **GitHub Releases Auto-Updater** — Checks the public `Velito-Crashlab-release` repository with zero embedded secrets, verifies SHA-256 hashes, recovers from interrupted downloads, and upgrades cleanly while preserving crash history, settings, custom themes, and service configuration.

See `docs/BUILD_AND_RELEASE.md` for step-by-step publishing instructions and `docs/TESTING_AND_QA.md` for the Windows QA verification protocol.


-Velito Team
