---
title: "App Store Compliance: guía y guard contra rechazos de App Store y Google Play"
description: "Playbook abierto con 128 patrones de rechazo documentados, un script que escanea tu proyecto iOS o Android antes de enviarlo, una base de plazos regulatorios y una skill con hook para agentes de código que bloquea los comandos de envío si encuentra un riesgo crítico."
tags: [ai, skill, hooks, ios, android, app-store, google-play, privacidad, compliance, claude-code, codex]
sidebar:
  order: 39
draft: false
tool: Cross-tool
runtime: Bash (Python 3 para los monitores)
resourceCategory: Sitio oficial
official: true
website: https://mjmirza.github.io/app-store-compliance/
github: https://github.com/mjmirza/app-store-compliance
technologies:
  - skills/skills-fundamentos/ai-tools-skills-fundamentals
  - agents/claude-code/claude-code-hooks
  - agents/claude-code/claude-code-plugins
  - skills/ia-mcp/mcp-mobile
note: "No es MIT: desde el 27 de agosto de 2026 usa la OpenRoots Agent License 2.3, una licencia de código disponible. Es gratuita para personas y para empresas de hasta 20 millones de dólares de facturación; por encima pide royalties, y entrenar modelos con el repositorio requiere otra licencia."
warnings:
  - "Un `CLEAR.` no es una aprobación. El escaneo es estático y no ve tu cuenta de desarrollador, los acuerdos aceptados, las notas de revisión ni lo que declaraste en App Store Connect o Play Console."
  - "El guard no modifica tu app, pero el instalador sí escribe en la configuración de tus agentes (`~/.claude/settings.json`, `~/.codex/hooks.json`, `~/.gemini/settings.json`…) para añadir un hook que se ejecuta antes de cada comando de shell. Hace copia de seguridad; revísalo con `install.sh --dry-run`."
  - "`release-audit.py` escribe `RELEASE-READINESS-REPORT.md` dentro de la carpeta de tu app, y algunos monitores pueden generar documentos o borradores de pull request si les pasas las opciones de salida."
  - "Los textos legales (Ley de IA de la UE, DSA, COPPA, leyes de verificación de edad) son resúmenes de un mantenedor individual, no asesoría jurídica. Contrasta cada plazo con la fuente oficial antes de decidir."
updatedAt: 2026-12-10
---

## En pocas palabras

