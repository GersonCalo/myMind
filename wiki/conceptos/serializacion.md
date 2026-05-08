---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [java, serializacion, seguridad, clean-code]
---

# Serialización

## Visión general
La serialización en Java es el proceso de convertir un objeto en un stream de bytes para almacenamiento o transmisión. La deserialización es el proceso inverso. Ambos presentan riesgos significativos de seguridad si no se manejan correctamente.

## Riesgos de seguridad

### Serialización
- Crea interfaz pública efectiva a todos los campos del objeto
- Agrega un constructor público oculto a la clase
- Puede bypassear chequeos de seguridad en `writeObject`

### Deserialización
- **Inherentemente peligrosa con datos no confiables**
- Crea nueva instancia sin invocar constructor
- Puede bypassear validación de inputs
- Permite creación de objetos con estado arbitrario

## Defensas recomendadas

### Evitar serialización en clases security-sensitive
- No hacer serializables clases que manejan datos sensibles
- Evitar hacer lambdas serializables sin consideración cuidadosa

### Proteger datos sensibles
- Declarar campos sensibles como `transient`
- Definir `serialPersistentFields` apropiadamente
- Implementar `writeObject` con `putField` selectivo
- Usar `writeReplace` para reemplazar con serial proxy
- Implementar interfaz `Externalizable`

### Duplicar chequeos de seguridad
- Chequeos en constructores deben duplicarse en `readObject`/`readObjectNoData`
- Chequeos en métodos de modificación deben duplicarse en `readObject`
- Chequeos en métodos de acceso deben duplicarse en `writeObject`

### Serialization Filtering (JDK 9+)
- Validar clases antes de deserializar
- Preferir allow-lists sobre reject-lists
- Configurar filtros programáticamente o via system properties
- JDK 17 añadió filtros context-specific (JEP 415)

## Patrones seguros

### readObject seguro
```java
private void readObject(ObjectInputStream in) 
    throws IOException, ClassNotFoundException {
    ObjectInputStream.GetField fields = in.readFields();
    this.data = ((byte[])fields.get("data")).clone();
}
```

### Flag de inicialización
```java
private transient boolean initialized;

private void readObject(ObjectInputStream in) {
    // ... lógica de deserialización ...
    this.initialized = true; // Última acción
}
```

## Véase también
- [[conceptos/deserializacion]]
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/java]]
