---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [java, seguridad, permisos, acceso, clean-code]
---

# Control de Acceso

## Visión general
El control de acceso en Java gestiona qué código puede realizar qué operaciones. Históricamente usaba el Security Manager con chequeos basados en stack, pero este fue deprecado en Java 17 y deshabilitado permanentemente en Java 24.

## Evolución del control de acceso

### Security Manager (Pre-Java 24)
- **Deprecado**: Java 17
- **Deshabilitado permanentemente**: Java 24 (JEP 486)
- Chequeos basados en stack de llamadas
- Intersección de permisos de todos los frames

### Enfoques modernos
- Procesos separados (JVMs) para aislar código no confiable
- Mecanismos de isolation a nivel de OS/containers
- Module system (Java 9+) para encapsulamiento

## Conceptos clave

### doPrivileged
Permite que código ejecute con sus propios permisos, truncando el stack check:
```java
AccessController.doPrivileged(new PrivilegedAction<String>() {
    public String run() {
        return System.getProperty("some.property");
    }
});
```

**Precauciones**:
- No usar inputs del caller con doPrivileged
- Mantener secciones privilegiadas pequeñas
- Verificar que return value no expose información sensible

### Caller-Sensitive Methods
APIs que varían comportamiento según class loader del caller inmediato:
- `Class.newInstance` (deprecated)
- `Class.forName`
- `ClassLoader.getSystemClassLoader`
- `Method.invoke`
- Reflection APIs

**Regla**: No invocar en nombre de código no confiable.

### Transferencia de contexto
Almacenar AccessControlContext para uso posterior:
```java
AccessControlContext acc = AccessController.getContext();
// ... más tarde ...
AccessController.doPrivileged(action, acc);
```

## Principios de isolation

### Separar procesos
- Usar JVMs separados para código no confiable
- Aislar por origen (diferentes websites, usuarios)
- Grant diferentes capabilities y OS permissions

### Class loaders
- Class loaders separados para código no confiable
- Library class loader como parent de application class loader
- Prevenir package-private access entre unrelated code

### Mutable statics
- Breach common de isolation
- Cualquier código puede interferir
- Tratar private statics como si fueran public

## Métodos que actualizan estado global
Requieren extrema precaución:
- `System.setProperties`, `System.setProperty`
- `Thread.setDefaultUncaughtExceptionHandler`
- `Locale.setDefault`, `TimeZone.setDefault`
- Varios en `java.net`, `javax.net.ssl`, `javax.sql`

## Véase también
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/java]]
