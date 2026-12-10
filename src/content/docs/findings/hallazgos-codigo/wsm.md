---
title: "WSM: apps de macOS en ventanas de Windows sobre una VM con QEMU"
description: "Windows Subsystem for macOS: proyecto open source (Apache-2.0) que mantiene una máquina virtual de macOS en segundo plano con QEMU y OpenCore y muestra cada app de Mac, Xcode y el simulador de iOS incluidos, en su propia ventana de Windows."
tags: [macos, windows, maquina-virtual, qemu, opencore, hackintosh, xcode, ios-simulator, whpx]
sidebar:
  order: 26
draft: false
runtime: Windows 10 21H2+ y Windows 11 (x64 y ARM64)
resourceCategory: Repositorio oficial
official: true
url: https://github.com/mxhm11cr/WSM
technologies:
  - terminal/terminal/terminal-wsl
  - devops/docker-conceptos/docker-contenedores-vs-vms
note: "Versión 0.2.7 (10 de diciembre de 2026), en desarrollo y no estable según el propio README. Código Apache-2.0; macOS no viene incluido, el asistente lo descarga de los servidores de Apple. Instalación inicial de 40–60 min y unos 20 GB de disco."
warnings:
  - "La licencia de macOS de Apple solo permite ejecutarlo en hardware de la marca Apple. Ejecutarlo en un PC, aunque sea en una VM, incumple ese acuerdo: es un uso no autorizado por Apple, no un hueco legal."
  - "El instalador y los programas no están firmados: SmartScreen y algunos antivirus los marcan como desconocidos. Descárgalo solo desde las Releases del repositorio y comprueba el SHA-256 publicado."
  - "Proyecto de una cuenta personal, creado el 2 de diciembre de 2026, que publica versiones casi a diario. El instalador lleva binarios precompilados (QEMU parcheado, OpenCore, renderizador de GPU) que la CI del repositorio no construye: estás confiando en el autor."
  - "Usar servicios de Apple (App Store, iCloud, Apple ID) desde una VM que se hace pasar por un Mac puede tener consecuencias para tu cuenta. El propio README no garantiza que los servicios en línea funcionen."
  - "La ruta experimental a macOS 27 usa Liberator, de un tercero, con licencia PolyForm Noncommercial 1.0.0: no admite uso comercial."
updatedAt: 2026-12-10
---

## En pocas palabras

