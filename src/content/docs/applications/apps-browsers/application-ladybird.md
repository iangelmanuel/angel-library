---
title: "Ladybird — navegador independiente con motor propio, en alpha"
description: "Navegador de código abierto con un motor web escrito desde cero, sin código de Blink, WebKit ni Gecko, respaldado por una organización sin ánimo de lucro. Alpha para macOS y Linux desde noviembre de 2026."
tags: [ladybird, navegador, motor-web, open-source, bsd, alpha]
sidebar:
  order: 3
draft: false
resourceCategory: Sitio oficial
official: true
website: https://ladybird.org/
github: https://github.com/LadybirdBrowser/ladybird
technologies:
  - applications/apps-browsers/application-brave
  - applications/apps-browsers/application-helium
note: "Software alpha: algunas webs no funcionan y puede cerrarse inesperadamente. Solo hay builds oficiales para macOS y Linux; Windows, solo compilando y con WSL2. Licencia BSD de 2 cláusulas."
warnings:
  - "El propio proyecto dice que hoy no hace promesas de seguridad: invita a atacarlo para endurecerlo. No lo uses para banca, correo de trabajo ni datos sensibles."
  - "Todavía no sirve como navegador principal: úsalo para explorar, probar tus webs y reportar errores, con otro navegador estable al lado."
updatedAt: 2026-12-10
---

> Proyecto de la **Ladybird Browser Initiative**, una organización sin ánimo de lucro 501(c)(3) de Estados Unidos. Lo dirige Andreas Kling, que lo empezó dentro de SerenityOS. ~71k estrellas en GitHub.

**Ladybird** es un navegador web con un **motor propio**: el componente que descarga, interpreta y dibuja HTML, CSS y JavaScript. Casi toda la web actual funciona sobre tres motores: Blink (Chrome, Edge, Brave, Opera), WebKit (Safari) y Gecko (Firefox). Ladybird no es un fork de ninguno ni usa su código.

Esa es la diferencia con navegadores como [Brave](/applications/apps-browsers/application-brave) o [Helium](/applications/apps-browsers/application-helium): esos cambian la interfaz y la privacidad sobre Chromium; Ladybird cambia el motor.

## Qué problema resuelve

La web es la plataforma más importante de la informática, y la controlan pocos motores, cada uno en manos de una empresa con intereses propios. Ladybird quiere ser una alternativa independiente:

- **Construido sobre los estándares web**, no sobre el comportamiento de otro motor.
- **Solo un navegador:** sin acuerdos de buscador por defecto, sin tokens cripto ni otras formas de monetizar al usuario.
- **Patrocinios sin condiciones:** las empresas que lo financian no compran asientos en la junta ni deciden la hoja de ruta.

## Estado: alpha desde noviembre de 2026

El 23 de noviembre de 2026 el proyecto publicó su primera **alpha** para macOS y Linux. Hasta entonces solo se podía probar compilándolo. La alpha es un canal continuo con actualizaciones automáticas frecuentes: en las dos semanas siguientes ya salieron varias versiones con el formato `2026.50.x`.

| Plataforma | Estado                                                                            |
| ---------- | --------------------------------------------------------------------------------- |
| macOS      | Alpha oficial (imagen de disco)                                                   |
| Linux      | Alpha oficial: Flatpak, paquetes para Ubuntu, Fedora y Arch, y AppImage           |
| Windows    | Sin build oficial; compila y corre con WSL2. Soporte nativo planificado más tarde |
| Móvil      | No es prioridad hasta que el escritorio esté maduro                               |

Según el anuncio, la alpha soporta **WebDriver** para pruebas automatizadas y el protocolo de **DevTools de Firefox**. El resumen de noviembre de 2026 menciona además un nuevo motor de estilos, layout en varios hilos, un compositor por teselas, menos consumo de memoria, WebRTC y passkeys.

## Cómo funciona

Ladybird usa una **arquitectura multiproceso**: un proceso principal para la interfaz, procesos *WebContent* que renderizan las páginas y procesos auxiliares para red, decodificación de imágenes, composición y multimedia.

