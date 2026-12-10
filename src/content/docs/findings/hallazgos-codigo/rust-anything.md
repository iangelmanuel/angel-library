---
title: "Rust Anything: portar una app a Rust con tu agente y comprobar que se comporta igual"
description: "CLI open source (MIT) que graba lo que hace el código original, deja que tu agente de código escriba el port en Rust función a función y solo lo da por terminado cuando todos los casos grabados coinciden. Incluye servidor MCP y skill."
tags: [rust, migracion, agentes, mcp, agent-skill, cli, testing, typescript, python]
sidebar:
  order: 24
draft: false
language: Rust
resourceCategory: Sitio oficial
official: true
website: https://rustanything.ai/
github: https://github.com/erkamyaman/rust-anything
technologies:
  - skills/ia-skills/skill-migrate-to-rust
  - agents/claude-code/claude-code-mcp
  - resources/ia/skills-sh
  - courses/cursos-midudev/aprende-rust
note: "Licencia MIT; los ports generados en tu repositorio son tuyos. Versión 5.3.1 a 10 de diciembre de 2026, en crates.io y npm. El proyecto nació en noviembre de 2026 y publica versiones casi a diario."
warnings:
  - "`record` ejecuta el código real del original con entradas generadas. Trabaja sobre una copia y apunta los servidores a una base de datos de prueba. `--sandbox` corta la red y deja el repositorio en solo lectura, pero en macOS no limita memoria y en Linux aún no se ha probado."
  - "Coincidir en todos los casos grabados no es una prueba formal: el port solo está verificado en las entradas que se ejecutaron. Usa `fuzz`, `--from-tests` y `obligations --check` para ampliar la cobertura."
  - "`enable` edita archivos del proyecto original (un bloque removible) y `setup` modifica la configuración de tus agentes. Revisa los cambios en Git."
  - "Proyecto joven y con cambios muy rápidos: fija la versión si lo usas en CI."
updatedAt: 2026-12-10
---

## En pocas palabras

