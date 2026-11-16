# Portfolio personal — Astro

Recreación del portfolio personal a partir del archivo de Figma **Portfolio Desktop — 1440**. Está hecho con Astro, HTML y CSS, sin frameworks extra para la interfaz.

## Requisitos

- Node.js **22.23.4 o superior**.
- npm (viene con Node.js).

> El proyecto usa Astro 7.4.13. La versión de Node indicada es necesaria para instalar y ejecutar esa versión de Astro.

## Instalar y ejecutar

Desde esta carpeta, abrí una terminal y ejecutá:

```bash
npm install
npm run dev
```

Después abrí la dirección que aparece en la terminal (normalmente `http://localhost:4321`).

## Compilar para publicar

```bash
npm run build
npm run preview
```

El sitio se genera en `dist/` y se puede publicar como sitio estático.

## Estructura

```text
portfolio-astro/
├── public/
│   └── images/
│       ├── perrubi-logo.svg
│       └── pcity-logo.svg
├── src/
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── .gitignore
├── .nvmrc
├── astro.config.mjs
├── package.json
└── README.md
```

## Dónde editar

- Los textos, proyectos, enlaces y secciones están en `src/pages/index.astro`.
- La paleta, las medidas, la grilla, las tipografías y la adaptación a celular están en `src/styles/global.css`.
- Los logos están en `public/images/`.

## Sobre la fidelidad visual

La estructura, las medidas principales del frame de 1440 px, la paleta, las tipografías, los textos y la disposición de las tarjetas se tomaron del diseño de Figma. Los fondos técnicos vectoriales y los dos logos de proyectos están recreados localmente como aproximaciones, porque los archivos originales de imagen/SVG no se pudieron descargar desde este entorno. Los enlaces de LinkedIn también quedan para revisar y reemplazar por la URL exacta del perfil.

Las fuentes se cargan desde Google Fonts; hace falta conexión a internet para verlas igual que en el diseño.
