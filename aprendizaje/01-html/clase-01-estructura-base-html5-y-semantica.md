# Clase 01: Estructura Base HTML5 y Semántica

## Objetivo de la clase
Comprender la anatomía de un documento HTML5 profesional y utilizar etiquetas semánticas para estructurar la página pública de nuestro CMS, garantizando accesibilidad, mantenibilidad y bases sólidas de SEO técnico desde el primer archivo.

---

## 1. ¿Qué es HTML5 y qué significa "Semántica"?

**HTML (HyperText Markup Language)** no es un lenguaje de programación ni de diseño visual: es el lenguaje que define el **significado y la estructura** del contenido de una página web.

Escribir **HTML semántico** significa elegir cada etiqueta por el **rol que cumple el contenido**, no por cómo se ve en el navegador (del diseño visual se encargará CSS).

¿Por qué importa en un CMS profesional?
1. **SEO Técnico:** Motores de búsqueda como Google entienden qué parte es la navegación, cuál es el contenido principal (`<main>`) y cuáles son los artículos (`<article>`).
2. **Accesibilidad (a11y):** Lectores de pantalla para personas con discapacidad visual usan las etiquetas semánticas (*landmarks*) para saltar directamente al contenido principal o al menú.
3. **Mantenibilidad:** Un equipo de ingeniería lee `<header>`, `<main>` y `<footer>` mucho más rápido que un mar de `<div>` anidados (*divitis*).

---

## 2. Anatomía mínima de un documento HTML5

Todo documento HTML5 válido comienza con esta estructura base:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Descripción breve del sitio para buscadores.">
  <title>Nombre del Sitio | Descripción corta</title>
</head>
<body>
  <!-- Aquí va el contenido visible -->
</body>
</html>
```

### ¿Qué hace cada línea del `<head>`?
- `<!DOCTYPE html>`: Indica al navegador que use el modo estándar de HTML5 (evita el *quirks mode*).
- `<html lang="es">`: Define el idioma principal del documento (clave para lectores de pantalla y buscadores).
- `<meta charset="UTF-8">`: Permite tildes, la letra `ñ` y caracteres internacionales sin corromper texto.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Esencial para diseño responsive en móviles; evita que el teléfono escale la página como si fuera de escritorio.
- `<meta name="description" ...>`: Resumen que suelen mostrar los buscadores debajo del título (ideal: 120–160 caracteres).
- `<title>`: Título de la pestaña del navegador y el enlace principal en resultados de búsqueda.

---

## 3. Etiquetas semánticas estructurales (*Landmarks*)

Estas son las piezas principales para maquetar un CMS:

| Etiqueta | Propósito semántico | Ejemplo en nuestro CMS |
| :--- | :--- | :--- |
| `<header>` | Cabecera de la página o de un artículo (logo, título, barra superior). | Cabecera global del sitio con el nombre del CMS y el menú. |
| `<nav>` | Bloque de enlaces de navegación principal. | Menú superior: Inicio, Artículos, Categorías, Acceso Admin. |
| `<main>` | **Contenido principal y único** del documento. Solo debe haber **uno** visible por página. | El listado de publicaciones recientes del CMS. |
| `<section>` | Agrupación temática de contenido; normalmente lleva un encabezado (`<h2>`, `<h3>`). | Sección "Últimos artículos publicados". |
| `<article>` | Contenido independiente y autocontenido que tendría sentido incluso fuera de la página (ej. en un feed RSS). | Cada publicación/post del CMS. |
| `<aside>` | Contenido complementario o tangencial al principal. | Barra lateral con categorías populares o sobre el sitio. |
| `<footer>` | Pie de página del documento o de un artículo (copyright, autoría, enlaces legales). | Pie global con copyright y enlaces secundarios. |

---

## 4. Jerarquía de encabezados (`<h1>` a `<h6>`)

Los encabezados construyen el índice del documento:
- Usa **un solo `<h1>` por página** que describa el propósito principal del documento.
- No saltes niveles por motivos estéticos (no pases de `<h1>` directo a `<h4>` solo porque `<h4>` se ve más pequeño; el tamaño se controla con CSS).
- Orden lógico: `<h1>` → `<h2>` (secciones) → `<h3>` (títulos de artículos dentro de una sección).

---

## 5. Ejemplo mínimo de estructura semántica

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Blog técnico administrado con nuestro CMS propio.">
  <title>Mi CMS | Inicio</title>
</head>
<body>
  <header>
    <a href="index.html">Mi CMS</a>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="index.html">Inicio</a></li>
        <li><a href="#articulos">Artículos</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h1>Publicaciones recientes</h1>

    <section id="articulos">
      <h2>Últimos artículos</h2>
      <article>
        <h3>Introducción a la arquitectura web</h3>
        <p>Resumen breve del artículo publicado en el CMS.</p>
      </article>
    </section>

    <aside>
      <h2>Categorías</h2>
      <ul>
        <li><a href="#html">HTML5</a></li>
        <li><a href="#seguridad">Seguridad</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 Mi CMS. Todos los derechos reservados.</p>
  </footer>
</body>
</html>
```

---

## 6. Buenas prácticas
- **Indentación consistente:** Usa 2 o 4 espacios de forma uniforme en todo el archivo.
- **Atributos en minúsculas y con comillas dobles:** `<meta charset="UTF-8">`, `<a href="...">`.
- **Un solo `<main>` por página** y **un solo `<h1>` principal**.
- Usa `aria-label` en `<nav>` cuando haya más de una navegación o para dar contexto claro a lectores de pantalla.
- Usa `<ul>` y `<li>` dentro de `<nav>` para listas de enlaces de menú.

## 7. Errores comunes a evitar
- **Divitis:** Usar `<div>` para todo en lugar de `<header>`, `<main>`, `<article>`, `<footer>`.
- **Saltar niveles de encabezado:** Usar `<h3>` después de `<h1>` sin pasar por `<h2>`.
- **Olvidar `lang="es"` o `<meta name="viewport">`.**
- **Poner `<header>` o `<footer>` globales dentro de `<main>`:** El `<header>` y `<footer>` del sitio van al mismo nivel que `<main>`, como hijos directos de `<body>`.
- **Usar `<br>` para crear márgenes verticales:** Los espacios visuales pertenecen a CSS, no a HTML.
