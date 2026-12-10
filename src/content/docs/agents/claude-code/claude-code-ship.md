---
title: "/ship y Claude Ship: guía práctica para llevar PR a producción"
description: "Resumen de la guía oficial de Anthropic, firmada por Addy Osmani, para delegar en Claude Code el trabajo posterior a abrir un pull request: /code-review, /ship, /steward, reglas en CLAUDE.md, REVIEW.md y skills, y la puesta en marcha de Claude Ship en un equipo."
tags: [ai, claude-code, code-review, pull-request, github, claude-ship, skills]
sidebar:
  order: 11
draft: false
tool: Claude Code
resourceCategory: Documentación oficial
official: true
website: https://claude.dev/blog/the-work-after-you-open-a-pr/
url: https://code.claude.com/docs/en/ship-command
technologies:
  - agents/claude-code/claude-code-claude-md
  - agents/claude-code/claude-code-skills
  - agents/claude-code/claude-code-hooks
  - agents/claude-code/claude-code-settings
  - agents/agents-fundamentos/agent-safe-workflow
note: "Guía publicada el 24 de noviembre de 2026 en el blog oficial claude.dev. /ship requiere Claude Code v2.1.330 o posterior, GitHub CLI 2.63+ (con gh auth login) y git 2.38+. Claude Ship (los agentes en la nube) es solo para planes Team y Enterprise."
warnings:
  - "Durante la vigilancia, Claude fusiona la rama base en la tuya y ejecuta tus tests con tus credenciales: cualquiera que pueda llevar cambios a la rama base puede ejecutar código en tu máquina. Úsalo solo en repositorios donde confíes en todos los que pueden hacer merge."
  - "/ship hace commit como un git add -A. Solo detecta secretos por el nombre del archivo (por ejemplo, .env), no por su contenido: revisa git status antes de lanzarlo."
  - "La vigilancia consume turnos del modelo mientras no estás: cuenta contra el uso de tu plan o tu factura de API. /code-review ultra puede facturarse aparte, y los agentes de Claude Ship se facturan con créditos de uso de la organización; Approvals y sus clasificadores facturan incluso en modo observe."
  - "Las aprobaciones de Claude cuentan como aprobaciones reales en GitHub. Con auto-merge y una política que no exija a una persona, un PR puede fusionarse sin que nadie actúe."
updatedAt: 2026-12-10
---

