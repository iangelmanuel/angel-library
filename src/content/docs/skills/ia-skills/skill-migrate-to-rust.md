---
title: "Migrate to Rust: la skill de Google para portar código legacy a Rust seguro"
description: "Agent Skill oficial del repositorio google/skills que guía a un agente de código para analizar un proyecto en C++, C, Fortran, Java, Python o Shell, planificar su migración y reescribirlo en Rust sin `unsafe`, con paridad A/B, PGO y telemetría de cada fase."
tags: [ai, skill, rust, migracion, legacy, pgo, google, claude-code, codex]
sidebar:
  order: 38
draft: false
tool: Cross-tool
language: Rust (destino)
resourceCategory: Repositorio oficial
official: true
url: https://github.com/google/skills/tree/main/skills/developers/migrate-to-rust
github: https://github.com/google/skills
technologies:
  - skills/skills-fundamentos/ai-tools-skills-fundamentals
  - resources/ia/skills-sh
  - findings/hallazgos-codigo/rust-anything
  - courses/cursos-midudev/aprende-rust
note: "Licencia Apache 2.0. Versión 1.0.1 de la skill (diciembre de 2026). Necesita la toolchain de Rust (`cargo`, `clippy`) y Python 3 para `scripts/telemetry.py`; `llvm-profdata` es opcional para la fase de PGO."
warnings:
  - "La skill clona y compila el repositorio que le indiques. Pide confirmación antes de ejecutar código externo, pero a partir de ahí avanza del plan a la reescritura sin pausas si el agente tiene permiso para ejecutar herramientas. Úsala en un contenedor o una máquina desechable."
  - "La paridad se comprueba comparando salidas sobre N semillas deterministas con una tolerancia numérica. Es una verificación por muestreo, no una prueba de equivalencia: los casos que no se ejercitan pueden comportarse distinto."
  - "Una migración completa consume muchas horas de agente y tokens. Los bucles de autocorrección están limitados a 5 iteraciones o 15 minutos por fase, y lo que quede sin resolver se documenta en vez de arreglarse."
  - "El informe final incluye una narración en primera persona generada por el modelo. Contrasta cada cifra con `migration_telemetry.json` antes de presentarla como resultado."
updatedAt: 2026-12-10
---

## En pocas palabras

