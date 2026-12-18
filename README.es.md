# ARA 1680 · Cuaderno de Calidad del Aire

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Convierte lecturas de PM2,5, PM10 y ozono en subíndices AQI simplificados y reporta el peor, para cuadernos de aire interior y exterior.

## Qué hace

Puntos de corte lineales simplificados; el AQI es el mayor subíndice.

- PM2,5 (µg/m³): `18`
- PM10 (µg/m³): `40`
- Ozono (O3) (ppb): `35`

Entradas de la demo `[18, 40, 35]` → **Índice de calidad del aire (AQI) = 62.8205 AQI**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Cómo ejecutarlo

```sh
make serve   # http://127.0.0.1:16800
./bin/ara1680 demo
./bin/ara1680 calc exemplo/entrada.json
./bin/ara1680 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1680","porta":16800}` · `GET /api/demo` · `POST /api/calc` con `{"x":…,"y":…,"z":…}`.

## Pruebas

```sh
make check   # pruebas + demo + diff del gráfico + ejemplo
```
Las pruebas cubren la fórmula central, la página trilingüe (diccionarios EN/PT/ES con claves idénticas, selector, preferencia guardada) y los tres README.

## Privacidad

Local y privado: escucha solo en `127.0.0.1:16800`, solo biblioteca estándar, cero dependencias, sin CDN, sin telemetría, sin cuenta. La demo es determinista y offline (fecha de referencia fija 2026-12-18, entradas ficticias).

## Límites honestos

Cuaderno educativo — no sustituye alertas oficiales de calidad del aire ni consejo médico. Modelo educativo simplificado — las entradas no se validan contra instrumentos reales y los resultados llevan la incertidumbre de los factores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
