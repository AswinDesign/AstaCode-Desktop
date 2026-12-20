# AstaCode Desktop — Windows x64

Desktop downloads for AstaCode. Each release ships two packages:

- **Installer** — `AstaCode-Setup-<version>.exe`
- **Portable** — `AstaCode-<version>-portable-win-x64.zip`

## v2.5.0 downloads

| Package | File | Use it if |
|---|---|---|
| Installer (recommended) | `AstaCode-Setup-2.5.0.exe` | You want Start Menu / Desktop shortcuts and an uninstaller. Installs per-user, no admin rights needed. |
| Portable | `AstaCode-2.5.0-portable-win-x64.zip` | You want to unzip anywhere and run `AstaCode.exe` without installing. |

Verify downloads against `SHA256SUMS.txt` in the release assets.

## First run

- **SmartScreen:** this build is not code-signed, so Windows may show "Windows protected your PC". Click **More info → Run anyway**.
- **API key:** add your own model provider key (NVIDIA and others) in the app settings. No keys are bundled.
- **Voice input (optional):** the speech sidecar is Python-based. Without a Python environment that has `pocket_tts`, `torchaudio`, `fastapi`, etc., chat works but voice is skipped. Set `ASTACODE_PYTHON` to a suitable `python.exe`, or place one at `resources\speech-service\.venv`.
- **Requirements:** Windows 10/11 x64. No Node.js or other runtime needed — the app embeds Electron and the local engine (`resources\astacode-cli.exe`).
- **App data:** stored per user in `%APPDATA%\ai.astacode.desktop` (sessions, settings, keys, speech cache). Uninstalling keeps this folder by default.

## Notes

- Auto-update is disabled in this build (`resources\app-update.yml` points at a dead local feed), so updates are manual — download the newer release from this repo.
- Third-party license texts are bundled: `LICENSE.electron.txt`, `LICENSES.chromium.html`, plus the app's own `package.json` (MIT, author Asta).
