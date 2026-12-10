# Changelog

Todos los cambios relevantes de `angel.library` se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

18 entradas nuevas y una subcategoría nueva en Paquetes.

### Añadido

- **18 entradas nuevas**.
  - **Recursos**: Algo Lab (Aprendizaje), Jellykit (Herramientas de
    desarrollo), Button Sounds (Animaciones), AWS Amplify (Servicios con
    capa gratuita) y Stitch Loop (IA).
  - **Cursos → Plataformas educativas**: 10 cursos gratis de IA y Oracle
    Agentic AI Foundations Associate.
  - **Agentes → Claude Code**: guía de Anthropic para entregar código con
    Claude Code (`/code-review`, `/ship`, `/steward`).
  - **Aplicaciones**: Ladybird (Navegadores) y midulive (Video y grabación).
  - **IA Tools → Skills**: migrate-to-rust y App Store Compliance.
  - **Hallazgos → Código y desarrollo**: rust-anything, Firecrawl y WSM.
  - **Hallazgos → IA y agentes**: FreeHand.
  - **Hallazgos → Web y producto**: Unkernel.
  - **Paquetes → JavaScript - img-auto-parallax** (subcategoría nueva).

### Cambiado

- Cifras del README, `docs/ARCHITECTURE.md` y `PRODUCT.md`: 845 entradas,
  24 categorías y 187 subcategorías.

## [0.45.0] — 2026-11-17

12 entradas nuevas, sin categorías ni subcategorías nuevas.

### Añadido

- **12 entradas nuevas**.
  - **Hallazgos → Código y desarrollo**: Floci, AWS Emulator, Scrapling,
    steamac y bootvine.
  - **Hallazgos → IA y agentes**: el memo de Amazon sobre el rol del
    ingeniero de software con IA.
  - **Hallazgos → Web y producto**: PMTiles.
  - **Hallazgos → Recursos de la comunidad**: DevOps Exercises.
  - **Aplicaciones → DevOps y contenedores**: Kiri.
  - **Aplicaciones → Herramientas de terminal (CLI)**: npkill.
  - **Cursos → Midudev**: Aprende Rust.
  - **IA Tools → Skills**: Modern Web Guidance.

### Cambiado

- Cifras del README, `docs/ARCHITECTURE.md` y `PRODUCT.md`: 827 entradas,
  24 categorías y 186 subcategorías.

## [0.44.0] — 2026-11-09

Actualización de Node.js a la LTS actual y estandarización del proyecto. El
contenido publicado no cambia.

### Cambiado

- **Node.js 26.13.0** (LTS) en `engines`, `.nvmrc` y CI; antes Node 22.
- **pnpm 12.18.0** como `packageManager`.
- **Dependencias actualizadas** a su última versión exacta: Astro 7.4.7,
  Starlight 0.42.10, Tailwind CSS 4.3.5, ESLint 10.14.0 y demás.
- `tsconfig.json`: se elimina `baseUrl` (deprecado en TypeScript 6); el alias
  `@/*` se mantiene vía `paths`.

### Fijado

- `@emnapi/core` y `@emnapi/runtime` fijados a `1.11.3` (estable) mediante `overrides` en `pnpm-workspace.yaml`: la versión beta arrastrada por `@napi-rs/wasm-runtime` falla al terminar el proceso en Node 26.
- TypeScript se mantiene en 6.0.3: `typescript-eslint` aún no soporta TS 7.

## [0.43.0] — 2026-10-27

13 entradas nuevas, una subcategoría nueva, HyperFrames al día y todas las
dependencias actualizadas y fijadas a versión exacta. El sitio genera las
mismas páginas que antes; los únicos cambios de código son de formato y
una regla nueva de ESLint.

### Añadido

- **13 entradas nuevas** y una subcategoría nueva.
  - **Hallazgos**: Fieldwatch, xtool, NXNative y AI Job Search.
  - **IA Tools → Skills**: Anatomy. **IA Tools → Plugins**: Better Claude.
  - **Aplicaciones → Editores de código**: ThinkRail.
  - **Paquetes → JavaScript - Pele**, subcategoría nueva con Pele.
  - **Recursos**: runonweb (IA), AnimateIcons (Animaciones), Algorithms de
    Jeff Erickson (Aprendizaje) y Oracle Cloud Always Free (Servicios con
    capa gratuita).
  - **Cursos → Plataformas educativas**: Stanford CS336.
- **Una subcategoría nueva**, declarada en `categories.ts` y `sidebar.ts`:
  `packages/javascript-pele`.
- **`docs/WEEKLY_RESOURCES_PROMPT.md`**: prompt y formato para pasarle a
  Claude Code la lista semanal de recursos.
- **`saveExact` y `savePrefix: ""`** en `pnpm-workspace.yaml`: cada
  `pnpm add` guarda la versión exacta, sin `^`.

### Cambiado

- **Dependencias actualizadas a su última versión y fijadas sin `^`** en
  `package.json`.
  - Sitio: Astro 7.3.5 → 7.4.2, Starlight 0.42.4 → 0.42.7,
    @astrojs/markdown-remark 7.3.4, @iconify-json/lucide 1.2.147 y
    unist-util-visit 5.2.0.
  - Desarrollo, con cambio mayor: ESLint y @eslint/js 9 → 10,
    eslint-plugin-astro 1 → 3, prettier-plugin-astro 0.14 → 1.1,
    prettier-plugin-tailwindcss 0.6 → 0.8 y
    @trivago/prettier-plugin-sort-imports 5 → 6.
  - Desarrollo, sin cambio mayor: @astrojs/check 0.9.12, Prettier 3.9.10,
    typescript-eslint 8.72.0, @types/node 26.6.5 y sharp 0.35.5.
- **TypeScript se queda en 6.0.3** (la última 6.x): `astro check` no admite
  TypeScript 7 y typescript-eslint pide `<6.1.0`.
- **Formato de los `.astro`**: prettier-plugin-astro 1 escribe las
  expresiones `{...}` en línea. Se reformatearon 10 componentes y un
  ejemplo de `docs/ARCHITECTURE.md`; no cambia el HTML generado.
- **`public/pm-tabs.js`**: quitados dos `= null` iniciales que la regla
  `no-useless-assignment` de ESLint 10 marca como asignaciones inútiles.
- HyperFrames actualizado: web oficial, requisitos, compatibilidad con
  agentes, skills y Studio.
- Cifras del README, `docs/ARCHITECTURE.md` y `PRODUCT.md`: 815 entradas,
  24 categorías y 186 subcategorías.

## [0.42.0] — 2026-10-12

34 entradas nuevas, dos subcategorías nuevas y dos hallazgos reubicados en
Skills. Solo contenido, configuración de categorías y herramientas de
trabajo con agentes: no cambia ninguna lógica del sitio.

### Añadido

- **34 entradas nuevas.**
  - **IA Tools → Skills**: Awesome Claude Skills, Caveman, Claude SEO,
    Fernando Skills, Graphify, Ponytail, Scroll World, Superpowers,
    UI UX Pro Max y Understand Anything. **IA Tools → MCP**: MCP Mobile.
  - **Paquetes → JavaScript - TanStack Charts**, subcategoría nueva con
    TanStack Charts.
  - **Recursos → Servicios con capa gratuita**, subcategoría nueva:
    CodeRabbit, Resend, Turso y UptimeRobot. **Recursos → Iconos**: SVGL.
  - **Hallazgos**: AnyPS5, God's Eye View, Laya, Prompting Claude Opus 5.5,
    REA, VoiceStudio, Inditex Tech, OpenGym, Openship y Protected Quick
    Tunnels.
  - **Agentes → Claude Code**: Claude Code Unpacked.
  - **Aplicaciones → DevOps y contenedores**: Coolify.
  - **Benchmarks → IA**: NerfBench.
  - **Cursos → Plataformas educativas**: curso de OpenAI Codex.
  - **Git → Gestión de repositorios**: gh-secure.
  - **Seguridad → Fundamentos y amenazas**: OWASP Cheat Sheet Series.
  - **Testing → Testing asistido por IA**: E2E Tester Army.
- **Dos subcategorías nuevas**, declaradas en `categories.ts` y
  `sidebar.ts`: `packages/javascript-tanstack-charts` y
  `resources/servicios`.
- **Agentes de Claude Code para el contenido** en `.claude/agents/`:
  `docs-writer`, que investiga recursos y redacta entradas siguiendo
  `docs/CONTENT_GUIDE.md`, y `docs-reviewer`, que revisa un lote de
  entradas y valida con build y Prettier.

### Cambiado

- **Archify y la colección de skills de Addy Osmani pasan de Hallazgos a
  IA Tools → Skills** (`skill-archify` y `skill-addyosmani-agent-skills`).
  Cambian sus URLs.
- **Entradas ampliadas**: Public APIs, itsfree.ai, Impeccable y dos
  entradas privadas.
- **`CLAUDE.md` se sustituye por `AGENTS.md`**, reescrito en español con la
  guía completa del repositorio.
- **La rama principal pasa de `master` a `main`.**
- **Cifras actualizadas a 802 entradas, 24 categorías y 185
  subcategorías** en `README.md` y `docs/ARCHITECTURE.md`.

## [0.41.1] — 2026-09-26

### Corregido

- **El build de producción fallaba** porque pnpm no ejecutaba los scripts
  de instalación de las dependencias nativas. `pnpm-workspace.yaml` ahora
  permite (`allowBuilds`) los de `esbuild`, que antes estaba bloqueado
  explícitamente, y los de `sharp`, que no estaba declarado.

## [0.41.0] — 2026-09-26

16 entradas nuevas sobre agentes, SDKs de IA y herramientas de desarrollo,
seis subcategorías nuevas y Herdr reubicado y ampliado. Solo contenido y
configuración de categorías: no cambia ninguna lógica del sitio.

### Añadido

- **16 entradas nuevas.**
  - **Agentes → Jev (TypeSafe)**, subcategoría nueva con cuatro entradas:
    qué es un modelo System One, primitivas (Choice, Score, Noul) y API
    HTTP, SDK de Python, JavaScript y el proveedor `@ai-sdk/typesafe-ai`
    con la skill oficial, y confianza, patrones y límites de `jev-1.13`.
  - **Agentes → Asistentes**, subcategoría nueva: Hermes CLI y Hermes
    Desktop, de Nous Research.
  - **IA SDK → Strands Agents**, el SDK de agentes de AWS para Python y
    TypeScript (agent loop, MCP, hooks, sesiones, multiagente y A2A).
  - **IA Tools → security-audit**, la skill de auditoría de seguridad en
    seis fases de Cloudflare.
  - **Aplicaciones → WezTerm**, terminal y multiplexor configurable con Lua.
  - **Paquetes → React Bits**, con la colección Micro de microinteracciones.
  - **Terminal & CLI → TryCloudflare**, Quick Tunnels de `cloudflared` para
    compartir `localhost`.
  - **Recursos → Perplexity** (app, Agent API, Search API, CLI `pplx` y MCP)
    y **Higgsfield CLI**.
  - **Hallazgos**: Kev (modelos de decisión locales tipo Jev), AX (el
    orquestador de agentes de Google) y Univer (SDK de hojas, documentos y
    presentaciones).
- **Seis subcategorías nuevas**, declaradas en `categories.ts` y
  `sidebar.ts`: `agents/jev`, `agents/asistentes`,
  `applications/apps-orchestration` («Orquestación de agentes»),
  `packages/react-bits`, `resources/ia-research` («IA · Research») y
  `resources/ia-media` («IA · Imagen y video»).

### Cambiado

- **Herdr pasa de Hallazgos a Aplicaciones → Orquestación de agentes**
  (`/applications/apps-orchestration/herdr`) y se actualizó: restauración
  tras reinicio, varias máquinas en una ventana, plugins, instalación en
  Windows y enlaces a la documentación actual.
- **Higgsfield y Midjourney pasan de `resources/ia` a `resources/ia-media`**,
  junto a la nueva Higgsfield CLI. Cambian sus URLs; se actualizaron los
  enlaces cruzados entre ellas.
- **Cifras actualizadas a 768 entradas, 24 categorías y 183
  subcategorías** en `README.md` y `docs/ARCHITECTURE.md`.

## [0.40.0] — 2026-09-15

Cabecera de entrada reconstruida, frontmatter unificado en las 755 entradas
y 18 entradas nuevas. El frontmatter deja de mezclar metadata muerta con
datos de presentación: cada campo o se pinta, o configura, o es metadata
declarada.

### Añadido

- **18 entradas nuevas.** Siete paquetes —Temporal, Chart.js, Pragmatic
  drag and drop, Fontsource, Better Auth, TanStack Table y nuqs— y once
  hallazgos: ClawScan, Mural, TradingAgents, LibreChat, MoneyPrinterTurbo,
  Agentic Inbox, VoxCPM, Fincept Terminal, Flowsint, Nango y la colección
  de skills de Addy Osmani. Zod, Motion y Zustand ya existían y se
  omitieron; HyperFrames ya estaba documentado en Hallazgos.
- **Siete subcategorías nuevas en Paquetes**, declaradas en
  `categories.ts` y `sidebar.ts`.
- **Avisos en la cabecera.** `note` se pinta como aviso violeta y
  `warnings` como aviso coral, con la barra del color del rol y el título
  con icono — la misma idea que los `:::note` del Markdown. El texto admite
  `código` entre comillas invertidas.
- **Tarjeta de acciones.** Cuando la entrada trae enlace, los botones van a
  la derecha y a su izquierda se dice qué se abre, con el texto de
  `resourceCategory`. El esquema ahora **exige** ese campo en toda entrada
  con `website` o `url`: si falta, el build se detiene señalando el
  archivo.
- **Categoría `secrets/`** para las entradas privadas (`myastro`, `myjson`,
  `mynext`). Conservan su URL y siguen apareciendo en el buscador, pero no
  están en ninguna rama del sidebar ni cuentan como aplicaciones.
- **`draft` explícito en las 755 entradas**, aunque sea `false`: publicada
  pasa a ser una decisión escrita, no la ausencia de una línea.

### Cambiado

- **La cabecera de una entrada se reestructuró en cuatro zonas de orden
  fijo** —ruta, tarjeta de acciones, datos en dos columnas, relacionado y
  avisos—. Cada zona aparece solo si la entrada trae sus campos y ninguna
  cambia de sitio por lo que traigan las demás, así que dos entradas con
  los mismos campos se ven igual, estén en Hallazgos o en Paquetes. Antes
  el panel repartía el espacio con `justify-content: space-between` y los
  botones se movían según si había datos o no.
- **`related` → `technologies`** en 506 entradas. `related` no estaba en el
  esquema, así que Astro lo descartaba y esos 1.095 cross-links no se veían
  en ninguna página; ahora se pintan bajo "Relacionado", con el mismo
  subrayado y el mismo hover que un enlace del cuerpo del artículo.
- **`personalNote` → `note`**, y cambia lo que significa: no es una
  valoración de la entrada, es el dato que hay que saber antes de usarla
  (una versión, un requisito, una licencia, un límite). Se revisaron las
  116 notas existentes: 31 se conservaron, 84 se quitaron por ser
  editoriales y se escribieron 10 nuevas con datos de versión —Zod 4,
  React 19 en `useOptimistic`, React 19.2 en `useEffectEvent`, los runtimes
  de Temporal, los mínimos de nuqs—.
- **Orden único del frontmatter** en las 755 entradas: identidad,
  configuración, campos de cabecera y, al final, la metadata que no se
  pinta.
- **Los paquetes se agrupan por familia** en `categories.ts` y
  `sidebar.ts`: JavaScript, CSS, Astro, React y Node, con cada entrada
  nueva junto a su pariente temático.
- **El índice de la portada sigue un orden deliberado**
  (`getCategoryCounts`): construir, producto, calidad, flujo y referencia,
  en vez del orden alfabético por clave en que están escritas las
  categorías.
- **Cifras actualizadas a 752 entradas, 24 categorías y 177
  subcategorías** en `README.md` y `docs/ARCHITECTURE.md`, que seguían
  diciendo 737 y 170.

### Quitado

- **El campo `type`** (`libraries`, `guides`, `resources`…) de las 755
  entradas. Nunca estuvo en el esquema —el build lo descartaba— y
  contradecía la regla de que la carpeta es la única clasificación.
- **El campo `command`** y su bloque en la cabecera. Existía para la
  terminal que el sitio tenía antes; un comando es contenido y va en el
  cuerpo, en un bloque de código.
- **Los campos de párrafo dejan de pintarse** en la cabecera (`problem`,
  `whenToUse`, `practice`, `why`). Siguen en el esquema como metadata: el
  artículo es el cuerpo del Markdown y la cabecera no compite con él.

## [0.39.0] — 2026-09-13

Rediseño visual completo del sitio —documentación y portada— con una
paleta y tipografía nuevas, tema claro y oscuro, y el menú siguiendo por
fin el orden de aprendizaje que ya traían las entradas.

### Añadido

- **Tema claro, además del oscuro.** Un botón (luna/sol) en la cabecera de
  la portada y de la documentación alterna `data-theme` en `<html>` y
  guarda la preferencia con la clave de Starlight (`starlight-theme`), así
  las dos superficies arrancan con el mismo tema. La primera visita sigue
  al sistema operativo. Componente compartido
  `src/components/shared/ThemeToggle.astro`; el override `ThemeSelect.astro`
  de Starlight lo renderiza en la cabecera y en el menú móvil.
- **Transiciones entre páginas solo con CSS** (`@view-transition` en
  `chrome.css`): el navegador funde una página con la siguiente, y la
  cabecera y el menú se quedan quietos. Cada navegación sigue siendo una
  carga normal, así que los scripts de Starlight se inician como siempre.
  Sin soporte (Firefox) se navega igual que antes; con movimiento reducido
  se desactivan.
- **Menú numerado.** Cada entrada de una subcategoría lleva su número de
  orden (01, 02…) en mono, como un número de línea, y la guía de sangría de
  un editor marca qué cuelga de cada carpeta abierta.

### Cambiado

- **Nuevo sistema visual «Tema de editor»**, que reemplaza a «El Esmalte».
  Los roles de sintaxis son los roles de la interfaz: violeta de keyword
  para navegar y enlazar; verde, ámbar y coral solo para estados (consejo,
  cuidado, peligro). Fondo carbón violáceo en oscuro (`#131318`, ya no
  negro puro) y papel frío en claro (`#fbfbfd`). Los 23 colores de
  categoría pasan de la familia azul a los roles de sintaxis. Tokens
  reescritos en `src/styles/tokens.css`; `starlight.css`, `chrome.css`,
  `search.css`, `button.css` y `landing.css` rehechos sobre ellos.
- **Tipografía: Onest** para interfaz y prosa y **JetBrains Mono** para
  código, teclas y datos, ambas variables y autoalojadas. Sale Geist.
- **El sidebar respeta el orden de aprendizaje.** 669 entradas tenían un
  campo `order` propio que Starlight no lee, así que el menú salía
  alfabético. Se migró a su campo nativo `sidebar.order` (mismo número);
  las 68 entradas sin orden quedan después, en orden alfabético.
