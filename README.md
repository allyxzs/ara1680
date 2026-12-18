# ARA 1680 · Air Quality Notebook

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Turns PM2.5, PM10 and ozone readings into simplified AQI sub-indices and reports the worst one, for indoor and outdoor notebooks.

## What it does

Simplified linear breakpoints; the AQI is the maximum sub-index.

- PM2.5 (µg/m³): `18`
- PM10 (µg/m³): `40`
- Ozone (O3) (ppb): `35`

Demo inputs `[18, 40, 35]` → **Air quality index (AQI) = 62.8205 AQI**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Run it

```sh
make serve   # http://127.0.0.1:16800
./bin/ara1680 demo
./bin/ara1680 calc exemplo/entrada.json
./bin/ara1680 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1680","porta":16800}` · `GET /api/demo` · `POST /api/calc` with `{"x":…,"y":…,"z":…}`.

## Tests

```sh
make check   # tests + demo + grafico diff + example
```
Tests cover the core formula, the trilingual page (EN/PT/ES dictionaries with identical keys, selector, saved preference) and the three READMEs.

## Privacy

Local-first and private: binds only to `127.0.0.1:16800`, standard library only, zero dependencies, no CDN, no telemetry, no account. The demo is deterministic and offline (fixed reference date 2026-12-18, fictional inputs).

## Honest limits

Educational notebook only — it does not replace official air-quality alerts or medical advice. Simplified educational model — inputs are not validated against real instruments and results carry the uncertainty of the stated factors.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
