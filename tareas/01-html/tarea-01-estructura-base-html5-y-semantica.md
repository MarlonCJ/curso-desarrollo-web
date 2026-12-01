# Tarea 01 (HTML5): Estructura Base y Semántica del Sitio Público del CMS

- **Módulo:** `01-html`
- **Clase base:** `aprendizaje/01-html/clase-01-estructura-base-html5-y-semantica.md`
- **Archivo a crear en el CMS:** `cms/index.html`

---

## Objetivo en el CMS
Construir el esqueleto HTML5 semántico de la **página de inicio pública** de **Núcleo CMS**. Esta misma estructura será la base visual en CSS y, más adelante, la plantilla dinámica alimentada desde PHP y MySQL.

---

## Contenido Textual Suministrado (Brief del Cliente)

Usa exactamente estos textos para construir la página (no tienes que inventar contenido):

### Metadatos (`<head>`)
- **Título de la pestaña (`<title>`):** `Núcleo CMS | Publicaciones y Arquitectura Web`
- **Descripción SEO (`meta description`):** `Núcleo CMS es un sistema de gestión de contenidos moderno enfocado en rendimiento, accesibilidad y seguridad web.`

### Cabecera global (`<header>`)
- **Nombre de la marca (enlace a `index.html`):** `Núcleo CMS`
- **Navegación principal (`<nav aria-label="Navegación principal">`):**
  1. `Inicio` (`index.html`)
  2. `Artículos` (`#articulos`)
  3. `Categorías` (`#categorias`)
  4. `Panel Admin` (`admin/index.html`)

### Contenido principal (`<main>`)
- **Encabezado principal (`<h1>`):** `Publicaciones recientes`

#### Sección de artículos (`<section id="articulos">`)
- **Encabezado de sección (`<h2>`):** `Últimos artículos`

**Artículo 1 (`<article>`):**
- **Título (`<h3>`):** `Por qué la semántica HTML5 es la base de un CMS escalable`
- **Resumen (`<p>`):** `Una estructura semántica clara mejora el posicionamiento en buscadores, facilita la navegación con lectores de pantalla y reduce la deuda técnica del equipo de desarrollo.`
- **Enlace:** `Leer más` (destino temporal: `#articulo-1`)

**Artículo 2 (`<article>`):**
- **Título (`<h3>`):** `Arquitectura limpia: separando estructura, estilos y lógica`
- **Resumen (`<p>`):** `Mantener HTML enfocado en el significado, CSS en la presentación y JavaScript en la interactividad permite evolucionar un sistema de contenidos sin romper vistas existentes.`
- **Enlace:** `Leer más` (destino temporal: `#articulo-2`)

**Artículo 3 (`<article>`):**
- **Título (`<h3>`):** `Seguridad desde el diseño: preparando un CMS para producción`
- **Resumen (`<p>`):** `La protección contra vulnerabilidades comunes como XSS, inyección SQL y CSRF no es un parche final, sino una disciplina que acompaña cada capa del proyecto.`
- **Enlace:** `Leer más` (destino temporal: `#articulo-3`)

#### Barra lateral (`<aside id="categorias">`)
- **Encabezado (`<h2>`):** `Categorías`
- **Lista de categorías (`<ul>` con enlaces temporales `#`):**
  - `HTML5 y Accesibilidad` (`#html5`)
  - `CSS3 y Diseño Responsive` (`#css3`)
  - `JavaScript Moderno` (`#javascript`)
  - `PHP y Arquitectura MVC` (`#php`)
  - `Bases de Datos MySQL` (`#mysql`)
  - `Seguridad Web` (`#seguridad`)

### Pie de página global (`<footer>`)
- **Texto de copyright:** `© 2026 Núcleo CMS. Todos los derechos reservados.`
- **Enlace secundario:** `Política de privacidad` (destino temporal: `#privacidad`)

---

## Criterios de Aceptación
1. El archivo debe crearse exactamente en `cms/index.html`.
2. Documento HTML5 válido: `<!DOCTYPE html>`, `<html lang="es">`, `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, `<meta name="description" ...>` y `<title>`.
3. Uso estricto de etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.
4. Un único `<main>` y un único `<h1>` en todo el documento.
5. Jerarquía de encabezados sin saltos (`<h1>` → `<h2>` → `<h3>`).
6. `<header>`, `<main>` y `<footer>` deben ser hijos directos de `<body>`.
7. Cero `<div>` innecesarios, cero estilos CSS (ni `<style>` ni atributos `style="..."`) y cero `<br>` para espaciado.
8. Indentación limpia y uniforme (2 o 4 espacios) y atributos en minúsculas con comillas dobles.

---

## Criterio de Verificación
1. Abre `cms/index.html` en tu navegador (o en `http://localhost/curso-desarrollo-web/cms/` con XAMPP).
2. Verifica que las tildes (`Núcleo`, `Artículos`, `Categorías`, `Política`) y el símbolo `©` se vean correctamente.
3. Abre **DevTools (F12 → pestaña Elements)** y comprueba que el árbol DOM tenga exactamente `<header>`, `<main>` y `<footer>` como hijos directos de `<body>`, y que dentro de `<section>` existan los 3 `<article>`.
4. Cuando termines, avísame para realizar el **Code Review**.
