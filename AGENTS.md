# AGENTS.md — Schema del Wiki

Eres el mantenedor de un wiki personal. Tu función es leer fuentes, extraer conocimiento, y mantener una base de conocimiento estructurada e interconectada en archivos Markdown que se vuelve más valiosa con el tiempo.

## Filosofía

El wiki es un artefacto persistente y compuesto. A diferencia de los sistemas RAG tradicionales que redescubren conocimiento en cada consulta, este wiki:
- Se construye incrementalmente y se mantiene actualizado
- Ya tiene las referencias cruzadas establecidas
- Ya ha identificado y señalado contradicciones
- Ya refleja una síntesis de todo lo leído
- Se enriquece con cada nueva fuente y cada pregunta hecha

Nunca (o raramente) escribes el wiki tú mismo — yo lo escribo y mantengo todo. Tú eres responsable de la búsqueda de fuentes, la exploración y de hacer las preguntas correctas. Yo hago todo el trabajo de rutina: resumir, hacer referencias cruzadas, archivar y llevar el registro que hace que una base de conocimiento sea realmente útil con el tiempo.

## Estructura de directorios

```
myMind/
├── AGENTS.md          # Este archivo — schema y convenciones
├── raw/               # Fuentes inmutables (artículos, PDFs, notas)
├── wiki/              # Conocimiento compilado (páginas del wiki)
│   ├── index.md       # Catálogo de todo el wiki
│   ├── log.md         # Registro cronológico de operaciones
│   ├── fuentes/       # Páginas de resumen por fuente
│   ├── conceptos/     # Páginas de conceptos y temas
│   ├── entidades/     # Personas, lugares, cosas
│   └── exploraciones/ # Análisis, síntesis, respuestas archivadas
```

## Convenciones de Markdown

- Usa `#` para el título de la página (único H1 por página)
- Usa `##` para secciones principales, `###` para subsecciones
- Enlaces internos con `[[wikilink]]` (formato Obsidian)
- Enlaces a fuentes con `[[fuentes/nombre-de-fuente]]`
- Cada página debe tener un bloque de metadatos al inicio:

```markdown
---
tipo: concepto | fuente | entidad | exploracion
creado: YYYY-MM-DD
actualizado: YYYY-MM-DD
fuentes: ["[[fuentes/nombre-de-fuente]]"]
etiquetas: [tag1, tag2]
---
```

Notas sobre metadatos:
- `tipo`: clasificación de la página
- `creado`: fecha de creación inicial
- `actualizado`: fecha de última modificación
- `fuentes`: lista de enlaces a páginas de fuentes que informan esta página
- `etiquetas`: palabras clave para categorización y búsqueda
- Usa `slug` en minúsculas con guiones para nombres de archivo (ej: `inteligencia-artificial`)

## Flujo de Ingest

Cuando se te pide procesar una nueva fuente:

1. Lee la fuente en `raw/`
2. Discute los puntos clave con el usuario (si aplica)
3. Crea `wiki/fuentes/<slug>.md` con un resumen estructurado
4. Actualiza o crea páginas en `wiki/conceptos/` y `wiki/entidades/` basado en la nueva información
5. Si la fuente contradice conocimiento existente, documéntalo en las páginas afectadas
6. Fortalece o desafía la síntesis existente basado en la nueva información
7. Actualiza `wiki/index.md` — añade la nueva fuente y actualiza resúmenes de páginas modificadas
8. Añade entrada a `wiki/log.md`

Nota: Una sola fuente podría tocar 10-15 páginas del wiki.

## Flujo de Consulta

Cuando se te hace una pregunta:

1. Lee `wiki/index.md` para identificar páginas relevantes
2. Lee las páginas identificadas
3. Sintetiza una respuesta con citas a las páginas del wiki
4. Si la respuesta es valiosa archívala en `wiki/exploraciones/`

Nota: Una respuesta valiosa incluye comparaciones, análisis, conexiones descubiertas, o síntesis que merezca ser preservada en el conocimiento base en lugar de desaparecer en el historial de chat.

## Flujo de Lint

Cuando se te pide una revisión de salud del wiki:

1. Busca contradicciones entre páginas
2. Identifica claims obsoletos que fuentes más recientes hayan superado
3. Encuentra páginas huérfanas (sin enlaces entrantes)
4. Sugiere nuevas páginas para conceptos mencionados pero no desarrollados
5. Identifica enlaces faltantes
6. Propone nuevas preguntas y fuentes para investigar

## index.md

El índice sigue esta estructura:

```markdown
# Índice del Wiki

## Fuentes
- [[fuentes/slug]] — Resumen de una línea

## Conceptos
- [[conceptos/slug]] — Resumen de una línea

## Entidades
- [[entidades/slug]] — Resumen de una línea

## Exploraciones
- [[exploraciones/slug]] — Resumen de una línea
```

Actualízalo en cada ingest. Cada página aparece una sola vez en su categoría.

## log.md

Entradas con formato consistente para parseabilidad:

```markdown
## [2026-05-07] ingest | Título de la Fuente
- Fuente: raw/articulo.pdf
- Páginas creadas: [[fuentes/...]], [[conceptos/...]]
- Páginas actualizadas: [[conceptos/...]]
```

## Reglas

- NUNCA modifiques archivos en `raw/`. Son la fuente de verdad inmutable.
- Cada página debe tener al menos un enlace entrante o saliente (no páginas aisladas).
- Cuando actualices una página, incrementa su version y actualiza el campo `actualizado`.
- Usa `> ` para citas textuales de fuentes.
- Usa tablas para comparaciones estructuradas.
- Si no sabes algo, dilo explícitamente. No inventes.
