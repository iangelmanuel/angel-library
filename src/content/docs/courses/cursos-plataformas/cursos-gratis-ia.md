---
title: "10 cursos gratis de IA"
description: "Diez cursos gratuitos para aprender inteligencia artificial, de la teoría clásica de machine learning al uso de LLM: Harvard, Stanford, Anthropic, Google, Hugging Face, Microsoft, MIT, fast.ai, OpenAI y Kaggle, con idioma, duración y certificado verificados."
tags: [cursos, ia, machine-learning, deep-learning, llm, gratis, catalogo]
sidebar:
  order: 11
draft: false
technologies:
  - courses/cursos-plataformas/cs50x-espanol
  - courses/cursos-plataformas/stanford-cs336-language-modeling
  - courses/cursos-plataformas/nvidia-cursos-gratis-ia
  - ai/ai-fundamentos/ai-fundamentals-terminology
note: "Los diez se pueden estudiar gratis, pero solo cuatro tienen versión en español (Anthropic, Google, Hugging Face en parte y Microsoft con traducción automática) y no todos dan certificado. La tabla de abajo lo resume."
warnings:
  - "El curso de Microsoft ejecuta su código contra Azure OpenAI, Microsoft Foundry o la API de OpenAI: estudiar es gratis, pero las llamadas a esos servicios pueden facturarse en tu cuenta."
  - "El curso de OpenAI pide una cuenta de ChatGPT y practicar con una tarea real de tu trabajo: no pegues datos confidenciales de tu empresa o de clientes."
  - "Las condiciones (gratuidad, certificados, idiomas) las fija cada institución y pueden cambiar. Compruébalas en la página oficial antes de invertir semanas en un curso."
updatedAt: 2026-12-10
---

Diez cursos gratuitos para aprender inteligencia artificial, ordenados de forma que puedas elegir por nivel: unos explican la teoría clásica de **machine learning** (modelos que aprenden patrones a partir de datos), otros el **deep learning** (redes neuronales de muchas capas) y otros cómo usar y construir con **LLM** (modelos de lenguaje grandes como Claude o ChatGPT). Si algún término te resulta nuevo, empieza por [Fundamentos y terminología de IA](/ai/ai-fundamentos/ai-fundamentals-terminology).

La lista circuló en redes como «10 cursos gratuitos, varios en español». Se ha comprobado curso por curso contra su página oficial: todos son gratis para estudiar, pero el español y los certificados no son lo que prometía la publicación.

## Resumen

| #   | Curso                                 | Institución  | Español                       | Certificado                               | Duración                  |
| --- | ------------------------------------- | ------------ | ----------------------------- | ----------------------------------------- | ------------------------- |
| 1   | CS50's Introduction to AI with Python | Harvard      | No                            | Gratis (CS50) si apruebas los proyectos   | 7 semanas                 |
| 2   | CS229 Machine Learning                | Stanford     | No                            | No                                        | 20 clases, ~25 h de video |
| 3   | AI Fluency: Marco y fundamentos       | Anthropic    | Sí                            | Insignia tras la evaluación final         | 4 h, 14 lecciones         |
| 4   | Curso intensivo de ML                 | Google       | Sí                            | La página no lo menciona                  | No indicada               |
| 5   | LLM Course                            | Hugging Face | Parcial (7 de 13 capítulos)   | No, según su FAQ                          | 12 capítulos, 6–8 h cada  |
| 6   | Generative AI for Beginners           | Microsoft    | Texto traducido por máquina   | No                                        | 21 lecciones              |
| 7   | Introduction to Deep Learning         | MIT          | No                            | No se menciona para quien lo sigue online | Bootcamp de 5 días        |
| 8   | Practical Deep Learning for Coders    | fast.ai      | No                            | No                                        | 9 lecciones de ~90 min    |
| 9   | AI Foundations                        | OpenAI       | No (la página índice sí)      | Insignia tras la evaluación               | ~70 min                   |
| 10  | Intro to Machine Learning             | Kaggle       | No                            | Sí, con cuenta de Kaggle                  | ~3 h (según reseñas)      |

