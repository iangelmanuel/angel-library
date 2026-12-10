---
title: "Freehand: el harness de Microsoft Research que deja las decisiones al modelo"
description: "Harness de agentes open source (MIT) con un prompt de unas 200 palabras, una sola herramienta bash y un contexto que gestiona el propio modelo. En el paper de sus autores supera en nota y coste a Codex, Claude Code y Gemini CLI con modelos de frontera, y queda por detrás con modelos más pequeños."
tags: [freehand, harness, agentes, microsoft-research, bash, benchmarks, python, agentopt]
sidebar:
  order: 27
draft: false
runtime: Python 3.10+ (macOS, Linux, WSL2)
resourceCategory: ia
official: true
website: https://microsoft.github.io/FreeHand/
github: https://github.com/microsoft/FreeHand
technologies:
  - findings/hallazgos-ia/deepseek-harness
  - agents/agents-fundamentos/coding-agents-fundamentals
  - agents/agents-fundamentos/agent-safe-workflow
note: "Licencia MIT. Versión alfa (0.1.5, paquete `freehand-ai` en PyPI). Sin soporte nativo para Windows todavía: usa WSL2. Necesita una cuenta de ChatGPT Plus/Pro o una clave de API de un proveedor."
warnings:
  - "No tiene sandbox ni pide aprobación: cada comando del modelo se ejecuta con tus permisos, tu red, tus credenciales y tus variables de entorno. Para código que no sea de confianza, ejecútalo en un contenedor o una VM."
  - "Un archivo o una página hostil puede intentar dirigir al modelo (inyección de prompts) y, sin sandbox, un modelo dirigido puede hacer lo mismo que cualquier comando. Solo carga `AGENTS.md` y skills en carpetas que marques como de confianza."
  - "Las sesiones en `~/.freehand/sessions/` se guardan en texto plano con todo lo que vio el modelo, incluidos secretos que imprima un comando. `/undo` no es una copia de seguridad."
  - "Los resultados de los benchmarks son del propio equipo de Microsoft Research, en su paper, no una evaluación independiente."
  - "Los instaladores de escritorio son vistas previas sin firmar; en macOS hay que quitar el atributo de cuarentena a mano."
updatedAt: 2026-12-10
---

## En pocas palabras

