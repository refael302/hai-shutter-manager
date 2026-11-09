# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

HACS custom integration for Home Assistant (`custom_components/hai_shutter_manager`, domain `hai_shutter_manager`) that automates `cover` entities (roller shutters) from sun azimuth/elevation, season, weather (Open-Meteo or local sensors) and comfort settings, with motor-protection guards and Telegram notifications. It also ships a Lovelace card (`hai-shutter-table-card`). Docs/UI are bilingual (`translations/en.json`, `he.json`); user-facing README/CHANGELOG are in English.

## Commands

There is no build or lint step and no local Home Assistant runtime in the repo. Validation is CI-only (`.github/workflows/validate.yml`: hassfest + HACS action).

- Run all tests: `python -m unittest discover tests`
- Single test: `python -m unittest tests.test_frontend_registration.<Class>.<test_name>`
- Tests load modules by file path with stubbed `homeassistant` modules (see `_load_frontend()` in `tests/test_frontend_registration.py`) instead of importing the package, so HA need not be installed. Follow that pattern for new tests.
- `scripts/push-to-github.ps1|.bat` and `pull-from-github.ps1|.bat` are Windows helpers for git add/commit/push and pull.

## Workflow rules (from `.cursor/rules/git-sync.mdc`)

After any code change: for user-facing changes bump `version` in `manifest.json` (semver) and add a `CHANGELOG.md` entry (Keep a Changelog format); commit with a `feat:`/`fix:` style message; push to `origin` on the current branch — unless the user says not to.

## Architecture

- `__init__.py` — entry setup: creates the coordinator, forwards to platforms (`PLATFORMS` in `const.py`: `sensor`, `binary_sensor`, `number`, `select`; there is no `switch.py`, so the per-cover "automation" toggle is not a switch platform despite what the README table says), registers services (`services.yaml`), runs `entity_registry_cleanup` (removes entities whose unique IDs are no longer expected), and calls `frontend/` to serve and register the card.
- `coordinator.py` (largest file, ~1000 lines) — the `DataUpdateCoordinator`. Owns environment state (day/night, rain, season, sun position, temperatures), listens to cover state changes, and **applies motor protection**: per-shutter debounce (`CONF_ACTION_DELAY`), manual-override backoff (uses `COMMAND_SUPPRESS_SECONDS` to distinguish own commands from third-party moves), idempotent commands, daily move limit. It issues the actual `cover.open_cover/close_cover` calls and writes the action log.
- `engine.py` — `decide_target(coordinator, cover_id, cfg)` returns a `Decision(target, reason, priority)`. Pure decision logic only (rain → night → season strategy with temperature hysteresis); guards live in the coordinator, not here. Targets are logical (`TARGET_OPEN`/`TARGET_CLOSED`).
- `sun_calc.py` / `season.py` / `location.py` — sun geometry (uses `astral`), including whether direct sun reaches a window given direction (45° steps), eave length, window height and FOV; season classification; location resolution.
- `open_meteo.py` — rain/outdoor-temp forecast fallback when no local sensors are configured.
- `notify.py` — Telegram (bot token or HA notify service) with `normal`/`emergency` priorities, de-duplication and rate limiting.
- `test_mode.py` — formatting for a built-in simulation mode (`CONF_TEST_*` options override day/rain/season/sun/temps so decisions can be exercised without real conditions). Not a unit-test module despite the name.
- `config_flow.py` + `const.py` — config/options flow and all `CONF_*`/`DEFAULT_*` keys. Per-shutter settings live in the config entry and are surfaced as entities (`number`/`select` per cover) that the card edits.
- `frontend/` — `__init__.py` serves `hai-shutter-table-card.js` at `/hai-shutter-manager/...` and registers it as a Lovelace resource (version query string). Order matters: serve the file first, create the new resource, and only then remove legacy `/local` or `/hacsfiles` resources (a past bug, fixed in 0.6.4, broke the card by reversing this; storage-mode resources start `loaded = False`). YAML-mode dashboards get the JS injected as extra module URL.

Adding a new setting generally touches `const.py`, `config_flow.py`, the entity platform file, `translations/en.json` and `he.json`, the card JS, and the engine/coordinator.
