---
title: "Algo Lab — estructuras de datos y algoritmos paso a paso"
description: "Curso web gratuito de 86 lecciones cortas sobre estructuras de datos y algoritmos, cada una con un diagrama isométrico que se mueve paso a paso; interfaz en inglés con traducción al español y otros idiomas."
tags: [algoritmos, estructuras-de-datos, grafos, programacion-dinamica, big-o, visualizacion, gratis, entrevistas]
sidebar:
  order: 3
draft: false
resourceCategory: learning
url: https://byte-sized-algorithms.vercel.app/
technologies:
  - resources/learning/algorithms-jeff-erickson
  - findings/hallazgos-codigo/javascript-algorithms-trekhleb
note: "El sitio está escrito en inglés y ofrece traducción al español desde el selector de idioma. Las secciones de práctica, retos, chuletas y progreso aparecen como «próximamente»."
updatedAt: 2026-12-10
---

**Algo Lab** (publicado en `byte-sized-algorithms.vercel.app`) es un curso web gratuito de estructuras de datos y algoritmos dividido en **86 lecciones cortas**. Cada lección es un recorrido paso a paso: avanzas y un diagrama isométrico (una vista 3D en perspectiva) muestra cómo cambian la memoria, los punteros o los nodos en cada operación. Según los metadatos del sitio, el autor es [Dilum Sanjaya](https://x.com/DilumSanjaya).

## En pocas palabras

- **Qué es:** lecciones breves con animación sincronizada con el texto y pseudocódigo, no un libro ni un juez de problemas.
- **Para quién:** quien empieza con algoritmos y necesita ver qué pasa por dentro, y quien repasa para entrevistas técnicas.
- **Coste y cuenta:** gratis y sin registro. El progreso (lecciones completadas, recientes, tema e idioma) se guarda en el `localStorage` del navegador, así que no se sincroniza entre dispositivos.

## Qué problema resuelve

Los algoritmos se suelen explicar con texto y una figura estática, y el lector tiene que imaginar los pasos intermedios. En Algo Lab cada paso del pseudocódigo se corresponde con un cambio visible en el diagrama: un puntero que se mueve, un nodo que se reordena o una tabla hash que se redimensiona. Eso ayuda sobre todo con estructuras que se entienden mal en papel, como montículos (heaps), árboles balanceados o la búsqueda en grafos.

## Temario

El curso tiene **14 capítulos** agrupados en tres bloques:

| Bloque      | Capítulo                 | Lecciones | Ejemplos                                                    |
| ----------- | ------------------------ | --------: | ----------------------------------------------------------- |
| Fundamentos | Foundations              |         4 | Notación Big-O, memoria y punteros, recursión, divide y vencerás |
| Fundamentos | Arrays & Strings         |        10 | Dos punteros, ventana deslizante, sumas prefijas, KMP       |
| Fundamentos | Linked Lists             |         6 | Listas simples y dobles, punteros rápido y lento, caché LRU |
| Fundamentos | Stacks & Queues          |         7 | Paréntesis balanceados, buffer circular, pila monótona      |
| Estructuras | Hashing                  |         5 | Colisiones, redimensionado, filtros de Bloom                |
| Estructuras | Trees                    |         8 | Recorridos, BST, árboles balanceados, tries, segment trees  |
| Estructuras | Heaps                    |         6 | Colas de prioridad, top-K, mediana de un flujo, heap sort   |
| Estructuras | Graphs                   |        13 | BFS, DFS, orden topológico, Bellman-Ford, Union-Find, Prim  |
| Técnicas    | Sorting & Searching      |         8 | Búsqueda binaria, merge sort, quicksort, radix sort         |
| Técnicas    | Greedy Algorithms        |         3 | Planificación de intervalos, Huffman, cuándo falla greedy   |
| Técnicas    | Backtracking             |         4 | Subconjuntos, permutaciones, N reinas, laberintos           |
| Técnicas    | Dynamic Programming      |         8 | Memoización, tabulación, mochila, distancia de edición      |
| Técnicas    | Bit Manipulation         |         3 | Máscaras, trucos con bits, bitsets                          |
| Técnicas    | Hard Problems            |         1 | P vs NP                                                     |

Dos conceptos que aparecen desde el principio:

- **Notación Big-O:** describe cómo crece el tiempo o la memoria de un algoritmo cuando crece la entrada. `O(n)` significa que el trabajo crece en proporción al tamaño de los datos.
- **Programación dinámica:** resolver un problema guardando los resultados de subproblemas que se repiten, para no calcularlos dos veces.

## Cómo aprovecharlo

1. Sigue el orden de los bloques si empiezas de cero: los capítulos de estructuras dan por sabidos los punteros y la recursión.
2. Avanza paso a paso sin saltarte la animación. El valor del recurso está en predecir el siguiente estado antes de verlo.
3. Después de cada lección, implementa la estructura en tu lenguaje. El sitio usa pseudocódigo, no código ejecutable, y aún no tiene ejercicios propios.
4. Para practicar, combínalo con un juez de problemas o con implementaciones de referencia como [javascript-algorithms](/findings/hallazgos-codigo/javascript-algorithms-trekhleb).

## Cuándo conviene y cuándo no

**Conviene** si te cuesta visualizar qué hace un algoritmo, si preparas entrevistas y quieres repasar patrones (dos punteros, ventana deslizante, monotonic stack) o si buscas lecciones de pocos minutos.

**No conviene** como única fuente si necesitas demostraciones formales o análisis riguroso de complejidad. Para eso, un libro universitario como [Algorithms, de Jeff Erickson](/resources/learning/algorithms-jeff-erickson) cubre la teoría con mucho más detalle.

## Límites y precauciones

- **Idioma:** el contenido original está en inglés. La traducción al español existe, pero conviene comparar con el original si una frase técnica resulta confusa.
- **Sin práctica todavía:** las pestañas Practice, Cheatsheets, Challenges y Progress muestran «coming soon». Hoy es un recurso de lectura y visualización.
- **Sin repositorio ni licencia a la vista:** el sitio no enlaza código fuente ni indica licencia, así que no hay un canal claro para reportar errores ni permiso explícito para reutilizar el contenido.
- **Progreso local:** borrar los datos del navegador borra las lecciones marcadas como completadas.

## Fuentes

- [byte-sized-algorithms.vercel.app](https://byte-sized-algorithms.vercel.app/) (temario, metadatos e idiomas revisados en la propia aplicación)
- [Perfil del autor en X](https://x.com/DilumSanjaya)
