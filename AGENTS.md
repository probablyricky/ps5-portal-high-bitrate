# PS5 Portal High Bitrate

Experimental higher-bitrate tools for PlayStation Portal: shell scripts for macOS/Windows/Linux plus a Raspberry Pi 4 Ethernet relay. Open source, multi-language docs (README.tr.md Turkish).

## Layout
- `*.command` / `Auto-*.sh` / `*-Windows.cmd` — per-platform automation scripts
- `raspberry-pi/` — the Pi 4 relay (Python, `requirements.txt` inside)
- Root Python files — relay/capture/probe utilities

## Commands
- `pip install -r requirements.txt` / `pip install -r raspberry-pi/requirements.txt` — python deps
- Scripts are run directly on user hardware; there is no CI or test suite — verify by code review and shellcheck-style care

## Conventions
- Scripts run on users' machines — never break the baseline/restore paths; check `Check-Windows.cmd`/`Baseline-Windows.cmd` pairing stays consistent
- User-facing docs in both English and Turkish — keep them in sync when changing behavior
