---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [java, inmutabilidad, diseño, clean-code]
---

# Inmutabilidad

## Visión general
Un objeto inmutable es aquel cuyo estado no puede cambiar después de su construcción. En Java, la inmutabilidad es una poderosa herramienta de seguridad y diseño que previene una variedad de problemas.

## Beneficios de la inmutabilidad

### Seguridad
- Previene modificaciones inesperadas del estado
- Elimina problemas de TOCTOU (Time-of-check, time-of-use)
- Thread-safe por naturaleza
- No necesita copias defensivas cuando se retorna

### Diseño
- Más fácil de razonar sobre el código
- Previene efectos secundarios inesperados
- Facilita caching y memoización
- Mejor para programación funcional

## Cómo crear clases inmutables en Java

1. Declarar la clase como `final` (no subclassable)
2. Hacer todos los campos `private` y `final`
3. No proporcionar métodos que modifiquen el estado
4. Proteger contra inputs mutables (crear copias)
5. Proteger contra outputs mutables (retornar copias)
6. Usar builders para construcción compleja

## Ejemplo

```java
public final class ImmutableDate {
    private final long timestamp;
    
    public ImmutableDate(long timestamp) {
        this.timestamp = timestamp;
    }
    
    public long getTimestamp() {
        return timestamp;
    }
}
```

## Problemas con mutabilidad

### TOCTOU exploits
```java
// Vulnerable - input mutable puede cambiar entre check y uso
public void process(Date date) {
    if (date.after(startDate)) { // check
        // date puede ser modificada aquí por otro thread
        useDate(date); // uso
    }
}
```

### Solución: Copias defensivas
```java
public void process(Date date) {
    Date safeCopy = new Date(date.getTime());
    if (safeCopy.after(startDate)) {
        useDate(safeCopy);
    }
}
```

## Alternativas modernas

### Java Date/Time API (java.time.*)
- Diseñada para ser inmutable desde el inicio
- Reemplaza `java.util.Date` y `java.util.Calendar`
- Thread-safe y más intuitiva

### Collections inmodificables (Java 9+)
```java
List<String> list = List.of("a", "b", "c");
Set<String> set = Set.of("x", "y", "z");
Map<String, Integer> map = Map.of("key", 1);
```

## Inmutabilidad y código limpio

La inmutabilidad también es un habilitador de [[codigo-limpio]]: menos estado mutable = menos partes móviles que mantener en la cabeza = menos bugs. Los objetos inmutables son inherentemente thread-safe y no requieren copias defensivas, reduciendo la cantidad de código.

## Véase también
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/java]]
- [[conceptos/serializacion]]
