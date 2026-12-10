---
title: "Button Sounds — sonidos de clic para botones e interruptores"
description: "Colección gratuita de Josh W. Comeau con más de 50 sonidos de clic y de interruptor grabados con varias muestras cada uno; se usa como paquete de npm (JavaScript y React) o como archivos MP3 y WAV, con licencia MIT."
tags: [sonido, audio, microinteracciones, ui, react, javascript, npm, gratis, mit]
draft: false
resourceCategory: animations
official: true
website: https://buttons.joshwcomeau.com/
github: https://github.com/joshwcomeau/button-sounds
technologies:
  - resources/animations/animista
  - accessibility/a11y-contenido/accessibility-contenido-multimedia
note: "Licencia MIT, también para los archivos de audio. El paquete de npm se llama button-sounds y por defecto carga los MP3 desde el CDN de jsDelivr."
warnings:
  - "Los navegadores bloquean o limitan el audio según sus propias heurísticas de autoplay: el sonido puede no reproducirse siempre, así que no lo uses para transmitir información importante."
updatedAt: 2026-12-10
---

**Button Sounds** es una colección de **más de 50 sonidos** de clics y conmutadores (toggles) para interfaces, creada por **Josh W. Comeau**, autor de los cursos _CSS for JavaScript Developers_ y _The Joy of React_. La web oficial es un "patio de juegos" donde escuchas cada sonido sobre un botón; los archivos se distribuyen en un paquete de npm y en el repositorio.

## En pocas palabras

- **Qué es:** efectos de sonido (SFX) para la respuesta táctil de botones, interruptores y selectores.
- **Lo distinto:** cada sonido trae **entre 4 y 8 pares de muestras** de pulsar y soltar, y en cada clic se elige una al azar. Así no suena robótico cuando se repite.
- **Licencia:** MIT, que permite uso comercial; solo exige conservar el aviso de copyright.

## Qué problema resuelve

La mayoría de los efectos de sonido gratuitos son "one-shots": una sola grabación. Si suena exactamente igual en cada clic, la interfaz se percibe artificial. Según el README, el autor (con formación en ingeniería de audio) grabó docenas de muestras de objetos reales, en la misma sala tratada acústicamente, y se quedó con las mejores de cada uno.

## Formatos

| Formato | Calidad                 | Dónde está                                |
| ------- | ----------------------- | ----------------------------------------- |
| MP3     | 192 kbps, estéreo       | Paquete npm y `package/assets` del repo   |
| WAV     | 48 kHz sin pérdida, estéreo | `package/audio` del repositorio       |

Cada sonido es un único archivo con todas sus muestras ("sprite" de audio): un segundo de silencio y luego, cada segundo, una muestra de pulsar (200 ms) seguida de una de soltar (800 ms). Está pensado para descargar un archivo en lugar de muchos.

## Instalación

```bash
npm install button-sounds
```

El mismo paquete sirve para JavaScript sin framework y para React; las funciones de React solo entran en tu bundle si las importas.

## Uso

Con JavaScript, `wireUp` conecta los eventos de puntero y precarga el sonido (`hi75-soft` es uno de los nombres; la lista está en la web):

```js
import { wireUp } from "button-sounds"

const button = document.querySelector(".my-button")

wireUp(button, "hi75-soft", {
  volume: 0.5,
  pitchVariation: 0.05,
})
```

Con React, el hook equivalente recibe una ref:

```tsx
import { useRef } from "react"
import { useButtonSounds } from "button-sounds/react"

function SaveButton() {
  const buttonRef = useRef(null)
  useButtonSounds(buttonRef, "hi75-soft", { volume: 0.4 })
  return <button ref={buttonRef}>Guardar</button>
}
```

Opciones principales:

| Opción           | Por defecto | Qué hace                                                       |
| ---------------- | ----------- | -------------------------------------------------------------- |
| `volume`         | `0.5`       | Volumen de 0 a 1; el autor recomienda entre 0,25 y 0,5          |
| `pitchVariation` | `0`         | Varía la velocidad de reproducción en cada clic (± el valor)    |
| `lofi`           | `false`     | Efecto retro tipo NES ("bitcrush"), ajustable con `lofiOptions` |

Para más control hay una API de bajo nivel (`load`, `press`, `release` y el hook `useImperativeButtonSounds`).

### Servir los archivos tú mismo

Por defecto, los MP3 se cargan desde jsDelivr. Si necesitas que funcione sin conexión (por ejemplo, en Electron) o servir todo desde tu dominio:

```bash
npx button-sounds copy ./public/sounds/btn
```

```js
import { setPath } from "button-sounds"

setPath("/sounds/btn")
```

`setPath` debe llamarse una vez y antes de `wireUp` o `load`.

## Cuándo conviene y cuándo no

**Conviene** en interfaces donde el tacto importa: juegos, herramientas creativas, portafolios o paneles con interruptores, siempre con volumen bajo.

**No conviene** en formularios largos, aplicaciones de trabajo intensivo o cualquier sitio donde un sonido inesperado moleste. El sonido en la web sigue siendo raro fuera del vídeo y no existe una preferencia del sistema equivalente a `prefers-reduced-motion`.

## Límites y precauciones

- **Da una forma de silenciarlo.** El README recomienda volumen bajo y un botón para desactivar los sonidos del sitio sin silenciar el dispositivo.
- **No es fiable al 100 %.** Los navegadores calculan un índice de interacción con el sitio para decidir si permiten audio; un clic puede quedarse sin sonido.
- **Accesibilidad:** el sonido es un complemento. Cualquier cambio de estado debe verse también en pantalla (ver [contenido multimedia accesible](/accessibility/a11y-contenido/accessibility-contenido-multimedia)).
- **Proyecto reciente:** el repositorio se creó en septiembre de 2026 y ronda las 700 estrellas; la API podría cambiar.

## Fuentes

- [buttons.joshwcomeau.com](https://buttons.joshwcomeau.com/)
- [Repositorio joshwcomeau/button-sounds](https://github.com/joshwcomeau/button-sounds), con su README, `LICENSE` y la carpeta `docs/` (uso en JavaScript, React, archivos de audio y autoalojamiento)
- Paquete `button-sounds` en el registro de npm (versión 1.0.2)
