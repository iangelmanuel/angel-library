---
title: img-auto-parallax
description: Web Component de Anthony Fu que sustituye a `<img>` y da profundidad y parallax a cualquier foto, estimando un mapa de profundidad con un modelo de IA que corre en el propio dispositivo (WebGPU) o usando uno precalculado en el build.
tags: [javascript, typescript, web-components, parallax, webgpu, webgl, onnx, depth-anything, imagenes]
sidebar:
  order: 1
draft: false
resourceCategory: Documentación del paquete
official: true
website: https://img-auto-parallax.vercel.app
github: https://github.com/antfu/img-auto-parallax
technologies:
  - languages/javascript/javascript-web-components
  - packages/react-atropos/atropos
note: "Licencia MIT; el modelo incluido (Depth Anything V2 Small) es Apache-2.0. La estimación en vivo necesita WebGPU y HTTPS; sin ellos, el elemento se muestra como un `<img>` normal. Versión 0.3.3 a diciembre de 2026."
warnings:
  - "El paquete pesa unos 25 MB descomprimido porque incluye los modelos: la primera imagen con estimación en vivo descarga ~19 MB de modelo más ONNX Runtime. En producción, precalcula los mapas de profundidad en el build."
  - "Proyecto creado a finales de noviembre de 2026 y aún en versiones 0.x: fija la versión y revisa los cambios antes de actualizar."
  - "Las imágenes de otro dominio necesitan CORS para poder leer sus píxeles; si no, el elemento queda en estado `error` y muestra la foto plana."
updatedAt: 2026-12-10
---

Un efecto de parallax con profundidad suele exigir preparar a mano varias capas de cada foto. **img-auto-parallax** lo automatiza: es un Web Component (un elemento HTML propio, ver [Web Components](/languages/javascript/javascript-web-components)) que se usa igual que `<img>` y que, a partir de una sola imagen, **estima qué está cerca y qué está lejos** y desplaza cada zona de forma distinta según el puntero, la inclinación del móvil o el scroll.

