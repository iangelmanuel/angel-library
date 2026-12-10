---
title: "unkernel: el kernel de Linux compilado a WebAssembly"
description: "El kernel de Linux compilado como un único módulo WebAssembly con MMU real, que ejecuta binarios aarch64 sin modificar de Alpine o Debian en el navegador o en Node. unkernel.dev es la demo: un escritorio con shell, disco persistente y red."
tags: [linux, webassembly, wasm, kernel, emulacion, aarch64, alpine, debian, navegador, node]
sidebar:
  order: 11
draft: false
runtime: Navegador con JSPI o Node 24+
resourceCategory: Sitio oficial
official: true
website: https://unkernel.dev
github: https://github.com/pithings/unkernel
technologies:
  - terminal/terminal/terminal-linux-cli
note: "Necesita JSPI: Chrome/Edge 137+, Firefox 153+, Safari 27+ o Node 24+. El proyecto es GPL-2.0-or-later; el SDK de JavaScript y la página son MIT. Versión 0.3.0 a diciembre de 2026."
warnings:
  - "En la demo, el tráfico de red del sistema invitado sale por un proxy Wisp: ese proxy ve los destinos y el contenido de las conexiones sin cifrar (HTTPS sigue cifrado de extremo a extremo). Puedes usar tu propio proxy con `?wisp=`."
  - "La página descarga cada vez una foto aleatoria de picsum.photos como fondo, salvo que elijas otro fondo en los ajustes."
  - "Proyecto creado en noviembre de 2026 que publica versiones casi a diario: si usas el SDK, fija la versión."
updatedAt: 2026-12-10
---

## En pocas palabras

