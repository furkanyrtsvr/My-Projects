# ChargeTrail v2.0.3 validation

Validated on Windows, 8 November 2026:

- Framework C# compiler produced the Windows x64 executable without warnings.
- 40 core checks passed, covering counter windows, pause/resume, session lock, JSON/CSV, archives, notes, manual reset/deletion and legacy compatibility.
- Added checks for unplugging every USB input interface without removing tracked devices, manual counting while all devices are absent, and reconnecting the same device identity without resetting names or counters.
- Storage checks cover migration choosing recorded data over an empty setup, persistent reload, pre-reset safety snapshots, recovery from corrupt/missing main files and refusing to silently initialize an already-used store after data loss.
- UI integration checks run in a temporary data folder and cover close-to-tray, background-only counting/reopening, periodic saves, backup recovery, repeated tab changes and confirmed/cancelled reset/delete/exit.
- Startup registration is read/written through StdRegProv under the current user's SID. Local deployment was verified independently through Win32_StartupCommand and a full-process restart using that exact configured command.

A whole-PC restart was not automated. Integration tests expect at least one Raw Input device; GitHub Actions runs the hardware-independent core suite. Test modes do not change production data or startup registration. Personal device records, recovery copies and test reports are excluded from the repository and release package.
