# Urban Trees & Green Guide · ARA 6059

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6059/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6059/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Trees & Green Guide logo">

**Guide to urban tree species.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to urban tree species. The demo is offline and deterministic: same input, same output, every time.

- Leaf shape, bark and fruit identify most street species; when in doubt, note the doubt instead of guessing a name.
- Native species feed local birds and insects: the guide marks them so the next planting chooses with the neighborhood in mind.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline. For health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60590> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Species to catalog** = `45.0`
- **Already cataloged** = `9.0`
- **Species per week** = `3.0`
- **Weeks of cataloging** = `9.0`

Outputs:

- **Species still to catalog**: `36.0`
- **Needed per week**: `4.0`
- **Projected cataloged**: `36.0`
- **Catalog progress (%)**: `20.0`

```console
$ ./bin/ara6059 demo
Urban Trees & Green Guide
{"agent": "ara6059", "name": "Urban Trees & Green Guide", "inputs": [45.0, 9.0, 3.0, 9.0], "result": [36.0, 4.0, 36.0, 20.0]}
$ ./bin/ara6059 calculate 45.0 9.0 3.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6059","port":60590}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Collection days, eco-points and tree work follow your city services: check official schedules before acting. Leaf shape, bark and fruit identify most street species; when in doubt, note the doubt instead of guessing a name.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