Lo publica Anthony Fu (Vite, Vitest, UnoCSS), se apoya en la librería [vgpu](https://vgpu.sh) de Vercel y su repositorio supera las 1.000 estrellas.

## Instalación

```bash
npm install img-auto-parallax
```

Registra el elemento y cambia `<img>` por `<img-auto-parallax>`:

```ts
import "img-auto-parallax/define"
```

```html
<img-auto-parallax src="/photo.jpg" alt="Un lago de montaña"></img-auto-parallax>
```

Acepta los atributos habituales de `<img>` (`src`, `srcset`, `sizes`, `alt`, `loading`, `crossorigin`…), así que el cambio es directo.

Sin bundler, existe la build precompilada `img-auto-parallax-cdn`, que incluye vgpu y ONNX Runtime:

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/img-auto-parallax-cdn@0.3/dist/define.mjs"></script>
```

El README del paquete todavía muestra `@0.1`, que en jsDelivr resuelve a la versión 0.1.2; usa el rango de la versión actual.

## Cómo calcula la profundidad

Un **mapa de profundidad** es una imagen en escala de grises del mismo encuadre donde el brillo indica la distancia (en este paquete, claro es cerca). El componente lo obtiene de dos formas:

1. **En el navegador.** Ejecuta un modelo de estimación de profundidad monocular con [ONNX Runtime Web](https://onnxruntime.ai) sobre WebGPU. Nada sale del dispositivo: la foto no se envía a ningún servidor.
2. **Precalculado.** Le pasas un PNG con `src-depth` y no se descarga ni el modelo ni ONNX Runtime.

Con el mapa, unos shaders WGSL desplazan los píxeles según su cercanía, rellenan los huecos que quedan detrás de los objetos y, opcionalmente, añaden desenfoque de profundidad de campo.

Modelos incluidos o disponibles:

| Preset                     | Licencia   | Tamaño | Dónde está                                                |
| -------------------------- | ---------- | ------ | --------------------------------------------------------- |
| `depth-anything` (defecto) | Apache-2.0 | ~19 MB | En el paquete (variante q4f16; ~27 MB desde Hugging Face si la GPU no admite `shader-f16`) |
| `fastdepth`                | MIT        | ~5 MB  | En el paquete; más rápido y más tosco                     |
| `midas`                    | MIT        | ~64 MB | Se descarga bajo demanda desde vgpu.sh                    |

Puedes registrar tu propio modelo ONNX con `registerModel()`.

## Precalcular en el build

Es la opción recomendable para producción: el visitante solo descarga la foto y un PNG pequeño.

```bash
npm install -D img-auto-parallax-build
npx img-auto-parallax-build precompute "public/images/*.jpg"
```

```html
<img-auto-parallax src="/photo.jpg" src-depth="/photo.depth.png"></img-auto-parallax>
```

También hay un plugin de Vite (`depthMaps` desde `img-auto-parallax-build/vite`) y una API para Node 22+.

## Atributos principales

| Atributo     | Para qué                                                                  |
| ------------ | ------------------------------------------------------------------------- |
| `trigger`    | Qué mueve el efecto: `auto` (defecto), `hover`, `gyro`, `scroll`, `manual`; se combinan con espacios |
| `strength`   | Desplazamiento máximo como fracción de la altura (0–0,3; defecto 0,03)    |
| `focus-depth`| Plano que se queda quieto: 0 fondo, 1 primer plano (defecto 0,5)          |
| `renderer`   | `auto`, `webgpu`, `webgl` o `static`                                      |
| `model`      | Preset o nombre registrado                                                |
| `src-depth`  | Mapa de profundidad precalculado                                          |
| `cache-model`, `cache-depth-map` | Guardar modelo y mapas entre visitas (Cache API, IndexedDB o `sessionStorage`); por defecto no se guarda nada |

La lista completa y un playground están en la [documentación](https://img-auto-parallax.vercel.app).

## Requisitos y soporte de navegadores

- **HTTPS.** WebGPU y los eventos de movimiento del dispositivo exigen un contexto seguro (`localhost` vale en desarrollo). Sobre `http://` se pinta un `<img>` normal.
- **WebGPU** para la estimación en vivo, la profundidad de campo y las capas de primer plano y fondo separadas.
- **WebGL** como alternativa, solo si aportas `src-depth`.
- **Giroscopio en iOS.** Safari pide un gesto del usuario antes de dar acceso; tocar la imagen lanza la petición, o puedes llamar a `requestGyroPermission()` desde un clic. En táctiles, `auto` sigue el scroll hasta tener lecturas válidas y respeta `prefers-reduced-motion`.

Si no hay forma de renderizar, el elemento degrada a la foto plana, así que no rompe la página.

## Notas de uso

- Las imágenes fuera de la vista vuelven a ser estáticas y liberan sus recursos de GPU. Aun así, estimar la profundidad de muchas imágenes en el navegador es trabajo pesado en un móvil: otra razón para precalcular.
- La propiedad `state`, reflejada en el atributo `data-state` (`static`, `loading`, `ready`, `unsupported`, `error`), te dice si el efecto está activo o si ha degradado a la foto plana.
- Si registras otra variante de Depth Anything con `registerModel()`, revisa su licencia: según el aviso del repositorio, solo la **Small** es Apache-2.0; Base y Large son CC-BY-NC-4.0 (no comerciales) y por eso no se incluyen.

## Fuentes

- [Documentación y playground](https://img-auto-parallax.vercel.app)
- [Repositorio antfu/img-auto-parallax](https://github.com/antfu/img-auto-parallax)
- [Aviso de licencias de los modelos](https://github.com/antfu/img-auto-parallax/blob/main/packages/img-auto-parallax/models/NOTICE.md)
- [Paquete `img-auto-parallax` en npm](https://www.npmjs.com/package/img-auto-parallax)
