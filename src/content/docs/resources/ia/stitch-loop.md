---
title: "Stitch Loop — agente de producto de Google Labs que abre pull requests"
description: "Experimento de Google Labs (noviembre de 2026): un agente de larga duración que se conecta al código en GitHub y a métricas del producto, propone mejoras de seguridad, latencia, accesibilidad u objetivos propios y las entrega como pull requests que revisa una persona; acceso por lista de espera."
tags: [ai, agentes, google, google-labs, stitch, github, pull-requests, seguridad, accesibilidad, rendimiento]
draft: false
resourceCategory: ia
official: true
url: https://stitch.google.com/loop/
technologies:
  - agents/agents-fundamentos/coding-agents-fundamentals
  - agents/agents-fundamentos/agent-safe-workflow
  - resources/servicios/coderabbit
  - skills/skills-fundamentos/design-md
note: "Es un experimento de Google Labs con acceso por lista de espera (prioridad para Google AI Ultra). Google no ha publicado precios."
warnings:
  - "Necesita acceso a tu repositorio y a datos del producto (logs, comportamiento de usuarios, feedback). El anuncio no explica cómo se almacenan ni cuánto se conservan: revísalo antes de conectar datos personales o código confidencial."
  - "Los cambios llegan como pull requests y nada se fusiona sin revisión, pero la revisión es tuya: un PR generado por IA puede introducir errores o dependencias que no pediste."
updatedAt: 2026-12-10
---

**Stitch Loop** es un **agente de producto** de [Google Labs](https://labs.google/), anunciado el 18 de noviembre de 2026 en el blog de Google. Se conecta a tu código y a métricas reales del producto, busca qué mejorar (vulnerabilidades, latencia, accesibilidad u objetivos que definas tú), escribe el cambio en un entorno aislado y lo entrega como **pull request** en GitHub. Forma parte de **Stitch**, la herramienta de Google para pasar de ideas a interfaces.

## En pocas palabras

- **Qué es:** un agente de larga duración ("always-on") que sigue trabajando después del lanzamiento, no un asistente que responde y se detiene.
- **Qué entrega:** pull requests con el cambio propuesto y, cuando aplica, capturas y vídeos.
- **Control:** según Google, "nada se fusiona hasta que revises el PR".
- **Acceso:** lista de espera global abierta desde el anuncio. No hay precio publicado.

Un **agente de programación** es un modelo de IA que no solo responde, sino que lee código, ejecuta herramientas y propone cambios con cierta autonomía (ver [agentes de programación](/agents/agents-fundamentos/coding-agents-fundamentals)).

## Qué problema resuelve

El argumento de Google: los agentes de programación ayudan a construir rápido, pero "su trabajo termina en cuanto se fusiona el pull request". El trabajo posterior al lanzamiento (parchear vulnerabilidades, entender por qué cae el registro de usuarios, bajar la latencia) queda para el equipo. Stitch Loop está pensado para equipos pequeños que no tienen tiempo de vigilar esas métricas de forma continua.

## Cómo funciona

Cada "loop" (bucle) persigue un objetivo y repite cuatro pasos:

1. **Sugerencias:** detecta oportunidades a partir de evidencia del producto.
2. **Soluciones:** cada sugerencia trae una o varias soluciones con sus ventajas, inconvenientes y alcance, y opciones visuales si hay cambios de diseño.
3. **Construcción:** eliges una dirección y el agente escribe el código en un **sandbox aislado en la nube** y abre el pull request.
4. **Reflexión:** vigila los resultados reales, aprende de lo que funcionó y de lo que no, y sigue observando la métrica después de cumplir el objetivo.

### Fuentes de datos

- **Código:** conectado a través de GitHub (con una GitHub App de Google Labs).
- **Contexto del producto:** logs, comportamiento de usuarios y feedback, mediante más de 180 integraciones, servidores MCP propios o subidas locales con la CLI. Un **servidor MCP** (Model Context Protocol) es un adaptador estándar que da a un modelo acceso a una herramienta o fuente de datos.

### Bucles incluidos

| Bucle          | Qué hace                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| Seguridad      | Combina Gemini 4 Carbon con [CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/), el agente de seguridad de código de Google DeepMind; cada hallazgo trae evidencia y un PR con la corrección |
| Latencia       | Busca mejoras de rendimiento                                                                              |
| Accesibilidad  | Busca problemas de accesibilidad                                                                          |
| Personalizados | Objetivos propios, por ejemplo mejorar la conversión del checkout                                         |

### Integraciones

- **Stitch CLI y MCP:** otros agentes de programación (Google pone como ejemplo Antigravity) pueden leer el contexto persistente del producto que mantiene Stitch Loop.
- **Slack:** mencionando `@stitch` recibes resúmenes diarios y puedes crear bucles nuevos.

## Cómo acceder

Únete a la [lista de espera](https://stitch.google.com/loop/waitlist) con una cuenta de Google. Los usuarios elegibles de Google AI Ultra tienen prioridad. Google pide feedback en su servidor de Discord de Google Labs.

## Cuándo conviene y cuándo no

**Conviene** a equipos pequeños con un producto ya publicado, código en GitHub y métricas que nadie revisa a diario, que quieren propuestas concretas en forma de PR en lugar de alertas.

**No conviene** si no puedes compartir código o datos de usuarios con un servicio externo, si tu código no está en GitHub, o si no tienes capacidad para revisar PRs con el mismo rigor que los de una persona. Tampoco para producción crítica mientras sea un experimento sin precio ni condiciones de servicio publicadas para el producto.

## Alternativas

| Herramienta                                    | Enfoque                                                                |
| ---------------------------------------------- | ---------------------------------------------------------------------- |
| Stitch Loop                                    | Agente continuo guiado por métricas del producto; propone y abre PRs   |
| [CodeRabbit](/resources/servicios/coderabbit)  | Revisa los PRs que abres tú; no busca mejoras por su cuenta            |
| Agentes de programación (Claude Code, Codex, Cursor) | Trabajan cuando se lo pides, en tu repositorio o en la nube      |

## Límites y precauciones

- **No confundir con la skill `stitch-loop`.** El repositorio [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) tiene una skill con el mismo nombre que genera sitios web de varias páginas a partir de un prompt. No es este producto.
- **Privacidad sin detallar.** El anuncio no describe retención ni uso de los datos conectados; solo enlaza la política de privacidad general de Google.
- **Revisión humana real.** Que nada se fusione sin tu aprobación solo protege si revisas cada PR. Aplica las mismas reglas que con cualquier agente (ver [flujo de trabajo seguro con agentes](/agents/agents-fundamentos/agent-safe-workflow)).
- **Madurez.** Es un experimento de Labs: funciones, acceso y existencia del producto pueden cambiar.

## Fuentes

- [Anuncio en el blog de Google: "Introducing Stitch Loop"](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-loop/)
- [stitch.google.com/loop](https://stitch.google.com/loop/) y [lista de espera](https://stitch.google.com/loop/waitlist)
- [Publicación de Google Labs en X](https://x.com/GoogleLabs/status/2123102389775573314)
- [CodeMender, de Google DeepMind](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/)
