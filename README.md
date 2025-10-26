# The Weekly Saver - Blog Estático (Edición Retro/Vintage)

Este proyecto es un blog estático de HTML y CSS creado para CatalogueThisWeek.com. Está diseñado para ser ligero, rápido, amigable para el SEO y totalmente responsivo, sin usar JavaScript ni frameworks externos. Esta versión presenta un encantador y amigable tema "Retro / Vintage".

## Resumen del Proyecto

El blog sirve como una plataforma de marketing de contenidos para aportar valor a los usuarios, ofreciendo consejos y estrategias para ahorrar dinero en varios supermercados de todo el mundo. Su objetivo es dirigir tráfico al sitio web principal `cataloguethisweek.com` con un enfoque cálido, casual y nostálgico. Todo el contenido está en español.

### Características

-   **HTML y CSS Puros:** Sin JavaScript para garantizar el máximo rendimiento y compatibilidad.
-   **Tema Retro / Vintage:** Un diseño profesional y con estilo que utiliza una paleta de colores cálidos, tipografía clásica y un diseño que recuerda a publicaciones antiguas.
-   **Diseño Responsivo:** Un diseño "mobile-first" construido con CSS Grid y Flexbox para una experiencia perfecta en todos los dispositivos.
-   **Optimizado para SEO:** Estructura HTML limpia y semántica con meta títulos, descripciones y palabras clave únicos para cada página (todo en español).
-   **Interfaz de Usuario Coherente:** Un diseño consistente, amigable y fácil de usar en todas las páginas.

## Estructura de Archivos

El proyecto sigue una estructura de archivos simple e intuitiva:

```
/
|-- index.html                       # Página de inicio principal
|-- offers.html                      # Subpágina de ofertas por país
|-- about.html                       # Subpágina de información de la empresa
|-- contact.html                     # Subpágina de detalles de contacto
|-- styles.css                       # Hoja de estilo única para todas las páginas
|-- articulo-es-us-shoprite.html     # Ejemplo de página de artículo
|-- articulo-es-uk-asda.html         # Ejemplo de página de artículo
|-- articulo-es-ca-sobeys.html       # Ejemplo de página de artículo
|-- articulo-es-au-iga.html          # Ejemplo de página de artículo
|-- articulo-es-za-spar.html         # Ejemplo de página de artículo
|-- articulo-es-de-penny.html        # Ejemplo de página de artículo
|-- README.md                        # Este archivo de documentación
```

## Cómo Añadir un Nuevo Artículo

1.  **Duplica un archivo de artículo existente:** Copia y pega un archivo HTML de artículo existente (p. ej., `articulo-es-us-shoprite.html`).
2.  **Renombra el nuevo archivo:** Usa un nombre descriptivo y amigable para las URLs (p. ej., `articulo-es-fr-carrefour.html`).
3.  **Actualiza el contenido (en español):**
    -   Cambia el `<title>`, `<meta name="description">` y `<meta name="keywords">` en la sección `<head>`.
    -   Actualiza el encabezado `<h1>` dentro de la sección `.article-header`.
    -   Modifica la fecha de publicación y el enlace de la categoría en el párrafo `.article-meta`.
    -   Reemplaza el contenido del cuerpo del artículo con tu nuevo texto, usando etiquetas semánticas como `<h2>`, `<h3>`, `<p>`, `<ul>`, `<blockquote>`, etc.
    -   Actualiza los enlaces en el widget de "Artículos Relacionados" en la barra lateral (`<aside>`).
4.  **Enlaza al nuevo artículo:** En la página de inicio (`index.html`), añade una nueva tarjeta de artículo con un enlace a tu nuevo archivo.

## Personalización

### Colores y Fuentes

Los colores primarios, las fuentes y otros elementos de diseño están definidos como variables CSS en el selector `:root` al principio de `styles.css`. Puedes cambiar fácilmente la apariencia del sitio modificando estas variables.

```css
:root {
    --primary-color: #d9534f; /* Rojo Apagado */
    --secondary-color: #4a6c6f; /* Azul Verdoso */
    --background-color: #fdf6e3; /* Crema */
    --heading-font: 'Lobster', cursive;
    --body-font: 'Roboto Slab', serif;
    /* ... etc. */
}
```

### Contenido

Todo el contenido está escrito directamente en los archivos HTML. Para cambiar el texto de cualquier página, simplemente abre el archivo `.html` correspondiente y edítalo.