- **Bloques de código con Night Owl (oscuro) y Night Owl Light (claro)**,
  la pareja oficial de un tema conocido, solo en las letras y sin
  cursivas. Se probaron y descartaron Dracula (sus letras no se leían en
  el tema claro), One Dark Pro y Monokai (no iban con la paleta del
  sitio). Fondo, barra y bordes siguen los tokens del sitio (`--bg-code`,
  `--bg-code-chrome`, `--line`) y cambian con el tema.
- **Tablas a todo el ancho de la columna**, con celdas y cabecera
  marcadas. Starlight las pinta como bloque y se encogían al ancho de su
  contenido; en móvil siguen desplazándose de lado.
- **Cabecera de entrada uniforme.** El panel de datos y enlaces
  (`PageTitle.astro`) es el mismo en todas las categorías: aparece cuando
  la entrada trae datos o enlaces (recurso, repositorio) y no aparece si no
  trae ninguno.
- **Un solo buscador para portada y documentación**
  (`src/components/shared/SearchButton.astro`). En la documentación
  reemplaza al botón de Starlight, cuyo `<Search />` sigue montado solo por
  el modal de Pagefind y el atajo Ctrl+K. El modal pasa a ser una paleta de
  comandos.
- Portada: la búsqueda del hero como paleta de comandos, «Lo último» como
  panel, las cifras como barra de estado y el índice de categorías como una
  línea de código con el color de cada categoría. Sin halos de luz.
- **Nueva imagen del README** (`public/angel-library.webp`, 1806×1080): la
  portada rediseñada en tema oscuro, sobre un fondo rosa y violeta que va
  con la paleta nueva en lugar del fondo azul anterior.

### Quitado

- **`ClientRouter` de Astro** en la portada, reemplazado por las
  transiciones CSS de arriba para que todo el sitio navegue igual.
- Dependencias `@fontsource/geist-sans` y `@fontsource/geist-mono`.
- El campo `order` propio del esquema (`src/content.config.ts`) y
  `sortEntries()` (`src/lib/content.ts`): sin uso tras la migración a
  `sidebar.order`.
- Estilos del botón de búsqueda y del selector de tema de Starlight, ya
  reemplazados por los componentes compartidos.

## [0.38.0] — 2026-09-13

Se retiraron `/categories` y `/tags` del todo (no solo el sidebar), se
rediseñó la cabecera de cada entrada y el índice de categorías de la
portada, y el sidebar terminó de asentarse tras varias vueltas de diseño.

### Quitado

- **`/categories` y `/tags` desaparecen por completo** — antes solo se les había
  quitado el sidebar (0.37.0) para bajar el peso del build; ahora las cuatro
  rutas, `EntryList.astro` y las funciones que solo ellas usaban
  (`getCategoryEntries`, `getEntriesByTag`) se borraron. Categoría y tag
  siguen existiendo como metadata (chip de categoría en cada entrada,
  `tags` para el buscador) pero sin página propia ni link. El navbar pasa de
  "Inicio · Categorías · Tags" a "Inicio · Documentación" (apunta a la ruta
  de aprendizaje). `dist/` bajó a 228MB.
- **15 logos de marca sin usar**, borrados de `src/icons/` (`brand-astro`,
  `brand-react`, `brand-nextjs`, etc.) — quedaban del diseño anterior del
  sidebar y ningún componente los importaba. Solo sobreviven `brand-github`
  y `brand-x`, los dos que sí se usan (header, botón de repositorio).
- Tokens muertos en `tokens.css`: `--glaze-tile` (era de las teselas de
  categoría, ya no existen) y, de nuevo, `--branch` quedó y volvió según la
  vuelta de diseño del sidebar — ver abajo.
- Secciones de `DESIGN.md` que describían componentes ya borrados en pases
  anteriores («Card de contenido», «Tarjetas de relación», los badges de
  tipo): se limpiaron en vez de seguir arrastrándolas desactualizadas.

### Cambiado

- **Cabecera de entrada (`PageTitle.astro`) rediseñada.** Los `tags` del
  frontmatter ya no se muestran ahí (competían en color con el título; siguen
  como metadata para el buscador). Categoría y subcategoría pasan de dos
  chips sueltos a una sola línea de ruta (`Categoría / Subcategoría ·
fecha`), en el color de la categoría. Los "facts" (problema, herramienta,
  lenguaje…) y los botones de acción (`url`/`website`/`github`) ahora
  comparten un solo campo esmaltado en vez de flotar por separado con un
  hueco entre los dos. `technologies` quedó aparte, bajo el rótulo
  "Relacionado".
- **Índice de categorías de la portada, rediseñado.** La grilla de teselas
  de color (heredada de antes de esta migración) leía como una grilla de
  botones sin serlo — ningún link real detrás. Pasó por varias formas
  (barras de estadística, nube tipográfica con tamaños variables) hasta
  quedar en un párrafo centrado: las 24 categorías al mismo tamaño y peso,
  mono, en mayúsculas y con tracking — el mismo registro que usa el resto
  del sitio para datos —, separadas por un punto azul uniforme. Nada
  pulsable, ninguna categoría pesa más que otra a la vista.
- **Sidebar: de columna de color por nivel a fichas con acordeón
  excluyente.** Tras la sangría progresiva de 0.37.0, el menú seguía
  sintiéndose cargado. Se probaron y descartaron un pase monocromo (sin
  color por nivel) y luego se asentó en: filas como fichas que flotan con
  margen a los lados (no franjas de borde a borde — el fondo de hover/activo
  se mueve con la ficha, no queda pegado al borde del menú), un panel
  esmaltado tenue que agrupa las subcategorías de la categoría abierta, y
  más aire entre categorías distintas que entre una categoría y sus propios
  hijos. Categoría y subcategoría **conservan su color** (blanca y azul de
  rama `--branch`, a pedido explícito) — solo el bloque de navegación
  (Construir, Producto…) cambió, ahora en el mismo azul que un `h1` de
  markdown en vez de mono apagado.
  Además, **una sola categoría abierta a la vez**: abrir una colapsa
  cualquier otra, en cualquier parte del menú — vía el atributo nativo
  `name` de `<details>` (soporte de navegador, no lógica propia); un script
  de una función le pega el atributo a los 24 `<details>` de categoría
  porque los renderiza `SidebarSublist` de Starlight, no el override.

## [0.37.0] — 2026-09-12

Migración completa a un proyecto Starlight nativo, más el rediseño del
sidebar que salió de usarlo a diario tras el cambio.

### Cambiado

- **Migración completa a un proyecto Starlight nativo.** Se retiró el
  catálogo por `fs` (`catalog.ts`), los tipos editoriales
  (`content-types.ts`, campo `type`, ruta `/tipos/[type]`), la validación de
  contenido en build y las relaciones al pie de cada entrada. Categorías y
  sidebar pasan a ser dos archivos estáticos escritos a mano
  (`src/config/categories.ts`, `src/config/sidebar.ts`); el sidebar es el de
  Starlight de fábrica, con un único override chico para que el primer nivel
  (Construir, Producto…) sea un rótulo fijo en vez de colapsable.
- **`/categories` y `/tags` (índices y páginas dinámicas) ya no cargan el
  sidebar de documentación** (`hasSidebar={false}`): son listados, no
  necesitan las 737 entradas del menú incrustadas. El build pasó de ~516MB a
  ~248MB en `dist/`.
- **Rediseño del sidebar: sangría progresiva por nivel.** El diseño original
  no llevaba sangría (la jerarquía dependía solo de tamaño y color); con
  cuatro niveles y letras a menos de 0.1rem de diferencia no se entendía de
  un vistazo. Ahora cada nivel se sangra un paso más (categoría 0.4rem →
  subcategoría 0.9rem → entrada 1.5rem) y los pesos se separan más
  (categoría 600, subcategoría 500, entrada 400).
- El azul de la subcategoría (`--branch`) pasa de un `color-mix` con gris
  (demasiado apagado, se confundía con el blanco de la categoría) a
  `--blue-400` puro.
- `docs/ARCHITECTURE.md` y `docs/CONTENT_GUIDE.md` reescritos de punta a
  punta para la arquitectura nueva; `docs/CONTENT_AUDIT.md`,
  `docs/COMPLEXITY_REVIEW.md` y `docs/content-inventory.json` se retiraron
  por describir un sistema que ya no existe.

## [0.36.1] — 2026-09-09

Dos retoques de acabado: la paginación se enciende como las tarjetas que tiene
encima y el visto de copiar deja de irse de golpe.

### Cambiado

- **La paginación del pie usa el mismo vidriado que las tarjetas de
  relaciones**: 22% en reposo y 36% al pasar por encima, en vez de 16% y 28%.
  El hover ya no era casi invisible al lado de las tarjetas que lo preceden.
  El foco de teclado ve lo mismo que el puntero.
- **El visto del botón de copiar se retira con un fundido, no con un corte.**
  La máscara SVG no se puede interpolar, así que el cambio de forma sigue
  siendo discreto; lo que cambia es cuándo ocurre: el visto se apaga y se
  encoge antes del relevo y el icono de copiar entra ya cambiado, de modo que
  el salto pasa con el icono invisible. La duración sigue siendo 0,8s.
- El fondo del campo del botón vuelve al reposo con la curva del proyecto en
  lugar de caer de un escalón al final de la animación.
- Con `prefers-reduced-motion: reduce` el botón conserva solo el cambio de
  icono, sin fundido ni escala.

## [0.36.0] — 2026-09-09

Ordena los paquetes como ruta de aprendizaje, saca la instalación de las
cabeceras y retira la página de búsqueda.

### Añadido

- Sección **Instalación** en las 32 entradas que declaraban el comando solo en
  el frontmatter y no lo explicaban en ningún sitio, con las pestañas
  pnpm · Bun · npm que ya genera el plugin de Markdown.
- Tokens `--glaze-tile` y `--glaze-tile-lit`: un único par de valores para las
  teselas de categoría de `/categories` y del índice de la portada.
- Hoja compartida `src/styles/search.css` con el cromo del buscador, que ahora
  cargan tanto la portada como la documentación.

### Cambiado

- **Las 40 subcategorías de Paquetes siguen una línea de aprendizaje** en vez
  del orden de escritura: JavaScript, CSS, Astro, React y Node, y dentro de
  cada bloque de lo fundamental a lo específico. El orden lo da el orden de las
  claves en `_meta.json`, que es lo que lee el catálogo.
- **La instalación vive en el cuerpo de la entrada, no en su cabecera.** El
  campo `install` desaparece del esquema y del encabezado; el comando se
  escribe en pnpm y el plugin genera las otras dos pestañas.
- **Las pestañas del gestor de paquetes son la cabecera del bloque de código**:
  ocupan el sitio del rótulo de la ventana de terminal y el código va soldado
  debajo. Las tres miden lo mismo y la abierta solo sube un escalón de luz.
- Botón de copiar con el icono `copy` de lucide, campo de esmalte pleno, sin
  anillo y con el visto sustituyendo al globo «¡Copiado!» durante 0,8s.
- El ancla de los títulos aparece en blanco al pasar por el encabezado y toma
  el color del título cuando el puntero llega al icono.
- Teselas de categoría más visibles: el vidriado sube de 17% a 30% (44%
  encendidas) en las dos superficies a la vez.
- Menú lateral con tres niveles legibles: categoría en blanco, subcategoría en
  `--branch` y entradas `.md` en gris.

### Eliminado

- **La página `/buscar`.** El buscador de Pagefind se abre desde la cabecera y,
  en la portada, también desde el campo del hero: el layout monta `<Search>`
  sin su botón y un listener delegado lo dispara. Con ella se retiran
  `SEARCH_LINK`, el enlace del pie y la excepción de la validación de rutas.

### Corregido

- Los tokens de fuente vivían solo dentro de `@theme`, que únicamente procesa
  Tailwind: en toda la documentación `var(--font-mono)` quedaba vacío y el
  navegador caía a su fuente por defecto.
- `::selection` estaba definido solo en la hoja de la portada, así que la
  documentación seleccionaba texto con el azul de fábrica del navegador.
- Barras de desplazamiento de 5 px: al declarar `scrollbar-width`, Chrome
  descarta las reglas `::-webkit-scrollbar`, así que la propiedad estándar
  queda para Firefox mediante `@supports`.
- Los botones de la cabecera de una entrada se quedaban a la izquierda cuando
  la entrada no tenía ficha de datos.
- El menú pintaba de azul también las categorías: el selector `ul ul` alcanzaba
  el primer nivel.
