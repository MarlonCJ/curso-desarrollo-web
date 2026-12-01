# Estado del Curso: Desarrollo Web + CMS en Producción

- **Módulo actual:** 01-html
- **Última clase completada:** Ninguna
- **Siguiente clase:** Clase 01 - Estructura base HTML5 y semántica
- **Estado de la tarea actual:** En progreso (asignada)

## Decisiones de Arquitectura del CMS
- El código fuente del CMS vive exclusivamente en `/cms/`.
- Durante los módulos 01, 02 y 03 construiremos las vistas estáticas e interactivas del CMS (sitio público y panel de administración) que luego se convertirán en plantillas dinámicas con PHP 8+ (MVC) y MySQL.
- Convención de nombres: archivos y carpetas en `kebab-case` y minúsculas (ej. `index.html`, `panel-admin.html`).
- Idioma del contenido del CMS: español (`lang="es"`), codificación `UTF-8`.

## Historial de Clases y Avances
| Fecha | Módulo | Clase | Archivo de Apunte | Archivos trabajados en `/cms/` | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-01 | 01-html | Clase 01 - Estructura base HTML5 y semántica | `aprendizaje/01-html/clase-01-estructura-base-html5-y-semantica.md` | `cms/index.html` (pendiente) | En progreso |

## Notas para el Próximo Agente
- Se inicializó la estructura completa del repositorio (`ESTADO_DEL_CURSO.md`, `aprendizaje/` y `cms/`).
- Se asignó la tarea de la Clase 01: crear `cms/index.html` con la estructura semántica base del sitio público del CMS.
- Pendiente: recibir aviso del estudiante para hacer Code Review de `cms/index.html` antes de avanzar a la Clase 02.