[App Store Compliance Playbook](https://github.com/mjmirza/app-store-compliance) es un proyecto de un solo mantenedor (Mirza Iqbal, [@mjmirza](https://github.com/mjmirza)) que reúne en un repositorio lo que suele hacer que Apple o Google rechacen una app: **128 patrones de rechazo** con la directriz exacta y su corrección, un **guard** (un script de Bash) que escanea tu proyecto antes del envío, una base de unos **118 plazos regulatorios** y una **skill** con hook para agentes de código.

Se lee como web en [su sitio](https://mjmirza.github.io/app-store-compliance/) y ronda las **12 000 estrellas** en GitHub. Está activo: los datos de patrones se actualizaron a finales de noviembre de 2026.

> Un **hook** es un script que la herramienta de IA ejecuta automáticamente en un momento fijo, por ejemplo antes de correr un comando. Aquí se usa para frenar un envío a la tienda si el escaneo encuentra un riesgo crítico. Más contexto en [Hooks en Claude Code](/agents/claude-code/claude-code-hooks).

## Qué problema resuelve

Cada rechazo cuesta un ciclo de días: enviar, esperar la revisión, recibir un mensaje de una línea, adivinar la causa y volver a enviar. Con agentes que generan apps en una tarde, el número de envíos ha subido y las tiendas han endurecido criterios como el manifiesto de privacidad de Apple o el consentimiento antes de mandar datos a una IA externa.

El playbook ataca primero las dos causas que su autor considera más frecuentes: una **cuenta demo que funcione** con el backend en marcha y una **declaración de privacidad que coincida** con lo que hace la app en ejecución, SDK incluidos.

## Cómo funciona

| Pieza | Qué es |
| --- | --- |
| `data/rejection-patterns.json` | Taxonomía de patrones con señales de detección y correcciones; es lo que usa el guard |
| `agent-os/hooks/app-store-compliance-guard.sh` | El guard: escanea la carpeta, ordena los hallazgos por gravedad y termina con un veredicto |
| `data/regulatory-deadlines.json` | Plazos por jurisdicción; el guard muestra los que vencen en los próximos 90 días |
| Skill y comando `/app-store-audit` | Auditoría completa guiada por el agente |
| `scripts/*.py` | Monitores de requisitos de Apple, Android, IA, privacidad, seguridad y accesibilidad, más una auditoría de la ficha de la tienda |
| `docs/` | Mapas de rechazos por directriz, checklist previa al envío y guía de apelación |

El veredicto del guard es una de estas líneas:

| Empieza por | Significado |
| --- | --- |
| `BLOCKED.` | Hay un riesgo crítico; cada `[CRITICAL]` trae una línea `fix.` |
| `CLEAR.` | Sin riesgos críticos en el código; quedan las comprobaciones que un escaneo no ve |
| `Rule pack STALE.` | Las reglas tienen más de 60 días; actualiza con `git pull` |
| `NOT CHECKED.` | No encontró un proyecto iOS o Android en esa carpeta |

Como hook, se dispara antes de comandos de envío como `fastlane`, `eas submit`, `gradle bundleRelease` o `xcrun altool`. Cubre proyectos nativos y, según su documentación, apps de Flutter, React Native, Expo, Capacitor, Unity, .NET MAUI y Kotlin Multiplatform, entre otros.

## Uso

Escaneo puntual, sin instalar nada. Necesita `git` y `bash`:

```bash
git clone https://github.com/mjmirza/app-store-compliance ~/repositories/app-store-compliance
bash ~/repositories/app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh "/ruta/a/tu/app"
```

Con un proyecto de Expo sin carpetas nativas, el guard lee `app.json` o `app.config`; para cubrir también el código nativo, ejecuta antes `npx expo prebuild`.

## Instalación en tu agente

El instalador añade el guard como hook, la skill y, donde se puede, el comando `/app-store-audit`. Admite Claude Code, Codex CLI, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Grok, Qwen Code, Kimi Code, Kiro, Factory Droid, Auggie y Windsurf. Todos salvo Claude Code necesitan `python3`.

```bash
bash ~/repositories/app-store-compliance/scripts/install.sh --dry-run
bash ~/repositories/app-store-compliance/scripts/install.sh --tool all
bash ~/repositories/app-store-compliance/scripts/install.sh doctor
```

`--tool <nombre>` instala en una sola herramienta y `uninstall` lo revierte. En Codex tienes que aprobar el hook con `/hooks` antes de que se ejecute. En Windows, ejecútalo desde Git Bash.

También se distribuye como plugin. En Claude Code (2.1.275 o posterior):

```text
/plugin install app-store-compliance --marketplace mjmirza/app-store-compliance
```

Con el plugin, el comando es `/app-store-compliance:app-store-audit`. No combines plugin e instalador: el guard se ejecutaría dos veces.

## Cuándo conviene y cuándo no

Conviene antes de un primer envío, al publicar apps generadas con agentes o cuando ya te han rechazado y quieres mapear el mensaje a una directriz concreta. Para quien no programa, la [checklist previa al envío](https://github.com/mjmirza/app-store-compliance/blob/main/docs/PRE-SUBMISSION-CHECKLIST.md) se puede seguir sin abrir una terminal.

No sustituye la revisión humana ni la de un abogado en temas regulatorios, y aporta poco si publicas solo en canales internos o fuera de las tiendas.

## Límites y precauciones

- **Licencia.** Las versiones anteriores al 24 de agosto de 2026 siguen bajo MIT (código) y CC BY 4.0 (contenido). Ese día el proyecto pasó a OpenRoots Agent License 1.0 y, desde el 27 de agosto, usa la 2.3: prohíbe revender el playbook como producto sin acuerdo y exige conservar la atribución en el manifiesto del paquete.
- **Falsos positivos deliberados.** Lo que no puede verificar lo marca para que lo revises en lugar de darlo por bueno. Es una decisión de diseño, no un fallo.
- **Cifras del README.** Las estadísticas de rechazos y del aumento de envíos se citan con enlaces a Apple, Google y prensa; el repositorio incluye `scripts/verify-citations.py` para comprobar que esas fuentes existen.
- **Prompts de instalación.** El README propone un prompt para que el agente lo instale y, al final, te muestre enlaces para dar una estrella. Léelo antes de pegarlo; el propio prompt prohíbe al agente actuar sobre tu cuenta de GitHub.
- **Privacidad.** Según su política, el plugin no recoge ni envía datos del proyecto; solo descarga archivos públicos de GitHub cuando un paso los necesita.

## Fuentes

- [Repositorio y README](https://github.com/mjmirza/app-store-compliance)
- [Sitio del playbook](https://mjmirza.github.io/app-store-compliance/)
- [Patrones de rechazo (`rejection-patterns.json`)](https://github.com/mjmirza/app-store-compliance/blob/main/data/rejection-patterns.json)
- [Política de privacidad del plugin](https://github.com/mjmirza/app-store-compliance/blob/main/docs/PLUGIN-PRIVACY.md)
- [OpenRoots Agent License 2.3](https://openroots.org/licenses/ora/2.3)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Políticas para desarrolladores de Google Play](https://play.google/developer-content-policy/)
