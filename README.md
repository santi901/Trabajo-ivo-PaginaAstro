# Yellimo Seguros — Sitio Web

Sitio web estatico para **Yellimo Seguros**, la rama de produccion de seguros del Estudio Yellimo & Asociados, a cargo de la Dra. Mariana Yellimo.

Este proyecto fue desarrollado como trabajo practico universitario.

## Descripcion del proyecto

El sitio presenta los servicios de produccion de seguros del estudio: informacion institucional, detalle de coberturas disponibles y datos de contacto. Esta pensado como un sitio independiente del area contable del estudio.

### Paginas

- **Inicio:** presentacion general con resumen de servicios y bloque de confianza.
- **Quienes somos:** informacion sobre el estudio, su filosofia y trayectoria profesional.
- **Coberturas:** detalle de las 5 ramas de seguros (automotores, vida, comercios, consorcios, ART) con un componente acordeon interactivo.
- **Contacto:** direccion, profesional a cargo, correo electronico y horario de atencion.

## Herramientas usadas

- **Astro** (v6) — framework para sitios estaticos.
- **TypeScript** — tipado estricto configurado en el proyecto.
- **CSS vanilla** — estilos globales con variables CSS y estilos por componente con `<style>` scoped de Astro.
- **JavaScript vanilla** — comportamiento del acordeon (eventos `click` y manipulacion del DOM).
- **HTML semantico** — uso de etiquetas `<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`.

No se utilizaron librerias CSS externas ni frameworks de JavaScript adicionales.

## Estructura del proyecto

```
yellimo-seguros/
├── public/
│   ├── favicon.ico
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Accordion.astro    # Acordeon con JS vanilla
│   │   ├── Footer.astro       # Footer con datos de contacto
│   │   └── Navbar.astro       # Navbar con links de navegacion
│   ├── layouts/
│   │   └── Layout.astro       # Layout base (head, navbar, main, footer)
│   ├── pages/
│   │   ├── index.astro        # Pagina de inicio
│   │   ├── quienes-somos.astro
│   │   ├── coberturas.astro
│   │   └── contacto.astro
│   └── styles/
│       └── global.css         # Variables CSS y reset global
├── astro.config.mjs
├── tsconfig.json
└── package.json
```

## Como ejecutar el proyecto

### Requisitos previos

- Node.js v22.12.0 o superior
- npm

### Instalacion

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd yellimo-seguros

# Instalar dependencias
npm install
```

### Servidor de desarrollo

```bash
npm run dev
```

El sitio se levanta en `http://localhost:4321`.

### Build de produccion

```bash
npm run build
```

Los archivos generados quedan en la carpeta `dist/`.

## Comportamiento JavaScript

El requisito de JavaScript se cumple con el componente acordeon en la pagina de coberturas: cada cobertura se puede expandir o colapsar haciendo click. Usa `addEventListener('click')` para escuchar eventos y manipula el DOM con `setAttribute` y la propiedad `hidden`. Solo permite un panel abierto a la vez.
