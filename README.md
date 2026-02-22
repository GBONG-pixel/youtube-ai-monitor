# YouTube AI Monitor

Sistema automatizado de monitorización de canales de YouTube sobre Inteligencia Artificial.

## Propósito

Este repositorio actúa como fuente centralizada de transcripciones de vídeos de canales de IA, organizadas por temática, para alimentar Google NotebookLM.

## Estructura

- **docs/**: Documentos activos por categoría temática (últimos 6 meses).
- **archive/**: Documentos archivados con contenido de más de 6 meses.
- **config.json**: Configuración de canales y categorías.
- **processed_videos.json**: Registro de vídeos ya procesados.
- **backlog.json**: Cola de tareas pendientes.

## Categorías

| Categoría | Archivo |
|---|---|
| Herramientas IA Gratuitas | `docs/herramientas-ia-gratuitas.md` |
| Productividad y Agentes | `docs/productividad-y-agentes.md` |
| Generación Multimedia | `docs/generacion-multimedia.md` |
| Desarrollo de Aplicaciones | `docs/desarrollo-de-aplicaciones.md` |
| Actualidad Tecnológica | `docs/actualidad-tecnologica.md` |

## Canal monitorizado

- [Alejavi Rivera](https://www.youtube.com/@alejavirivera)

## Límites

- Máximo 500.000 caracteres por documento (límite de NotebookLM).
- Contenido de más de 6 meses se mueve automáticamente a archive/.
