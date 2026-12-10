---
title: "Midulive — app nativa de macOS para emitir en directo a varias plataformas"
description: "Alternativa nativa a OBS escrita en Rust por midudev: codifica una sola vez por hardware y emite a la vez a YouTube, Twitch, Kick, TikTok, Instagram, X, Facebook o cualquier servidor RTMP, con lienzo horizontal y vertical simultáneos."
tags: [midulive, streaming, obs, rtmp, multistreaming, rust, gpui, macos, open-source]
sidebar:
  order: 3
draft: false
runtime: macOS 14+ con Apple Silicon
resourceCategory: Sitio oficial
official: true
website: https://midu.live/
github: https://github.com/midudev/midulive
technologies:
  - courses/cursos-midudev/aprende-rust
  - courses/cursos-midudev/midudev-cursos-por-tecnologia
note: "Solo macOS 14 o posterior en Apple Silicon: no hay versión para Windows, Linux ni Macs Intel. GPL v3 con dos términos adicionales (crédito obligatorio y nombre e icono propios en los forks). Versión 0.x, publicada en diciembre de 2026."
warnings:
  - "Proyecto muy reciente (la primera versión es del 8 de diciembre de 2026): para un directo importante, ten OBS u otra herramienta como respaldo."
  - "Las cifras de consumo frente a OBS son una medición del propio autor en un único equipo (M4 Max) y una escena concreta; no hay medición independiente."
  - "Guarda tus claves de emisión (stream keys) como contraseñas: quien las tenga puede emitir en tu canal."
updatedAt: 2026-12-10
---

> Proyecto de **midudev** (Miguel Ángel Durán), publicado como software libre. No comparte código con OBS Studio, aunque el README le dedica un agradecimiento. ~590 estrellas.

**Midulive** es una aplicación de escritorio para **emitir en directo a varias plataformas a la vez** (*multistreaming*). Su autor la presenta como «una alternativa nativa a OBS, escrita en Rust»: compone la escena, la codifica una sola vez con el codificador de hardware del Mac y envía esa misma señal a YouTube, Twitch, Kick, TikTok, Instagram, X, Facebook o cualquier servidor **RTMP** (el protocolo estándar con el que las plataformas reciben un directo).

«Multiplataforma» se refiere a los destinos del directo, no al sistema operativo: la app solo funciona en macOS con Apple Silicon.

## Qué problema resuelve

Emitir en varias plataformas suele obligar a usar un servicio intermedio de pago o a codificar el video varias veces, con el coste de CPU que eso implica. OBS, la herramienta de referencia, es multiplataforma y muy extensible, lo que le obliga a abstraer el hardware de cada sistema.

Midulive apuesta por lo contrario: una app pensada solo para macOS que aprovecha directamente el hardware de Apple para gastar menos recursos durante directos largos.

## Cómo funciona

- **El video no pasa por la CPU.** Captura, composición (con **Metal**, la API gráfica de Apple), vista previa y codificación por hardware (**VideoToolbox**) comparten los mismos búferes de la GPU.
- **Una codificación, varios destinos.** Si un destino se cae, se reconecta solo y el resto sigue emitiendo.
- **Nada se redibuja si la imagen no cambia.**
- **Sin Electron, sin Chromium, sin ffmpeg.** La interfaz usa **GPUI**, el framework de interfaz en Rust creado por el equipo del editor Zed. El proyecto incluye una copia de GPUI con un parche de rendimiento propio.
- **Bitrate adaptativo** cuando la subida flojea, y recuperación automática de cámaras, micrófonos y capturas.

## Características

| Función                         | Detalle                                                                          |
| ------------------------------- | -------------------------------------------------------------------------------- |
| Multistreaming                  | YouTube, Twitch, Kick, TikTok, Instagram, X, Facebook o cualquier RTMP           |
| Horizontal y vertical a la vez  | Un segundo lienzo 9:16 con su propio diseño para TikTok, Instagram y Shorts      |
| Twitch y YouTube integrados     | Inicias sesión y la clave se configura sola; ambos chats en un panel; título y categoría desde la app; Twitch Enhanced Broadcasting |
| Fuentes                         | Pantalla, ventana, cámara, micrófono, imágenes, video, texto, cuentas atrás, páginas web y chat en pantalla |
| Fondo de cámara                 | Eliminación del fondo sin pantalla verde, en el Neural Engine                    |
| Grabación                       | MP4 directamente del stream, sin segunda codificación; el archivo se puede reproducir aunque el Mac se apague |
| Idiomas                         | Inglés y español                                                                 |

## Consumo frente a OBS

El README publica esta comparación, emitiendo la misma escena (pantalla 4K, cámara 4K, micrófono y una capa web):

| Medida           | Midulive  | OBS Studio 33 | Diferencia |
| ---------------- | --------- | ------------- | ---------- |
| CPU (un núcleo)  | 27 %      | 37 %          | 27 % menos |
| Memoria          | 659 MB    | 1579 MB       | 58 % menos |
| Tiempo de GPU    | 73 ms/s   | 120 ms/s      | 39 % menos |
| Hilos            | 46        | 131           | 65 % menos |

Condiciones: Apple M4 Max, H.264 1080p30 a 6000 kbps CBR, codificador por hardware, servidor RTMP local, media de 60 segundos; OBS 33.0.3 con el renderizador OpenGL.

Por tanto, «la mitad de RAM, CPU y GPU» solo se cumple con la memoria: la CPU baja un 27 % y la GPU un 39 %. La prueba fijó OBS en el renderizador OpenGL; con otra configuración de OBS o en otro Mac, la diferencia puede cambiar.

## Instalación

Con Homebrew:

```bash
brew install --cask midudev/tap/midulive
```

O a mano: descarga el `.zip` para `macos-arm64` desde [Releases](https://github.com/midudev/midulive/releases/latest), descomprímelo y mueve Midulive a Aplicaciones.

Para empezar a emitir, añade tus claves en **Settings → Stream** (`⌘,`) y mantén pulsado **Start Streaming**.

### Compilar desde el código

```bash
git clone https://github.com/midudev/midulive
cd midulive
cargo run --release
```

Para iniciar sesión en Twitch o YouTube desde una build propia necesitas tus propias credenciales de aplicación en `.env.local`, según la guía de desarrollo del repositorio.

## Cuándo conviene y cuándo no

**Conviene** si emites desde un Mac con Apple Silicon, quieres llegar a varias plataformas sin un servicio intermedio, necesitas formato vertical y horizontal a la vez o tu Mac sufre con OBS en directos largos.

**No conviene** si usas Windows, Linux o un Mac Intel, si dependes de plugins, scripts o escenas complejas de OBS, o si necesitas una herramienta probada durante años. OBS sigue siendo la opción más madura y extensible.

## Límites y precauciones

- **Madurez:** la v0.1.0 salió el 8 de diciembre de 2026 y la v0.3.0, dos días después. Espera cambios rápidos y errores.
- **Licencia:** GPL v3. Cualquier proyecto derivado debe decir «Based on Midulive by midudev» en su ventana *Acerca de*, y los forks necesitan nombre e icono propios (ver `TRADEMARKS.md`).
- **Marcas:** los logotipos de las plataformas pertenecen a sus dueños; emitir a cada una implica aceptar sus términos de servicio.

## Fuentes

- [Repositorio y README](https://github.com/midudev/midulive)
- [Sitio oficial](https://midu.live/)
- [Releases](https://github.com/midudev/midulive/releases)
- [Cargo.toml (dependencias, GPUI)](https://github.com/midudev/midulive/blob/main/Cargo.toml)