- El cierre de la portada enlazaba a `/search`, una ruta que no existe.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm check:catalog` y `pnpm prettier:check`:
  sin errores.
- `pnpm build`: 1.750 páginas generadas.

## [0.35.8] — 2026-09-10

### Añadido

- Añadida la guía completa de React 19.3 en `frontend/react/react-19-3`.
- Documentadas las View Transitions, `addTransitionType`, Fragment Refs,
  `browser()`, Trusted Types y el uso de Context desde Server Components.
- Incluidos ejemplos de TypeScript/JSX, CSS, SSR, Suspense, hidratación,
  accesibilidad, migración y diagnóstico de errores.
- Resumidos los cambios relevantes de React y React DOM incluidos en React 19.3,
  con enlaces a la documentación oficial.
- Enlazada la nueva guía desde la ficha principal de React.

### Verificado

- Catálogo comprobado con `node --experimental-strip-types scripts/check-catalog.mjs`.
- Astro Check y build estático ejecutados para validar el nuevo contenido.

## [0.35.7] — 2026-09-10

### Ajustado

- Refinadas las fichas de Archify y OmniRoute con una explicación más precisa
  del runtime, la integración compatible con OpenAI y los ejemplos iniciales.
- Sincronizados README, PRODUCT y los informes internos con el catálogo actual:
  736 entradas, 24 categorías, 170 subcategorías y 1.789 páginas generadas.

### Verificado

- Catálogo comprobado con `node --experimental-strip-types scripts/check-catalog.mjs`.
- Astro Check completado con 0 errores, advertencias ni sugerencias.
- Build estático completado y preview local disponible en `127.0.0.1:4321`.

## [0.35.6] — 2026-09-10

### Añadido

- Documentados diez recursos investigados y organizados en Hallazgos:
  Archify, Herdr, Omarchy y AnyDoc en «Código y desarrollo»; OmniRoute,
  Orca, DeepSeek Harness, OpenMontage y Munder Difflin en «IA y agentes»;
  y Matt Pocock Skills en «Recursos de la comunidad».
- Añadidos en cada ficha el propósito, el modelo mental, un recorrido inicial,
  límites operativos y enlaces a la fuente oficial o al repositorio.
- Incluidas advertencias específicas para OCR hospedado, gateways y cuotas de
  modelos, worktrees, terminales persistentes, permisos de agentes, licencias,
  instalación de sistemas operativos y software en preview.

### Verificado

- Catálogo validado con `pnpm check:catalog`.
- Astro Check completado con 0 errores, advertencias ni sugerencias.
- Build estático completado y las nuevas rutas respondieron con HTTP 200 en el
  servidor de preview local.

## [0.35.5] — 2026-09-09

### Cambiado

- Creada la categoría **Paquetes** dentro de «Construir», con una subcategoría
  independiente para cada una de las 40 librerías documentadas.
- Migradas las fichas de librerías de General, Frontend, Backend, Testing y UI /
  UX a rutas `packages/<ecosistema>-<paquete>/`, con referencias internas
  actualizadas.
- Express y las demás tecnologías que son frameworks permanecen en sus
  categorías tecnológicas; solo se movieron dependencias instalables.
- Reordenado el bloque «Construir» para colocar Paquetes entre Backend y Bases
  de datos, manteniendo un orden explícito para las categorías siguientes.
- Retiradas las subcategorías vacías de paquetes en General y UI / UX, y
  ajustadas sus descripciones para que no dupliquen el nuevo catálogo.
- Actualizada la guía de autoría, el inventario y los metadatos del catálogo
  para reflejar la nueva organización, junto con README, PRODUCT y los datos
  actuales de 726 entradas, 24 categorías y 170 subcategorías.
- Añadida la carpeta local de almacén de pnpm al `.gitignore` para evitar que
  artefactos de instalación aparezcan como cambios del proyecto.

### Verificado

- Catálogo validado con `pnpm check:catalog`.
- Astro Check completado con 0 errores, advertencias ni sugerencias.
- Build estático completado con 1.751 páginas y el índice de Pagefind.

## [0.35.4] — 2026-09-09

### Añadido

- Documentado **tgrep**, la herramienta de búsqueda indexada de Microsoft, con
  arquitectura cliente-servidor, actualización por observador de archivos,
  instalación, criterios para compararla con ripgrep y límites de sus
  benchmarks.
- Añadido **K2 Horizon** de IFM/MBZUAI con la tabla de sus seis modelos,
  arquitecturas densas, MoE y MoVA, licencias, evaluación, despliegue y
  responsabilidades de los datos.
- Añadida la guía de **React Compiler con Oxc y Vite**, incluida la
  configuración `react({ compiler: true })`, las reglas de Oxlint, el flujo de
  adopción gradual y las restricciones de la integración.

## [0.35.3] — 2026-09-08

### Mejorado

- Rediseñada la interfaz del buscador integrado de Starlight/Pagefind sin
  cambiar su motor ni su índice.
- Los resultados ahora se presentan como grupos por página, con coincidencias
  internas separadas horizontalmente y sin líneas verticales ramificadas.
- Mejorados el foco visible, el contraste, el espaciado, el botón de limpiar,
  el botón de cargar más y el comportamiento responsive del modal.

## [0.35.2] — 2026-09-08

### Documentación

- Sincronizados `DESIGN.md`, `AGENTS.md` y los comentarios de tokens con los
  porcentajes reales de esmalte, código y tarjetas del sitio.
- Actualizada la referencia de iconos para reflejar `RECOLORED_ICONS`, los SVG
  de `src/icons/` y el resolver de `src/components/shared/Icon.astro`.

## [0.35.1] — 2026-09-08

### Corregido

- Astro vuelve a sincronizar, comprobar y compilar el contenido con Vite 8: el
  adaptador local carga `picomatch` como CommonJS sin cambiar el contenido ni
  el resultado visual.
- El favicon usa una versión ligera del mismo logo del navbar y ya no apunta a
  un `/favicon.svg` inexistente.
- Todo el repositorio cumple el formato de Prettier y los diagnósticos de
  Astro quedan en cero.

## [0.35.0] — 2026-09-08

### Cambiado

- La navegación compartida de la portada y Starlight vive en un único archivo
  (`src/config/navigation.ts`), sin repetir enlaces ni redes sociales.
- Las categorías, el menú y los listados descubren su estructura desde las
  carpetas; los módulos de aprendizaje respetan su prioridad y `order`, y los
  módulos de consulta se ordenan alfabéticamente.
- Las relaciones entre entradas usan índices en memoria para evitar recorrer
  todo el catálogo varias veces al construir cada página.
- La documentación de arquitectura, autoría, landing e inventario refleja la
  ruta real `src/content/docs/`, el buscador `/buscar` y las 723 entradas
  actuales.
- Astro carga la configuración desde rutas relativas y usa el procesador
  `unified` recomendado para Markdown, sin la opción deprecada de Astro.

### Corregido

- Se eliminaron colisiones de insignias entre subcategorías con el mismo id en
  distintas categorías.
- La validación de enlaces internos reconoce rutas con query/hash, tags y las
  rutas reales del sitio.
- El manifest y el color del tema quedan declarados en el head de Starlight.
- Los iconos SVG de Express, TypeScript y Zod ya no dependen de texto SVG que
  fallaba durante la optimización.

## [0.34.0] — 2026-09-07

Afina la lectura del menú lateral y termina de unificar la cabecera de las
entradas.

### Añadido

- Token `--branch`: el azul del menú rebajado con gris, para que la rama se lea
  como carpeta sin pesar más que la categoría ni que las entradas.

### Cambiado

- **Tres niveles legibles de un vistazo en el menú**: la categoría en blanco,
  la subcategoría en `--branch` y las entradas `.md` en gris. El color pasa a
  significar una sola cosa.
- Barras de desplazamiento de 5 px, sin pista, sin borde y con el pulgar
  redondeado, definidas una sola vez para la portada y la documentación.

### Corregido

- Los botones de la cabecera de una entrada se quedaban a la izquierda cuando
  la entrada no tenía ficha de datos; ahora los empuja su propio margen y van
  siempre pegados al borde derecho, haya ficha o no.
- El menú pintaba de azul también las categorías: el selector `ul ul` alcanzaba
  el primer nivel, porque cada categoría ya cuelga de dos listas anidadas.
- La barra de desplazamiento se quedaba en el tamaño del sistema: al declarar
  `scrollbar-width`, Chrome descarta las reglas `::-webkit-scrollbar`. Ahora la
  propiedad estándar vive dentro de `@supports not selector(::-webkit-scrollbar)`
  y solo la usa Firefox.

### Verificado

- `pnpm check` y `pnpm eslint`: sin errores.
- `pnpm build`: 1.735 páginas generadas.

## [0.33.0] — 2026-09-07

Ajusta la maqueta de la documentación en pantallas anchas y reescribe la
presentación del repositorio.

### Añadido

- Captura de la portada (`public/angel-library.webp`) como presentación en el
  `README.md`, con la estructura de cabecera al uso: imagen, una frase que
  resume el proyecto, los distintivos de versión y una fila de accesos.
- Sección **Autor** en el `README.md` con GitHub, LinkedIn, X y sitio personal,
  y cierre invitando a dejar una estrella.

### Cambiado

- **El menú lateral acompaña al contenido centrado.** A partir de 1400 px, el
  menú y el índice toman el mismo margen que la cabecera, de modo que los tres
  bordes coinciden en lugar de quedar pegados a los extremos de la ventana.
- El índice de la derecha deja de repartirse el espacio sobrante y mantiene un
  ancho fijo de 17,5 rem en pantallas anchas.
- El aire del menú separa grupos, no categorías: las filas de un mismo bloque
  van seguidas (28 px de paso) y el salto entre bloques sube a 2,25 rem.

### Verificado

- `pnpm check` y `pnpm eslint`: sin errores.
- `pnpm build`: 1.735 páginas generadas.

## [0.32.0] — 2026-09-07

Unifica los botones del sitio en un solo componente, migra los iconos a
astro-icon y añade dos hallazgos.

### Añadido

- **Componente `Button`** (`src/components/shared/Button.astro`) con cuatro
  variantes y ninguna más: `primary`, `secondary`, `outline` y `link`, en tres
  tamaños. Con `href` renderiza un enlace; sin él, un `<button>`. Sus estilos
  viven en `src/styles/components/button.css`, que cargan tanto la portada como
  la documentación.
- **astro-icon** como sistema de iconos, con la colección `@iconify-json/lucide`
  y los diecisiete logos propios como archivos en `src/icons/`.
- Dos hallazgos: **Cloud in a Bottle** (nube personal sobre hardware propio) y
  **Portal de Spotify** (enrutar el trabajo de entrada/salida de un agente hacia
  modelos más baratos). La biblioteca pasa de 721 a 723 entradas.
- Tokens de relleno para los botones: `--primary-fill`, `--primary-fill-hover`,
  `--neutral-fill`, `--neutral-fill-hover` y `--gray-700`.

### Cambiado

- **Los enlaces de una entrada son siempre dos como máximo y en el mismo sitio**:
  el recurso a la izquierda con el botón primario y el repositorio a la derecha
  con el secundario y el logo de GitHub. Un enlace a `github.com` cuenta como
  repositorio venga del campo que venga (`github`, `url` o `website`). Sin
  repositorio queda solo «Abrir el recurso». Desaparece el tercer botón,
  «Sitio oficial».
- Primario y secundario son campos de color planos, sin borde, degradado ni
  relieve; al pasar por encima el primario se quema hacia el negro y el
  secundario sube un escalón de gris.
- `<Icon>` recibe el tamaño en píxeles (`size`) en lugar de una clase de
  Tailwind, y los logos monocromos (`brand-github`, `brand-x`) usan
  `currentColor`, de modo que heredan el color de su contexto.
- La portada usa el botón compartido en el hero, el inventario y el cierre.

### Eliminado

- `src/lib/icons.ts`, la tabla `BRAND_ICONS` y la dependencia `lucide-static`,
  reemplazados por astro-icon.
- Las reglas de botón duplicadas en la hoja de la portada y en la cabecera de
  entrada (`.wall-btn`, `.wall-hero__cta`, `.wall-hero__secondary`,
  `.wall-inventory__all`, `.entry-meta__links a`).

### Corregido

- Los iconos de la documentación se dibujaban a 24 px —y el logo de GitHub a
  81 px— porque `size-4` es una utilidad de Tailwind y las páginas de
  documentación no cargan Tailwind.
- El logo de GitHub salía gris dentro del botón secundario: `svgo` traslada el
  `fill` del `<svg>` al `<path>`, y ese atributo ganaba al color heredado.
- Las categorías del menú lateral no mostraban el cursor de mano al pasar por
  encima, ni sobre su icono ni sobre su etiqueta.
- Botón duplicado cuando `website` y `github` apuntaban al mismo repositorio.
- El cierre de la portada enlazaba a `/search`, una ruta que ya no existe.

### Verificado

- `pnpm check` y `pnpm eslint`: sin errores.
- `pnpm build`: 1.735 páginas generadas.

## [0.31.0] — 2026-09-07

Simplifica la incorporación de contenido y reúne las mejoras de documentación
realizadas después de la migración a Starlight.

### Añadido

- Ruta de aprendizaje web, laboratorio inicial de TypeScript y guía compartida
  de Prisma 7 con PostgreSQL. La biblioteca pasa de 718 a 721 entradas.
- Inventario y auditoría editorial en `docs/`, con hallazgos, correcciones y
  alcance de la verificación técnica.
- Descubrimiento de categorías y subcategorías desde las carpetas. Un archivo
  opcional `_meta.json` por categoría reúne etiquetas, descripciones, icono,
  color, grupo y orden sin registrar cada carpeta en varias constantes.
- Comando `pnpm check:catalog` para comprobar descubrimiento, orden y validación
  de metadatos con carpetas temporales.

### Cambiado

- Catálogo central derivado del disco y construcción del menú a partir de ese
  catálogo; los metadatos existentes se trasladan conservando sus valores.
- Requisitos, ejemplos, comprobaciones y referencias más uniformes en las
  guías revisadas de autenticación, HTTP, utilidades, React y Prisma.
- Integraciones de Prisma en Astro, Express y Next.js apoyadas en un mismo
  esquema, cliente y servicio de escritura.
- Validaciones separadas de las relaciones de lectura, agrupaciones y conteos
  simplificados, y prioridad editorial definida junto a cada tipo.
- Guías de contenido y arquitectura actualizadas; nueva tabla de complejidad y
  riesgos de retirar funciones en `docs/COMPLEXITY_REVIEW.md`.

### Eliminado

- Registros globales duplicados de categorías y subcategorías y helpers
  genéricos que solo los transformaban.
- Tipos y arrays de servicios/FAQ sin uso, tipos SEO sin consumidores,
  opciones JSX de React y la dependencia directa `@shikijs/transformers`.
- Módulo de datos del proyecto y reexportaciones de la portada sin consumidores.

### Corregido

- Asignación de roles desde datos del cliente, validación de cuerpos HTTP,
  manejo de JSON inválido y límites del servidor de archivos de ejemplo.
- Contratos de Fetch, reintentos, cancelación, lotes y utilidades de formularios.
- Hidratación y sincronización de almacenamiento y media queries en Hooks;
  listeners con refs vacíos y explicaciones de efectos y Actions.
- Configuraciones incompatibles de Prisma, Better Auth, daisyUI y Flowbite;
  ejemplos de persistencia Docker, puertos, caché HTTP y GitHub Actions.

### Verificado

- `pnpm check`, `pnpm check:catalog` y `pnpm eslint`: sin errores.
- `pnpm build`: 1.728 páginas generadas.
- Refactorización interna: las 1.728 páginas HTML son idénticas a la referencia
  previa; los 721 Markdown, las siete hojas de estilo y los archivos públicos
  permanecen intactos respecto al inicio de esa refactorización.
- `pnpm prettier:check` detecta archivos con formato pendiente; no se considera
  una comprobación superada.

## [0.30.0] — 2026-09-07

Cierra el ciclo de la migración a Starlight y prepara el repositorio para
publicarse: todo lo que llegó en las 0.28.x y 0.29.x se consolida en esta
versión.

### Cambiado

- **`README.md` reescrito como presentación del proyecto**: qué es la
  biblioteca, cómo se clasifica el contenido, el stack, los comandos, el
  frontmatter mínimo para crear una entrada y los enlaces a la documentación.
  La documentación larga se queda en `docs/`.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.

## [0.29.7] — 2026-09-07

### Cambiado

- **El contraer se muda a cada categoría**: el botón deja de ocupar una barra
  propia arriba del menú y aparece dentro de la fila de la categoría, solo
  cuando está abierta. Cierra esa categoría y todo lo que tuviera desplegado.
- **El buscador de la documentación deja de parecer texto seleccionado**: el
  distintivo del atajo era doble —un campo dentro de otro— porque el estilo
  alcanzaba también a las teclas interiores. Ahora solo lo lleva el de fuera.
- **Las secciones de la portada se centran con su contenido**: el título y su
  columna comparten eje vertical (`align-items: center`).

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Medido: los tres títulos de sección coinciden al píxel con el centro de su
  contenido; el contraer cierra la categoría y sus subcarpetas.

## [0.29.6] — 2026-09-07

### Corregido

- La cabecera de la documentación se salía de su barra: al pasar sus estilos a
  la hoja compartida, el interior heredó un alto fijo de 3.75rem que se sumaba
  al relleno vertical que Starlight ya reserva. Ahora ese alto fijo es solo de
  la portada y en la documentación el interior rellena su barra (`height: 100%`),
  con el relleno lateral en un único sitio.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Medido en las dos: barra de 60px, contenido en una sola línea y buscador de
  256×36.

## [0.29.5] — 2026-09-06

La cabecera pasa a ser una sola pieza compartida y el menú recupera el contraer.

### Añadido

- `src/styles/chrome.css`: los estilos de la cabecera y del campo de búsqueda,
  cargados por la portada y por la documentación. Las dos cabeceras dejan de
  tener estilos propios.
- El menú recupera el **contraer todo**, ahora como botón de icono discreto
  arriba a la derecha, además del acordeón que ya cerraba las hermanas.

### Cambiado

- La cabecera de la portada es idéntica a la de la documentación: mismos
  atajos (Inicio, Categorías, Tipos, Tags), mismo buscador de 16rem y las redes
  a la derecha.
- La tecla `ctrl K` se ancla al borde derecho del campo de búsqueda, en los dos
  sitios.
- Los iconos de X y GitHub van en blanco y pasan a azul al posarse, tanto en la
  cabecera como en el pie.
- El color de categoría sube de 12% a 17% (27% al pasar) en el índice de la
  portada y en el muro de `/categories`: se nota, sin hacer ruido.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Cabeceras, menú, pie y búsqueda de entradas privadas revisados sobre el build.

## [0.29.4] — 2026-09-06

Las dos cabeceras pasan a ser la misma pieza, el menú se compacta solo y el
color de categoría baja a un tinte de fondo.

### Cambiado

- **La marca es el mismo componente en los dos sitios**: `Logo.astro` deja de
  depender de Tailwind y lo usa también la cabecera de la documentación, en
  lugar del `SiteTitle` de Starlight. Mismo icono de 30px, mismo texto de
  0.875rem y misma separación.
- **El buscador de las dos cabeceras copia el del hero**: campo de esmalte al
  22% (32% al pasar), lupa azul y tecla `ctrl K` en azul, de 16rem de ancho y
  2.25rem de alto en ambos sitios.
- **El menú se compacta solo**: al abrir una categoría se cierran las demás del
  mismo bloque. Sustituye al botón «Contraer todo», que se retira.
- **El color de categoría baja a un tinte**: 12% de esmalte en reposo y 22% al
  pasar, tanto en el índice de la portada como en el muro de `/categories` y en
  las pastillas de una entrada. Antes chocaba.
- **El pie de la portada es de producto, no una ficha técnica**: marca y lema,
  atajos a Categorías, Tipos, Tags y Buscar, iconos sociales y una línea de
  copyright. Fuera licencia, versión, idioma y tipo de build.
- El botón «Leer la documentación» del hero lleva a `/categories`.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Cabeceras (256×36 el buscador en ambas), menú, pie y muros de categorías
  revisados sobre el build.

## [0.29.3] — 2026-09-06

Iguala las dos cabeceras, devuelve el azul pleno al botón principal y ajusta el
peso del color.

### Cambiado

- **El botón principal vuelve al azul pleno** (`--primary`, sin transparencia):
  el CTA del hero, el del cierre y el enlace externo de una entrada. Solo ese;
  las tarjetas y los campos siguen translúcidos.
- **Las dos cabeceras miden lo mismo** (3.75rem) y comparten estructura: marca y
  atajos a la izquierda, buscador e iconos sociales juntos **a la derecha**. El
  buscador ya no va centrado.
- **El buscador se ve sin necesidad de hover**: esmalte al 18% en reposo y 30% al
  pasar, en la portada y en la documentación.
- **Los iconos sociales van en blanco** y pasan a azul al posarse.
- **La marca deja de cambiar de color al azar**: blanco fijo y un único azul
  (`--blue-400`) al pasar, con la utilidad de Tailwind en el propio componente.
- **La cabecera de una entrada aprovecha el ancho**: los datos del tipo y el
  botón del recurso comparten fila con `justify-content: space-between`, así que
  ya no queda un hueco grande a la derecha.
- Las teselas de categoría bajan de 24% a 20% de esmalte (32% al pasar): a medio
  camino entre lo que había y lo de antes.

### Eliminado

- El ciclo de color del logo (`logo-cycle`) y sus estilos.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Cabeceras, buscador, botón del recurso y teselas revisados sobre el build.

## [0.29.2] — 2026-09-06

Arregla el menú, iguala las dos cabeceras y termina de quitar código muerto.

### Corregido

- La flecha de una categoría **gira al abrirse**: la rotación de Starlight está
  en estilos con ámbito y el menú propio no la heredaba.
- Doble clic sobre una categoría ya no selecciona su texto (`user-select: none`).
- El botón del buscador vuelve a tener fondo: esmalte al 22%, 34% al pasar.

### Añadido

- **Atajos en la cabecera de la documentación**: Inicio, Categorías, Tipos y
  Tags, con la página actual marcada. La cabecera pasa a ser un override propio
  (`src/components/starlight/Header.astro`) e iguala a la de la portada.
- **«Contraer todo»** en el menú: cierra de golpe todas las categorías abiertas.
- El enlace externo de una entrada usa el **botón principal** del sitio, con un
  icono SVG de «abrir en otra pestaña» delante del texto.

### Cambiado

- El azul sube un punto en todo el sistema: `--glaze` 20% → 26%, `--glaze-lit`
  30% → 36%, bloques de código 30% → 34% y sus rótulos 44% → 48%; las tarjetas
  de listado, relaciones y categorías suben en la misma proporción.

### Eliminado

- Funciones sin consumidores desde la migración: `getCategorySections`,
  `groupEntriesByCategory` y `stripMarkdown` de `lib/content.ts`; `articleLd` y
  `breadcrumbLd` de `lib/seo.ts`; `CONTENT_TYPE_LIST` de `config/content-types.ts`.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Menú (flecha, selección, contraer), cabecera, buscador y botón de recurso
  revisados sobre el build.

## [0.29.1] — 2026-09-06

Ajusta la escala tipográfica y el peso del color tras la migración, y termina de
alinear la portada con la documentación.

### Cambiado

- **El menú se reorganiza**: las categorías son el primer nivel desplegable,
  cada una con **su icono** y su color, y se agrupan bajo el rótulo de su bloque
  (Construir, Producto, Flujo, Calidad, Referencia), que ya no es un
  desplegable. El menú baja de 18rem a 16rem, sin viñetas y con las filas más
  juntas.
- **Los botones dejan de ser color pleno**: el CTA del hero, el del cierre y el
  enlace externo de una entrada usan el esmalte translúcido del sistema.
- **El enlace externo de una entrada es ahora un botón** («Abrir el recurso»,
  «Repositorio», «Sitio oficial»), no un renglón de texto.
- **Los bloques de código se separan del lienzo**: `--code-bg` sube del 20% al
  30% de esmalte y su rótulo del 32% al 44%.
- **Las dos cabeceras se igualan**: mismo ancho (87.5rem), buscador centrado con
  22rem de ancho máximo e iconos sociales a la derecha, tanto en la portada como
  en la documentación. La de la documentación pierde el filete que separaba los
  iconos.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Menú, entrada de lectura y portada revisados sobre el build.

## [0.29.0] — 2026-09-06

Cierra la migración: recupera las pestañas de instalación, aplana el menú,
quita todo lo que dejó de usarse y documenta el proyecto.

### Añadido

- **Los metadatos vuelven a la cabecera de cada entrada**, con sus enlaces:
  categoría, subcategoría y tipo llevan a sus listados, los tags a `/tags/<tag>`,
  y debajo van el comando o la instalación, los campos propios del tipo, las
  tecnologías relacionadas, los enlaces externos y los avisos. Es el override
  `src/components/starlight/PageTitle.astro`.
- **El buscador de Pagefind adopta el sistema visual**: panel sin canto con la
  sombra de ventana, campo de búsqueda esmaltado, resultados que se rellenan al
  pasar, coincidencias resaltadas en azul y el contador en monoespaciada.
- **Pestañas pnpm · bun · npm** otra vez en los bloques de instalación. El plugin
  `src/markdown/package-manager.mjs` traduce el comando y envuelve los tres
  bloques en pestañas; `public/pm-tabs.js` cambia de pestaña y recuerda la
  elección. Cada bloque lo sigue resaltando Expressive Code.
- `docs/ARCHITECTURE.md`: la lógica del proyecto en nueve pasos, del contenido a
  las validaciones que rompen el build.
- `docs/CONTENT_GUIDE.md`: cómo crear una entrada, paso a paso, con la tabla de
  campos obligatorios por tipo y los errores frecuentes.

### Cambiado

- **El menú vuelve a su segmentación completa**: grupo → categoría →
  subcategoría → entradas, con las entradas listadas una a una y ordenadas por
  título. Las privadas y los borradores no salen. Lo construye
  `src/config/sidebar.ts` leyendo el config y las carpetas reales.
- El menú se ve como el resto del sitio: el grupo es un rótulo en monoespaciada,
  la categoría abre, las entradas cuelgan de un hilo y la activa se rellena.
- Las validaciones de contenido (estructura, relaciones y enlaces internos)
  vuelven a correr: `getAllEntries()` las ejecuta una vez por build.
- Los puntos del marco de terminal de Expressive Code quedan invisibles.

### Eliminado

- **React entero**: `@astrojs/react`, `react`, `react-dom`, sus tipos,
  `lucide-react`, `@radix-ui/react-dialog`, `fuse.js` y `tw-animate-css`. No
  quedaba ninguna isla tras sustituir la terminal por Pagefind.
- `DynamicIcon.tsx`, `src/markdown/code-blocks.mjs` y
  `src/markdown/external-links.mjs`, sin consumidores desde la migración.

### Verificado

- `pnpm check`, `pnpm eslint`, `pnpm prettier:check`: sin errores.
- `pnpm build`: 1719 páginas.
- Pestañas, menú, portada y entrada de lectura revisadas sobre el build.

## [0.28.0] — 2026-09-06

Migra el sitio a **Starlight**. La documentación pasa a su layout, su menú y su
buscador; lo propio del proyecto —la segmentación por carpetas, los tipos
editoriales, los tags y las relaciones— se conserva encima, y el sistema visual
«El Esmalte» se traduce a las variables de Starlight.

### Añadido

- `@astrojs/starlight` como capa de documentación, con `docsLoader()` y
  `docsSchema({ extend })`: los campos propios (`type`, `tags`, `related`,
  `private`, `updatedAt` y los de cada tipo) viven sobre los de Starlight.
- `src/config/sidebar.ts`: construye el menú desde el config y las carpetas
  reales. Grupo → categoría → subcategoría → entradas, con `autogenerate`.
- `src/styles/starlight.css`: «El Esmalte» sobre las variables `--sl-color-*`,
  incluidos menú, buscador, paginación y bloques de código.
- `src/components/starlight/Footer.astro`: override que pinta las relaciones de
  cada entrada (explícitas, retroenlaces, integraciones, recetas, recursos y
  afinidad por tags) sobre el pie de Starlight.
- `src/pages/buscar.astro`: abre el buscador de Starlight al entrar, para que la
  portada pueda enlazarlo.
- `@astrojs/sitemap`, en lugar de la ruta `sitemap.xml.ts` hecha a mano.
- `src/components/content/EntryList.astro`: la tarjeta de entrada que comparten
  las páginas de tags, categorías y tipos.

### Cambiado

- El contenido se muda de `src/content/<categoría>/` a
  `src/content/docs/<categoría>/`. Las 718 entradas conservan su ruta pública.
- `/categories`, `/categories/[category]`, `/tipos/[type]`, `/tags` y
  `/tags/[tag]` se reescriben con `<StarlightPage>`: mismo contenido, layout de
  Starlight.
- La colección `library` pasa a llamarse `docs`; `getAllEntries()` valida que
  toda entrada declare `type`.
- Astro sube a 7.3.1 y `@astrojs/markdown-remark` a 7.3.0 (lo exige Starlight).
- La portada sigue con su propio layout; su buscador ahora enlaza a `/buscar`.

### Eliminado

- La terminal propia (`src/features/terminal/`), su índice
  (`search-index.json.ts`) y la página `/search`: los sustituye Pagefind.
- El layout de documentación propio: `DocsLayout`, `Sidebar`, `Toc`, `PageNav`,
  `ReadingProgress`, `Breadcrumbs`, `MobileNav`, `EntryMeta`, `RelationSection`,
  `ContentCard`, `TagExplorer`, `TypeBadge`, `TagList` y `CopyButton`.
- La tubería propia de bloques de código y sus hojas (`code.css`,
  `markdown.css`, `card.css`, `fields.css`, `sidebar.css`,
  `command-palette.css`): Expressive Code y Starlight hacen ese trabajo.
- `src/scripts/site-interactions.ts` y `src/lib/nav.ts`, sin consumidores.
- El 404 propio: Starlight trae el suyo.

### Verificado

- `pnpm check`: 0 errores y 0 avisos.
- `pnpm build`: 1719 páginas.
- Entrada de lectura, portada, `/tags` y `/categories` revisadas sobre el build.

## [0.27.1] — 2026-09-06

Arregla la integración continua, que fallaba desde la publicación de 0.27.0, y
pule tres detalles de la portada y de la terminal.

### Corregido

- **CI en verde otra vez.** `pnpm eslint` fallaba con 1442 errores, todos de los
  scripts vendorizados de `.agents/` y `.claude/`; ahora esas carpetas están en
  los `ignores` de `eslint.config.mjs`. `pnpm prettier:check` fallaba con 249
  archivos, todos de `src/content/`: el contenido pasa a `.prettierignore` —es
  prosa de autor y Prettier reformatearía los bloques de código de ejemplo, que
  se muestran tal como se enseñan. Los siete archivos restantes fuera de
  contenido sí se formatearon.

### Cambiado

- La ventana de la terminal de búsqueda pierde los tres círculos de la barra de
  título: recordaban demasiado al semáforo de macOS y esto no imita a ningún
  sistema operativo.
- «Cómo se recorre» estrena entradilla, como las otras dos secciones, y sus tres
  pasos se alinean al centro en lugar de por la línea base.
- El texto del hero ya no dice que el contenido esté «escrito a mano».

### Verificado

- `pnpm eslint`, `pnpm prettier:check` y `pnpm check`: sin errores.
- `pnpm build`: 1719 páginas.
- Portada y terminal revisadas sobre el build de producción (`pnpm preview`).

## [0.27.0] — 2026-09-06

Rehace el sistema visual del sitio entero bajo «El Esmalte» —color que rellena,
un hilo de 1px como única línea— y reconstruye portada, terminal de búsqueda y
bloques de código sobre esa base.

### Añadido

- **Sistema visual «El Esmalte»** en `tokens.css`: escala azul de marca, cuatro
  esmaltes de superficie, los hilos `--thread` / `--thread-strong` /
  `--thread-bright` y un color propio por categoría (`--cat-*`) en lugar de
  reutilizar la rampa `--accent-*`.
- `src/styles/components/fields.css` y `src/styles/components/command-palette.css`,
  que recogen las piezas repartidas por las hojas antiguas.
- `/categories`: página índice con el muro completo de categorías en tres pesos
  según cuánto guarda cada una.
- Portada reconstruida en `src/features/landing/`: `HeroWall`, `CatalogSection`,
  `RouteSection`, `FlowSection`, `InventorySection` y `CtaSection`, con
  `SectionHeading` como columna de título y `data/content.ts` para todo el texto.
- Botón principal **«Leer la documentación»** en el hero, junto al buscador.
- Enlace al perfil de X en las dos cabeceras, con el icono `brand-x` nuevo en
  `icons.ts`.
- Primitiva `.chrome-search`: el buscador de cabecera, compartido por la portada,
  la documentación y el menú móvil.
- Tokens `--gray-450` (el gris más apagado que sigue cumpliendo AA),
  `--code-chrome` y `--thread-soft`.
- `DESIGN.md` y `PRODUCT.md`.

### Cambiado

- **Portada**: la profundidad la hace la luz (un halo azul tras el titular y otro
  en el horizonte del cierre) y el orden lo hacen las reglas de 1px. El hero
  ocupa la ventana; cada sección se abre con su hilo y respira 6rem arriba y
  abajo. Las cifras van en una línea, las categorías en campos esmaltados y los
  tipos en tarjetas con su barra de proporción.
- **Terminal de búsqueda**: ventana moderna con barra de título, tres puntos
  apagados, alto fijo de sesión, monoespaciada en todo y el renglón de entrada
  como campo propio. Entra desde arriba —el centrado pasó a `translate` para que
  la animación no lo pisara— y ya no depende de cromo CRT.
- **Tarjetas**: el esmalte baja de 34% a 20% en reposo y de 50% a 30% encendido,
  y ningún estado dibuja canto: el relleno es todo. Vale para listados,
  categorías, relaciones y cabecera de entrada.
- **Relaciones al final de cada entrada**: vuelven a una rejilla de tarjetas, con
  el esmalte más rebajado que un listado.
- **Bloques de código**: fondo azul leve (`--code-bg` al 20%) con el rótulo un
  solo paso por encima (`--code-chrome` al 32%), botón de copiar como pastilla y
  pestañas pnpm/bun/npm en el mismo registro.
- `landing.css` pasa a `@layer components`: las utilidades de Tailwind vuelven a
  ganar sobre las reglas de la portada, como en el resto del sitio.
- Contraste del texto más apagado: de 4.38:1 a **5.9:1** sobre negro, por encima
  del mínimo AA para texto pequeño.
- La portada pierde los antetítulos: fuera el rótulo del hero y las anotaciones
  numeradas (`01 — src/content/`) de cada sección. Cada bloque abre con su
  título y nada más.

### Eliminado

- `src/styles/components/terminal.css` y `src/styles/components/search-terminal.css`,
  sustituidos por `command-palette.css`.
- Los efectos CRT: scanlines, cursor parpadeante y el comando `/scanlines`.
- Código muerto: la variante `.card--outlined`, el bloque `.tag-console*`, el
  keyframe `field-glaze`, las reglas de terminal sin marcado vivo y los tokens
  `--accent-teal`, `--accent-orange`, `--accent-yellow`, `--reading-muted` y
  `--gray-500`.
- La precarga de Geist Pixel en `BaseHead.astro`: ninguna hoja la declaraba ya,
  así que cada una de las 1719 páginas descargaba una fuente que no se usaba.
  Con ella se va también la dependencia `@fontsource/geist-pixel`.
- La variante `bare` de `ContentCard` y su CSS: sin uso desde que las relaciones
  volvieron a la rejilla de tarjetas.

### Verificado

- `pnpm check`: 0 errores y 0 avisos.
- `pnpm build`: 1719 páginas generadas, con la validación de estructura,
  relaciones y enlaces internos en verde.
- Portada, `/categories`, listados por tipo, entrada de lectura y terminal
  revisados en escritorio (1440) y móvil (390).

## [0.26.0] — 2026-09-05

Reconstruye la portada del sitio como una feature autocontenida en vez de un
único archivo monolítico.

### Añadido

- `src/features/landing/`: portada dividida en `HeroSection`, `AboutSection`,
  `StepsSection`, `TypesSection`, `StackSection`, `PrinciplesSection` y
  `CtaSection`, compuestas por `LandingLayout` con cabecera y pie propios.
- `data/content.ts` centraliza todos los textos fijos de la portada;
  `lib/stats.ts` calcula docs, categorías, tags y conteo por tipo desde la
  colección `library`; `lib/project.ts` lee versión y repositorio.
- `styles/landing.css`, deliberadamente fuera de `global.css` y sin `@layer`,
  para reutilizar `.terminal-window`, `.library-stats`, `.card` y demás piezas
  del sistema visual sin tocarlas.

### Cambiado

- `src/pages/index.astro` pasa de componer la portada entera a solo cargar las
  cifras y montar `LandingLayout` con sus secciones.

## [0.25.0] — 2026-09-04

Incorpora una sección dedicada a interpretar benchmarks técnicos con contexto,
metodología y límites, en lugar de presentar sus puntuaciones como rankings
universales.

### Añadido

- Nueva categoría **Benchmarks** dentro del bloque de referencia, con cinco
  subcategorías: IA, Web y navegadores, Frameworks, Bases de datos, y Hardware
  y sistemas.
- Nueve fichas comparativas: **Artificial Analysis**, **CursorBench**,
  **Speedometer**, **WebPageTest**, **TechEmpower Framework Benchmarks**,
  **js-framework-benchmark**, **ClickBench**, **BenchBase** y
  **OpenBenchmarking.org / Phoronix Test Suite**.
- Convención editorial específica para benchmarks: enlace y metodología al
  inicio, responsable, ejecución, estudios, credibilidad, conflictos de interés
  y límites de interpretación.

### Cambiado

- El bloque de referencia de la navegación queda ordenado como Aplicaciones →
  Cursos → Hallazgos → Benchmarks → Recursos.
- La guía de contenido define la estructura obligatoria de futuras fichas y
  exige declarar cuándo el responsable del benchmark también participa en la
  comparación.

### Verificado

- Las nueve fichas tienen frontmatter válido, enlaces oficiales al principio,
  campos obligatorios, subcategorías registradas e iconos disponibles.
- TypeScript, Prettier y `git diff --check` no reportan errores en los cambios.

## [0.24.0] — 2026-09-04

Separa los agentes de programación de las extensiones que utilizan, amplía las
colecciones de aplicaciones y recursos visuales, e introduce una frontera más
clara entre los cursos ofrecidos por plataformas y los repositorios encontrados
en la comunidad.

### Añadido

- Nueva categoría **Agentes**, situada antes de IA Tools e IA SDK, con
  fundamentos propios, un workflow seguro y la documentación de Claude Code,
  Codex CLI, Cursor y OpenCode que antes vivía en IA Tools & Skills.
- Subcategoría **Navegadores** en Aplicaciones, con fichas completas de **Brave**
  y **Helium** sobre privacidad, compatibilidad, instalación y limitaciones.
- **VoiceStudio** en Aplicaciones → Video y grabación, con el sitio oficial y el
  repositorio presentados por separado, instalación multiplataforma y los flujos
  locales de clonación, transcripción, doblaje y audiolibros.
- **Programa de Certificación MongoDB en Español** en Cursos → MongoDB, con los
  requisitos de MongoDB University, la sesión en vivo y los tres Skill Badges.
- Cuatro recursos nuevos: **Dribbble** y **Pinterest** para inspiración visual,
  y **Midjourney** y **Higgsfield** para generación de imagen y video.
- **Taste Skill** e **Impeccable** en IA Tools → Skills, documentadas como
  recursos para dirigir, auditar y refinar interfaces generadas con agentes.
- Subcategorías **Código y desarrollo** y **Recursos de la comunidad** en
  Hallazgos para separar repositorios técnicos de guías, plantillas, apuntes y
  otras referencias compartidas por la comunidad.

### Cambiado

- **IA Tools & Skills** se divide en dos categorías: **Agentes** reúne Claude
  Code, Codex CLI, Cursor y OpenCode; **IA Tools** conserva fundamentos,
  comandos, skills, plugins y MCP. En el bloque de producto quedan ordenadas
  como Agentes → IA Tools → IA SDK, después de UI / UX. Agentes incorpora una
  introducción propia y el workflow seguro, mientras IA Tools redefine sus
  fundamentos alrededor de las capacidades que extienden a esos agentes.
- **Cursos y Hallazgos** delimitan su propósito: Cursos reúne cursos,
  programas, plataformas y certificaciones; Hallazgos se centra en repositorios
  y proyectos donde la comunidad presenta soluciones, herramientas,
  experimentos o material educativo. Se elimina la subcategoría **Cursos en
  repositorios**: cinco entradas pasan a `Hallazgos → Código y desarrollo` y
  **LLMs from Scratch** a `Hallazgos → IA y agentes`.
- **Node.js Best Practices** acompaña los repositorios trasladados en Hallazgos
  → Código y desarrollo; las guías de entrevistas, plantillas, apuntes y
  chuletas quedan agrupadas en Recursos de la comunidad.
- **librosgratis.dev** sale de Cursos y pasa a Recursos → Aprendizaje, usando el
  nombre del sitio como título principal. Se actualizaron todas las relaciones,
  rutas internas, etiquetas, descripciones y órdenes afectados por los cambios.
- La guía editorial define el criterio permanente: las ofertas formativas y
  certificaciones pertenecen a Cursos; los repositorios y proyectos de la
  comunidad pertenecen a Hallazgos, incluso cuando contienen material
  educativo; los directorios externos pertenecen a Recursos.

### Verificado

- Las 709 entradas se revisaron estáticamente sin relaciones, enlaces internos
  ni órdenes rotos. TypeScript, Prettier y `git diff --check` no reportan
  errores.

## [0.23.0] — 2026-09-01

Tanda de contenido: nueve módulos nuevos repartidos entre CSS, aplicaciones,
hallazgos, recursos y cursos, más dos subcategorías que hacían falta para que
esos módulos cayeran donde les corresponde.

### Añadido

- **Subcategoría "Música y multimedia"** (`apps-media`) en Aplicaciones, para
  reproductores y clientes de escritorio de audio y video. Ninguna de las
  existentes servía: la más cercana, `apps-video`, es grabación de pantalla.
- **Subcategoría "Amazon"** (`cursos-amazon`) en Cursos, junto a Midudev,
  Microsoft y Google, para la formación y las credenciales de AWS.
- **`flex-wrap: balance`** en Lenguajes → CSS: el valor que reparte los items
  entre líneas para evitar el elemento huérfano de la última fila, con la
  gramática completa, `flex-line-count`, el soporte real (Chrome y Edge 150) y
  el patrón `@supports` para usarlo sin romper el resto de navegadores.
- **Fastpotify** en Aplicaciones → Música y multimedia: cliente de Spotify en
  Rust que gasta 100–250 MB de RAM frente a los 600 MB–1 GB de la app oficial.
  Incluye la instalación de cada sistema —Homebrew, AUR, instalador de Windows,
  `cargo` y las dependencias de audio en Linux—, los atajos, el control por
  línea de comandos y el archivo de configuración.
- **nodeterm** en Hallazgos → IA y agentes: terminales y sesiones de agentes
  como nodos sobre un lienzo infinito, con el estado en tmux para que
  sobrevivan a un reinicio.
- **How To Secure A Linux Server** en Hallazgos → Web y producto: guía de
  endurecimiento de servidores, con sus cinco secciones, las medidas centrales
  y los avisos del propio autor sobre no copiarla a ciegas.
- **it's free\*.ai** en Recursos → IA: directorio de capas gratuitas de APIs de
  modelos, con sus límites por minuto y por día y las cautelas de privacidad y
  disponibilidad antes de apoyarse en una.
- **DeepWiki** en Recursos → Herramientas de desarrollo: documentación generada
  de cualquier repositorio público cambiando `github` por `deepwiki` en la URL.
- **RICOUI Brands** en Recursos → Inspiración de interfaces: 69 sistemas
  visuales de marcas reales en `DESIGN.md`, Tailwind v4 y variables CSS, para
  dar dirección visual a un asistente de código.
- **Microcredenciales de AWS** en Cursos → Amazon: las ocho evaluaciones
  prácticas gratuitas, su formato en un entorno real y la regla de los 25 días
  de espera tras un suspenso.
- **Think Python en español** en Cursos → Midudev: la traducción de midudev de
  la tercera edición del libro de Allen B. Downey, con sus 19 capítulos en
  notebooks de Colab.

### Cambiado

- **Zod** documenta la versión 4.5: `z.compile()` (parseo 3–9× más rápido),
  `z.validate()` (16× sobre datos inválidos), `z.fromJSONSchema()` —todavía
  experimental—, `z.creditCard()`, `deepPartial`/`exactPartial`, claves
  `symbol`, datos cíclicos y ocho idiomas nuevos. Se documentan aparte los
  cambios que pueden romper código existente: `z.iso.datetime()` exige
  segundos y `.min()`/`.max()` cuentan puntos de código Unicode.

### Verificado

- 1.656 páginas generadas · `pnpm check` 0 errores · `pnpm eslint` sin avisos ·
  `pnpm prettier:check` sin diferencias.

## [0.22.1] — 2026-09-01

Deja el sitio listo para publicar: corrige los cuatro fallos que se notaban el
primer día, todos alrededor de la URL pública y de los metadatos que leen
buscadores, redes sociales y navegadores.

### Añadido

- Página 404 propia (`src/pages/404.astro`) con el layout completo —sidebar,
  cabecera y buscador—, para que un enlace roto no saque al lector del sitio.
  Explica el patrón de rutas `/categoría/subcategoría/documento`, ofrece
  accesos a inicio, buscador y tags, y recuerda el atajo `ctrl K`. Va con
  `noindex`.
- `SITE.config` agrupa `SITE_URL`, `IS_LOCAL` e `isDev` en un solo lugar, y
  `astro.config.mjs` deriva de ahí su campo `site`.
- Vercel Analytics (`@vercel/analytics`) montado desde `BaseLayout.astro`.

### Cambiado

- La URL pública se resuelve desde `process.env.SITE` con el dominio de
  producción como valor por defecto; `astro dev` sigue en `localhost`.
- `.env.example` documenta el dominio real y qué ocurre si la variable falta.
- La tarjeta social pasa a `summary`, la variante cuadrada, con las medidas
  reales de la imagen (1254×1254) en vez de las de un banner.

### Corregido

- Un deploy sin la variable `SITE` publicaba el sitio entero como invisible:
  `robots.txt` con `Disallow: /`, `noindex, nofollow` en cada página y los
  canonical y el sitemap apuntando a `localhost`. Ahora el valor por defecto
  del build es el dominio publicado, así que olvidar la variable ya no
  deindexa nada.
- El manifest declaraba `type: "image/svg+xml"` y `sizes: "any"` para un
  archivo `.webp`, lo que invalidaba el icono de la PWA. El tipo y las medidas
  se derivan ahora de la extensión del archivo para que no vuelvan a
  desincronizarse.
- `og:image` anunciaba 1200×630 para una imagen cuadrada de 1254×1254, así que
  X y LinkedIn la recortaban por el centro.
- La URL del sitio vuelve a descartar la barra final, para que `robots.txt` no
  imprima `//sitemap.xml` cuando la variable la incluya.

