---
title: "Firecrawl: scraping a Markdown para agentes, en local, autoalojado o en la nube"
description: "Plataforma open source (AGPL-3.0) que convierte páginas web en Markdown limpio para agentes de IA. Firecrawl Local es un binario en Rust que hace scrape, crawl y map en tu máquina, sirve la API v2 en localhost y se conecta a tu agente como servidor MCP."
tags: [firecrawl, scraping, crawling, markdown, rust, mcp, rag, agentes, self-hosting]
sidebar:
  order: 25
draft: false
language: Rust (Local) · TypeScript (servidor)
resourceCategory: Sitio oficial
official: true
website: https://www.firecrawl.dev/
github: https://github.com/firecrawl/firecrawl
technologies:
  - findings/hallazgos-codigo/scrapling
  - findings/hallazgos-codigo/anydoc
  - agents/claude-code/claude-code-mcp
  - skills/ia-mcp/mcp-playwright
note: "Licencia AGPL-3.0 (los SDK y algunos componentes de UI son MIT). Firecrawl Local se instala con `cargo install firecrawl-local` y necesita Rust y un compilador de C; Chrome o Chromium para páginas con JavaScript y Node.js 22+ para el servidor MCP son opcionales."
warnings:
  - "Que puedas extraer una página no significa que tengas permiso. Los términos de servicio del sitio, el robots.txt, el RGPD u otras leyes de datos personales y los derechos sobre bases de datos siguen aplicando. El README deja la responsabilidad en quien usa la herramienta."
  - "Firecrawl Local no es 100 % local por defecto: con `FIRECRAWL_CLOUD=auto` las búsquedas, las páginas que bloquean tu máquina y Alexandria van a Firecrawl Cloud, con un ID de instalación aleatorio. Usa `FIRECRAWL_CLOUD=off` si no quieres que salga nada."
  - "AGPL-3.0: si modificas el servidor y lo ofreces como servicio a terceros por red, tienes que publicar el código de tus cambios. Revísalo antes de integrarlo en un producto."
  - "Un agente que lee páginas con instrucciones ocultas puede ser dirigido a abrir URLs internas. Si navega por sitios no fiables, registra el MCP con `firecrawl-local mcp --public-only`."
updatedAt: 2026-12-10
---

## En pocas palabras

