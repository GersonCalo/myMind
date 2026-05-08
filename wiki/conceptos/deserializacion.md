---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [java, deserializacion, seguridad, vulnerabilidades, clean-code]
---

# Deserialización

## Visión general
La deserialización es el proceso de reconstruir un objeto desde un stream de bytes. En Java, esto presenta riesgos de seguridad significativos porque crea objetos sin invocar constructores, bypasseando validación y chequeos de seguridad.

## Por qué es peligrosa

### Bypassea constructores
- La deserialización crea nuevas instancias sin llamar a ningún constructor
- Chequeos de seguridad en constructores son omitidos
- Validación de inputs no ocurre

### Acceso a campos privados
- La serialización proporciona interfaz a todos los campos
- Controles de acceso del lenguaje son sidestepped
- Attackers pueden analizar serialized byte streams

### Ejecución de código arbitrario
- Objetos maliciosos pueden ejecutar código durante deserialización
- `readObject` puede contener lógica hostil
- Cadenas de deserialización pueden trigger comportamientos inesperados

## Defensas

### Evitar deserialización de datos no confiables
- **Regla de oro**: No deserializar datos de fuentes no confiables
- Si es unavoidable, usar con extrema precaución

### Serialization Filtering (JDK 9+)
- Validar clases antes de deserializar
- Configurar filtros programáticamente:
  ```java
  ObjectInputFilter filter = ObjectInputFilter.Config.createFilter(
      "java.base/java.lang.String;!*");
  ```
- Configurar via system properties o security properties
- JDK 17: Filtros context-specific (JEP 415)

### Allow-lists vs Reject-lists
- **Allow-lists** (preferido): Especificar qué clases están permitidas
- **Reject-lists**: Especificar qué clases están bloqueadas
  - Problema: Subclasses de clases rechazadas aún pueden deserializarse
  - Difícil enumerar todas las clases potencialmente peligrosas

### Patrones seguros

#### readObject con validación
```java
private void readObject(ObjectInputStream in) 
    throws IOException, ClassNotFoundException {
    ObjectInputStream.GetField fields = in.readFields();
    // Validar y copiar antes de asignar
    this.data = ((byte[])fields.get("data")).clone();
    if (!isValid(this.data)) {
        throw new InvalidObjectException("Invalid data");
    }
}
```

#### Flag de inicialización
```java
private transient boolean initialized;

private void readObject(ObjectInputStream in) {
    // ... deserializar campos ...
    this.initialized = true; // Última acción antes de return
}

public void doSomething() {
    if (!initialized) {
        throw new IllegalStateException("Not initialized");
    }
    // ... lógica normal ...
}
```

#### Pimpl pattern
```java
public class PublicClass {
    private final Impl impl;
    
    public PublicClass() {
        this.impl = new Impl();
    }
    
    // Delegar todos los métodos a impl
}

class Impl {
    // Lógica real aquí
    // Si no se inicializa completamente, NullPointerException
}
```

## Mejores prácticas

1. No hacer clases security-sensitive serializables
2. Usar campos `transient` para datos sensibles
3. Duplicar chequeos de seguridad en `readObject`
4. Usar `readFields()` en lugar de `defaultReadObject()`
5. Crear copias de objetos mutables deserializados
6. Implementar Serialization Filtering
7. Preferir formatos alternativos (JSON, Protocol Buffers)

## Véase también
- [[conceptos/serializacion]]
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/java]]
