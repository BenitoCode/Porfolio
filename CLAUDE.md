# Ficha — Portfolio Benito Gallardo

## Proyecto
- Nombre: Portfolio personal (repo BenitoCode/Porfolio)
- Tipo: portfolio personal
- Objetivo: mostrar quién soy, mi trayectoria, formación, proyectos y negocios; incluye blog.

## Tecnologías
- Next.js 16 (App Router, `output: "export"`), React 19, TypeScript 5.9, marked (blog).
- Web estática: sin servidor ni base de datos.
- Despliegue: Netlify (`npm run build` → publica `out/`), Node 24.

## Comandos
- `npm run dev` → http://localhost:3000
- `npm run build` → genera `out/`
- `npm run typecheck` → comprueba tipos (ejecutar antes de cada commit)

## Reglas de este proyecto
- Antes de cambiar contenido, lee README.md: explica dónde va cada cosa.
- El contenido vive en `content/es.ts` y `content/en.ts`: todo cambio en un idioma se replica en el otro.
- No uses funciones que requieran servidor (API routes, SSR dinámico): la web es estática.
- Imágenes en `.webp` y por debajo de 300 KB.
- Datos marcados `POR CONFIRMAR`: no los inventes, pregúntame.
- Git: una rama por cambio y Pull Request a `main`.

## Estado
- Publicado en Netlify. Versión 2.0.
- Rama actual: `main`.
- 2026-12: foto de perfil en el Hero (PR #8). En Proyectos, JT Rent sustituido por SIFT,
  con imágenes de SIFT y Benitek (PR #9).

## Decisiones aprobadas
- 2026-11: web estática con Next.js en Netlify, bilingüe ES/EN, blog en Markdown.
- 2026-12: JT Rent se retira del portfolio; SIFT se muestra como web para cliente, en desarrollo y sin enlace.

## Tareas pendientes
- Actualizar el texto y las tecnologías de Benitek: el portfolio dice «diseño y desarrollo web»,
  pero benitek.es ahora ofrece asistentes con IA. POR CONFIRMAR: descripción de Benito.
- Corregir la vulnerabilidad de seguridad de Next.js que avisa `next build`.
- Añadir el enlace de SIFT cuando tenga dominio.

## Próximo paso
- Definir el nuevo texto de Benitek.
