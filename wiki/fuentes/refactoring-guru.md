---
tipo: fuente
creado: 2026-05-08
actualizado: 2026-05-08
fuentes: ["[[fuentes/refactoring-guru]]"]
etiquetas: [refactoring, clean-code, deuda-tecnica, code-smells]
---

# refactoring.guru — Guía de Refactoring

Fuente web: https://refactoring.guru/refactoring

## Resumen

Guía comprehensiva sobre refactoring que cubre el concepto de código limpio, la metáfora de la deuda técnica (acuñada por Ward Cunningham), cuándo y cómo refactorizar, y un catálogo de "code smells" (olores del código) clasificados en 5 categorías.

## Contenido principal

### Código Limpio
El propósito principal del refactoring es combatir la deuda técnica, transformando el desorden en código limpio y diseño simple. El código limpio:
- Es obvio para otros programadores (sin nombres pobres de variables, clases infladas, magic numbers)
- No contiene duplicación
- Contiene un número mínimo de clases y partes móviles
- Pasa todos los tests

### Deuda Técnica
Metáfora original de Ward Cunningham: como un préstamo bancario, acelerar sin tests genera "intereses" que ralentizan el progreso hasta que se paga la deuda.

10 causas identificadas: presión de negocio, falta de comprensión de consecuencias, fallo en combatir coherencia estricta de componentes, falta de tests, falta de documentación, falta de interacción entre equipo, desarrollo simultáneo en ramas, refactoring retrasado, falta de monitoreo de cumplimiento, incompetencia.

### Cuándo Refactorizar
- **Regla de tres**: la primera vez hazlo, la segunda te da reparo pero repites, la tercera refactoriza.
- Al agregar una función: ayuda a entender código ajeno y facilita añadir funcionalidad.
- Al corregir un error: el código limpio hace que los bugs se descubran solos.
- Durante revisión de código: última oportunidad de pulir antes de hacer público.

### Cómo Refactorizar
Pequeños cambios que mejoran sin comprometer funcionalidad. Checklist:
1. El código debe quedar más limpio (si no, se perdió el tiempo)
2. No crear nuevas funcionalidades durante el refactoring
3. Todos los tests deben pasar después del refactoring

### Catálogo de Code Smells

1. **Hinchazones (Bloaters)**: Método largo, Clase grande, Obsesión primitiva, Lista larga de parámetros, Agrupaciones de datos.
2. **Abusadores de OO**: Clases alternativas con diferentes interfaces, Legado rechazado, Sentencias switch, Campo temporal.
3. **Impedimentos del cambio**: Cambio divergente, Jerarquías de herencia paralelas, Cirugía de escopeta.
4. **Artículos prescindibles**: Comentarios, Código duplicado, Clase de datos, Código muerto, Clase perezosa, Generalidad especulativa.
5. **Acopladores**: Acoplamiento excesivo entre clases o delegación excesiva.

## Conexiones con otras fuentes

Los principios de código limpio son validados independientemente por perspectivas de seguridad:
- **Avoid duplication** aparece tanto en refactoring.guru como en [[fuentes/java-secure-coding-guidelines-oracle]] (Guideline 0-2)
- La **deuda técnica** explica por qué "retrofitting security is more difficult" (Oracle Guideline 0-1)
- Los **code smells** son también indicadores de riesgo de seguridad (ver [[conceptos/code-smells#Code smells como riesgos de seguridad]])

Ver [[conceptos/seguridad-en-software#Seguridad y Codigo Limpio]] para la síntesis completa.
