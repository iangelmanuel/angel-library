---
title: "AWS Amplify — hosting, PostgreSQL y autenticación con plan gratuito"
description: "Nueva versión de AWS Amplify (re:Invent 2026): hosting de apps web con PostgreSQL serverless, autenticación con Better Auth y una API de datos compatible con PostgREST; plan Basic gratuito con 25 apps, 2 backends, 100 GB de transferencia y 1 millón de peticiones al mes."
tags: [servicios, aws, amplify, hosting, postgresql, autenticacion, serverless, gratis]
sidebar:
  order: 6
draft: false
resourceCategory: servicios
official: true
website: https://aws.amazon.com/amplify/
github: https://github.com/aws-amplifygen3/amplifygen3
technologies:
  - resources/servicios/turso
  - packages/node-better-auth/better-auth
  - database/database-postgresql/postgresql-practico
  - applications/apps-cli/cli-vercel
  - applications/apps-cli/cli-supabase
note: "Los límites de esta página son los de aws.amazon.com/amplify/pricing a diciembre de 2026. El plan Basic de Amplify es gratis, pero necesitas una cuenta de AWS, y el plan gratuito de la cuenta dura como máximo 6 meses."
warnings:
  - "Si la cuenta de AWS está en el plan gratuito (Free plan), AWS la suspende a los 6 meses o al agotar los créditos, y borra los datos si no pasas al plan de pago en 90 días."
  - "Los servicios de AWS que conectes fuera de Amplify (S3, Bedrock, Aurora DSQL) se cobran aparte, aunque estés en el plan Basic."
  - "Un rollback de despliegue no deshace los cambios de base de datos: las migraciones hay que revertirlas a mano."
updatedAt: 2026-12-10
---

**AWS Amplify** es el servicio de Amazon Web Services para publicar aplicaciones web con hosting y backend en un solo sitio. En re:Invent 2026, AWS presentó una **versión reconstruida** (en la CLI y en GitHub se llama `amplifygen3`) que, en lugar de AppSync y DynamoDB como Amplify Gen 2 (que sigue soportado), usa **PostgreSQL serverless**, autenticación con **Better Auth** y una API de datos compatible con **PostgREST**: una propuesta muy parecida a la de Vercel más Supabase, dentro de tu cuenta de AWS.

## Conceptos en dos frases

- **PostgreSQL serverless:** una base PostgreSQL en la que no eliges ni dimensionas servidores. Escala con el tráfico y, sin peticiones, baja a cero y "despierta" en segundos.
- **PostgREST:** una forma de exponer las tablas de PostgreSQL como API REST sin escribir backend. Es lo que usa Supabase, por eso el código existente "funciona con pocos o ningún cambio", según AWS.
- **Row-level security (RLS):** reglas de PostgreSQL que limitan qué filas puede leer o modificar cada usuario. En Amplify, la API de datos ejecuta cada petición como el usuario autenticado y aplica esas reglas.

## Plan gratuito