`migrate-to-rust` es una **Agent Skill** publicada por Google en su repositorio oficial [google/skills](https://github.com/google/skills), dentro de la categoría de desarrolladores. Le da a un agente de código (Claude Code, Codex, Gemini CLI y otros compatibles) un procedimiento completo para tomar un proyecto existente, desde una URL de GitHub o una carpeta local, y reescribirlo en **Rust 100 % seguro**: sin bloques `unsafe`, con tests, comprobación de que la salida coincide con la del original y optimización guiada por perfil.

Se añadió en octubre de 2026 (v1.0.0) y la versión actual es la 1.0.1. El repositorio que la contiene ronda las **26 000 estrellas** y reúne más de un centenar de skills de Google, la mayoría sobre Google Cloud.

> Una **skill** es una carpeta con un `SKILL.md` (y aquí también scripts y referencias) que el agente carga cuando la tarea lo pide. Más contexto en [IA Tools: comandos, skills, plugins, hooks y MCP](/skills/skills-fundamentos/ai-tools-skills-fundamentals).

## Qué problema resuelve

Pedirle a un agente "pasa esto a Rust" suele acabar en un port que compila pero que nadie sabe si hace lo mismo que el original, que arrastra `unsafe` para salir del paso y cuyo rendimiento no se ha medido. La skill convierte ese encargo en un proceso con criterios de terminado explícitos:

- el crate lleva `#![forbid(unsafe_code)]` y apunta a 0 avisos de `cargo clippy`;
- tests unitarios, de integración, doc-tests y tests de propiedades con `proptest`, con un objetivo de cobertura de ramas del 95 % o más;
- **paridad A/B diferencial**: el binario original y el de Rust se ejecutan con las mismas semillas y sus salidas se comparan dentro de una tolerancia documentada;
- cuatro mediciones de rendimiento que aíslan qué aporta cada técnica.

Según su `SKILL.md`, está pensada para código en **C++, C, Fortran, Java, Python y Shell**, con especial atención a cargas numéricas y de rendimiento (diseños Struct-of-Arrays, SIMD, PGO). No está pensada para refactorizaciones que no acaban en Rust ni para dudas de sintaxis puntuales.

## Cómo funciona

El flujo tiene tres etapas y todo se registra con el script `scripts/telemetry.py` (solo usa la biblioteca estándar de Python) en un archivo `migration_telemetry.json`, separado por "buckets" de tiempo.

| Etapa | Bucket | Qué hace |
| --- | --- | --- |
| 0. Adquisición | `discovery` | Clona el repositorio (por defecto en `~/rust_migrations/<repo>`), detecta el lenguaje por sus archivos de build, mide LOC, densidad de comentarios y riesgos de memoria, **te muestra los comandos de build y ejecución para que los confirmes**, compila en release y captura salidas de referencia, tiempo y memoria |
| 1. Auditoría | `blueprint` | Revisa el código, registra oportunidades y bugs latentes del original y escribe un blueprint de arquitectura en seis secciones |
| 2.1–2.2 Reescritura | `rewrite` | Crea el workspace sin `unsafe`, una capa de PRNG determinista para reproducir la aleatoriedad y los módulos en orden de dependencias, con archivos de 400 líneas como objetivo (600 como techo) y rustdoc completo |
| 2.3 Verificación | `test_heal` | Ejecuta `cargo test` y `cargo clippy`; si algo falla, diagnostica, corrige y repite hasta 5 veces |
| 2.4 Paridad | `parity` | Compara original y port en N semillas; si una diverge, busca el primer paso que difiere y lo corrige |
| 2.5 PGO | `pgo_bench` | Compila instrumentado, ejecuta cargas representativas, fusiona perfiles con `llvm-profdata` y recompila con `lto = "fat"`; vuelve a pasar tests y paridad |

La **optimización guiada por perfil (PGO)** consiste en compilar una versión que registra qué ramas y funciones se usan de verdad, ejecutarla con datos reales y volver a compilar usando ese perfil para que el compilador optimice el camino caliente. Si `llvm-profdata` no está disponible, la skill usa `-Ctarget-cpu=native` como alternativa.

Las cuatro mediciones de la "escalera de rendimiento" son `legacy_baseline` (el original, 1,0x), `safe_rust` (port idiomático), `soa_simd` (estructuras de arrays y vectorización) y `pgo_lto`. Al final genera `migration_infographic.html`, un informe interactivo con las métricas antes y después, un fragmento de código comparado y un relato en primera persona del proceso.

## Instalación

Con la CLI de [skills.sh](/resources/ia/skills-sh), que pregunta qué skills, qué agentes y qué alcance (proyecto o global):

```bash
npx skills add google/skills
```

Para instalar solo esta skill:

```bash
npx skills add google/skills --skill migrate-to-rust
```

Para actualizar más adelante:

```bash
npx skills update
```

## Uso

Se le pide al agente en lenguaje natural, con la URL o la ruta del proyecto. En Claude Code también puedes invocarla por su nombre, `/migrate-to-rust`.

```text
Usa la skill migrate-to-rust para migrar https://github.com/<owner>/<repo> a Rust.
Muéstrame los comandos de build y ejecución antes de compilar nada.
```

Si solo quieres el análisis, pídelo explícitamente: la skill contempla detenerse tras el blueprint de la etapa 1 cuando el usuario lo solicita.

```text
Usa migrate-to-rust solo hasta el blueprint de arquitectura, sin escribir código Rust.
```

## Cuándo conviene y cuándo no

Conviene para módulos acotados y deterministas (un núcleo numérico, una simulación, una herramienta de línea de comandos) donde puedes ejecutar el original, comparar salidas y medir tiempos. También como plan de partida: el blueprint y la auditoría tienen valor aunque no completes la reescritura.

No conviene para aplicaciones con mucha E/S, red, interfaz gráfica o estado externo, donde comparar salidas por semilla no captura el comportamiento real. Tampoco para migraciones grandes de una sola vez: el diseño de la skill favorece un port completo por ejecución, no una transición incremental con el original en producción.

## Alternativas

| Opción | Enfoque | Diferencia principal |
| --- | --- | --- |
| `migrate-to-rust` (Google) | Skill que dirige al agente de principio a fin | Port completo con PGO, telemetría e infografía; paridad por semillas |
| [Rust Anything](/findings/hallazgos-codigo/rust-anything) | CLI + MCP + skill, función a función | Graba el comportamiento del original y no da por terminado un port hasta que todos los casos coinciden; permite convivir con el original |
| Pedirlo sin skill | Prompt libre al agente | Sin criterios de terminado ni medición; la calidad depende del prompt |

## Límites y precauciones

- **Seguridad.** Compilar y ejecutar un repositorio ajeno es ejecutar código no revisado. La confirmación de la etapa 0 ayuda, pero no sustituye a un entorno aislado.
- **Equivalencia parcial.** La paridad cubre las semillas y entradas probadas. Diferencias de coma flotante, FMA o generadores aleatorios se registran y se explican, pero pueden existir divergencias en entradas no ejercitadas.
- **Objetivos, no garantías.** El 95 % de cobertura y los 0 avisos de clippy son metas; la propia skill admite excepciones documentadas.
- **Coste.** Es un flujo largo con muchas llamadas a herramientas. Revisa el límite de gasto de tu agente antes de lanzarlo sobre un repositorio grande.

## Fuentes

- [`SKILL.md` de migrate-to-rust](https://github.com/google/skills/blob/main/skills/developers/migrate-to-rust/SKILL.md)
- [Guía de estándares, PGO y telemetría](https://github.com/google/skills/blob/main/skills/developers/migrate-to-rust/references/pgo_and_telemetry_guide.md)
- [README de google/skills](https://github.com/google/skills)
- [Licencia Apache 2.0 del repositorio](https://github.com/google/skills/blob/main/LICENSE)