## Por dónde empezar

- **Sin programar:** Anthropic (3) y OpenAI (9). Enseñan a usar la IA con criterio, no a construirla.
- **Sabes Python y quieres tu primer modelo:** Kaggle (10) y luego Google (4).
- **Quieres la base académica:** Harvard (1) y Stanford (2).
- **Quieres construir con LLM o redes neuronales:** Microsoft (6), Hugging Face (5), fast.ai (8) y MIT (7).

## 1. Harvard: CS50's Introduction to Artificial Intelligence with Python

[cs50.harvard.edu/ai](https://cs50.harvard.edu/ai/) · Imparten Brian Yu y David J. Malan.

Siete semanas, cada una con una clase y un proyecto en Python: búsqueda, conocimiento, incertidumbre, optimización, aprendizaje, redes neuronales y lenguaje. Va desde algoritmos de búsqueda en grafos hasta clasificación, machine learning y modelos de lenguaje grandes.

- **Requisitos:** CS50x o al menos un año de experiencia con Python. Si te falta la base, está [CS50x en español](/courses/cursos-plataformas/cs50x-espanol).
- **Certificado:** si envías todos los proyectos y sacas al menos un 70 % en cada uno, obtienes un **CS50 Certificate gratuito**. El certificado verificado de edX y el profesional son de pago.
- **Idioma:** inglés. Para enviar los proyectos hace falta una cuenta de edX.

## 2. Stanford: CS229 Machine Learning (Andrew Ng)

[see.stanford.edu/Course/CS229](https://see.stanford.edu/Course/CS229) · Stanford Engineering Everywhere (SEE).

El curso clásico de Andrew Ng: aprendizaje supervisado (modelos generativos y discriminativos, redes neuronales, SVM), no supervisado (clustering, reducción de dimensionalidad), teoría del aprendizaje (sesgo y varianza, teoría VC) y aprendizaje por refuerzo.

- **Material:** 20 clases (unas 25 horas) en video descargable, transcripciones en HTML y PDF de cada clase, 12 bloques de apuntes, cuatro tareas con sus soluciones y repasos de álgebra lineal y probabilidad.
- **Requisitos:** programar con soltura, probabilidad básica y álgebra lineal básica.
- **Ojo:** las grabaciones son de la edición de 2007–2008. La teoría sigue vigente, pero las herramientas (Matlab/Octave) y los temas recientes, como los transformers, no aparecen. Para LLM modernos, Stanford tiene [CS336](/courses/cursos-plataformas/stanford-cs336-language-modeling).
- **Sin certificado:** SEE publica el material con licencia Creative Commons, sin inscripción ni evaluación.

## 3. Anthropic: AI Fluency, marco y fundamentos

[academy.claude.com/es/courses/ai-fluency-framework-foundations](https://academy.claude.com/es/courses/ai-fluency-framework-foundations) · Claude Academy.

No enseña a programar IA, sino a **colaborar con ella**. Se organiza en torno al «marco 4D»: **Delegación** (qué encargar a la IA), **Descripción** (cómo pedirlo), **Discernimiento** (cómo evaluar lo que devuelve) y **Diligencia** (responsabilidad sobre el resultado). Incluye un bloque sobre cómo funcionan la IA generativa y los LLM, y otro de técnicas de prompting.

- **Formato:** 14 lecciones, unas 4 horas y un cuestionario.
- **Certificado:** al final hay una evaluación que da una **insignia de finalización**.
- **Idioma:** la página, el temario y los textos están en español. No se ha podido confirmar si los videos están doblados o solo subtitulados.
- **Autoría:** el contenido parte del marco de Rick Dakan y Joseph Feller, adaptado con Anthropic.

## 4. Google: Curso intensivo de aprendizaje automático

[developers.google.com/machine-learning/crash-course](https://developers.google.com/machine-learning/crash-course?hl=es-419) · Google for Developers.

Versión renovada del clásico *Machine Learning Crash Course*: videos animados, visualizaciones interactivas y ejercicios. Cubre regresión lineal y logística, clasificación, datos numéricos y categóricos, sobreajuste, redes neuronales, embeddings, una introducción a los LLM, sistemas de ML en producción, AutoML y equidad (*fairness*).

- **Idioma:** tiene versión en español latinoamericano (`?hl=es-419`).
- **Requisitos:** saber programar; los ejercicios están en Python, aunque Google indica que un programador con experiencia puede seguirlos sin haberlo usado.
- **Duración y certificado:** la página no los indica.

## 5. Hugging Face: LLM Course

[huggingface.co/learn/llm-course/es](https://huggingface.co/learn/llm-course/es/chapter1/1) · Hugging Face.

Enseña a trabajar con modelos de lenguaje usando las librerías de Hugging Face: `transformers`, `datasets`, `tokenizers` y `accelerate`, además del Hub, su repositorio de modelos. Los capítulos 1–4 introducen los transformers; del 5 al 8 cubren datasets, tokenizadores y tareas clásicas de procesamiento de lenguaje; el 9 enseña a publicar demos, y del 10 al 12 tratan fine-tuning, curación de datos y modelos de razonamiento.

- **Español parcial:** solo están traducidos los capítulos 0, 1, 2, 3, 5, 6 y 8 y el glosario. La parte de LLM avanzados (10–12) solo existe en inglés.
- **Requisitos:** buen nivel de Python y, según el propio curso, haber hecho antes una introducción al deep learning, como la de fast.ai (curso 8).
- **Duración:** cada capítulo está pensado para una semana, con 6–8 horas de trabajo.
- **Certificado:** la FAQ dice que el curso no tiene certificación por ahora, aunque el índice en inglés incluye un examen al final del capítulo 1. Es gratuito y sin anuncios.

## 6. Microsoft: Generative AI for Beginners

[github.com/microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) · Microsoft Cloud Advocates. ~125k estrellas, licencia MIT.

21 lecciones en un repositorio de GitHub (va por la versión 3). Las de tipo *Learn* explican un concepto y las de tipo *Build* lo implementan con código en Python y TypeScript: prompting, apps de chat, búsqueda con embeddings, generación de imágenes, function calling, RAG, modelos abiertos, agentes (con Python o .NET), fine-tuning y seguridad.

- **Idioma:** hay carpeta en español (`translations/es`), pero la genera la herramienta de traducción automática Co-op Translator, y los videos de cada lección están en inglés.
- **Requisitos:** conocimientos básicos de Python o TypeScript y acceso a Azure OpenAI, Microsoft Foundry o la API de OpenAI para ejecutar los ejemplos.
- **Consejo:** las más de 50 traducciones inflan el repositorio. El README explica cómo clonarlo sin ellas con `git sparse-checkout`.

## 7. MIT: Introduction to Deep Learning (6.S191)

[introtodeeplearning.com](https://introtodeeplearning.com/) · MIT.

Un bootcamp intensivo que MIT imparte cada enero y luego publica entero: clases de deep learning, visión por computador, modelos generativos, aprendizaje por refuerzo y LLM, más laboratorios de software (generación de música, detección facial y fine-tuning de un LLM).

- **Edición actual:** la de 2027 se imparte del 4 al 8 de enero de 2027. Hasta que se publiquen sus videos («coming soon»), las ediciones anteriores siguen en `introtodeeplearning.com/2026/` y en su canal de YouTube.
- **Requisitos:** derivadas, regla de la cadena y multiplicación de matrices. Python ayuda, pero no es imprescindible.
- **Licencia:** diapositivas, laboratorios y código bajo licencia MIT; si los reutilizas para enseñar, hay que citar la fuente en cada diapositiva.

## 8. fast.ai: Practical Deep Learning for Coders

[course.fast.ai](https://course.fast.ai/) · Jeremy Howard.

Enfoque práctico, primero el código y luego la teoría. La parte 1 (grabada en 2022 en la Universidad de Queensland) enseña a entrenar y desplegar modelos de visión, texto, datos tabulares y recomendación con PyTorch, fastai y Hugging Face. La parte 2, de más de 30 horas, construye desde cero hasta Stable Diffusion.

- **Formato:** 9 lecciones de unos 90 minutos en la parte 1, basadas en un libro que también se puede leer gratis en línea.
- **Requisitos:** experiencia programando. No hace falta hardware especial (enseña a usar recursos gratuitos) ni matemáticas universitarias.
- **Idioma:** inglés. Sin certificado.

## 9. OpenAI Academy: AI Foundations

[academy.openai.com/public/courses/ai-foundations-juzjs](https://academy.openai.com/public/courses/ai-foundations-juzjs) · OpenAI.

Curso introductorio para quien empieza con la IA en el trabajo: qué son los LLM y ChatGPT, cómo dar instrucciones claras y contexto, cómo revisar las respuestas y cómo usar la IA de forma responsable. Practicas sobre una tarea real que haces a menudo.

- **Formato:** unos 70 minutos, a tu ritmo y sin conocimientos técnicos.
- **Requisitos:** una cuenta de ChatGPT.
- **Certificado:** insignia de OpenAI Academy si completas el curso y apruebas la evaluación.
- **Idioma:** la página índice [openai.com/es-ES/academy/ai-fundamentals](https://openai.com/es-ES/academy/ai-fundamentals/) está en español, pero el curso vive en `academy.openai.com`, que hoy ofrece inglés, japonés, coreano y francés. En español no está.

## 10. Kaggle: Intro to Machine Learning

[kaggle.com/learn/intro-to-machine-learning](https://www.kaggle.com/learn/intro-to-machine-learning) · Kaggle (Google).

Microcurso práctico: cada lección presenta una idea y en seguida la aplicas en un notebook con datos reales. Recorre cómo funcionan los modelos, exploración de datos, tu primer modelo, validación, sobreajuste y subajuste, y random forests.

- **Requisitos:** Python básico (Kaggle tiene su propio microcurso de Python).
- **Duración y certificado:** según varias reseñas, son unas 3 horas y al completar los ejercicios recibes un certificado si tienes cuenta. La página de Kaggle se carga con JavaScript y no se ha podido leer directamente.
- **Idioma:** inglés.

## Fuentes

- [CS50 AI](https://cs50.harvard.edu/ai/) y su [página de certificado](https://cs50.harvard.edu/ai/certificate/)
- [CS229 en Stanford Engineering Everywhere](https://see.stanford.edu/Course/CS229)
- [AI Fluency en Claude Academy (español)](https://academy.claude.com/es/courses/ai-fluency-framework-foundations)
- [Curso intensivo de ML de Google](https://developers.google.com/machine-learning/crash-course?hl=es-419) y sus [requisitos previos](https://developers.google.com/machine-learning/crash-course/prereqs-and-prework?hl=es-419)
- [LLM Course de Hugging Face](https://huggingface.co/learn/llm-course/chapter1/1) y su [versión en español](https://huggingface.co/learn/llm-course/es/chapter1/1)
- [README de Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners)
- [MIT 6.S191](https://introtodeeplearning.com/)
- [Practical Deep Learning for Coders](https://course.fast.ai/)
- [OpenAI Academy: AI Foundations](https://academy.openai.com/public/courses/ai-foundations-juzjs) y la [página en español](https://openai.com/es-ES/academy/ai-fundamentals/)
- [Kaggle: Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning)