### Verificado

- `pnpm build` sin `.env`: `robots.txt` con `Allow: /`, `index, follow`, y
  canonical y sitemap en `https://angel-library.vercel.app`.
- `pnpm build` con el `.env` local: sigue en `localhost` y con `noindex`, como
  corresponde.
- 1.631 páginas generadas · `pnpm check` 0 errores · `pnpm eslint` sin avisos ·
  `pnpm prettier:check` sin diferencias.

## [0.22.0] — 2026-09-01

Prettier pasa sobre todo el repositorio y `SITE` deja de ser una plantilla de
sitio comercial: se queda solo con lo que `angel.library` realmente es, con
datos verdaderos en vez de campos en `null`.

### Añadido

- Datos reales de identidad en `SITE.info`: año de fundación (2026), rol del
  fundador y `Angel DM` como autor.
- Redes sociales verdaderas en `SITE.social`: Instagram, LinkedIn, X y YouTube;
  `tiktok` sigue explícitamente en `null`.
- Metadatos SEO con valores concretos: `currency` (COP), `contactRegion` (CO),
  `geo` con la región y las coordenadas de Bogotá, y las cuentas
  `twitterAuthor` y `twitterHandle`.

### Cambiado

- `pnpm prettier` aplicado a todo el repositorio; `pnpm prettier:check` pasa
  sin diferencias.