[WSM](https://github.com/mxhm11cr/WSM) (Windows Subsystem for macOS) quiere hacer con macOS lo que [WSL](/terminal/terminal/terminal-wsl) hace con Linux: que sus aplicaciones aparezcan en el escritorio de Windows como ventanas propias, con icono en la barra de tareas, accesos directos y portapapeles compartido, sin trabajar dentro de un escritorio virtual aparte.

Por debajo no hay magia: es una **máquina virtual** de macOS Tahoe (26) gestionada en segundo plano. Las demos del README muestran Xcode, el simulador de iOS, Safari, la Mac App Store, GarageBand y, en una captura de la comunidad, Logic Pro.

Lo publica un desarrollador individual (cuenta `mxhm11cr`), está escrito en C++20 y ha superado las 6.900 estrellas en poco más de una semana.

## Qué problema resuelve

Para usar software que solo existe en macOS, como Xcode o el simulador de iOS, hace falta un Mac. Las alternativas de siempre en un PC eran instalar macOS a mano en una VM (la escena "Hackintosh") con mucha configuración, o alquilar un Mac en la nube. WSM empaqueta ese proceso en un asistente y añade la integración de ventanas.

## Conceptos previos

- **Máquina virtual (VM)**: un ordenador simulado que ejecuta otro sistema operativo completo sobre el tuyo. Ver [contenedores frente a VM](/devops/docker-conceptos/docker-contenedores-vs-vms).
- **QEMU**: emulador y virtualizador de código abierto. En Windows usa **WHPX** (Windows Hypervisor Platform) para acelerar la CPU por hardware.
- **OpenCore**: cargador de arranque que hace que macOS arranque en hardware que no es de Apple, presentándole la máquina como si fuera un Mac.

## Cómo funciona

```text
Escritorio de Windows y WSM Manager
        ↓
Servicio del host y compositor de ventanas
        ↓
macOS virtualizado y servicios del invitado
        ↓
Aplicaciones de macOS
```

- **Runtime**: QEMU con parches propios para WHPX, latencia de pantalla y teclado, más OpenCore y EDK2 como firmware.
- **Gráficos**: una GPU virtual (reims-vgpu) expone Metal dentro de macOS y lo traduce a Vulkan en el host. Si el driver no cumple Vulkan 1.3, cae a una gráfica compatible sin aceleración.
- **Ventanas**: un servicio en el host sigue las ventanas de macOS y retransmite su contenido y la entrada a ventanas de Windows independientes (unos 60 fps según las mediciones del autor).
- **Integración**: un agente dentro de macOS gestiona apps, portapapeles y las unidades de Windows, que aparecen en `~/Windows`.

## Instalación

Requisitos según el README:

- Windows 10 21H2+ o Windows 11 en x64; Windows 11 en ARM64 usa el mismo instalador.
- Virtualización activada en la BIOS/UEFI y **Windows Hypervisor Platform** activo.
- 6 GB de RAM como mínimo, GPU compatible con Vulkan, SSD recomendado y conexión a internet.

| Uso                      | RAM del PC | RAM para macOS | vCPU         |
| ------------------------ | ---------- | -------------- | ------------ |
| Xcode sin simulador      | 8 GB       | ~4 GB          | Según carga  |
| Simulador de iOS         | 16 GB      | 8 GB o más     | 6 o más      |

Pasos:

1. Descarga `WSM-Setup-0.2.7.exe` desde las [Releases](https://github.com/mxhm11cr/WSM/releases) y comprueba su hash.
2. Ejecuta el instalador. Se instala por usuario en `%LOCALAPPDATA%\Programs\WSM`, sin servicios de Windows, tareas programadas ni drivers, y solo escribe en `HKCU`.
3. Abre WSM y sigue el asistente, que descarga macOS de Apple (`swscan.apple.com`) y OpenCore de GitHub.
4. Añade una app desde la biblioteca o abre un `.dmg`, `.pkg` o `.app` desde el Explorador.

El usuario de macOS es `wsm`, con una contraseña aleatoria que puedes ver y cambiar en **Settings > Runtime password**.

## Cuándo conviene y cuándo no

Conviene para **probar** el flujo de Xcode y el simulador de iOS, o una app concreta de Mac, cuando no tienes un Mac a mano y aceptas los riesgos de abajo.

No conviene para trabajo profesional ni para publicar en la App Store: el uso incumple la licencia de Apple, la compatibilidad varía según la app y el hardware, y el proyecto tiene días de vida. En Windows on ARM la CPU se emula por software (QEMU TCG) y todo va varias veces más lento.

## Alternativas

| Opción                           | Diferencia                                                                 |
| -------------------------------- | -------------------------------------------------------------------------- |
| Un Mac (físico o de segunda mano) | La única vía que cumple la licencia de Apple; todo funciona               |
| Mac en la nube (alquiler)         | Hardware Apple real a cambio de una cuota y latencia de red                |
| [xtool](/findings/hallazgos-codigo/xtool) | Compila e instala apps de iOS desde Linux o WSL sin macOS; sin simulador |
| VM de macOS montada a mano        | Mismas bases (QEMU + OpenCore), sin integración de ventanas               |

## Límites y precauciones

- **Legal.** El acuerdo de licencia de macOS limita su instalación a ordenadores de la marca Apple. WSM no distribuye macOS, pero eso no cambia lo que tú haces al ejecutarlo en un PC. El README aclara que es un proyecto independiente, sin relación con Apple ni con Microsoft.
- **Confianza en el binario.** El código está publicado (Apache-2.0) y se puede compilar con Visual Studio 2022 y CMake, pero el paquete final incluye binarios del runtime y firmware preparados aparte; la CI no demuestra que la instalación real de macOS funcione.
- **Seguridad del invitado.** El host habla con la VM por SSH con una clave propia guardada en `%LOCALAPPDATA%\WSM`. Las unidades de Windows quedan accesibles desde macOS, así que lo que corra dentro de la VM puede leer tus archivos.
- **Hardware.** Las rutas para AMD y ARM64 se probaron en un PC Intel; las GPU integradas antiguas y algunas AMD necesitan ajustes o pierden la aceleración.
- **macOS 27.** Es experimental: necesita unos 100 GB libres, puede tardar varias horas y solo se ha probado de principio a fin en un PC con NVIDIA.
- **Desinstalación.** El desinstalador pregunta si borrar también el runtime de macOS; una desinstalación silenciosa lo conserva. Windows Hypervisor Platform se queda activado.

## Fuentes

- [Repositorio mxhm11cr/WSM y README](https://github.com/mxhm11cr/WSM)
- [Releases](https://github.com/mxhm11cr/WSM/releases)
- [Política de seguridad](https://github.com/mxhm11cr/WSM/blob/main/SECURITY.md)
- [Liberator (macOS 27 en PC)](https://github.com/nullmoth/liberator)
- [Acuerdos de licencia de software de Apple](https://www.apple.com/legal/sla/)