- Cada sitio se ejecuta en su propio proceso de renderizado, aislado (*sandboxed*) del resto del sistema.
- La decodificación de imágenes y las conexiones de red van fuera de proceso y separadas por sitio, para resistir mejor el contenido malicioso.

Muchas bibliotecas base vienen de SerenityOS:

| Biblioteca         | Función                                      |
| ------------------ | -------------------------------------------- |
| LibWeb             | Motor de renderizado                         |
| LibJS              | Motor de JavaScript                          |
| LibWasm            | WebAssembly                                  |
| LibCrypto / LibTLS | Criptografía y TLS                           |
| LibHTTP            | Cliente HTTP/1.1                             |
| LibGfx             | Gráficos 2D y decodificación de imágenes     |
| LibMedia           | Audio y video                                |
| LibIPC             | Comunicación entre procesos                  |

«Desde cero» se refiere al motor. Desde que se separó de SerenityOS, el proyecto usa bibliotecas de terceros para tareas comunes (formatos de imagen, audio y video, cifrado, gráficos), algunas las mismas que usan otros navegadores.

### C++ y Rust

El código nació en C++ y en su mayor parte sigue siéndolo. En febrero de 2026 el proyecto adoptó **Rust** como lenguaje sucesor y está portando subsistemas poco a poco, empezando por el analizador y el generador de bytecode de LibJS. Kling explicó que hizo esa traducción con Claude Code y Codex, dirigida por personas, y verificada con la batería de tests test262.

## Instalación

Descarga la alpha desde la [página oficial](https://ladybird.org/download/), que detecta tu sistema y muestra los pasos de cada formato. En macOS se abre la imagen de disco y se arrastra Ladybird a Aplicaciones. En Linux puedes elegir Flatpak, el paquete de tu distribución o un AppImage, que solo necesita permiso de ejecución (`chmod +x` o desde sus propiedades). La página también publica sumas de verificación para comprobar la descarga.

Para compilarlo tú mismo (por ejemplo, en Windows con WSL2), sigue las [instrucciones de compilación](https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/BuildInstructionsLadybird.md) del repositorio.

## Cuándo conviene y cuándo no

**Conviene** si haces desarrollo web y quieres ver cómo se comporta tu sitio en un motor distinto, si te interesa la arquitectura de navegadores o si quieres contribuir con reportes de errores. El navegador permite reportar una web rota desde dentro y, tras un cierre inesperado, leer el informe antes de decidir si enviarlo.

**No conviene** como navegador diario todavía: el propio proyecto dice que no está listo para reemplazar tu navegador habitual. Tampoco hay versión para Windows ni para móvil.

## Límites y precauciones

- **Seguridad:** un navegador nuevo recibe ataques una y otra vez, y el anuncio de la alpha dice expresamente que hoy no hacen promesas de seguridad.
- **Compatibilidad:** muchas webs complejas fallarán o se verán mal. Es lo esperable en una alpha y es justo lo que piden que reportes.
- **Telemetría:** los informes de error son opcionales; la [política de privacidad](https://ladybird.org/privacy/) detalla qué se envía.
- **Licencias:** el código es BSD de 2 cláusulas, pero los binarios incluyen bibliotecas LGPL, cuyo código fuente publican junto a cada release.
- **Equipo:** lo desarrolla un equipo pequeño a tiempo completo más la comunidad; el proyecto dice mantener siempre 18 meses de financiación.

## Fuentes

- [Sitio oficial y FAQ](https://ladybird.org/)
- [Anuncio de la alpha](https://ladybird.org/posts/alpha)
- [Ladybird adopta Rust](https://ladybird.org/posts/adopting-rust/)
- [Página de descargas](https://ladybird.org/download/)
- [README y licencia en GitHub](https://github.com/LadybirdBrowser/ladybird)
- [Releases en GitHub](https://github.com/LadybirdBrowser/ladybird/releases)
