# Illustrated Watercolour Curator · ARA 5089

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5089/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5089/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Illustrated Watercolour Curator logo">

**illustrated watercolour curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

illustrated watercolour curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the shelf you actually have: works you own, minutes and notes on this device beat any global top-ten list, and excerpts stay short and credited.
- Watercolour plans backwards: save the whites first, glaze light to dark, and stop one wash before you think it needs it.
- Progress is information, not pressure: a slower drawing week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your pages, scenes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:50890> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (watercolour illustrations)** = `44.0`
- **Already ranked** = `11.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `8.0`

Outputs:

- **Still to rank**: `33.0`
- **Needed per week**: `4.12`
- **Projected ranked**: `27.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5089 demo
Illustrated Watercolour Curator
{"agent": "ara5089", "name": "Illustrated Watercolour Curator", "inputs": [44.0, 11.0, 2.0, 8.0], "result": [33.0, 4.12, 27.0, 25.0]}
$ ./bin/ara5089 calculate 44.0 11.0 2.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5089","port":50890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and protected works only in short credited excerpts, without redistribution only. Respect copyright: protected works only in short credited excerpts, without redistribution; draw and publish your own work or work you are licensed for. Watercolour plans backwards: save the whites first, glaze light to dark, and stop one wash before you think it needs it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (50xx · Animation, Comics & Illustration).
