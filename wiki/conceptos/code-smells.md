---
tipo: concepto
creado: 2026-05-08
actualizado: 2026-05-08
fuentes: ["[[fuentes/refactoring-guru]]", "[[fuentes/java-secure-coding-guidelines-oracle]]"]
etiquetas: [code-smells, refactoring, diseño, ingenieria-de-software, seguridad]
---

# Code Smells (Olores del Código)

Los "code smells" son indicadores visibles de [[deuda-tecnica]] y señalan dónde aplicar [[refactoring]]. Se clasifican en 5 categorías.

Fuente principal: https://refactoring.guru/refactoring/smells

## 1. Hinchazones (Bloaters)

Código, métodos y clases que han crecido hasta proporciones descomunales que dificultan trabajar con ellos. Se acumulan con el tiempo a medida que el programa evoluciona.

| Smell | Descripción |
|-------|-------------|
| Método largo (Long Method) | Método con demasiadas líneas, difícil de entender y mantener |
| Clase grande (Large Class) | Clase que intenta hacer demasiado, con muchos campos/métodos |
| Obsesión primitiva (Primitive Obsession) | Usar primitivos en lugar de objetos pequeños para tareas simples |
| Lista larga de parámetros (Long Parameter List) | Método con demasiados parámetros |
| Agrupaciones de datos (Data Clumps) | Grupos de datos que siempre aparecen juntos y deberían ser una clase |

## 2. Abusadores de la Orientación a Objetos

Aplicación incompleta o incorrecta de los principios de programación orientada a objetos.

| Smell | Descripción |
|-------|-------------|
| Clases alternativas con diferentes interfaces | Dos clases hacen lo mismo pero tienen nombres de métodos diferentes |
| Legado rechazado (Refused Bequest) | Subclase que no usa la mayoría de métodos/propiedades heredados |
| Sentencias switch (Switch Statements) | Uso excesivo de switch en vez de polimorfismo |
| Campo temporal (Temporary Field) | Campo que solo tiene valor en ciertas circunstancias |

## 3. Impedimentos del Cambio (Change Preventers)

Si necesitas modificar algo en una parte del código, debes hacer muchos cambios en otras partes también.

| Smell | Descripción |
|-------|-------------|
| Cambio divergente (Divergent Change) | Una clase cambia por diferentes razones de manera desproporcionada |
| Jerarquías de herencia paralelas (Parallel Inheritance Hierarchies) | Cada vez que creas una subclase en una jerarquía, debes crear otra en otra jerarquía |
| Cirugía de escopeta (Shotgun Surgery) | Un cambio pequeño obliga a modificar muchas clases diferentes |

## 4. Artículos Prescindibles (Dispensables)

Algo inútil e innecesario cuya ausencia haría el código más limpio, eficiente y fácil de entender.

| Smell | Descripción |
|-------|-------------|
| Comentarios (Comments) | Comentarios que explican "qué" hace el código en vez de "por qué" |
| Código duplicado (Duplicate Code) | Mismo código en dos o más lugares |
| Clase de datos (Data Class) | Clase que solo contiene datos y getters/setters sin comportamiento |
| Código muerto (Dead Code) | Código que nunca se ejecuta (variables, métodos, clases sin uso) |
| Clase perezosa (Lazy Class) | Clase que hace muy poco para justificar su existencia |
| Generalidad especulativa (Speculative Generality) | Código genérico "por si acaso" que no se usa actualmente |

## 5. Acopladores (Couplers)

Acoplamiento excesivo entre clases, o lo que sucede cuando el acoplamiento se reemplaza por delegación excesiva.

| Smell | Descripción |
|-------|-------------|
| Feature Envy | Un método usa más datos de otra clase que de la propia |
| Intimidad inapropiada (Inappropriate Intimacy) | Dos clases conocen demasiado de los detalles internos de la otra |
| Cadena de mensajes (Message Chains) | `a.getB().getC().getD().doSomething()` |
| Middle Man | Clase que delega todo su trabajo a otra clase |

## Code smells como riesgos de seguridad

Los code smells no solo afectan la mantenibilidad — también son indicadores de riesgo de seguridad. Ejemplos:

| Code Smell | Riesgo de seguridad |
|---|---|
| Código duplicado | Parches de seguridad inconsistentes; una copia queda vulnerable |
| Método largo | Difícil de auditar; lógica de validación enterrada |
| Clase grande | Múltiples responsabilidades = más superficie de ataque |
| Comentarios | Pueden ocultar código que no debería existir o validación faltante |
| Código muerto | Aún accesible vía reflection; puede exponer funcionalidad no mantenida |
| Sentencias switch | Nuevo caso = posible omisión de checks de seguridad |

Oracle Guideline 0-2 explícitamente advierte contra la duplicación porque causa inconsistencia en cambios de seguridad. Ver [[seguridad-en-software#Seguridad y Codigo Limpio]].

## Relación con otros conceptos
- [[refactorizacion]] — las técnicas para eliminar cada code smell
- [[deuda-tecnica]] — los code smells son la manifestación visible de la deuda
- [[codigo-limpio]] — el estado deseado sin code smells
- [[seguridad-en-software]] — los code smells también son indicadores de riesgo de seguridad