- `EntryMeta.astro`: los `<pre class="command-line">` con `set:text` quedan con
  un atributo por línea.
- Los bloques de código de `applications/apps-editors/myastro`,
  `backend/express/express-api-protegida` y
  `backend/express/express-auth-completa` se reformatean: las cadenas
  `res.status(...).json(...)` pasan a una sola llamada encadenada y la unión de
  `twitterCard` vuelve a una línea. Solo cambia el formato, no el código.

### Eliminado

- Ramas de `SITE` heredadas de la plantilla comercial y sin ningún consumidor:
  `location`, `contact`, `whatsAppMessage`, `businessHours`, `legal`,
  `navigation`, `stats` y `teams`.
- La función exportada `whatsAppMessage()`, que no se usaba en ningún sitio.
- Comentarios de `src/config/site.ts` que repetían lo que el propio objeto ya
  deja claro.

### Verificado

- `pnpm prettier:check`: todos los archivos con el estilo aplicado.
- `pnpm check`: 0 errores.
- `pnpm build`: 1.630 páginas generadas correctamente.

## [0.21.1] — 2026-09-01

Corrección del espaciado en los bloques de terminal y sincronización completa
del patrón `SITE` con la documentación de inicialización de Astro.

### Cambiado

- `src/config/site.ts` conserva una única configuración `SITE` con todos los
  campos del patrón documentado: identidad, sitio, ubicación, contacto,
  WhatsApp, redes sociales, horarios, legales, navegación, estadísticas y SEO.
- Los campos que no aplican a `angel.library` quedan definidos explícitamente
  como `null`, sin inventar datos comerciales o de contacto.
- El bloque `SITE` de `/myastro` coincide línea por línea con
  `src/config/site.ts`, incluyendo la URL derivada de `import.meta.env.SITE`.
- `SERVICES`, `FAQ_ITEMS` y `whatsAppMessage()` se mantienen compatibles con
  la estructura documentada sin agregar datos ficticios.

### Corregido

- Los bloques de comandos e instalaciones ya no reciben espacios literales por
  la indentación del template dentro de `<pre>`.
- `set:text` conserva el contenido escapado y evita que Prettier vuelva a
  introducir saltos de línea visibles en la terminal.
- El prefijo visual `$` continúa aplicándose directamente sobre el bloque de
  comando.
- La documentación dejó de referenciar datos ficticios de Acme y hace segura
  la lectura de `areaServed` cuando su valor es `null`.

### Verificado

- `pnpm check`: 0 errores.
- `pnpm build`: 1.630 páginas generadas correctamente.

## [0.21.0] — 2026-09-01

Reestructuración interna del sitio para separar configuración, contenido, SEO y
validaciones sin cambiar las rutas ni la salida visual existente.

### Añadido

- Configuración separada para tipos, categorías, subcategorías y recursos en
  `src/config/`, manteniendo sus ids como fuente de verdad.
- Validaciones de estructura, relaciones y enlaces internos durante el build.
- Base SEO con `BaseHead`, JSON-LD, manifest, `robots.txt`, sitemap y recursos
  sociales reutilizables.
- Configuración de ESLint, Prettier, `.editorconfig`, variables de entorno de
  ejemplo y workflow de calidad para GitHub Actions.

### Cambiado

- `package.json` sigue el orden documentado en `/myastro` y declara los scripts
  de Astro, comprobación, sincronización, ESLint y Prettier.
- Los layouts y rutas consumen la configuración modular sin duplicar reglas de
  navegación o metadatos SEO.

### Verificado

- `pnpm sync` completado correctamente.
- `pnpm check` y `pnpm build` sin errores de contenido o rutas.

## [0.20.2] — 2026-09-01

Mejoras visuales centradas en la legibilidad del contenido y en la jerarquía
de la navegación lateral.

### Cambiado

- El contenido Markdown limita el ancho de párrafos, listas y citas a una
  medida cómoda de lectura y usa un ajuste de línea más natural.
- Los títulos Markdown equilibran sus líneas para mejorar la lectura de
  encabezados largos.
- Los iconos del sidebar conservan el color de cada categoría, pero se mezclan
  con la escala oscura del proyecto para verse vivos sin dominar la interfaz.
- Se conserva el fondo negro `#000000` y la paleta original del proyecto.

### Verificado

- `pnpm check` con 0 errores.
- `pnpm build` generando 1630 páginas.

## [0.20.1] — 2026-09-01

Correcciones visuales y de presentación para los bloques de comandos y la
tipografía global.

### Corregido

- Los comandos de las entradas (`command`, `install` y las variantes de
  `pnpm`, `bun` y `npm`) ya no heredan espacios de la indentación del template
  dentro de `<pre>`. Esto elimina el desplazamiento visible antes del prompt
  `$` y mantiene todos los comandos alineados.
- El suavizado tipográfico global se aplica también en `html`, con escala de
  grises para sistemas que la soportan, reduciendo halos de color en textos,
  títulos, código y navegación.

### Verificado

- `pnpm check` con 0 errores y `pnpm build` generando 1630 páginas.
- Rutas `/applications/apps-editors/myastro`,
  `/applications/apps-editors/mynext` y un bloque de instalación con los tres
  gestores de paquetes revisados visualmente.

## [0.20.0] — 2026-09-01

El contenido deja de organizarse por tipo de documento y pasa a organizarse por
categoría: `src/content/<categoría>/<subcategoría>/<módulo>.md`. La carpeta es
ahora la fuente de verdad de dónde vive una entrada, y el frontmatter solo
declara de qué **tipo** es. Las 14 colecciones se funden en una sola con un
esquema por tipo, y el build gana dos validaciones nuevas.

### Añadido

- `validateContentStructure()`: el build falla si un archivo está en una
  carpeta que no es una categoría o subcategoría declarada en
  `src/config/site.ts`. Sustituye a la validación por enum que hacía el schema
  cuando la categoría se escribía en el frontmatter.
- `validateInternalLinks()`: el build falla si un enlace `](/…)` del cuerpo de
  una entrada no lleva a ninguna parte. Antes nada vigilaba los 674 enlaces
  internos del contenido.
- `categoryOf()` y `subcategoryOf()` en `src/lib/content.ts`: deducen la
  ubicación de una entrada a partir de su id.
- `getSubcategoriesForCategory()` en `src/config/site.ts`: devuelve las
  subcategorías válidas de una categoría y su orden público.

### Cambiado

- **Estructura del contenido**: los 689 `.md` pasan de `src/content/<tipo>/` a
  `src/content/<categoría>/<subcategoría>/`. Recategorizar una entrada es
  mover el archivo; ya no hay nada que editar.
- **Frontmatter**: `category` y `stack` desaparecen (los dice la carpeta) y
  aparece `type`, obligatorio, en el lugar que ocupaba `category`.
- **Rutas**: la URL de una entrada es su id
  (`/frontend/react/react-context-api`, antes `/guides/react-context-api`);
  los listados por tipo pasan de `/<tipo>` a `/tipos/<tipo>`. Las páginas de
  categoría siguen en `/categories/<id>`.
- **Referencias**: `related`, `technologies` y `libraries` usan el id completo
  de la entrada (`frontend/react/react-context-api`) en vez del par
  colección/id.
- **Esquema**: `src/content.config.ts` pasa de 14 `defineCollection` a una
  colección `library` con `z.discriminatedUnion("type", …)`. Cada tipo
  conserva sus campos obligatorios y ahora TypeScript los estrecha por `type`.
- `getCategoryEntries()` pasa de tres ramas a un solo camino: agrupa siempre
  por la subcategoría deducida de la carpeta. El render de las páginas de
  categoría no cambia.
- El concepto `stack` se renombra a **subcategoría** en todo el código:
  `SUBCATEGORY_LABELS`, `SUBCATEGORY_DESCRIPTIONS`, `SUBCATEGORY_ICONS`,
  `CATEGORY_SUBCATEGORY_ORDER`.
- La barra de las tarjetas muestra la ruta completa de la entrada
  (`~/general/packages/zod`) porque el id ya incluye la categoría.
- Comentarios del código reescritos a una línea corta por bloque o función:
  se conserva la intención y desaparece la prosa larga.
- Documentación reescrita: `docs/CONTENT_GUIDE.md` explica cómo crear,
  modificar, mover y borrar categorías, subcategorías, módulos y secciones;
  `docs/ARCHITECTURE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `README.md` y
  `CLAUDE.md` se actualizan al modelo nuevo.

### Corregido

- Enlace roto `/category/git` en el contenido, que apuntaba a una ruta
  inexistente y que nada detectaba.
- La referencia al tema de Shiki en `CLAUDE.md` decía `github-dark-default`
  cuando `astro.config.mjs` usa `tokyo-night`.

### Eliminado

- Reglas CSS sin ningún consumidor: `.search-card`, `.pixel-corners` y
  `.type-components`, esta última de un tipo de contenido que ya no existe.
- Exportaciones que nadie importaba fuera de su archivo: `RESOURCE_CATEGORY_LIST`,
  `SUBCATEGORY_IDS`, `CATEGORY_SUBCATEGORY_ORDER`, `translateLine` y los tipos
  `NavItem`, `NavGroup`, `NavCategory`, `EntryGroup`, `CategorySection`,
  `TagCount`, `RelatedData`, `BrandIcon`, `SubcategoryMeta`, `SubcategoryGroup`
  y `ResourceCategoryMeta` pasan a ser internas.
- `SUBCATEGORY_GROUPED_CATEGORIES`, que quedó sin uso al unificar el agrupado.
- La rama muerta "Ruta de aprendizaje" de `getCategorySections()`, que ninguna
  categoría alcanzaba.
- El script de migración `scripts/migrate-content.mjs`, de un solo uso.

### Verificado

- `pnpm check` con 0 errores y `pnpm build` generando 1630 páginas (689
  entradas, 21 categorías, 14 tipos) tras cada tanda de cambios.
- Home, `/categories/resources`, `/categories/frontend`, una entrada con
  relaciones e instalación, `/tipos/guides`, `/tags`, el buscador y los
  atajos de la terminal revisados en el navegador.

## [0.19.0] — 2026-08-31

Segunda pasada sobre el sistema visual: la paleta se reorganiza para que cada
color tenga un único significado (jerarquía de lectura, categoría, tipo de
contenido o estado), el gris queda unificado en la escala zinc sin restos con
tinte azulado, y el hover interactivo pasa a ser una sola definición
reutilizada en todo el sitio en vez de variantes distintas por componente.

### Añadido

- Enlace al repositorio de GitHub en el navbar.
- Barra superior de acento (3px) en las tarjetas de contenido, visible al
  pasar el cursor en el color de su tipo de documento.

### Cambiado

- **Jerarquía de lectura**: título en violeta, subtítulos (`h2`/`h3`) en dos
  tonos de amarillo fuerte sin mezcla pastel (`#eab308`/`#facc15`); "Recursos"
  y "Contenido similar", al cierre de una entrada, comparten el color de los
  subtítulos en vez de ir en blanco o en un cuarto color suelto.
- El hover de las tarjetas de contenido pasa a colorearse según su **tipo de
  documento** (guía, recurso, snippet…) en vez de su categoría — separa la
  identidad de navegación (categoría) de la identidad de contenido (tipo). No
  aplica a links de redirección externos (documentación oficial, GitHub,
  recurso, anterior/siguiente), que quedan neutros como ya estaban.
- Efecto pixel-art 3D del hover **unificado en una sola definición**
  (`translate(-2px, -2px)` + sombra dura desplazada en el color de acento) y
  reutilizado en cards, badge de categoría y tiles de tags — antes cada
  componente tenía su propia variante.
- Hash de tags (`#tag`) sin borde ni fondo, mismo azul que los enlaces del
  contenido, estilo suelto tipo Twitter; conserva un borde propio solo en la
  cuadrícula de `/tags`, donde funciona como botón de filtro.
- Semáforo estilo macOS movido al lado izquierdo de la barra de cada
  tarjeta, con los colores reales del sistema operativo (`#ff5f57`
  `#febc2e` `#28c840`) en vez de la paleta pastel del resto del sitio.
- Iconos de categoría en la sidebar en versión pastel (mezclados con zinc
  claro) para orientar sin competir con la lectura.
- Buscador de la portada con el mismo hover neutro que el del navbar — antes
  se resaltaba en azul al pasar el cursor.
- Breadcrumb reescrito: ya no simula el comando `cd`, muestra la ruta actual
  en formato prompt (`usuario@host:ruta $`) con su propia paleta.
- Escala de grises unificada en zinc de Tailwind; varios hex sueltos con
  tinte azulado (`#c9c9cf`, `#687384`, `#25252b`, entre otros) pasan a los
  tokens `--zinc-*`.
- Amarillo y naranja quedan reservados para categorías; fuera de la
  jerarquía de lectura, los tags y los badges de tipo de contenido.
- Colores de categoría reasignados donde coincidían en hex con los de la
  jerarquía de lectura (título/subtítulos).

### Corregido

- Especificidad CSS que anulaba el hover de las tarjetas dentro de
  "Relacionado" y "Contenido similar": una regla declarada después en el
  CSS, con la misma especificidad que `.card:hover`, pisaba el color de
  borde del hover.
- El badge de categoría no llegaba a colorearse al pasar el cursor: el color
  y el borde estaban fijados con un estilo inline, que siempre gana sobre el
  `:hover` de una hoja de estilos.

### Eliminado

- Textura de retícula de 32px en el fondo de la página; queda en un solo
  color plano.
- Indicador "online" del terminal de la portada.

### Verificado

- `pnpm check` completado con 0 errores tras cada tanda de cambios.

## [0.18.0] — 2026-08-31

La biblioteca adopta un sistema tipográfico único basado en la familia Geist y
una jerarquía visual más clara para leer documentación técnica sin abandonar su
interfaz oscura de inspiración brutalista.

### Añadido

- Precarga de los archivos WOFF2 principales de **Geist Sans**, **Geist Mono**
  y **Geist Pixel** desde el layout base para evitar esperas innecesarias al
  entrar al sitio.
- Tokens específicos para texto de lectura, enlaces y los cuatro niveles de
  encabezados; permiten ajustar la jerarquía editorial sin alterar los colores
  funcionales de categorías y tipos de contenido.
- Separación visual al final de cada módulo para presentar **Relacionado** y
  **Contenido similar** como caminos para continuar leyendo.

### Cambiado