[Firecrawl](https://github.com/firecrawl/firecrawl) convierte la web en datos que un agente de IA puede leer: descarga una página, quita navegación, anuncios y ruido, y devuelve **Markdown limpio**, HTML o la lista de enlaces. Recorre sitios enteros (**crawl**), lista todas sus URLs (**map**) y se integra en agentes como servidor **MCP**, el protocolo con el que un asistente de IA llama a herramientas externas.

Es uno de los repositorios de scraping más populares de GitHub, con unas **219 000 estrellas**, y se publica con licencia **AGPL-3.0**. Lo mantiene la empresa del mismo nombre, que vende la versión en la nube.

## Tres formas de usarlo

| Modalidad | Qué es | Para quién |
| --- | --- | --- |
| **Firecrawl Local** | Un binario en Rust, sin base de datos, cola ni contenedor | Uso personal, agentes en tu máquina, prototipos |
| **Self-hosting** | El servidor completo de `apps/api` con Docker Compose, Redis, PostgreSQL y un servicio de navegador | Equipos que necesitan colas, workers y todos los formatos en su infraestructura |
| **Firecrawl Cloud** | El servicio de pago | Búsqueda, extracción a JSON estructurado, acciones en el navegador y escala |

Firecrawl Cloud ofrece además **Firecrawl Keyless**: 1000 créditos gratuitos al mes sin clave ni registro, a través del MCP, la CLI o la API.

## Firecrawl Local

Se anunció el 18 de noviembre de 2026 y el 2 de diciembre añadió el crawl de sitios completos. Usa el mismo código de limpieza que la API de Firecrawl.

### Instalación

```bash
cargo install firecrawl-local
firecrawl-local --version
```

Requiere Rust y un compilador de C (`xcode-select --install` en macOS, `build-essential` en Debian y Ubuntu). Sin Rust, la alternativa es la CLI de la nube:

```bash
npx -y firecrawl-cli@latest scrape https://firecrawl.dev
```

### Uso

```bash
firecrawl-local scrape https://example.com --markdown
firecrawl-local crawl https://docs.firecrawl.dev --limit 50 --out ./pages
firecrawl-local map https://firecrawl.dev
```

Sin `--markdown`, `scrape` imprime el mismo JSON que la API. `--format markdown,links` pide varios formatos (`markdown`, `html`, `rawHtml`, `links`). En `crawl`, `--limit` tiene 100 páginas por defecto. Los PDF y documentos de Office se procesan en local. Las páginas que necesitan JavaScript se renderizan en el Chrome o Chromium que ya tengas; sin navegador, las páginas estáticas funcionan y las demás vuelven con un aviso.

### Conectarlo a tu agente

```bash
firecrawl-local init
```

`init` detecta Claude Code, Claude Desktop, Cursor, Windsurf, Gemini CLI y Codex, hace copia de seguridad de cada archivo de configuración y añade Firecrawl Local como servidor MCP (`--dry-run` muestra los cambios sin escribirlos). Scrape, crawl, map y batch scrape corren en tu máquina; el resto de herramientas van a la nube.

### La API en localhost

```bash
firecrawl-local serve
```

Responde la API v2 en el puerto 3002 sin clave para las rutas locales, así que los SDK oficiales funcionan cambiando la URL:

```python
from firecrawl import Firecrawl

app = Firecrawl(api_url="http://localhost:3002")
print(app.scrape("https://example.com").markdown)
```

`serve` escucha en `127.0.0.1` y rechaza direcciones privadas salvo con `--allow-private`; para exponerlo en otra interfaz exige `--token`. Las direcciones de metadatos de la nube están bloqueadas siempre.

## Qué corre dónde

| Función | Firecrawl Local | Firecrawl Cloud |
| --- | --- | --- |
| Scrape | Markdown, HTML, HTML crudo y enlaces | Añade JSON estructurado, resúmenes, capturas y acciones |
| Crawl, map, batch scrape | Sí | Sí |
| PDF y Office | Sí | Sí, más Parse para archivos subidos |
| Búsqueda | A través de la nube, sin cuenta y con límite | Sí |
| Alexandria (proveedores de datos) | A través de la nube, con `firecrawl-local login` | Sí |
| Interact, Agent, Monitor | No | Sí |

En local, los trabajos de crawl y batch viven en memoria y caducan una hora después de empezar; las rutas v0 y v1 de la API no existen.

## Sobre la velocidad

Firecrawl publica dos cifras propias. En el lanzamiento, Local era **37 veces más rápido y usaba 230 veces menos memoria** que la versión autoalojada (11 MB en reposo), sin metodología publicada. En el anuncio del crawl, **100 páginas en unos 550 ms** (0,53–0,56 s en 5 ejecuciones) y unas 20 veces más rápido que el servidor autoalojado.

Esa prueba de 100 páginas se hizo con la documentación de Python **servida en local**, sin latencia de red real, y no indica hardware. En sitios reales, la red y el propio servidor de destino marcan el tiempo, así que espera cifras bastante más altas.

## Cuándo conviene y cuándo no

Conviene para alimentar un agente o un pipeline de RAG con Markdown limpio sin pagar por página, para desarrollar contra la API de Firecrawl sin gastar créditos o para dar a tu agente un MCP de lectura web que corre en tu máquina.

No conviene si el sitio ofrece una API oficial o un volcado de datos, si necesitas extracción a JSON estructurado o acciones en el navegador sin pagar la nube, o si buscas evadir protecciones anti-bot: para eso [Scrapling](/findings/hallazgos-codigo/scrapling) va más lejos, con los riesgos legales que conlleva.

## Alternativas

| Opción | Diferencia |
| --- | --- |
| [Scrapling](/findings/hallazgos-codigo/scrapling) | Framework en Python (BSD-3) con navegador sigiloso, spiders y MCP; más control, más código |
| [Playwright MCP](/skills/ia-mcp/mcp-playwright) | Automatiza un navegador real paso a paso; no está pensado para convertir sitios a Markdown |
| [AnyDoc](/findings/hallazgos-codigo/anydoc) | Del mismo equipo; convierte documentos (Office, PDF, EPUB) a Markdown, no páginas web |

## Límites y precauciones

- **Legalidad.** Scrapear datos públicos no es automáticamente legal: depende del país, de los términos del sitio y de si hay datos personales.
- **robots.txt.** Firecrawl Local se identifica en su User-Agent como `FirecrawlLocal` y lee `robots.txt` al hacer crawl; según el README, Firecrawl respeta robots.txt por defecto.
- **Docker.** Para renderizar JavaScript en un contenedor, Chrome necesita un perfil seccomp que permita `clone`, `setns` y `unshare`. No uses `seccomp=unconfined`.
- **Producto comercial.** El README empuja hacia la nube en varios puntos y Alexandria cobra créditos por cada consulta a un proveedor de datos.

## Fuentes

- [Repositorio y README de Firecrawl](https://github.com/firecrawl/firecrawl)
- [README de Firecrawl Local](https://github.com/firecrawl/firecrawl/tree/main/apps/local)
- [Anuncio de Firecrawl Local](https://www.firecrawl.dev/changelog/firecrawl-local)
- [Anuncio del crawl en Firecrawl Local](https://www.firecrawl.dev/changelog/firecrawl-local-crawl)
- [Guía de self-hosting](https://docs.firecrawl.dev/contributing/self-host)
- [Crate `firecrawl-local` en crates.io](https://crates.io/crates/firecrawl-local)
- [Sitio oficial](https://www.firecrawl.dev/)
