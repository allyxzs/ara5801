# ✨ ARA 5801 · Organizador · Constelaciones

[![CI](https://github.com/allyxzs/ara5801/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5801/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5801/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5801/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5801/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Constelaciones** en el rol de **Organizador**. **Función:** Entrenamiento de reconocimiento de constelaciones por estaciones. Organiza registros, equipos, listas y responsabilidades.

- ✨ Entrenamiento de reconocimiento de constelaciones por estaciones
- ✨ Constelaciones: mantén registros ordenados por grupo y fecha
- ✨ Deja que tus ojos se adapten a la oscuridad por 20 minutos
- ✨ Revisa antes fecha, lugar, fase de la Luna y condiciones del cielo

## Captura
![ARA 5801 screenshot](docs/screenshot.png)

## Demostración
![ARA 5801 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5801.cr` with specs in `spec/ara5801_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
