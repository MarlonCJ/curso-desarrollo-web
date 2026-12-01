# Estado del Curso: Desarrollo Web + CMS en Producción

- **Módulo actual:** 01-html
- **Última clase completada:** Ninguna
- **Siguiente clase:** Clase 01 - Estructura base HTML5 y semántica
- **Estado de la tarea actual:** En progreso (asignada en `tareas/01-html/tarea-01-estructura-base-html5-y-semantica.md`)

## Decisiones de Arquitectura del CMS
- Nombre del proyecto CMS: **Núcleo CMS**.
- El código fuente del CMS vive exclusivamente en `/cms/`.
- Todas las tareas secuenciales se documentan por tecnología en `tareas/<modulo>/tarea-XX-nombre-del-tema.md`, incluyendo siempre el contenido textual completo (brief) suministrado por el mentor para que el estudiante desarrolle.
- Durante los módulos 01, 02 y 03 construiremos las vistas estáticas e interactivas del CMS (sitio público y panel de administración) que luego se convertirán en plantillas dinámicas con PHP 8+ (MVC) y MySQL.
- Convención de nombres: archivos y carpetas en `kebab-case` y minúsculas (ej. `index.html`, `panel-admin.html`).
- Idioma del contenido del CMS: español (`lang="es"`), codificación `UTF-8`.

## Historial de Clases y Avances
| Fecha | Módulo | Clase | Archivo de Apunte | Archivo de Tarea | Archivos trabajados en `/cms/` | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-01 | 01-html | Clase 01 - Estructura base HTML5 y semántica | `aprendizaje/01-html/clase-01-estructura-base-html5-y-semantica.md` | `tareas/01-html/tarea-01-estructura-base-html5-y-semantica.md` | `cms/index.html` (pendiente) | En progreso |

## Notas para el Próximo Agente
- Se inicializó la estructura completa del repositorio (`ESTADO_DEL_CURSO.md`, `aprendizaje/`, `tareas/` y `cms/`).
- Se actualizó el metaprompt en `prompt/gemini-code-1796131701828.md` para incluir el directorio `tareas/` por tecnología/secuencial y la regla obligatoria de suministrar el contenido textual completo en cada tarea.
- Se asignó y documentó la Tarea 01 en `tareas/01-html/tarea-01-estructura-base-html5-y-semantica.md` para crear `cms/index.html`.
- Pendiente: recibir aviso del estudiante para hacer Code Review de `cms/index.html` antes de avanzar a la Clase 02.