Según [la página de precios](https://aws.amazon.com/amplify/pricing/), a diciembre de 2026:

| Recurso                                   | Basic (0 USD)              | Pro (20 USD/mes)     | Pro Plus (45 USD/mes) |
| ----------------------------------------- | -------------------------- | -------------------- | --------------------- |
| Apps                                      | 25, con 2 entornos cada una | 5 entornos por app   | 10 entornos por app   |
| Backends                                  | 2                          | Ver precios          | Ver precios           |
| Cómputo de build y renderizado            | 5 vCPU-h y 400 GB-h        | 100 vCPU-h y 1.000 GB-h | 150 vCPU-h y 1.500 GB-h |
| Cómputo de backend                        | 100 BCU-h por backend      | 300 BCU-h compartidas | 600 BCU-h compartidas |
| Almacenamiento de base de datos           | 1 GB por backend           | 10 GB compartidos    | 20 GB compartidos     |
| Transferencia y peticiones CDN            | 100 GB y 1 millón          | 1 TB y 1 millón      | 50 TB y 10 millones   |
| Firewall (AWS WAF) y AWS Shield Standard   | Sí, reglas gestionadas     | 15 reglas propias    | Gestión de bots       |

Lo importante del plan Basic:

- **Nunca factura.** Cuando se agota un límite, ese recurso **se pausa hasta el mes siguiente**: el sitio deja de servirse si gastas la transferencia. AWS avisa al 50 %, 80 % y 100 %.
- **Protección DDoS:** todos los planes incluyen AWS WAF con reglas gestionadas y AWS Shield Standard sin coste extra.
- **La base de datos en reposo no consume cómputo.** Una BCU (unidad de cómputo de backend) mide el tiempo que el backend está despierto: mientras sirve tráfico y hasta 5 minutos después de la última petición, con un mínimo de 0,5 BCU.

### La cuenta de AWS y la tarjeta

El plan de Amplify y el plan de la cuenta de AWS son cosas distintas:

- Según las [preguntas frecuentes del Free Tier](https://aws.amazon.com/free/free-tier-faqs/), **la mayoría de los clientes nuevos no necesitan método de pago para registrarse**, aunque AWS puede pedirlo para verificar la identidad.
- Una cuenta nueva empieza en el **Free plan** de AWS, con hasta 200 USD en créditos (100 al registrarte y hasta 100 más completando actividades). Ese plan dura **como máximo 6 meses** o hasta agotar los créditos, y no se puede extender.
- Para seguir usando la cuenta después, hay que pasar al **Paid plan** de AWS. Amplify Basic sigue sin cobrar, pero la cuenta ya es de pago.

## Cómo empezar

Necesitas la última versión de la AWS CLI v2 (incluye el subcomando `aws amplifygen3`) y Node.js 24 o superior:

```bash
aws login                      # inicia sesión en la CLI desde el navegador
npx create-next-app@latest my-app
cd my-app
aws amplifygen3 local init     # detecta el framework y crea amplify.jsonc
aws amplifygen3 deploy         # despliega en el entorno preview
aws amplifygen3 deploy --env production
```

`local init` solo crea archivos en tu equipo; nada se crea en AWS hasta el primer `deploy`. Los comandos `npm create amplify` y `npx ampx sandbox` son de Amplify Gen 2, no de esta versión. Para borrar la app:

```bash
aws amplifygen3 app delete --app my-app --yes
```

También puedes conectar un repositorio de GitHub o GitLab para desplegar en cada push, o usarlo desde un agente de programación con la skill oficial:

```bash
aws agent-toolkit add-skill --skill-name aws-amplify
```

## Qué incluye

- **Frameworks:** detecta 18. Next.js, Nuxt, Astro y SvelteKit tienen adaptadores para SSR mantenidos por AWS; React, Vue, Angular o Vite estáticos se despliegan sin adaptador.
- **Previews por pull request** y rollback instantáneo a cualquiera de los últimos 50 despliegues.
- **Backend branches:** una copia aislada del backend (base de datos, auth y API) por rama, sin copiar datos de producción.
- **Auth:** email y contraseña, Google, Apple, GitHub, Microsoft y otros proveedores, o un user pool de Amazon Cognito existente.
- **PostgreSQL estándar:** acepta extensiones como pgvector y PostGIS, y ORMs como Prisma o Drizzle pueden conectarse.
- **Dominio propio con HTTPS** en todos los planes.

## Cuándo conviene y cuándo no

**Conviene** si quieres hosting y backend con PostgreSQL en un único servicio, si ya trabajas en AWS o si quieres un plan gratuito que nunca genere una factura sorpresa.

**No conviene** si necesitas suscripciones GraphQL en tiempo real, DynamoDB o Lambda: AWS recomienda seguir en Amplify Gen 2 en esos casos. Tampoco si tu proyecto debe seguir publicado aunque se agote la cuota de transferencia, porque en Basic se pausa. Y es un producto recién lanzado: el plan Enterprise y sus certificaciones (SOC, ISO, PCI DSS, HIPAA, FedRAMP) están "próximamente".

## Alternativas

| Servicio                                        | Enfoque                                                         |
| ----------------------------------------------- | --------------------------------------------------------------- |
| AWS Amplify                                     | Hosting más PostgreSQL, auth y API de datos en tu cuenta de AWS  |
| Vercel ([CLI](/applications/apps-cli/cli-vercel)) | Hosting de frontends y funciones serverless                    |
| Supabase ([CLI](/applications/apps-cli/cli-supabase)) | Backend con PostgreSQL, auth, API PostgREST y almacenamiento   |
| [Turso](/resources/servicios/turso)             | Base de datos SQLite gestionada con plan gratuito amplio         |

## Fuentes

- [AWS Amplify](https://aws.amazon.com/amplify/), [precios](https://aws.amazon.com/amplify/pricing/) y [preguntas frecuentes](https://aws.amazon.com/amplify/faqs/)
- [Tutorial: desplegar un sitio web](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html)
- [Repositorio aws-amplifygen3/amplifygen3](https://github.com/aws-amplifygen3/amplifygen3)
- [Preguntas frecuentes del AWS Free Tier](https://aws.amazon.com/free/free-tier-faqs/)
- [Cobertura del relanzamiento en InfoQ](https://www.infoq.com/news/2026/12/aws-amplify-relaunch-postgres/)