[Rust Anything](https://github.com/erkamyaman/rust-anything) es una herramienta de línea de comandos para **migrar una aplicación a Rust por partes**. No traduce código: el Rust lo escribe tu agente de código (Claude Code, Codex, Cursor, Gemini CLI, OpenCode…). Lo que hace Rust Anything es **grabar** qué devuelve, lanza e imprime el original, **reproducir** cada caso contra el port y **bloquear** el resultado hasta que todo coincide.

Lo mantiene Erkam Yaman, se publica con licencia **MIT** y ronda las **16 000 estrellas** en GitHub en su primer mes. Se instala desde crates.io, npm, Homebrew, Scoop, `.deb` o Nix.

## Qué problema resuelve

Con agentes, reescribir es barato. Lo difícil es responder a la pregunta siguiente: ¿la versión en Rust hace lo mismo? Misma salida, mismos errores, mismos casos límite. "Compila y pasan mis tests" no basta, porque los tests rara vez cubren todo lo que hace el código.

Rust Anything define "terminado" por **comportamiento observado**: el comando `gate` solo pasa si todos los casos grabados coinciden (incluido el tipo de error) y además pasan `cargo fmt`, `clippy`, `cargo test`, una comprobación de `unsafe`, una de stubs y otra que detecta respuestas grabadas pegadas en el código del port.

## Cómo funciona

1. **`analyze`** genera un plan ordenado de qué portar y qué es arriesgado. No usa ningún modelo y no gasta tokens.
2. **`profile`** mide qué es lo caliente bajo una carga real.
3. **`bridge`** crea un crate de Rust con bindings para una unidad (una función) y stubs en `src/port.rs`.
4. **`record`** ejecuta el original y guarda cada caso. Con `--from-tests -- npx jest` (o `pytest`) convierte la suite existente en casos; `--pin-clock` fija reloj y números aleatorios en ambos lados.
5. El agente escribe el port; **`diff`** reproduce los casos y **`gate`** decide.
6. **`enable`** cambia los llamadores a Rust y **`disable`** lo revierte.

`go` encadena todo para la función más caliente, con un máximo de 3 turnos de agente por defecto (`--rounds`). Funciona de forma automática para TypeScript/JavaScript, Python, Go, Ruby y Java; en los dos primeros activa el port en el sitio, en el resto se detiene tras `gate` y `bench`.

Para **aplicaciones completas** (CLIs y servidores) existe una "puerta de entrada" en Rust: `app record` graba salidas, códigos de salida, archivos escritos o respuestas HTTP; `app front-door` crea un binario que atiende lo ya portado y reenvía el resto al original; `app wire` mueve unidades una a una; y `app lift` deja una app solo en Rust cuando ya nada cae al original. Los efectos secundarios cuentan: con `--effects http,smtp` graba también webhooks y correos.

## Instalación

```bash
cargo install rust-anything
rust-anything setup
rust-anything doctor
```

También con npm:

```bash
npm install -g rust-anything
```

`setup` lo registra en Claude Code, Codex, Cursor, Gemini CLI y OpenCode; `doctor` revisa los runtimes que necesita el original. Cualquier otro cliente [MCP](/agents/claude-code/claude-code-mcp) puede usar `rust-anything mcp`, y la skill se instala sola con la CLI de [skills.sh](/resources/ia/skills-sh):

```bash
npx skills add erkamyaman/rust-anything
```

## Uso

El plan, sin coste de tokens:

```bash
rust-anything analyze .
```

Portar la unidad más caliente, dejando que el agente trabaje hasta que pase `gate`:

```bash
rust-anything go -- <comando-lento-de-tu-app>
```

O indicando el agente y el modelo:

```bash
rust-anything go --agent "claude --model <modelo>" -- <comando-lento>
```

## Lenguajes soportados

| Lenguaje | Estado según el README | Comprobado en |
| --- | --- | --- |
| TypeScript/JavaScript | Verificado | Prettier, ESLint, json-server, Fuse.js, vercel/ms, Maskito |
| Python | Verificado | `colorsys` de CPython |
| Go | Verificado | paquete `path` |
| Ruby | Verificado | `shellwords` de Ruby 3.3 |
| Java | Verificado | JDK 21 tras una fachada |
| C | Verificado | libavutil de ffmpeg, glibc |
| C# | Verificado | Google.Protobuf |
| PHP | Verificado | PEAR `XML_Util` |
| Kotlin, PowerShell, Swift | Probado solo con fixtures | tests del propio repositorio |

"Verificado" significa portado de extremo a extremo sobre código real de terceros; "probado", cubierto por los tests del repositorio. En Kotlin, una prueba en Android coincidió en 279 de 291 casos.

## Resultados publicados

El README enlaza cada ejecución con fechas y comandos. Algunos ejemplos: Prettier con 17 224 de 17 224 ejecuciones idénticas byte a byte; ESLint con 10 585 de 10 585; libavutil de ffmpeg con 226 447 llamadas grabadas coincidentes; y json-server convertido en un binario de 5,3 MB.

Sobre velocidad es prudente: **Rust no es automáticamente más rápido**. Una función pequeña llamada a través del puente una vez por llamada suele ir más lenta que el JIT de JavaScript, y `bench` lo muestra (en Maskito, por ejemplo, dos funciones quedaron más lentas). Compensa portar lo que es caliente o agrupar llamadas.

El README cita también la reescritura del Storefront Renderer de Shopify de Ruby a Rust como el mismo enfoque, pero aclara que **Shopify no usó Rust Anything**.

## Cuándo conviene y cuándo no

Conviene cuando quieres migrar de forma incremental, con el original en marcha y un interruptor para volver atrás, o cuando necesitas evidencia de que el port se comporta igual antes de aceptarlo.

No conviene si el código depende mucho de estado externo difícil de reproducir, o si no tienes una carga representativa para grabar: sin buenos casos, `gate` solo confirma lo poco que se ejecutó.

## Alternativas

| Opción | Diferencia |
| --- | --- |
| [Migrate to Rust (Google)](/skills/ia-skills/skill-migrate-to-rust) | Skill para un port completo con PGO y telemetría; paridad por semillas, sin convivencia con el original |
| Anneal (Google) | Prueba código Rust contra una especificación; `gate` lo ejecuta si está instalado. Complementario, no alternativo |
| Prompt libre al agente | Sin grabación ni criterio de terminado |

## Límites y precauciones

- **No es una prueba.** Comprueba que el port coincide en los casos ejecutados; el propio README lo dice.
- **Mensajes de error.** Por defecto se ignoran; `record --messages` los incluye en la comparación.
- **Privacidad.** Según el README no tiene telemetría ni cuenta, y la CLI, el MCP y la skill no envían código ni grabaciones. Solo sale a la red lo que ejecutas tú o ejecuta tu agente (Cargo, gestores de paquetes, la base de RustSec).
- **Ojo con imitaciones.** El autor advierte de que no existe ninguna moneda o token de Rust Anything.

## Fuentes

- [Repositorio y README](https://github.com/erkamyaman/rust-anything)
- [Documentación oficial](https://rustanything.ai/)
- [Resultados en proyectos reales](https://github.com/erkamyaman/rust-anything/blob/main/docs/real-world.md)
- [Estado por lenguaje](https://github.com/erkamyaman/rust-anything/blob/main/docs/STATUS.md)
- [Paquete en crates.io](https://crates.io/crates/rust-anything)
- [Paquete en npm](https://www.npmjs.com/package/rust-anything)