> Guía de **Anthropic** publicada en su blog [claude.dev](https://claude.dev/blog/the-work-after-you-open-a-pr/) y firmada por **Addy Osmani**, que trabaja en el equipo de Claude Code desde septiembre de 2026 (antes estuvo unos 14 años en Google). Él mismo la difundió en X.

Cuando abres un **pull request** (PR, la propuesta para fusionar tu rama en la principal) empieza un trabajo menudo: el CI falla, llegan seis comentarios de revisión, aparece un conflicto con `main`. La guía explica cómo delegar ese seguimiento en Claude Code con los comandos `/code-review`, `/ship` y `/steward`, y cómo convertir lo que se repite en reglas escritas para el equipo.

Está escrita para desarrolladores y líderes técnicos que trabajan en GitHub **sin permisos de administrador**: casi todo se puede empezar hoy desde tu terminal, y los administradores solo intervienen si el equipo quiere automatizarlo en la nube.

## Las piezas

**Claude Ship** es el nombre de tres agentes de Anthropic para PR de GitHub:

| Agente           | Qué hace                                                                     | Estado     |
| ---------------- | ---------------------------------------------------------------------------- | ---------- |
| Code Review      | Busca bugs, fallos de seguridad y casos límite; comenta en las líneas        | Disponible |
| PR Steward       | Atiende checks fallidos, conflictos y comentarios, y empuja los arreglos     | Beta       |
| Claude Approvals | Aplica una política escrita: cuántas personas deben aprobar cada ruta        | Beta       |

Desde tu sesión de Claude Code tienes la versión local de esas tareas:

| Quieres                                            | Comando        | Dónde corre             |
| -------------------------------------------------- | -------------- | ----------------------- |
| Encontrar bugs antes de que nadie mire             | `/code-review` | Tu sesión               |
| Abrir el PR, revisarlo y atender lo que llegue     | `/ship`        | Tu sesión               |
| Cuidar un PR que ya abriste, sin revisarlo de nuevo | `/steward`     | Tu sesión               |
| Hacerlo en todos los PR del equipo                 | Claude Ship    | La nube de Anthropic    |

## Paso 1: revisar antes de subir

Si solo haces una cosa, que sea esta: revisa tu rama antes de hacer push.

```text
/code-review
/code-review high 1234
/code-review --fix
/code-review --comment 1234
/code-review ultra
```

Revisa los commits de tu rama y los cambios sin confirmar. El nivel de esfuerzo va de `low` a `max`: cuanto más alto, más hallazgos, incluidos algunos de los que está menos seguro. `--fix` aplica los arreglos a tu árbol de trabajo y `--comment` los publica en el PR. `ultra` corre en la nube, pide sesión en claude.ai y puede facturarse aparte.

Detalles a tener en cuenta: el `/code-review` local lee tus `CLAUDE.md` pero **no** `REVIEW.md`, y los cambios de `--fix` en una revisión en segundo plano pueden escapar a `/rewind`. Haz commit antes si quieres una vuelta atrás fácil.

## Paso 2: `/ship` en tu siguiente PR

```text
/ship
/ship high
/ship 41
/ship +my-lint-bot
/ship stop
```

Si tu rama aún no tiene PR, `/ship`:

1. Hace commit de los cambios pendientes, como si ejecutaras `git add -A` (respeta `.gitignore`). Crea una rama si hace falta y te avisa antes; puedes cancelar con `Esc`.
2. Hace push y abre el PR **en tu nombre**.
3. Lo revisa con `/code-review` y corrige lo que considera válido.
4. **Vigila el PR hasta siete días**: atiende checks fallidos, conflictos y comentarios de revisión, y termina si el PR se fusiona o se cierra.

No hace commit de archivos con nombre de secreto ni de los que fijan reglas (`CLAUDE.md`, `REVIEW.md`, `.claude/`, `.github/`); esos van a mano. En repositorios públicos no hace commit de nada por ti.

Por defecto lee los comentarios tuyos, de quien tiene permiso de escritura y de la app de Claude en GitHub. Con `+nombre` añades un bot: sus comentarios se tratan como afirmaciones que hay que comprobar contra el código.

### Cómo funciona la vigilancia

- Corre **en tu máquina y con tu cuota**: si cierras el portátil, se detiene.
- Necesita la rama en su propio checkout. Si vas a seguir con otra tarea, usa un `git worktree` aparte (un segundo directorio de trabajo del mismo repositorio).
- Fuera del [modo auto](https://code.claude.com/docs/en/permission-modes) se detiene en cada permiso; en `bypassPermissions` no arranca.
- No arranca si tu repo tiene hooks `PreToolUse` o `PermissionRequest` sobre Bash en `.claude/settings.json` (ver [hooks](/agents/claude-code/claude-code-hooks)).
- Claude tiene prohibido fusionar el PR, y Claude Code restringe los comandos `git` y `gh` en los turnos desatendidos para impedir merges directos y force-push.
- Sus commits se saltan los git hooks del repo: lo que deba comprobarse tiene que estar en el CI y en las reglas de rama.
- Hace cambios pequeños y escala los grandes (rediseños, problemas de seguridad sin resolver). Tras **tres intentos** fallidos sobre un mismo problema, para y te informa.

### `/steward` para PR ya abiertos

`/steward 41` ejecuta solo la parte de vigilancia, sin revisión previa. Es buena opción para un PR con checks en rojo o atascado en conflictos, y mala para uno en mitad de un debate de diseño: esa decisión es tuya. No lo confundas con **PR Steward**, el servicio de equipo que actúa como `claude[bot]`.

## Paso 3: convertir lo repetido en reglas

Cuando un patrón aparece en al menos dos PR, la guía propone escribirlo, y que una persona apruebe el PR que añade la regla:

| Lo que se repite                     | Dónde va                         | Quién lo lee                                    |
| ------------------------------------ | -------------------------------- | ----------------------------------------------- |
| Una convención de código             | `CLAUDE.md`                      | Claude Code, `/code-review`, Code Review, Steward |
| Una regla de cómo se revisan los PR  | `REVIEW.md`                      | Code Review y PR Steward (no el local)          |
| Cómo arrancar y probar la app        | `.claude/skills/verify/SKILL.md` | Claude Code al verificar un cambio              |
| Cómo cuidar los PR de este repo      | `.claude/skills/steward/SKILL.md` | `/ship`, `/steward` y PR Steward                |

Las dos últimas son [skills](/agents/claude-code/claude-code-skills): carpetas con un `SKILL.md` que Claude carga cuando las necesita. La de `steward` lleva `user-invocable: false` y `disable-model-invocation: true` para que no aparezca en el menú `/` ni se active sola. Revisa los cambios a estos archivos con el mismo cuidado que los del CI: quien pueda fusionar puede editarlos.

## Paso 4: llevarlo al equipo

Para todos los PR del equipo hace falta un administrador. El orden que propone la guía:

1. Acordar el presupuesto.
2. Proteger la rama por defecto: PR con aprobación sobre el último push, y la app de Claude fuera de la lista de excepciones.
3. Activar Code Review en un solo repositorio.
4. Activar PR Steward en modo manual (se invoca comentando `@claude steward`; `@claude stop` lo detiene).
5. Crear una política de Approvals en **modo observe** (`.claude/approvals.yml`), que solo informa de lo que habría decidido.

Tras una o dos semanas, compara sus decisiones con las de tus revisores y corrige primero los casos en que la política habría aprobado algo que un humano rechazó. Solo entonces quita `mode: observe`, pide que el check sea obligatorio y deja las rutas sensibles (auth, facturación, CI) en reglas que siempre exijan a una persona que no sea autora.

## Cuándo conviene y cuándo no

**Conviene** en repositorios privados con colaboradores de confianza, CI fiable y PR que se atascan por tareas mecánicas: checks rojos, conflictos, comentarios menores.

**No conviene** en repositorios donde no controles quién puede fusionar en la rama base, sin CI que cubra lo que hoy comprueban tus git hooks, ni cuando el PR necesita decisiones de diseño. La guía insiste en que quien invoca al agente es responsable del cambio, como si lo hubiera escrito él.

## Límites y precauciones

- La documentación oficial está más actualizada que la guía en algunos puntos. La guía dice que en Windows la vigilancia no arranca, pero la documentación ya la admite en Windows nativo con Git for Windows y Claude Code v2.1.339 o posterior. También describe vigilancia de ramas en GitLab, Bitbucket y Azure DevOps.
- Claude Ship no está disponible para organizaciones con Zero Data Retention, la configuración HIPAA o claves de cifrado gestionadas por el cliente.
- PR Steward lee comentarios y actúa según ellos: como cualquier agente que procesa texto, se puede manipular con lo que alguien escriba (*prompt injection*). Revisa lo que hace a partir de comentarios de usuarios no confiables.
- Antes del primer uso, `/ship terms` muestra las condiciones completas de la vigilancia.

## Fuentes

- [A practical guide to shipping with Claude Code (claude.dev)](https://claude.dev/blog/the-work-after-you-open-a-pr/)
- [Documentación de /ship y /steward](https://code.claude.com/docs/en/ship-command)
- [Documentación de Claude Ship](https://code.claude.com/docs/en/claude-ship)
- [Anuncio de Claude Ship](https://claude.com/resources/articles/introducing-claude-ship)
- [Publicación de Addy Osmani en X](https://x.com/addyosmani/status/2125492213903978917)
