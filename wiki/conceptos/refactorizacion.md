---
tipo: concepto
creado: 2026-05-08
actualizado: 2026-05-08
fuentes: ["[[fuentes/refactoring-guru]]", "[[fuentes/java-secure-coding-guidelines-oracle]]"]
etiquetas: [refactoring, clean-code, diseño, ingenieria-de-software, seguridad]
---

# Refactoring (Refactorización)

El refactoring transforma código desordenado en [[codigo-limpio]] y diseño simple. Su propósito principal es combatir la [[deuda-tecnica]].

## Cuándo Refactorizar

### Regla de Tres
1. Cuando hagas algo por **primera vez**, simplemente hazlo.
2. Cuando hagas algo similar por **segunda vez**, te da reparo repetir, pero lo haces igual.
3. Cuando lo hagas por **tercera vez**, empieza a refactorizar.

### Al agregar una función
- La refactorización ayuda a comprender código de otros. Si tienes que lidiar con código desordenado, intenta refactorizarlo primero. El código limpio es mucho más fácil de entender.
- La refactorización facilita añadir nuevas funcionalidades. Es mucho más sencillo hacer cambios en código limpio.

### Al corregir un error
Los errores se esconden en los rincones más recónditos. Limpia tu código y los errores prácticamente se descubrirán solos. Los gerentes valoran la refactorización proactiva porque elimina la necesidad de tareas especiales de refactoring posteriores.

### Durante una revisión de código
La revisión de código puede ser la última oportunidad para pulirlo antes de que esté disponible al público. Lo ideal es hacer estas revisiones en colaboración con el autor.

## Cómo Refactorizar

La refactorización debe realizarse mediante una **serie de pequeños cambios**, cada uno de los cuales mejora ligeramente el código existente sin comprometer el funcionamiento del programa.

### Checklist para una refactorización bien hecha

1. **El código debe quedar más limpio.** Si el código sigue igual de desordenado después de refactorizar, se perdió el tiempo. Esto suele ocurrir cuando se mezclan varias refactorizaciones en un solo cambio grande, o al trabajar con código extremadamente deficiente (en este caso, considerar reescribir partes completas, con tests previos y tiempo suficiente).

2. **No crear nuevas funcionalidades durante el refactoring.** No mezclar refactoring con desarrollo de nuevas features. Separar estos procesos al menos dentro de cada commit.

3. **Todos los tests existentes deben pasar después del refactoring.** Si fallan, hay dos casos:
   - Cometiste un error durante el refactoring → corrígelo.
   - Los tests eran de nivel demasiado bajo (ej. probaban métodos privados) → refactoriza los tests o escribe nuevos de nivel superior. Se recomienda estilo BDD para evitar esto.

## Conceptos relacionados
- [[codigo-limpio]] — el objetivo del refactoring
- [[deuda-tecnica]] — lo que el refactoring combate
- [[code-smells]] — indicadores que señalan qué refactorizar
- [[seguridad-en-software]] — el refactoring también mejora la seguridad al eliminar code smells que son vectores de ataque
