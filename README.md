# Portafolio — Fernando Morales

Sitio hecho con [Astro](https://astro.build). Construido a partir de tu CV.

## Cómo correrlo en tu computadora

1. Instala las dependencias (solo la primera vez):
   ```bash
   npm install
   ```
2. Levanta el servidor de desarrollo:
   ```bash
   npm run dev
   ```
3. Abre `http://localhost:4321` en tu navegador. Los cambios que hagas en los archivos se reflejan al instante.

## Estructura del proyecto

```
src/
├── layouts/
│   └── Layout.astro       ← <head>, fuentes, wrapper de todas las páginas
├── components/
│   ├── Header.astro        ← barra de navegación
│   ├── StatusPanel.astro   ← el widget de métricas en el hero
│   ├── ChangelogEntry.astro← cada bloque de experiencia laboral
│   └── CaseStudyCard.astro ← cada tarjeta de proyecto
├── pages/
│   └── index.astro         ← la página principal (aquí se arma todo)
└── styles/
    └── global.css           ← toda la paleta de colores y tipografía
```

## Qué puedes personalizar tú mismo

- **Colores**: cambia las variables al inicio de `src/styles/global.css` (busca `:root`).
- **Textos del hero, métricas, experiencia y proyectos**: todo está en `src/pages/index.astro`,
  en los arreglos `metrics`, `skillGroups` y dentro de cada `<ChangelogEntry>` / `<CaseStudyCard>`.
- **Agregar un proyecto personal con repo público**: cuando tengas uno, agrega otra
  `<CaseStudyCard>` en `index.astro` y ponle `privateCode={false}`, o crea una versión
  con botón a GitHub/demo si quieres — el componente está en
  `src/components/CaseStudyCard.astro`.

## Cómo publicarlo (gratis)

**Opción recomendada: Vercel**
1. Crea un repo en GitHub y sube este proyecto (sin la carpeta `node_modules`, ya está
   ignorada en `.gitignore`).
2. Entra a [vercel.com](https://vercel.com), conecta tu cuenta de GitHub e importa el repo.
3. Vercel detecta Astro automáticamente. Dale "Deploy" y listo — cada `git push` vuelve a
   publicar el sitio solo.

**Alternativa: Netlify** — mismo flujo, en [netlify.com](https://netlify.com).

**Alternativa: GitHub Pages** — necesitas ajustar `site` y `base` en `astro.config.mjs`;
avísame si quieres que te configure esta opción en vez de Vercel/Netlify.

## Dominio propio (opcional)

Cualquiera de las plataformas de arriba te deja conectar un dominio propio
(ej. `fernandomorales.dev`) gratis, comprándolo en un registrador como Namecheap o Google
Domains y apuntando los DNS según las instrucciones de Vercel/Netlify.
