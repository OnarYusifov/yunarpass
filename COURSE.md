# Course notes

yunarpass was the semester project for ICS0022 Secure Programming at TalTech School of Information
Technologies, in autumn 2026. The project had three checkpoints and a final hand-in.

| Checkpoint | Due | State |
|---|---|---|
| 1. Threat model and architecture | 25 Sep 2026 | Done: [DESIGN.md](DESIGN.md) |
| 2. Core implemented | 30 Oct 2026 | Done: [PROGRESS.md](PROGRESS.md) |
| 3. Near-final | 27 Nov 2026 | Done: [PROGRESS.md](PROGRESS.md) |
| Final report and code | 4 Dec 2026 | Done: [REPORT.md](REPORT.md) |

The three documents use the course's short names for the checkpoints: CP1, CP2 and CP3.

## Notes

`copy` was planned for Checkpoint 3 but moved into Checkpoint 2: the CP2 brief requires an
interface that never prints passwords, and without printing, the clipboard is the only way to get a
password out (see [DESIGN.md §6](DESIGN.md#6-as-built)).

The `v0.1.0` release is the Checkpoint 2 build. It does not have the audit log, the ownership check
or the 15-character minimum for the master password.
