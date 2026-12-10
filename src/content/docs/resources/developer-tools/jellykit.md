---
title: "Jellykit — 549 herramientas que funcionan en el navegador"
description: "Colección gratuita de herramientas web para imágenes, PDF, datos, código, texto, diseño y archivos que, según su autor, procesa todo en el navegador sin subir nada a un servidor; sin cuenta y con versión en español."
tags: [developer-tools, pdf, imagenes, conversores, privacidad, navegador, gratis, estudiantes]
draft: false
resourceCategory: developer-tools
url: https://jellykit.site/
note: "El único sitio oficial es jellykit.site. Hay sitios con nombres parecidos que no son del autor: no subas archivos a ellos."
warnings:
  - "No es código abierto: que los archivos no salgan del navegador es una afirmación del autor que no se puede auditar. No lo uses con documentos confidenciales sin comprobarlo antes."
  - "Proyecto de un solo desarrollador lanzado el 31 de octubre de 2026 y financiado con patrocinios: su continuidad no está garantizada."
updatedAt: 2026-12-10
---

**Jellykit** es un sitio con **549 herramientas gratuitas** que se usan desde el navegador: editar y comprimir imágenes, unir, dividir y firmar PDF, limpiar CSV, formatear JSON, probar expresiones regulares o generar contraseñas, entre muchas otras. Lo hace **Abhinav Jha**, un desarrollador independiente ([@AbhinavXJ](https://x.com/AbhinavXJ)), y no pide cuenta ni instalación.

## En pocas palabras

- **Qué es:** una "navaja suiza" web, no una aplicación especializada. Cada herramienta resuelve una tarea concreta.
- **Precio:** gratis. Según sus preguntas frecuentes, no hay plan de pago, cuenta ni marca de agua; se financia con patrocinadores y donaciones.
- **Idioma:** inglés por defecto, con versión en español en [jellykit.site/es/](https://jellykit.site/es/) y otros idiomas.

## Qué problema resuelve

Para tareas puntuales (pasar un PNG a JPG, unir dos PDF, ver qué hay dentro de un ZIP) lo habitual es acabar en webs que suben tus archivos a su servidor, piden registro o ponen marca de agua. Jellykit promete lo contrario: el archivo se procesa en tu propio equipo.

Por eso circula como "recurso para estudiantes": cubre trabajos frecuentes en clase (PDF, imágenes, un editor de LaTeX que compila en el navegador, contador de palabras, editor de Markdown) sin pagar ni instalar nada. Pero no está hecho específicamente para estudiantes; es una colección general.

## Cómo funciona

Según su [página de privacidad](https://jellykit.site/privacy):

- El navegador solo da acceso al archivo que abres. Las herramientas lo leen en memoria y lo procesan con **JavaScript, WebAssembly, Canvas y Web Workers** (hilos en segundo plano de la misma pestaña). WebAssembly es un formato que permite ejecutar en el navegador código compilado desde lenguajes como C o Rust, a velocidad cercana a la nativa.
- El resultado se descarga con el mecanismo normal del navegador. Declara que no hay rutas de API ni funciones de servidor.
- Favoritos, archivos recientes (nombre, tamaño y miniatura) y preferencias se guardan en **IndexedDB** del navegador. Hay un botón para borrarlo todo.
- Tras la primera visita, el código queda en caché y las herramientas siguen funcionando sin conexión.

## Categorías

| Categoría | Herramientas | Ejemplos                                         |
| --------- | -----------: | ------------------------------------------------ |
| Developer |          134 | Probador de regex, formateador de JSON           |
| Images    |           99 | Editor de fotos, compresor, conversor de formato |
| Utilities |           91 | Generador de QR, conversor de unidades           |
| Text      |           69 | Contador de palabras, editor de Markdown         |
| PDF       |           63 | Unir, dividir, comprimir, firmar, desbloquear    |
| Design    |           45 | Selector de color, generador de degradados       |
| Media     |           41 | Herramientas de audio y vídeo                    |
| Data      |           38 | CSV Studio                                       |
| Security  |           36 | Generador de contraseñas, redactor de texto      |

También hay categorías de Social, Business (facturas y recibos), Files y Career. Las cifras son las que muestra la portada y suman más de 549, así que algunas herramientas están en varias categorías.

## Cuándo conviene y cuándo no

**Conviene** para tareas rápidas y ocasionales: convertir una imagen, comprimir un PDF antes de enviarlo, formatear un JSON o generar un QR.

**No conviene** como sustituto de software especializado. Su propia página reconoce límites: el navegador limita la memoria por pestaña, así que imágenes, PDF o conjuntos de datos muy grandes pueden fallar; algunos formatos (HEIC, PDF cifrados) no se decodifican en todos los navegadores, y la compresión de PDF no siempre iguala a la de un programa de escritorio.

## Alternativas

| Herramienta                                         | Enfoque                                                       |
| --------------------------------------------------- | ------------------------------------------------------------- |
| Jellykit                                            | Cientos de utilidades generales, procesadas en el navegador   |
| [Omatsuri](/resources/developer-tools/omatsuri)     | Pocas utilidades, centradas en frontend (CSS, formas, colores) |

## Límites y precauciones

- **Verifica la dirección.** El propio sitio advierte de que hay webs con nombres parecidos que no están afiliadas.
- **Privacidad declarada, no auditable.** El código no está publicado. La página de privacidad dice que no hay rastreadores de terceros, pero la web carga un script de analítica propio (`analytics.jellykit.site`) para contar visitas de forma anónima; eso no implica que se envíen tus archivos, pero conviene saberlo.
- **Patrocinios en portada.** Los bloques patrocinados son anuncios de terceros, no herramientas de Jellykit.
- **Cifras de uso.** Los "4.000.000+ usuarios" y el récord de marcadores en X que menciona el sitio son datos del propio autor, sin fuente independiente.

## Fuentes

- [jellykit.site](https://jellykit.site/): portada y preguntas frecuentes
- [Privacidad de Jellykit](https://jellykit.site/privacy)
