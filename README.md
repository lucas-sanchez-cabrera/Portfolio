# Portfolio - Lucas Sánchez Cabrera

Portfolio personal desarrollado con Astro para mostrar perfil profesional, experiencia y proyectos.

## Tecnologías

- Astro
- HTML + CSS
- JavaScript (en componentes Astro)

## Secciones de la web

- Inicio
- Sobre mí
- Experiencia
- Proyectos
- Contacto
- Botones sociales (GitHub, LinkedIn y descarga de CV)

## Estructura del proyecto

```text
/
├── public/
│   ├── favicon.svg
│   ├── foto-lucas.jpg
│   └── Lucas-Sanchez-Cabrera-CV.pdf
├── src/
│   ├── components/
│   │   ├── About.astro
│   │   ├── Contact.astro
│   │   ├── Experience.astro
│   │   ├── Hero.astro
│   │   ├── Projects.astro
│   │   └── SiteHeader.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
└── package.json
```

## Comandos

Ejecuta estos comandos desde la raíz del proyecto:

- `npm install` - Instala dependencias.
- `npm run dev` - Inicia el servidor de desarrollo en `http://localhost:4321`.
- `npm run build` - Genera el build de producción en `dist/`.
- `npm run preview` - Previsualiza localmente el build de producción.

## Personalización rápida

- Foto: reemplaza `public/foto-lucas.jpg`.
- CV: reemplaza `public/Lucas-Sanchez-Cabrera-CV.pdf`.
- Textos: edita los componentes de `src/components/`.
- Colores globales: edita variables en `src/styles/global.css`.

## Autor

Lucas Sánchez Cabrera  
Programador Full-Stack
