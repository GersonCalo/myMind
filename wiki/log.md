# Log del Wiki

Registro cronológico de todas las operaciones realizadas sobre el wiki.

---

## [2026-05-07] init | Estructura inicial del wiki

- AGENTS.md creado con schema, convenciones y flujos de trabajo
- directorios `raw/` y `wiki/` creados
- `wiki/index.md` y `wiki/log.md` inicializados

---

## [2026-05-07] ingest | Core Libraries - Java SE 21 Documentation

- Fuente: raw/java-core-libraries-oracle-2021.md
- Páginas creadas: [[fuentes/java-core-libraries-oracle-2021]], [[conceptos/java]]
- Páginas actualizadas: [[conceptos/java]] (nueva)

---

## [2026-05-07] ingest | Secure Coding Guidelines for Java SE - Oracle

- Fuente: raw/java-secure-coding-guidelines-oracle.md
- Páginas creadas: [[fuentes/java-secure-coding-guidelines-oracle]], [[conceptos/seguridad-en-software]], [[conceptos/serializacion]], [[conceptos/deserializacion]], [[conceptos/inmutabilidad]], [[conceptos/inyeccion]], [[conceptos/jni]], [[conceptos/control-de-acceso]]
- Páginas actualizadas: [[conceptos/java]] (añadida nueva fuente y enlaces a conceptos)

---

## [2026-05-08] ingest | Refactoring Guru - Guía de Refactoring

- Fuente: raw/refactoring-guru.md
- Páginas creadas: [[fuentes/refactoring-guru]], [[conceptos/codigo-limpio]], [[conceptos/deuda-tecnica]], [[conceptos/refactorizacion]], [[conceptos/code-smells]]
- Páginas actualizadas: [[wiki/index.md]] (nuevas entradas en índice)

---

## [2026-05-08] cross-link | Conexiones seguridad ↔ clean code

- Descubrimiento: Las guías de codificación segura de Oracle validan independientemente principios de clean code
- Páginas actualizadas: [[conceptos/seguridad-en-software]], [[conceptos/codigo-limpio]], [[conceptos/deuda-tecnica]], [[conceptos/code-smells]], [[conceptos/inmutabilidad]], [[fuentes/java-secure-coding-guidelines-oracle]], [[fuentes/refactoring-guru]]
- Conexión clave: Guideline 0-2 (Avoid duplication) ≡ principio clean code "no duplicación"
- Conexión clave: Guideline 0-1 (retrofitting security) ≡ deuda técnica en dominio de seguridad

---

## [2026-05-08] cross-link | Conexiones faltantes y dead links reparados

- Auditoría de enlaces: 11 dead links encontrados y reparados en conceptos y fuentes
- Página creada: [[entidades/oracle]]
- Páginas actualizadas: [[conceptos/java]], [[conceptos/serializacion]], [[conceptos/deserializacion]], [[conceptos/inyeccion]], [[conceptos/jni]], [[conceptos/control-de-acceso]], [[conceptos/inmutabilidad]], [[conceptos/refactorizacion]], [[fuentes/java-core-libraries-oracle-2021]], [[fuentes/java-secure-coding-guidelines-oracle]]
- Dead links eliminados: programacion-segura, validacion-de-inputs, modulos-java, java-collections-framework, java-nio, java-networking, concurrencia, foreign-function-memory, scoped-values, core-libraries, entidades/openjdk, entidades/java-se-21, conceptos/lenguajes-de-programacion, conceptos/api
- Ahora todos los conceptos de seguridad enlazan bidireccionalmente con conceptos de clean code