[unkernel](https://unkernel.dev) es **el kernel de Linux real (serie 7.x) compilado a WebAssembly**, con una MMU de verdad. Abres la página y, tras descargar unos 10 MB, tienes un escritorio con terminal, gestor de paquetes, disco persistente, acceso a internet, pantalla y sonido, todo ejecutándose en tu dispositivo.

No es una distribución propia: arranca **Alpine** o **Debian** (también tu propio userland aarch64), y sus paquetes funcionan tal cual. Además de la demo web hay un CLI (`npx unkernel`) y un SDK de TypeScript para incrustar Linux en tu aplicación.

Lo crea [Pooya Parsa](https://github.com/pi0) (pi0, autor de Nitro y UnJS), con patrocinio de Vercel. El repositorio [pithings/unkernel](https://github.com/pithings/unkernel) supera las 7.000 estrellas.

## Qué problema resuelve

Casi todos los proyectos de "Linux en el navegador" eligen una de tres vías, y cada una cede algo:

- **Emular un PC completo** (v86, JSLinux, container2wasm): fiel, pero lento, porque cada syscall y cada fallo de página pasan por hardware emulado.
- **Emular la CPU y reimplementar las syscalls** (WebVM/CheerpX): rápido, pero solo cubre la parte de Linux que el runtime reimplementa.
- **Compilar los programas a WebAssembly** (WebContainers, Wasmer WASIX, linux-wasm sin MMU): rápido, pero hay que recompilar y `fork` se rompe o se aproxima.

unkernel toma una cuarta vía que combina partes de las tres: el kernel corre como WebAssembly nativo y solo se emulan los programas de usuario.

## Conceptos previos

- **WebAssembly (wasm)**: formato binario que los navegadores y Node ejecutan a velocidad cercana a la nativa.
- **MMU**: la unidad que traduce direcciones de memoria virtual a física mediante tablas de páginas. Sin ella no hay `fork` real, copy-on-write ni memoria compartida como en un servidor.
- **Syscall**: la llamada con la que un programa pide algo al kernel (abrir un archivo, crear un proceso).
- **JSPI** (JavaScript Promise Integration): propuesta de WebAssembly que permite suspender y reanudar código wasm desde promesas de JavaScript.

## Cómo funciona

1. **El kernel es wasm nativo.** Linux 7.3.8 con un `arch/wasm` propio (basado en el port [linux-wasm](https://github.com/joelseverin/linux-wasm)) se compila a un único `unkernel.wasm`. Syscalls, planificador, memoria, ext4 y TCP/IP son código compilado, no emulado.
2. **Los programas corren en kwemu**, una CPU aarch64 (ARMv8.0-A con FP, AdvSIMD y extensiones de cripto) escrita en Zig y enlazada dentro del kernel. kwemu recorre las tablas de páginas del propio kernel, así que la gestión de memoria la hace el código real de Linux.
3. **Sin modo kernel emulado.** Cuando un programa hace una syscall, kwemu vuelve al kernel, que la atiende como wasm nativo. Los cambios de tarea usan JSPI (`WebAssembly.Suspending`).
4. **Dos niveles de ejecución.** Un intérprete de operaciones decodificadas y un JIT que compila a wasm el código aarch64 más usado mientras corre.
5. **Dispositivos paravirtuales** que hablan con el host en JavaScript: disco, red, framebuffer, entrada, sonido ALSA, cámara V4L2, virtio-gpu (GL sobre WebGL2 y Vulkan sobre WebGPU), vsock, puertos serie, Bluetooth y USB a través de Web Serial, Web Bluetooth y WebUSB.

El sistema de archivos raíz es un overlay: la imagen de la distro, de solo lectura, debajo de tus cambios, que van a un disco ext4 persistente. Según la documentación, cgroups, namespaces y el resto bastan para que systemd arranque Ubuntu 26.10 hasta `multi-user.target`.

## Uso

En el navegador, abre [unkernel.dev](https://unkernel.dev). La página acepta parámetros en la URL, entre ellos:

| Parámetro         | Qué hace                                            |
| ----------------- | --------------------------------------------------- |
| `?mem=512`        | Memoria del invitado en MiB                         |
| `?net=0`          | Arranca sin red                                     |
| `?wisp=wss://...` | Usa tu propio proxy Wisp                            |
| `?data=0`         | Sin disco persistente: sistema limpio en cada carga |
| `?cpus=2`         | Número de CPU, cada una en un Web Worker            |
| `?jit=0`          | Solo el intérprete                                  |

Desde la terminal, con Node 24+:

```bash
npx unkernel                       # Alpine con red por los sockets del host; Ctrl-] sale
npx unkernel --distro debian       # Debian 13 (unos 78 MB, se descarga una vez)
npx unkernel --mount .:/work       # monta el directorio actual en /work
npx unkernel --forward 8000:80     # 127.0.0.1:8000 del host al puerto 80 del invitado
```

Y desde código, con el SDK (sin dependencias):

```bash
npm install unkernel
```

```js
import { createKernel, fetchDistro } from "unkernel"

const vm = await createKernel({ distro: await fetchDistro("alpine") })
vm.onOutput((bytes) => process.stdout.write(bytes))
vm.write("uname -a; poweroff\n")

const { code, kind } = await vm.exited // 0, "halt"
```

En Node, `fetchDistro` descarga la imagen desde la release de GitHub, la verifica con SHA-256 y la guarda en `~/.cache/unkernel`. En el navegador tienes que alojar tú la imagen y pasar su URL.

## Rendimiento

Cifras del README, medidas en Node en noviembre de 2026:

| Operación              | Nativo  | qemu-system | unkernel |
| ---------------------- | ------- | ----------- | -------- |
| `getppid`              | ~110 ns | ~1,7 µs     | ~170 ns  |
| `fork` + `exit` + wait | ~73 µs  | ~1,2 ms     | ~57 µs   |

El kernel llega a `/init` en unos 70 ms. El cálculo puro es otra historia: el propio README admite que los programas que usan mucha CPU van **muy por detrás** del nativo, incluso con el JIT.

## Cuándo conviene y cuándo no

Conviene para demos y tutoriales interactivos de Linux sin servidor, entornos de prácticas que no tocan tu máquina, ejecutar herramientas de línea de comandos dentro de una web, o pruebas aisladas desde Node.

No conviene para cargas de cálculo intensivo, para servicios que necesitan conexiones entrantes o IPv6, ni para binarios x86: solo ejecuta userland **aarch64**.

## Alternativas

| Proyecto           | Enfoque                                         | Diferencia principal                            |
| ------------------ | ----------------------------------------------- | ----------------------------------------------- |
| v86 / JSLinux      | Emulan un PC x86 completo                       | Más fieles al hardware, mucho más lentos        |
| WebVM (CheerpX)    | Emula x86 y reimplementa syscalls               | Binarios x86; no hay kernel Linux real          |
| WebContainers      | Runtime POSIX para Node en wasm                 | Solo JavaScript/wasm, no binarios nativos       |
| container2wasm     | Convierte contenedores en wasm con un emulador  | Ejecuta imágenes de contenedor, con emulación   |

## Límites y precauciones

- **Red.** Sin IPv6, sin ICMP más allá de la pasarela, sin conexiones entrantes y, en la página, sin UDP más allá de DHCP y DNS. Sobre Wisp, el cierre parcial (`shutdown(SHUT_WR)`) no llega al servidor y los nombres se resuelven a direcciones de relleno en `198.18.0.0/15`.
- **Privacidad.** El proxy Wisp por defecto ve a qué hosts te conectas y el tráfico HTTP sin cifrar. Para datos sensibles, usa tu propio proxy o arranca con `?net=0`.
- **Persistencia.** Tus cambios se guardan en el navegador; si borras los datos del sitio, los pierdes. Ajustes permite exportar el disco.
- **Licencias.** El paquete npm es `MIT AND GPL-2.0-only` porque incluye el kernel y busybox. Si lo redistribuyes dentro de un producto, cumple las obligaciones de la GPL sobre esas partes.
- **Depuración.** No hay breakpoints ni watchpoints de hardware para `gdb`.

## Fuentes

- [unkernel.dev](https://unkernel.dev) y su [llms.txt](https://unkernel.dev/llms.txt)
- [Documentación: introducción](https://docs.unkernel.dev)
- [Documentación: red](https://docs.unkernel.dev/sdk/network)
- [Repositorio pithings/unkernel y README](https://github.com/pithings/unkernel)
- [Paquete `unkernel` en npm](https://www.npmjs.com/package/unkernel)
