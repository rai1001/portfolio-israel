# Portfolio — Israel Méndez Vázquez

Portfolio personal estático. Reconversión profesional de chef (27 años) a Data Analytics + SaaS Operations.

## Stack

- [Astro 5](https://astro.build) — SSG, cero JS cliente
- CSS puro — sin framework
- Tipografía: IBM Plex Serif (títulos) + Inter (texto) + JetBrains Mono (mono) vía Google Fonts
- Deploy: Vercel

## Desarrollo

```bash
pnpm install
pnpm dev        # http://localhost:4321
pnpm build      # genera /dist
pnpm preview    # sirve /dist local
```

## Deploy en Vercel

Configuración automática al conectar el repo. Sin variables de entorno. Build command `pnpm build`, output `dist/`.

## Contenido

El contenido (certificaciones, proyectos, objetivos) vive directamente en `src/pages/index.astro` como arrays TS al principio del frontmatter. Editar ahí cuando haya actualizaciones (p. ej. progreso Google Data Analytics, nuevas certificaciones).

## Licencia

Código MIT. Contenido © Israel Méndez Vázquez.
