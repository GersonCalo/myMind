---
tipo: concepto
creado: 2026-05-08
actualizado: 2026-05-08
fuentes: ["[[fuentes/refactoring-guru]]", "[[fuentes/java-secure-coding-guidelines-oracle]]"]
etiquetas: [refactoring, clean-code, diseño, ingenieria-de-software, seguridad]
---

# Código Limpio (Clean Code)

El propósito principal del refactoring es combatir la deuda técnica, transformando código desordenado en código limpio y diseño simple. Ver [[refactorizacion]] y [[deuda-tecnica]].

## Características del Código Limpio

### Es obvio para otros programadores

No se trata de algoritmos sofisticados. El naming pobre de variables, las clases y métodos inflados, los magic numbers — todo eso hace que el código sea descuidado y difícil de entender.

### No contiene duplicación

Cada vez que hay que hacer un cambio en código duplicado, hay que recordar aplicar el mismo cambio en cada instancia. Esto aumenta la carga cognitiva y ralentiza el progreso. Ver [[code-smells#Codigo Duplicado]].

### Contiene un número mínimo de clases y partes móviles

Menos código es menos cosas que mantener en la cabeza. Menos código es menos mantenimiento. Menos código es menos bugs. El código es un pasivo (liability), mantenlo corto y simple.

### Pasa todos los tests

Sabes que tu código está sucio cuando solo el 95% de los tests pasan. Sabes que estás en problemas cuando tu cobertura de tests es 0%.

## Relación con la Deuda Técnica

Nadie escribe código sucio intencionalmente. La pregunta es: ¿en qué punto el código limpio se vuelve sucio? La respuesta está en la metáfora de la [[deuda-tecnica]], acuñada por Ward Cunningham.

El código limpio es el objetivo del [[refactoring]]. Cada pequeño cambio de refactoring acerca el código un paso más hacia estas características.

## Validación desde seguridad

Las guías de codificación segura de Oracle ([Guideline 0-2]([[fuentes/java-secure-coding-guidelines-oracle]])) establecen explícitamente:

> "Avoid duplication. Code and data duplication leads to inconsistency when changes aren't applied to all copies."

Esto valida independientemente el principio de clean code desde la perspectiva de [[seguridad-en-software]]: la duplicación no solo aumenta carga cognitiva, sino que también introduce vulnerabilidades cuando los parches de seguridad no se aplican consistentemente. Ver [[seguridad-en-software#Seguridad y Codigo Limpio]].