[Freehand](https://github.com/microsoft/FreeHand) es un **harness de agentes**: el programa que rodea a un modelo de lenguaje y decide qué instrucciones recibe, qué herramientas puede usar y qué recuerda entre turnos. Claude Code, Codex o Gemini CLI son harnesses; Freehand es una alternativa con la filosofía contraria.

Lo publica **Microsoft Research** en la organización oficial `microsoft` de GitHub, dentro de su serie de proyectos **AgentOpt**, con licencia MIT y un [paper en arXiv](https://arxiv.org/abs/2612.02442) ("Freehand: The Bitter Lesson Comes to Agent Harnesses"). Salió en diciembre de 2026 y ronda las **10 000 estrellas**.

## Qué problema resuelve

Los harnesses habituales vienen muy configurados: prompts de sistema largos con reglas y flujos, más de 20 herramientas prediseñadas, tiempos de espera fijos y compactación automática del contexto al llegar a un umbral. Todo eso se decide antes de que el modelo vea la tarea.

Los autores aplican la idea de la **"lección amarga"** (*The Bitter Lesson*, de Richard Sutton): el conocimiento que se programa a mano en un sistema de IA ayuda al principio, pero acaba superado por métodos generales. Su tesis es que esas ayudas son una muleta para modelos débiles y una jaula para los de frontera.

## Cómo funciona

| Decisión | Harness típico | Freehand |
| --- | --- | --- |
| Estrategia | Reglas, flujos y recordatorios en un prompt largo | Un prompt descriptivo de unas 200 palabras, sin reglas |
| Herramientas | Decenas, prediseñadas | Una sola: `bash`; el modelo construye lo que necesita |
| Tiempos | Timeouts e intervalos fijos | El modelo fija el timeout de cada comando y puede lanzar trabajos en segundo plano |
| Memoria | Compactación automática a un umbral | El modelo poda su propio historial |

Antes de empezar, el modelo ve unos 350 tokens y una herramienta. Tras cada turno recibe además un **medidor** con el tamaño del contexto, los tokens (y cuántos venían de caché), el coste y el tiempo transcurrido. La compactación automática existe como opción, desactivada por defecto.

La parte para humanos sí es completa: interfaz de terminal, interfaz web local (`freehand web`), app de escritorio en beta, sesiones que se retoman, deshacer por turno, cambio de modelo en caliente y exportación a HTML. También expone el agente por ACP (Agent Client Protocol) para editores.

## Instalación

Soporta macOS y Linux; en Windows, a través de WSL2.

```bash
pip install freehand-ai
```

O como herramienta de `uv`:

```bash
uv tool install freehand-ai
```

El README ofrece también un script `install.sh` que instala `uv` si falta y Freehand con su propio Python 3.12. Revísalo antes de ejecutarlo.

## Uso

```bash
freehand login
cd tu/proyecto
freehand
freehand -c
freehand -p "fix the failing test"
freehand web
```

`freehand login` usa una cuenta de ChatGPT Plus o Pro; con `freehand login openai` o `freehand login anthropic` usas una clave de API. Admite también Amazon Bedrock, Azure OpenAI, Claude en Microsoft Foundry, Google Vertex AI, cualquier API compatible con Chat Completions y pasarelas como LiteLLM. `-p` ejecuta sin interfaz: actividad por stderr y el resumen final por stdout.

## Qué dicen sus benchmarks

En el paper, Freehand se compara con los harnesses de cada fabricante (Codex, Claude Code, Gemini CLI) y con OpenCode, Pi, DeepSeek Harness y mini-swe-agent, **usando el mismo modelo** en cada comparación. No compara modelos entre sí, sino el envoltorio.

En 11 configuraciones (cinco benchmarks con GPT-6-astra, Claude Opus 5.5 y Gemini 4 Carbon) obtuvo la nota más alta y el coste más bajo en todas. Frente a los harnesses oficiales, de media, **5,1 puntos más a un 45 % menos de coste**. Algunos datos de la tabla del README:

| Benchmark | Modelo | Freehand | Harness oficial |
| --- | --- | --- | --- |
| Terminal-Bench 4 | Claude Opus 5.5 | 61,9 % · 3,38 $ | Claude Code 54,9 % · 4,91 $ |
| Terminal-Bench 4 | GPT-6-astra | 57,1 % · 3,34 $ | Codex 54,6 % · 6,13 $ |
| Terminal-Bench 4 | Gemini 4 Carbon | 57,1 % · 8,76 $ | Gemini CLI 49,5 % · 13,72 $ |
| OSWorld 2.1 | GPT-6-astra | 76,2 % · 4,51 $ | Codex 68,3 % · 15,33 $ |
| Terminal-Bench Science | Claude Opus 5.5 | 55,2 % · 8,16 $ | Claude Code 54,3 % · 12,86 $ |

Las cifras son nota y coste por tarea. La ventaja varía mucho: en algunos casos es de menos de un punto.

**Con modelos más pequeños el orden se invierte.** En Terminal-Bench 4, el harness oficial gana con GPT-6 Sol (Codex 34,9 % frente a 29,2 %), Claude Sonnet 5.5 (Claude Code 41,6 % frente a 34,9 %) y DeepSeek V4.1 Flash (DeepSeek Harness 28,9 % frente a 23,8 %). Los propios autores recomiendan usarlo solo con modelos de frontera.

## Cuándo conviene y cuándo no

Conviene para experimentar con modelos de frontera en tareas largas de terminal, para comparar harnesses o para estudiar qué pasa cuando se le quita estructura al agente.

No conviene con modelos pequeños o baratos, en máquinas con credenciales sensibles sin aislamiento, ni en equipos que necesitan aprobación por comando o políticas de permisos: Freehand no las tiene. Para eso, un harness con permisos y sandbox como Claude Code o Codex encaja mejor.

## Alternativas

| Harness | Enfoque |
| --- | --- |
| Claude Code, Codex, Gemini CLI | Harnesses oficiales con muchas herramientas, permisos y compactación automática |
| [DeepSeek Harness](/findings/hallazgos-ia/deepseek-harness) | Runtime componible por plugins sobre Cordis |
| mini-swe-agent | Otro harness mínimo que usa solo bash; Freehand también lo supera en el paper |

## Límites y precauciones

- **Alfa.** La API, la configuración y el formato de sesiones pueden cambiar entre versiones.
- **Sin sandbox.** El límite de seguridad lo pones tú. El repositorio incluye una [guía para ejecutarlo en contenedor](https://github.com/microsoft/FreeHand/blob/main/docs/container.md). Un hook `pre_bash` en `~/.freehand/config.json` puede revisar y rechazar comandos.
- **Variables de entorno.** Los comandos heredan tus claves de API salvo que configures `shell_environment_policy` para excluir las variables con `KEY`, `SECRET` o `TOKEN`.
- **Telemetría.** No envía analíticas. Las interfaces web y de escritorio cargan favicons de enlaces públicos desde el servicio de Google.
- **Marcas.** No está afiliado a OpenAI, Anthropic ni Google; los nombres de sus productos aparecen solo para la comparación.

## Fuentes

- [Repositorio y README](https://github.com/microsoft/FreeHand)
- [Página del proyecto](https://microsoft.github.io/FreeHand/)
- [Paper en arXiv (2612.02442)](https://arxiv.org/abs/2612.02442)
- [Modelo de seguridad](https://github.com/microsoft/FreeHand/blob/main/docs/security.md)
- [Paquete `freehand-ai` en PyPI](https://pypi.org/project/freehand-ai/)
