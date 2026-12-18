# ARA 1680 · Caderno de Qualidade do Ar

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Converte leituras de PM2,5, PM10 e ozônio em subíndices AQI simplificados e reporta o pior deles, para cadernos de ar interno e externo.

## O que faz

Pontos de quebra lineares simplificados; o AQI é o maior subíndice.

- PM2,5 (µg/m³): `18`
- PM10 (µg/m³): `40`
- Ozônio (O3) (ppb): `35`

Entradas da demo `[18, 40, 35]` → **Índice de qualidade do ar (AQI) = 62.8205 AQI**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Como rodar

```sh
make serve   # http://127.0.0.1:16800
./bin/ara1680 demo
./bin/ara1680 calc exemplo/entrada.json
./bin/ara1680 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1680","porta":16800}` · `GET /api/demo` · `POST /api/calc` com `{"x":…,"y":…,"z":…}`.

## Testes

```sh
make check   # testes + demo + diff do grafico + exemplo
```
Os testes cobrem a fórmula central, a página trilíngue (dicionários EN/PT/ES com chaves idênticas, seletor, preferência salva) e os três READMEs.

## Privacidade

Local e privado: escuta só em `127.0.0.1:16800`, só biblioteca padrão, zero dependências, sem CDN, sem telemetria, sem conta. A demo é determinística e offline (data de referência fixa 2026-12-18, entradas fictícias).

## Limites honestos

Caderno educacional — não substitui alertas oficiais de qualidade do ar nem orientação médica. Modelo educacional simplificado — as entradas não são validadas contra instrumentos reais e os resultados carregam a incerteza dos fatores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