- **Geist Sans** se utiliza en párrafos, descripciones y textos extensos;
  **Geist Mono**, en código, comandos, metadatos y badges; y **Geist Pixel**, en
  títulos, subtítulos y encabezados importantes.
- Los títulos principales usan un naranja cálido, las secciones un dorado, las
  subsecciones un cian moderado y los encabezados auxiliares un violeta
  contenido. Los tonos conservan presencia sin aumentar la saturación del resto
  de la página.
- El fondo general, las superficies principales y las tarjetas de contenido
  relacionado vuelven al negro puro. Estas últimas se distinguen exclusivamente
  mediante bordes, incluido su estado interactivo.
- Mejorada la lectura de párrafos, listas, tablas, citas, código en línea y
  bloques de código mediante espaciado, contraste y familias tipográficas según
  su función.
- Los enlaces dentro del contenido mantienen subrayado visible y estados de
  foco y hover reconocibles sin competir con los encabezados.
- Todos los prompts con `$`, incluido el historial de la terminal, utilizan el
  verde existente del proyecto de forma independiente al resto del comando.
- El color del navegador declarado mediante `theme-color` pasa a negro puro
  para coincidir con la superficie del sitio.

### Eliminado

- Dependencias y cargas de **Fira Code** y **JetBrains Mono**; la interfaz queda
  limitada a Geist Sans, Geist Mono y Geist Pixel.

### Verificado

- Las tres fuentes locales se sirven en WOFF2 y sus variantes principales se
  precargan correctamente.
- Revisión visual de una guía completa en escritorio y móvil, incluida la
  jerarquía de títulos, los enlaces, el código y las tarjetas relacionadas.
- Fondo de página y tarjetas relacionadas calculado como `rgb(0, 0, 0)`, sin
  tinte ni sombra adicional.
- `pnpm check` completado con 0 errores y un único hint conocido por el
  fallback de copia con `document.execCommand`.
- `pnpm build` completado correctamente con 1630 páginas estáticas y todas las
  relaciones de contenido validadas.

## [0.17.0] — 2026-08-31

Aplicaciones, Cursos, Hallazgos y Recursos presentan ahora cada herramienta o
material desde el problema que resuelve, con lenguaje accesible para quien
empieza y precisión suficiente para quien ya conoce el tema.

### Añadido

- Contexto de uso, límites y criterios de integración en **24 fichas de
  Recursos** que antes tenían entre una y cuatro líneas de contenido.
- Explicaciones sobre accesibilidad, licencias, privacidad, dependencias y
  seguridad cuando son necesarias para decidir si un recurso encaja en un
  proyecto real.

### Cambiado

- Reescritas las descripciones de las **88 entradas públicas** de las cuatro
  categorías: 19 de Aplicaciones, 29 de Cursos, 5 de Hallazgos y 35 de
  Recursos.
- Cada tarjeta identifica primero qué tipo de herramienta o material es,
  después qué problema resuelve y, cuando importa, el nivel, los requisitos o
  el resultado que se puede esperar.
- Las presentaciones generales de Aplicaciones, Cursos, Hallazgos y Recursos
  explican ahora cómo interpretar su contenido y qué diferencia a cada
  categoría.
- Las subcategorías de estas secciones abandonan descripciones genéricas y
  explican acciones concretas: escribir y depurar código, probar APIs,
  administrar despliegues, practicar, estudiar implementaciones o evaluar
  herramientas externas.
- Los nombres visibles `UI Inspiration`, `Loaders` y `Developer Tools` pasan a
  **Inspiración de interfaces**, **Indicadores de carga** y **Herramientas de
  desarrollo**.
- Los términos técnicos necesarios —CLI, API, MCP, SVG, WCAG, skills, formatos
  de imagen y mockups— se conservan, pero se explican desde su función antes de
  utilizarlos como referencia especializada.

### Verificado

- Las **88 de 88 entradas públicas** previstas recibieron la nueva redacción;
  las tres entradas privadas de Aplicaciones permanecen fuera del alcance
  porque no aparecen en sus módulos públicos.
- Ninguna ficha de Recursos queda reducida a una nota aislada de menos de 50
  palabras.
- `pnpm check` completado con 0 errores y un único hint conocido por el
  fallback de copia con `document.execCommand`.
- `pnpm build` completado correctamente con 1630 páginas estáticas y todas las
  relaciones de contenido validadas.

## [0.16.1] — 2026-08-31

Los títulos de Hallazgos y Recursos adoptan el patrón `[nombre] — [qué hace]`
que ya usaban Aplicaciones y otras categorías.

### Cambiado

- **37 títulos** reescritos con el patrón `[nombre] — [qué hace]`: las 5
  entradas de Hallazgos, las 31 de Recursos y **Borumi** en Aplicaciones, que
  era la única de su subcategoría sin descriptor y desentonaba junto a Figma y
  Excalidraw.
- El descriptor se mantiene corto, entre tres y siete palabras, para que la
  barra lateral siga siendo legible: `Squoosh — comprimir y convertir imágenes
en el navegador`, `Buzz — espacio de trabajo para personas y agentes`.

### Verificado

- Auditoría del frontmatter: las 40 entradas de Hallazgos y Recursos cumplen
  el patrón, sin excepciones.
- Barra lateral comprobada en el navegador: Borumi aparece con el mismo
  formato que Figma, Excalidraw y Notion dentro de Aplicaciones.
- `pnpm check` con 0 errores y `pnpm build` con 1630 páginas estáticas.

### Nota

- `img.xyz — verificar antes de usar` conserva su descriptor de advertencia en
  lugar de uno funcional: el dominio no sirve hoy una herramienta operativa y
  el aviso es más útil que describir lo que debería hacer.

## [0.16.0] — 2026-08-31

Cada subcategoría explica ahora qué contiene, los recursos se reagrupan por lo
que realmente son, y los enlaces del contenido se distinguen del texto.

### Añadido

- **Descripción en las 101 subcategorías** del sitio, escrita en lenguaje
  claro para alguien que empieza sin resultar obvia para quien ya sabe. Se
  muestra bajo el título de cada sección en la página de categoría, que es
  donde alguien decide en qué apartado entrar.
- **Descripción en las 15 subcategorías de Recursos**, con el mismo criterio.
- Subcategoría **Imágenes y mockups** en Recursos, con PostSpark, Shots,
  Squoosh e img.xyz.
- **Aprende SQL** en Cursos → Midudev: curso interactivo de 26 lecciones con
  editor SQL en cada una y certificado en PDF publicable en LinkedIn.

### Cambiado

- Los enlaces dentro del contenido pasan de gris a un **azul tenue**
  (`#93bbfc`), con el subrayado en el mismo tono al 45 %. Antes solo se
  distinguían por el subrayado, que en un párrafo largo cuesta ver.
- **DESIGN.md** se mueve de Hallazgos a IA Tools & Skills → Fundamentos: es un
  formato para hablarle a un agente de codificación, no un proyecto que se use
  como herramienta.
- Las subcategorías de recursos **Gradientes** y **Glassmorphism** se fusionan
  en **CSS**: las tres eran generadores de CSS y separarlas dejaba grupos de
  una sola entrada.
- Reescrita la presentación de Midudev en su catálogo: se retira la
  explicación del esquema `midu.link`, y en su lugar se menciona que emite en
  directo casi a diario en Twitch y YouTube, con enlace a su comunidad de
  Discord.
- La fila de SQL del catálogo apunta a `aprendesql.dev` en vez de a la
  playlist, por ser el material actual y con certificado.
