# Planificador de Juegos de Palabras · ARA 4585

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4585/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4585/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Juegos de Palabras logo">

**Planificador local de juegos de palabras con metas, tareas, plazos y recordatorios en el dispositivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador local de juegos de palabras con metas, tareas, plazos y recordatorios en el dispositivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Un plan con plazo se vuelve un número semanal: lo que falta dividido por las semanas restantes. Ajusta el ritmo, no la diversión.
- Los juegos de palabras premian las letras raras: aprende las palabras de dos letras, ten un diccionario de la casa y acuerda los nombres propios antes.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la mesa es para las personas primero.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus juegos o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:45850> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Sesiones de juegos de palabras planificadas** = `34.0`
- **Ya hecho** = `8.5`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `8.0`

Salidas:

- **Falta hacer**: `25.5`
- **Necesario por semana**: `3.19`
- **Proyección al plazo**: `16.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4585 demo
Word Games Planner
{"agent": "ara4585", "name": "Word Games Planner", "inputs": [34.0, 8.5, 1.0, 8.0], "result": [25.5, 3.19, 16.5, 25.0]}
$ ./bin/ara4585 calculate 34.0 8.5 1.0 8.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4585","port":45850}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de juego nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin apuestas y sin dinero real, sin cuentas y sin rastreo. El contenido de dados y suerte enseña solo probabilidad y nunca recomienda apostar. Los juegos de palabras premian las letras raras: aprende las palabras de dos letras, ten un diccionario de la casa y acuerda los nombres propios antes.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (45xx · Juegos de Tablero, RPG y Juegos Analógicos).