- Crédito de los apuntes de Majo ampliado con su perfil de GitHub,
  [majoledesma](https://github.com/majoledesma).
- Títulos de PostSpark y Shots con el patrón `[nombre] — [qué hace]`.

### Eliminado

- Sección "Aviso sobre el certificado de SQL" del catálogo de Midudev, que
  advertía sobre un enlace de afiliado a DataCamp. Sale de la biblioteca por
  completo: el curso de SQL con certificado gratuito es `aprendesql.dev`.

### Verificado

- Las páginas de categoría muestran la descripción bajo cada subcategoría;
  comprobado en Recursos, Cursos, Hallazgos, Frontend e IA Tools & Skills.
- Recursos queda en 12 grupos con contenido, sin subcategorías de una sola
  entrada por división artificial.
- El color de enlace calculado en el navegador es `rgb(147, 187, 252)` frente
  al `rgb(156, 156, 165)` del párrafo, contraste suficiente para distinguirlo.
- `pnpm check` con 0 errores y `pnpm build` con 1630 páginas estáticas.

### Nota

- Las descripciones se muestran en la página de categoría, no en la barra
  lateral. Un `[nombre] — [descripción]` en la etiqueta habría ocupado tres
  líneas por subcategoría en una columna de 288 px, con 101 subcategorías en
  el árbol; la barra lateral conserva solo el nombre.

## [0.15.0] — 2026-08-30

Revisión de tono y precisión sobre lo publicado en las últimas versiones:
un tono innecesario en la entrada de Midudev, un formato que no aportaba
distinción real, un título sin nombre propio, y **Shots**, la herramienta
de mockups que faltaba junto a PostSpark.

### Añadido

- **Shots** en Recursos → Developer Tools, junto a PostSpark: mockups de
  dispositivo animables a partir de una captura o un diseño estático.

### Cambiado

- Reescrita la introducción de "Cursos de Midudev por tecnología": el párrafo
  explicaba el esquema de enlaces `midu.link` en un tono que sonaba a señalar
  un defecto de Miguel Ángel Durán, cuando el problema era solo que un
  acortador no revela su destino. La introducción ahora presenta quién es y
  qué más publica, sin comentar sus enlaces.
- El formato **"Directo grabado"** se fusionó con **"Video"**. La mayoría de
  los cursos en formato video de Midudev son directos re-subidos tal cual a
  YouTube, así que la distinción no describía nada que el lector fuera a
  encontrar distinto; queda una nota breve sobre eso dentro del formato
  "Video" en vez de una categoría propia.
- El título del recurso de color pasa de una frase descriptiva sin nombre a
  **"UX Planet — alternativas al negro puro en texto y fondos"**, y el de la
  plantilla de CV a **"Midudev — plantilla de CV para desarrollo"**: el resto
  de títulos de la categoría ya incluían el nombre de su fuente y estos dos
  eran la excepción.

### Corregido

- Enlace cruzado entre PostSpark y Shots en ambas entradas, con una tabla que
  compara cuándo conviene cada una.

### Verificado

- Los 388 enlaces externos del cuerpo Markdown siguen con `target="_blank"` y
  `rel="noopener noreferrer"` tras los cambios de esta versión.
- Estructura de las 34 entradas de Cursos y Hallazgos revisada de nuevo:
  entre 1 y 7 secciones cada una, consistente con el resto de la categoría.
- `pnpm check` con 0 errores y `pnpm build` con 1629 páginas estáticas.

## [0.14.0] — 2026-08-30

Los enlaces externos del contenido pasan a abrirse en otra pestaña, y las
categorías Cursos y Hallazgos se reordenan tras revisarlas entrada por entrada.

### Corregido

- **Los enlaces externos del Markdown se abrían en la misma pestaña**, sacando
  al lector del sitio. Un plugin nuevo, `src/lib/rehype-external-links.mjs`,
  les añade `target="_blank"` y `rel="noopener noreferrer"` durante el build.
  Sin `noopener`, la página de destino recibe una referencia a la nuestra por
  `window.opener` y puede redirigirla. Afecta a **388 enlaces** repartidos por
  todo el contenido. Los enlaces internos se dejan intactos para no romper las
  View Transitions.

### Añadido

- Subcategoría **Empleo y entrevistas** en Cursos, con la plantilla de CV y la
  guía de entrevistas de DevCaress. Ninguna de las dos enseña una tecnología,
  así que desentonaban en Midudev y en Repositorios.

### Cambiado

- Los dos cursos de **Next.js** dejan de tener entrada propia y pasan al
  catálogo de cursos de Midudev, con sus dos enlaces y la explicación de la
  diferencia entre App Router y Pages Router. La playlist de App Router queda
  enlazada como playlist completa, no como un video suelto.
- **LLMs from Scratch** se mueve de Hallazgos a Cursos → Repositorios y
  apuntes: es el código que acompaña a un libro, o sea material de estudio, no
  un proyecto que se use como herramienta.
- Orden recalculado dentro de las subcategorías afectadas.

### Verificado

- Auditoría del HTML generado: los 388 enlaces externos del cuerpo Markdown
  llevan `target="_blank"` con `rel` completo, y ningún enlace interno abre en
  pestaña nueva.
- Las 31 entradas de Cursos y Hallazgos revisadas una a una: todas tienen
  crédito al autor, entre 1 y 7 secciones y entre 159 y 623 palabras.
- `pnpm check` con 0 errores y `pnpm build` con 1626 páginas estáticas.

### Nota

- **InShot no se añadió.** El sitio `inshot.com` es una aplicación móvil de
  edición de video y foto, no una herramienta web para convertir capturas en
  mockups. Queda pendiente confirmar a qué producto se refería la petición.

## [0.13.0] — 2026-08-30

Categoría **Hallazgos** para repositorios y proyectos que vale la pena
conocer, más créditos explícitos a quien publica cada recurso en las 40
entradas de Cursos y Hallazgos.

### Añadido

- Categoría **Hallazgos**, entre Cursos y Recursos, con dos subcategorías:
  `IA y agentes` y `Web y producto`.
- Siete entradas en Hallazgos: **Buzz** (espacio de trabajo donde personas y
  agentes comparten salas, sobre un relé Nostr), **Open Executive** (ocho
  agentes especializados tras una sola voz ejecutiva), **LLMs from Scratch**
  (construir un modelo tipo GPT paso a paso), **DESIGN.md** (formato para
  describir una identidad visual a agentes de codificación), **HyperFrames**
  (HTML a video MP4 determinista), **Astro Storefront** (referencia de
  comercio electrónico con Astro) y **los 12 principios de la animación**
  aplicados a interfaces.
- Dos librerías en UI / UX → UI con React: **GridStack.js** para dashboards
  con widgets arrastrables y **Untitled UI React**, componentes abiertos sobre
  Tailwind y React Aria.
- Tres recursos: **PostSpark** en Developer Tools, **transition.style** en
  Animaciones y el artículo sobre **alternativas al negro puro** en Colores.
- Crédito explícito al autor o la organización de cada recurso, al inicio de
  las 40 entradas de Cursos y Hallazgos, con enlace a su perfil y la licencia
  cuando aplica.

### Cambiado

- La subcategoría de cursos pasa a mostrarse como **Midudev**, con mayúscula.
  El id `cursos-midudev`, los tags y las rutas `midu.link` no cambian.

### Verificado

- Los seis repositorios contrastados contra la API de GitHub: estrellas,
  licencia, lenguaje y fecha del último cambio.
- `withastro/storefront` está marcado como alfa y su último cambio es de
  octubre de 2024; queda advertido en la entrada para que no se tome como
  plantilla de arranque.
- `transition.style` identificado como el paquete `transition-style`, del
  repositorio `argyleink/transition.css` de Adam Argyle.
- Los 12 enlaces internos de las entradas nuevas devuelven 200, y las dos
  subcategorías de Hallazgos aparecen en la navegación y en su página de
  categoría con sus 7 entradas.
- `pnpm check` con 0 errores y `pnpm build` con 1627 páginas estáticas.

### Nota

- La entrada de PostSpark quedó en la subcategoría **Developer Tools**, junto
  a Squoosh y img.xyz. La referencia de InShot que motivaba la ubicación no
  existe en la biblioteca.

## [0.12.0] — 2026-08-30

La categoría Cursos deja de estar vacía: 28 entradas repartidas en cinco
subcategorías por procedencia, con el formato real de cada recurso verificado
enlace por enlace.

### Añadido

- Cinco subcategorías en **Cursos**, ordenadas por procedencia del material:
  `midudev`, `Microsoft`, `Google`, `Repositorios y apuntes` y
  `Plataformas y comunidad`.
- Seis entradas de **midudev**: catálogo de cursos por tecnología con su
  formato resuelto, el bootcamp JS Camp, los dos cursos de Next.js separados
  por enrutador, los libros gratuitos, las plantillas de CV y el repositorio
  del curso de React.
- Cuatro de **Microsoft**: las series de Reactor sobre Python + Agentes y
  sobre MCP, el Centro de estudiantes de Microsoft Learn con sus currículos
  abiertos de GitHub, y las rutas de LinkedIn con certificado.
- Dos de **Google**: el programa por cohortes GEAR Get Certified de Google
  Cloud y el certificado profesional de IA en Coursera.
- Siete de **repositorios y apuntes**: preguntas de JavaScript de
  lydiahallie, 30 Days of JavaScript, Node.js Best Practices, algoritmos y
  estructuras de datos de trekhleb, Clean Code en JavaScript, la guía de
  entrevistas de DevCaress y los apuntes manuscritos de Majo.
- Nueve de **plataformas y comunidad**: cursos gratuitos de NVIDIA, CS50x en
  español, Exercism, la certificación A2 de inglés de freeCodeCamp,
  curso-ingles.com, Learn Testing de web.dev, Replit Learn, Learn MCP de
  Cloudflare y dos chuletas en PDF de Git y CSS.
- Iconos de las cinco subcategorías nuevas en `src/config/icons.ts`.
- Sección en `docs/CONTENT_GUIDE.md` sobre el error
  `bad indentation of a mapping entry`, que aparece cuando un valor del
  frontmatter contiene `: ` sin comillas.

### Corregido

- Formatos mal atribuidos en la lista de cursos de midudev. Al resolver los
  acortadores `midu.link`, seis enlaces que figuraban como video suelto son en
  realidad playlists completas (SQL, CSS, TypeScript) o directos grabados
  (Docker), lo que cambia por completo el tiempo que requieren.
- El enlace que circula como "certificado de SQL de midudev" lleva a la
  certificación _SQL Associate_ de DataCamp, que es de pago y ajena a
  midudev; queda advertido en la entrada correspondiente.
- Las dos series de Microsoft Reactor estaban cruzadas: `S-1567` es el MCP
  Bootcamp LATAM y `S-1633` es Python + Agentes, no dos ediciones de lo mismo.

### Verificado

- Los 25 enlaces `midu.link` resueltos a su destino final con `curl` para
  documentar el formato real de cada curso.
- Los ocho repositorios de GitHub contrastados contra la API: estrellas,
  licencia, última actualización y existencia real de la traducción al
  español. `devictoribero/clean-code-javascript` resultó ser un fork sin
  cambios desde 2024, así que la entrada apunta al original.
- Requisitos de acceso comprobados donde condicionan el uso: GEAR Get
  Certified exige trabajar en una empresa cliente de Google Cloud con correo
  corporativo, y las plantillas de CV requieren sesión de Google.
- Los 9 enlaces internos de las entradas nuevas devuelven 200.
- `pnpm check` con 0 errores y `pnpm build` con 1590 páginas estáticas.

## [0.11.0] — 2026-08-30

Tres subcategorías nuevas y 19 entradas: el gateway de WhatsApp OpenWA, una
sección completa de estilos visuales de interfaz con demostraciones
renderizadas, una aplicación de video, una librería de skeletons y dos
recursos de IA.

### Añadido

- Subcategoría **WhatsApp API** en General, con cinco guías de OpenWA: qué es
  y sus riesgos reales de bloqueo, instalación con Docker y perfiles de
  servicios, sesiones y envío de mensajes por REST, webhooks con verificación
  HMAC y filtros previos al envío, y el servidor MCP para agentes de IA.
- Subcategoría **Estilos visuales** en UI / UX, con un panorama comparativo de
  los nueve estilos y una guía por cada uno: skeuomorphism, neumorphism,
  glassmorphism, claymorphism, minimalism, maximalism, brutalism, Liquid Glass
  y Spatial UI. Siete incluyen una demostración renderizada en la propia
  página, además del CSS comentado y notas de accesibilidad.
- Subcategoría **Video y grabación** en Aplicaciones, con Borumi: editor de
  escritorio para macOS y Windows con grabación por escenas y edición por
  transcripción.
- Boneyard en UI / UX → UI con React: genera los skeletons de carga midiendo
  los componentes reales con Playwright en tres anchos, en vez de mantenerlos
  a mano.
- Recursos de IA: Napkin AI, que convierte texto en diagramas editables
  (la exportación a SVG requiere plan de pago), y Vibiz AI, que genera embudos
  de marketing completos a partir de la URL de un sitio.
- Iconos `brand-whatsapp` (logotipo propio), `brand-ui-ux-estilos` y
  `brand-apps-video` en `src/config/icons.ts`.

### Cambiado

- `CATEGORY_STACK_ORDER` sitúa las subcategorías nuevas en su lugar de la
  curva de lectura: `whatsapp` al final de General, `ui-ux-estilos` justo
  después de los fundamentos de UI / UX, y `apps-video` entre Diseño y
  diagramación y Notas y documentación.

### Verificado

- Datos de los cinco proyectos externos contrastados contra su fuente real
  —API de GitHub, registro de npm y README oficial— y no contra resúmenes
  automáticos, que confundían OpenWA con el proyecto homónimo
  `@open-wa/wa-automate` y le atribuían una licencia equivocada.
- Las nueve páginas de estilos revisadas en el navegador: el HTML embebido se
  renderiza como demostración real y no queda escapado como texto; el
  `backdrop-filter` del ejemplo de glassmorphism se aplica de verdad.
- Enlaces internos de las entradas nuevas comprobados uno por uno; las tres
  subcategorías aparecen en la navegación y en su página de categoría.
- `pnpm check` con 0 errores y `pnpm build` con 1518 páginas estáticas.

### Nota

- Los tres iconos nuevos quedan registrados por coherencia, pero hoy no se
  dibujan en ninguna página: los iconos de subcategoría solo se renderizan en
  entradas sueltas de categorías sin agrupación, y las entradas nuevas viven
  dentro de una subcategoría.

## [0.10.0] — 2026-08-30

Refactorización completa del código para que sea legible y modificable sin
conocer el proyecto de antemano. La salida pública del sitio no cambia: las
1469 páginas generadas son idénticas a las de 0.9.0.

### Añadido

- `src/config/icons.ts`: tabla única de iconos que leen tanto `<Icon>` (Astro)
  como `DynamicIcon` (React). `BRAND_ICONS` guarda los logos propios y
  `RECOLORED_ICONS` los iconos de lucide con un color fijo.
- `src/features/terminal/`: la consola de `/search` y de Ctrl/Cmd + K como
  feature autocontenido, con su propio README para añadir comandos.
- Guard en build que falla si un comando con descripción no está listado en
  `PUBLIC_COMMANDS`, igual que el que ya existía para `CATEGORY_GROUPS`.
- Plantillas de frontmatter listas para copiar en `docs/CONTENT_GUIDE.md`,
  una por colección.

### Cambiado

- Los iconos dejaron de tener dos registros paralelos. Antes había 40 nombres
  registrados solo en el lado de Astro: no se veía en pantalla, pero cualquier
  icono nuevo podía caer en el genérico sin avisar.
- `src/config/site.ts` deriva los ids de las claves de sus mapas y las
  subcategorías se declaran como `id: "Etiqueta"`; el icono `brand-<id>` se
  calcula solo, con cuatro excepciones declaradas. 945 → 655 líneas.
- `src/lib/content-groups.ts` y `src/lib/page-data.ts` se integraron en
  `src/lib/content.ts` y en las propias rutas. La página de categoría recibe
  una lista de secciones en vez de una unión de tres formas distintas.
- La sidebar y el menú móvil reciben un único campo `groups` en lugar de
  `resourceGroups` y `stackGroups`, que ya se trataban igual.
- La terminal pasó de dos archivos de 1578 líneas a 22 archivos separados por
  responsabilidad: el estado en cuatro hooks, un archivo por familia de
  comandos y los textos largos en `data/`. `executeCommand`, que ocupaba 534
  líneas seguidas, es ahora una tabla de comandos; `COMMAND_DESCRIPTIONS`,
  `COMMANDS_WITH_ARGS` y `COMMAND_SET` se derivan de ella.
- `src/lib/rehype-code-blocks.mjs` construye los nodos con un helper `h()`.
- Cada sección de la página de categoría lleva `aria-label` con su título.

### Eliminado

- `scripts/new-content.ts` y el comando `pnpm content:new`. Para crear una
  entrada se copia el frontmatter de una similar.
- Código sin uso: `groupByType`, `STACK_LIST`, `LEARNING_TYPE_ORDER`
  exportado, y los campos `dependencies` y `library` de las relaciones, que no
  existían en ningún schema.
- `src/content/guides/node_modules/`, una caché de Vite creada por error
  dentro de la carpeta de contenido.

### Corregido

- `text-var(--accent-green)` en la home: no era una clase válida de Tailwind y
  dejaba el icono del badge sin color.

### Verificado

- `pnpm check` con 0 errores; permanece el hint conocido de `document.execCommand`.
- `pnpm build` con 1469 páginas estáticas.
- Comparación página por página del HTML generado contra la versión anterior:
  1449 de 1469 idénticas, 19 con solo el `aria-label` nuevo y diferencias de
  espacios sin efecto visual, y `index.html` por un cambio previo sin publicar.
- Terminal probada en el navegador: los 31 comandos públicos, el ciclo de
  `/quiz`, el historial con flechas, el autocompletado con Tab, la navegación
  con `/open` y `/cd`, y el diálogo abriendo y cerrando con Ctrl+K, `/` y Escape.

## [0.9.0] — 2026-08-29

Reorganización estructural de la aplicación, flujo asistido para crear
contenido y ampliación de Git, GitHub, gestión de repositorios y GitHub
Actions, manteniendo sin cambios la salida pública del sitio.

### Añadido

- Comando interactivo `pnpm content:new` para crear borradores Markdown en la
  colección correcta, con validación de tipo, categoría, subcategoría,
  referencias, orden y campos específicos.
- Opción `pnpm content:new -- --list` para consultar los tipos, categorías,
  subcategorías y categorías de recursos directamente desde la configuración
  vigente, sin tener que leer el código.
- Guía completa de autoría en `docs/CONTENT_GUIDE.md`, con el paso a paso para
  crear, relacionar, publicar y organizar entradas, además de ampliar
  categorías, stacks y colecciones.
- Documentación de arquitectura en `docs/ARCHITECTURE.md`, centrada en el flujo
  real de configuración, contenido, relaciones, rutas y comportamiento del
  navegador.
- Módulos internos para agrupar contenido por categoría, stack o tipo de
  recurso y para preparar los datos complejos de inicio, detalle y búsqueda.
- Componente compartido para los botones de copia usados en comandos e
  instalaciones.

### Cambiado

- Git & GitHub se organizó en seis subcategorías claras: Git, GitHub,
  Gestión de repositorios, Perfil y cuenta, GitHub CLI y GitHub Actions.
- Se ampliaron las rutas de aprendizaje de Git, trabajo colaborativo,
  repositorios locales y remotos, forks, pull/push, configuración comunitaria,
  seguridad, workflows, matrices, caché, secretos, permisos y despliegues.
- Las reglas de agrupación que estaban repetidas entre páginas de categorías,
  tags y navegación ahora viven en un único módulo explícito.
- Los esquemas de las 14 colecciones reutilizan un único constructor para el
  loader y los campos base, conservando los mismos campos, defaults y errores.
- Los IDs de tipos, stacks y categorías de recursos se derivan de sus mapas.
  `CATEGORY_IDS` conserva su orden público histórico de forma explícita.
- La configuración y las funciones puras de la terminal se separaron del
  estado y renderizado de `SearchResults.tsx`.
- Las interacciones globales del navegador se extrajeron del script inline de
  `BaseLayout.astro` a un módulo dedicado.
- README y guía de contribución enlazan ahora el generador y la documentación
  de autoría.

### Eliminado

- Componentes internos sin consumidores: `Kbd.astro`, `ui/button.tsx` y
  `ui/command.tsx`.
- Dependencias directas que dejaron de ser necesarias: `cmdk`,
  `class-variance-authority` y `@radix-ui/react-slot`.
- Listas duplicadas de IDs cuando su orden podía derivarse sin modificar la
  API pública.

### Verificado

- `pnpm check` con 0 errores y 0 warnings; permanece un único hint conocido
  por el fallback de copia con `document.execCommand`.
- `pnpm build` completado correctamente con 1469 páginas estáticas.
- Los exports públicos de tipos, categorías, recursos y stacks conservan los
  mismos valores y el mismo orden que en la versión anterior.
- Comparación de 1470 salidas textuales sin diferencias funcionales y hash
  idéntico para el índice de búsqueda.
- Generador validado con catálogo, combinaciones categoría/subcategoría,
  integraciones y creación en modo `--dry-run`.

## [0.8.0] — 2026-08-28

Expansión de las guías de Base de Datos y Testing, incorporación de
herramientas CLI, una nueva categoría para Cursos y nuevos recursos técnicos.

### Añadido

- Recurso `Shadow Palette Generator` en la subcategoría CSS, con una guía
  breve para convertir sus niveles de sombra en tokens de elevación.
- Recursos `RapidAPI Hub` en APIs y `Apify MCP Connectors` en IA, con
  criterios para evaluar proveedores, costos, credenciales y permisos.
- Nueva categoría vacía `Cursos`, ubicada después de Aplicaciones y preparada
  para incorporar rutas de estudio progresivamente.
- Nueva subcategoría `CLI` en Aplicaciones, con una guía de
  instalación y flujo esencial de Git.
- Siete módulos para Testing: plan de pruebas y calidad no funcional, datos y
  fixtures, MSW, Testcontainers para Node.js, Playwright práctico, regresión
  visual/accesibilidad y evals para aplicaciones con IA.
- Ocho guías nuevas para Base de Datos: tipos, `NULL` e integridad; patrones de
  modelado; escritura SQL segura; SQL avanzado; mantenimiento y seguridad de
  PostgreSQL; MongoDB; Redis; y observabilidad y seguridad operacional.

### Cambiado

- GitHub CLI, Vercel CLI, Supabase CLI, Railway CLI, NVM, pnpm, Bun y
  Chocolatey se organizaron dentro de Aplicaciones y se ampliaron con
  instalación, verificación, autenticación cuando corresponde, comandos de
  uso diario, seguridad, automatización y errores habituales.
- Las instalaciones basadas en pnpm, Bun o npm de las nuevas guías CLI usan
  el selector unificado por pestañas del proyecto.
- Las cinco subcategorías propias de Testing y sus apartados de React, Astro y
  Next.js se ampliaron con ejemplos, tablas de consulta, criterios de nivel,
  aislamiento, datos, flakiness, CI, seguridad y diagnóstico.
- La curva de Testing ahora avanza desde terminología, estrategia y diseño de
  casos hacia Vitest, integración/contratos, frameworks, Playwright y testing
  asistido por IA, manteniendo accesos rápidos para consulta.
- Las seis subcategorías de Base de Datos ahora siguen una curva progresiva
  para aprender desde cero y conservan tablas, ejemplos y listas rápidas para
  consulta: fundamentos → modelado → SQL → PostgreSQL → NoSQL → operación.
- Las nueve guías existentes de Base de Datos se ampliaron con terminología,
  casos de uso, errores frecuentes, seguridad, concurrencia, migraciones sin
  interrupción, recuperación, pooling y diagnóstico.

### Verificado

- Diagnósticos de Astro y TypeScript mediante `pnpm check`.
- Generación estática y validación de relaciones de contenido mediante
  `pnpm build`.

## [0.7.0] — 2026-08-27

Subcategorías HTML y React en UI/UX con catálogos de componentes reales,
logos de marca oficiales para IA Tools & Skills, subcategorías CSS y Utils
en General, y el menú móvil reescrito con accordion real.

### Añadido

- Subcategorías `HTML` y `React` en UI/UX con 15 librerías/catálogos de
  componentes: shadcn/ui, HeroUI, Magic UI, Chakra UI, Mantine, Material UI
  y Ant Design (React); Tailwind Plus, Flowbite, daisyUI, Preline UI,
  HyperUI, Bootstrap, Bulma y Pico CSS (HTML). Cada una con instalación,
  configuración inicial y link a documentación oficial.
- Bloque "documentación oficial" (+ GitHub) en `EntryMeta.astro` para
  cualquier entrada con `website`/`github` en el frontmatter — esos campos
  existían hace tiempo pero no se renderizaban en ningún lado del sitio.
- Subcategorías `CSS` y `Utils` en General, agrupando los 7 snippets de CSS
  y las 9 utilities existentes. Ícono nuevo `brand-utils` (wrench en ámbar).
- Logos de marca reales (paths oficiales de simple-icons) para Claude Code,
  Codex/OpenAI, Cursor y OpenCode en IA Tools & Skills, reemplazando los
  glifos de texto ("CC"/"OC"/"Cu"/"Cx") que tenían antes.

### Cambiado

- Menú móvil (`MobileNav.tsx`) reescrito con accordion nativo
  `<details>/<summary>`, igual que la sidebar de escritorio: categorías y
  subgrupos cierran por defecto y solo se auto-abre la rama que contiene la
  página activa. Antes listaba todo expandido de una — scroll larguísimo e
  imposible de navegar rápido en teléfono.
- `technologies/react.md` con `stack: react` asignado, para que viva dentro
  de la subcategoría React de Frontend en vez de aparecer como entrada
  suelta e independiente en el sidebar.

### Eliminado

- Componente "Dialog reutilizable con shadcn/ui" (duplicado de
  `shadcn-ui.md`), junto con la referencia rota que quedaba en ese archivo.

### Verificado

- `pnpm check` sin errores tras cada tanda de cambios.
- Accordion del menú móvil verificado en viewport 375×812: en una página de
  contenido solo se auto-abre la categoría y el subgrupo con la entrada
  activa, el resto del árbol queda colapsado.

## [0.6.1] — 2026-08-27

Bugs reales de GitHub Actions encontrados al usar el CI de `/myastro` en un
proyecto real, ESLint reescrito para Astro con el bloqueo real de TypeScript
7.0, workflow de CI simplificado a un solo diseño (paralelo), y un aviso
nuevo sobre `content.config.ts` que hasta ahora no estaba documentado en
ningún lado.

### Añadido

- Aviso en [Content Collections](/guides/astro-content-collections) sobre la
  ruta exacta de `src/content.config.ts`: moverlo a `src/content/index.ts` (o
  cualquier otra ruta) no rompe el build con un error claro — la colección
  queda vacía en silencio, y el síntoma aparece después, en `astro check`,
  como `Property 'data' does not exist on type 'never'` en cualquier
  componente que la consuma.
- Nota de secuencia en el paso de ESLint de `/myastro`: TypeScript en `< 7`
  primero → `typescript-eslint` → `eslint.config.mjs` → `pnpm install` (para
  sincronizar `pnpm-lock.yaml`) → recién ahí `pnpm sync` y
  `check`/`eslint`/`prettier:check`. Saltarse el orden deja el lockfile
  desincronizado y `pnpm install --frozen-lockfile` (paso 3) falla en CI
  aunque en local funcione.
- Dos ítems nuevos en el checklist final de `/myastro`: TypeScript `< 7` antes
  de instalar `typescript-eslint`, y `pnpm-lock.yaml` regenerado tras
  cualquier cambio de versión en `package.json`.

### Cambiado

- `eslint.config.mjs` de `/myastro` reescrito: `@eslint/js` +
  `typescript-eslint` + `eslint-plugin-astro`, con dos reglas explícitas
  (`no-explicit-any`, `no-unused-vars` con `argsIgnorePattern`/
  `varsIgnorePattern`) y un bloque de globals para archivos `.mjs`.
  Documentado por qué el orden del array importa (`jseslint` sin `...`,
  `tseslint`/`astro` con `...`, y por qué Astro va al final) y por qué las
  variables se llaman `jseslint`/`tseslint`/`astro` — nombrados por paquete,
  no genéricos, para que no se confundan entre sí.
- Workflow de GitHub Actions de `/myastro` y `/mynext` reducido a un solo
  diseño: se quitó el workflow secuencial de un job y quedó únicamente el de
  dos jobs (`quality` en matriz + `build` con `needs`), que antes se
  presentaba como "variante en paralelo". La prosa que explicaba
  `--frozen-lockfile`, `pnpm/action-setup` sin `version` y los pasos
  pendientes se fusionó en el único workflow que queda.

### Arreglado

- `pnpm/action-setup@v4` con `with: version` fijo chocaba con `packageManager`
  en `package.json`: dos fuentes de versión de pnpm desincronizadas producían
  `ERR_PNPM_BAD_PM_VERSION`. Quitado el `version:` explícito en los workflows
  de `/myastro` y `/mynext`, y en `github-actions-matrices-cache.md` y
  `repository-rules-security.md` — la action ahora lee la versión solo de
  `packageManager`. Agregada una nota en `/myastro` y `/mynext` explicando por
  qué no debe fijarse en los dos lugares.
- `github-actions-matrices-cache.md` tenía `actions/setup-node` con
  `cache: pnpm` **antes** de `pnpm/action-setup`: el cache necesita el binario
  `pnpm` ya en el PATH para resolver el store, así que quedaba desactivado sin
  fallar el job. Orden corregido.

### Verificado

- `pnpm build` sin errores (1417 páginas).
- Los 5 archivos con `pnpm/action-setup` revisados uno por uno; solo esa guía
  tenía el orden invertido, el resto ya era correcto.

## [0.6.0] — 2026-08-27

Directorios en plural en toda la documentación (`lib` → `libs`), `SITE`
reestructurada con autoría de SEO explícita, y dos pasos nuevos —GitHub
Actions y ESLint— en las páginas ocultas `/myastro` y `/mynext`.

### Añadido

- Paso de **GitHub Actions** en `/myastro` y `/mynext` (paso 3 en ambos): un
  workflow que corre `check`, `eslint`, `prettier:check` y `build` con pnpm,
  más una variante en paralelo documentada (matriz con `fail-fast: false` para
  las tres verificaciones rápidas, y `needs:` para que el build espere a que
  pasen).
- Paso de **ESLint** en `/myastro` (paso 9: `eslint-plugin-astro` +
  `typescript-eslint` con configuración plana) y en `/mynext` (paso 7: revisar
  la config que ya genera `create-next-app`, con `FlatCompat`,
  `next/core-web-vitals` y `next/typescript`).
- Campos nuevos en `SITE.seo`: `author`, `creator`, `publisher`,
  `twitterAuthor` y `twitterCard`, todos con consumidor real en las seis
  implementaciones.
- Bloque `SITE.site` (URL, locale, lang, timezone, currency) y `SITE.legal`,
  `SITE.navigation`, `SITE.stats` presentes ahora también en el `SITE` de
  `/mynext`, que antes era una versión reducida del de Astro.
- `SITE.contact` con `countryCode`, `phone`, `phoneDisplay()` y `whatsapp()`
  como funciones derivadas, en vez de un número escrito dos veces.

### Cambiado

- **Directorios en plural en toda la documentación**: `lib` → `libs` en 47
  archivos de contenido (149 rutas `@/lib/` y `src/lib/`, más diagramas de
  árbol, prosa, `_lib/` → `_libs/` y el alias `@lib/*` → `@libs/*`). `config`
  se mantiene en singular a propósito; el resto de directorios ya estaba en
  plural.
- Archivos de referencia de la skill de Next renombrados a `libs.md` y
  `components.md`, para que coincidan con los de la skill de Astro.
- Scripts de `package.json` en `/myastro`: se agregan `start` y `astro`, y
  `format`/`format:check` pasan a `prettier`/`prettier:check`. En `/mynext` se
  adaptan al mismo criterio (`preview`, `next`, `check`, `eslint`,
  `eslint:fix`, `prettier`, `prettier:check`).
- `meta author`/`creator`/`publisher` leen `SITE.seo.*` en vez de derivarse de
  `info.founders` y `info.legalName`; `twitter:card` y `twitter:creator` leen
  `twitterCard` y `twitterAuthor`.
- Pasos renumerados en ambas páginas ocultas (`/myastro` 1–14, `/mynext` 1–18)
  y las referencias cruzadas actualizadas al paso correcto.

### Eliminado

- `SITE.services` y la sección "Crear una página con metadata propia" de
  `/myastro`. El listado de servicios vive en `SERVICES`, que ya existía como
  export hermano.
- Bloques `certificates`, `work` y `featured` de `SITE.info`, junto con
  `tagline`, que no tenía ningún consumidor.

### Arreglado

- `SITE_URL` se usaba sin declarar en el fragmento de `site.ts` de
  `astro-seo-completo` y `skill-seo-astro`: copiar ese bloque fallaba con
  `Cannot find name 'SITE_URL'`.
- `SITE.contact.whatsapp` pasó a ser función, pero trece consumidores la
  seguían usando como string, lo que habría serializado la función dentro de
  la URL de WhatsApp y del JSON-LD.
- `slogan` y `founders` estaban definidos pero sin consumidor en Next —
  conectados a `buildBusinessSchema()`, igual que ya hacía Astro.
- `alternates.languages` de Next tenía el locale fijo, así que un segundo
  idioma en `SITE.seo.locales` nunca generaba su `hreflang`.
- `contactRegion`, `category` y `classification` no se consumían en Next, ni
  `currency` en Astro — todos conectados a su meta o schema correspondiente.
- El paso "Añadir los archivos del repositorio" volvía a listar el workflow de
  CI como pendiente, cuando ya se crea en el paso 3.

### Verificado

- `pnpm build` sin errores (1417 páginas) y `pnpm check` con 0 errores y 0
  warnings.
- Paridad exacta de campos de `SITE.seo` entre los 7 archivos que la
  documentan, con `titleTemplate` solo en los tres de Next.
- Cada campo de `SITE.seo` tiene al menos un consumidor real en las seis
  implementaciones.

## [0.5.0] — 2026-08-27

Nueva subcategoría Paquetes en General, endurecimiento del patrón `SITE`/SEO
tras varias rondas de revisión, y sincronización completa entre las páginas
ocultas `/myastro`/`/mynext`, la categoría SEO y la skill de SEO.

### Añadido

- Subcategoría `Paquetes` en General, con ícono propio (`brand-packages`).
- `npm-check-updates.md`: instalación, `ncu` vs `ncu -u`, flags principales,
  `--target` en detalle, modo interactivo, modo `--doctor`, workspaces,
  `.ncurc.json` y `--errorLevel` para CI.
- `SERVICES`/`FAQ_ITEMS` (con sus interfaces `Service`/`FaqItem`) documentados
  como exports hermanos de `SITE` en el mismo `src/config/site.ts`, en vez de
  importarse de módulos `@/content/faq`/`@/content/services` que nunca se
  definían — sincronizado en `/myastro`, `astro-seo-completo`, `skill-seo-astro`
  y el patrón `SITE`.
- Script `"astro": "astro"` en el `package.json` de ejemplo de `/myastro`.
- Comentario `// deprecado en TypeScript 7.0` junto a `baseUrl` en los 5
  lugares del sitio que lo mencionan (`/myastro`, guías de configuración de
  Astro y Next.js, guía de alias de TypeScript), más una nota explícita en
  esta última.

### Cambiado

- `zod.md` movido de `stack: config` a `stack: packages`.
- `package.json`/`.prettierrc` de ejemplo en `/myastro` y `/mynext`: los
  campos que dependen del proyecto o del gestor (`license`, `packageManager`,
  `engines`, `tailwindStylesheet`) ahora son placeholders `"..."` explícitos
  en vez de valores concretos que quedaban desactualizados; orden de campos
  sincronizado entre ambos.
- Orden de `SITE.seo` sincronizado entre Astro y Next.js: `areaServed` al
  final del bloque, en `/myastro`, `/mynext` y las 4 recetas/skills de SEO.
- Orden de meta tags de `BaseHead.astro` sincronizado entre `/myastro`, la
  receta `astro-seo-completo` y `skill-seo-astro`: `<title>` antes de
  `charset`/`viewport`, con un ejemplo comentado de precarga de fuente.
- Comentarios eliminados de los bloques de código para copiar de `/myastro`
  (JsonLd.astro, seo.ts, BaseHead.astro, sitemap.xml.ts) — están pensados
  para pegarse tal cual en un proyecto real.
- `SITE.ts` propio del proyecto (`src/config/site.ts`): `name`/`description`/
  `locale` agrupados bajo `SITE.info` en vez de ir sueltos en la raíz.

### Arreglado

- `const URL = SITE.seo.url` tapaba el constructor global `URL`, rompiendo
  `new URL(...)` con `Type 'String' has no construct signatures.ts(2351)` —
  renombrado a `SITE_URL` en `/myastro`, `astro-seo-completo` y
  `skill-seo-astro`.
- `titleTemplate` (patrón `%s`) eliminado de la `SITE` de `/myastro` — es una
  función de la Metadata API de Next.js, Astro nunca la consumía.

### Verificado

- `pnpm build` sin errores tras cada tanda de cambios (1417 páginas).

## [0.4.0] — 2026-08-26

Categoría Aplicaciones ampliada y auditada, documentación completa de monorepos,
descripciones faltantes en Utilities, y un rediseño del sistema visual: tema
de código, tipografías, colores de encabezados, logo real y la sidebar
terminada.

### Añadido

- Tema de resaltado de código Tokyo Night, tipografía Fira Code para bloques
  de código y JetBrains Mono para el texto general del sitio, autohospedadas
  vía Fontsource.
- Logo real del proyecto (pixel art) en el header y como favicon, con una
  interacción de color al pasar el cursor por encima.
- Cursor de selección `❯` estilo terminal para la entrada activa de la
  sidebar, coloreado según la categoría.
- Sección "Instalación" verificada contra documentación oficial en las 4
  guías de aplicaciones existentes (VS Code, Cursor, Insomnia, Warp), que
  antes solo enlazaban a documentación externa.
- 5 aplicaciones nuevas en la categoría Aplicaciones: Docker Desktop, Figma,
  Excalidraw, Notion y Discord, cada una con instalación, funcionalidad base
  y ejemplos.
- 4 subcategorías nuevas en Aplicaciones: DevOps y contenedores, Diseño y
  diagramación, Notas y documentación, Comunicación.
- Campo `website` en el schema de `guides`, para reutilizar la card de
  enlace externo que ya usaban `technologies` y `libraries`.
- Subcategoría `Monorepo` en General, con 5 guías nuevas: qué es un monorepo
  y cómo funciona, monorepo con pnpm, con npm, con Bun, y un ejemplo
  completo de frontend + backend (Express + Vite) con un comando de
  desarrollo único por gestor.
- Descripciones faltantes en 3 archivos de Utilities (`object`, `promise`,
  `url`), alineados a la estructura de grupos, tabla resumen y
  consideraciones que ya usaba el resto de la categoría.

### Cambiado

- Gama de color fija para encabezados de contenido: título en naranja,
  subtítulo en amarillo, tercer nivel en cian, cuarto nivel en gris —
  reemplaza la rotación decorativa anterior sin significado por posición.
- Etiquetas de sección (`section-label`) recoloreadas a azul, consistente en
  toda la navegación.
- Color de los tags unificado a un único morado con estilo de pill (antes
  variaba por hash del texto).
- Badges por defecto (accesos rápidos de la sidebar, listado de categorías
  del inicio) recoloreados a gris terminal.
- Código inline en el cuerpo del texto sin fondo, solo borde, en Geist
  Pixel.
- Sidebar sin contador numérico de entradas por categoría/subcategoría.
- Ancho de sidebar y color de los accesos rápidos (Inicio, Buscar, Tags)
  corregidos tras el rediseño agrupado de la versión anterior.

### Verificado

- `pnpm check` sin errores tras cada tanda de cambios.
- Build estático de producción generado correctamente.
- Comandos de instalación de aplicaciones (winget, Homebrew, apt/snap)
  verificados contra documentación oficial antes de publicarlos.
- Referencias de contenido y schemas validados durante el build.

## [0.3.0] — 2026-08-26

Reestructuración de la taxonomía de conocimiento, nueva sección de GitHub
Actions, guías de perfil de GitHub, guía de Prettier y mejoras en la
navegación agrupada de la sidebar.

### Añadido

- Nueva categoría `Lenguajes` para HTML, CSS y JavaScript, extraída de General.
- Categoría `Git & GitHub` integrada: GitHub Actions, GitHub CLI, plataforma,
  perfil de cuenta y gestión de repositorios en una sola sección.
- Subcategoría `github-profile` con guías de presentación, README, claves SSH
  y commits verificados.
- Subcategoría `config` para configuración de proyectos en General.
- Guía de Prettier con configuración, integración y uso en Astro.
- `CATEGORY_GROUPS` en `site.ts` para navegación agrupada por bloques:
  construir, producto/IA, flujo de trabajo, calidad y referencia.
- Sidebar agrupada por categorías en vez de listado plano.
- Enlaces rápidos (Inicio, Buscar, Tags) en la parte superior de la sidebar.
- Validación en build para detectar categorías sin grupo en `CATEGORY_GROUPS`.

### Cambiado

- `CATEGORY_LIST` se deriva de `CATEGORY_GROUPS` en vez de `CATEGORY_IDS`.
- Sidebar ampliada de `w-60` a `w-72` para alojar el nuevo diseño.
- `category: tools` eliminada; su contenido se reasignó a otras categorías.
- `category: github-actions` eliminada; se fusionó en Git & GitHub.
- `stack: libs` renombrado a `stack: config` en General.
- IA relabelada de "IA" a "IA SDK" en la categoría.
- `stack: github-actions` y `stack: github-profile` añadidos a Git & GitHub.
- Las pestañas de gestores de paquetes reconocen comandos `create` e `init`.
- Reformato de `site.ts` a comillas dobles y sin punto y coma.

### Eliminado

- Guías de herramientas generales: `tools-calidad-codigo`,
  `tools-chrome-devtools`, `tools-debugging-workflow`,
  `tools-documentacion-tecnica`, `tools-vite-build`,
  `tools-vscode-workspace`, `developer-tools-fundamentals`.
- Guías de recursos: `resources-evaluation-guide`,
  `resources-segundo-cerebro`.
- Guía `content-references` (contenido reubicado).

### Verificado

- `pnpm sync` ejecutado tras actualizar el schema de contenido.
- `pnpm check` sin errores.
- Build estático de producción generado correctamente.

## [0.2.0] — 2026-08-25

Nueva funcionalidad para guardar configuraciones personales como comandos
privados dentro de la biblioteca, conservando el layout y el flujo de contenido
existentes.

### Añadido

- Comando secreto `/myjson` en la terminal interna, con redirección a su entrada
  de configuración personal de VS Code.
- Comandos secretos `/myastro` y `/mynext` con recetas completas de
  configuración inicial para Astro y Next.js respectivamente.
- Entradas `commands/myjson`, `commands/myastro` y `commands/mynext` con
  configuraciones detalladas y explicación por secciones.
- Campo `private` en el schema compartido para mantener entradas personales fuera
  de la navegación, listados, tags e índice de búsqueda públicos.
- Soporte para que las entradas privadas conserven sus rutas dinámicas y el mismo
  layout, metadata, navegación anterior/siguiente y bloques de código que las
  entradas públicas.
- Instrucciones en `AGENTS.md` y `CLAUDE.md` para añadir futuras configuraciones
  personales sin crear páginas aisladas.

### Verificado

- `pnpm sync` ejecutado tras actualizar el schema de contenido.
- `pnpm check` sin errores.
- Build estático de producción generado correctamente, incluidas las rutas
  `/commands/myjson`, `/commands/myastro` y `/commands/mynext`.

## [0.1.0] — 2026-08-25

Primera versión organizada para publicar el proyecto en GitHub. `angel.library` funciona como un segundo cerebro técnico: sirve para aprender desde cero, recordar rápidamente y reutilizar ejemplos en proyectos reales.

### Añadido

- Taxonomía de conocimiento por categorías y subcategorías, con curva de aprendizaje y navegación por contexto.
- Documentación base y ampliada de HTML moderno, CSS avanzado y JavaScript, incluyendo tipos, operadores, ciclos, funciones, objetos, arrays, APIs nativas, DOM, eventos, asincronía, módulos, Web Components, multimedia y almacenamiento.
- Documentación de Astro, React y Next.js: fundamentos, routing, renderizado, datos, formularios, estado, Server Components, Server Actions, performance y testing.
- Documentación backend para Node.js y Express: APIs, autenticación, sesiones, errores, validación, persistencia, seguridad, archivos, jobs y observabilidad.
- Categorías y contenido de bases de datos, arquitectura, DevOps, seguridad, performance, accesibilidad, UI/UX, SEO, IA, terminal, herramientas y recursos.
- Sección de Git & GitHub para gestión de repositorios: README, licencia, CONTRIBUTING, SECURITY, CODEOWNERS, Issues, Pull Requests, reglas de ramas, CI y releases.
- Guías de licencias de software y criterios para elegir una licencia según el proyecto.
- Categoría Aplicaciones con documentación de VSCode, Cursor, Warp e Insomnia.
- Guías de testing unitario, integración, contratos, bases de datos, React Testing Library, Astro, Next.js, E2E, property-based testing y mutation testing.
- Testing asistido por IA con principios de uso y una guía de Midscene.js integrada con Playwright.
- SDKs y flujos para OpenAI, Vercel AI SDK y OpenRouter, incluyendo streaming, memoria, headers y comunicación frontend/backend.
- Sistema de pestañas para comandos de instalación compatibles con npm, pnpm y Bun desde un único bloque de código.
- Búsqueda tipo terminal con rutas de índice, comandos, historial, tags, navegación con teclado y acceso rápido mediante `Ctrl + K`.
- Temas de terminal, tema `angel`, comandos interactivos, comandos educativos y detalles visuales pixel art/terminal.
- Iconos coloreados por categoría y subcategoría, con excepciones corporativas para Next.js y GitHub.
- Español latinoamericano como tono editorial general.

### Cambiado

- Reorganización de SEO fuera de Frontend y de los SDKs de IA fuera de Backend hacia sus categorías semánticas.
- Orden editorial de las subcategorías para colocar fundamentos antes de integraciones, utilidades, snippets y recetas.
- Recursos reservado para enlaces externos; las guías sobre curación y mantenimiento del segundo cerebro pasaron a Herramientas → Documentación técnica.
- React dejó de incluir duplicados de shadcn/ui y Magic UI; sus documentos se mantienen en UI/UX como librerías.
- El contenido de accesibilidad, performance, seguridad y testing fue ampliado con explicaciones, casos de uso, ejemplos y buenas prácticas.
- La colección vacía de componentes fue retirada del catálogo activo para evitar rutas fantasma y ruido durante el build.
- El prompt de navegación usa `$` y una ruta de terminal genérica, sin referencias a un equipo o sistema operativo específico.

### Verificado

- `pnpm check` sin errores.
- Build estático de producción generado correctamente.
- Referencias de contenido y schemas validados durante el build.

[Unreleased]: https://github.com/iangelmanuel/angel-library/compare/v0.45.0...HEAD
[0.45.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.45.0
[0.44.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.44.0
[0.43.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.43.0
[0.42.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.42.0
[0.41.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.41.1
[0.41.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.41.0
[0.40.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.40.0
[0.39.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.39.0
[0.38.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.38.0
[0.37.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.37.0
[0.36.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.36.1
[0.36.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.36.0
[0.35.5]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.5
[0.35.4]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.4
[0.35.3]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.3
[0.35.2]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.2
[0.35.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.1
[0.35.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.35.0
[0.34.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.34.0
[0.33.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.33.0
[0.32.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.32.0
[0.31.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.31.0
[0.30.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.30.0
[0.29.7]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.7
[0.29.6]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.6
[0.29.5]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.5
[0.29.4]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.4
[0.29.3]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.3
[0.29.2]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.2
[0.29.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.1
[0.29.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.29.0
[0.28.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.28.0
[0.27.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.27.1
[0.27.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.27.0
[0.26.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.26.0
[0.25.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.25.0
[0.24.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.24.0
[0.23.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.23.0
[0.22.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.22.1
[0.22.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.22.0
[0.21.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.21.1
[0.21.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.21.0
[0.20.2]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.20.2
[0.20.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.20.1
[0.20.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.20.0
[0.19.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.19.0
[0.18.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.18.0
[0.17.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.17.0
[0.16.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.16.1
[0.16.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.16.0
[0.15.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.15.0
[0.14.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.14.0
[0.13.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.13.0
[0.12.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.12.0
[0.11.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.11.0
[0.10.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.10.0
[0.9.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.9.0
[0.8.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.8.0
[0.7.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.7.0
[0.6.1]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.6.1
[0.6.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.6.0
[0.5.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.5.0
[0.4.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.4.0
[0.3.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.3.0
[0.2.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.2.0
[0.1.0]: https://github.com/iangelmanuel/angel-library/releases/tag/v0.1.0
