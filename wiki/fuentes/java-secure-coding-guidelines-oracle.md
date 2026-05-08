---
tipo: fuente
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: []
etiquetas: [java, seguridad, coding-guidelines, oracle, mejores-practicas]
---

# Resumen: Secure Coding Guidelines for Java SE (Oracle)

## Información de la fuente
- **Título**: Secure Coding Guidelines for Java SE
- **Fuente**: https://www.oracle.com/java/technologies/javase/seccodeguide.html
- **Autor**: Oracle
- **Versión**: 11.0
- **Fecha de publicación**: Junio 2025
- **Fecha de acceso**: 2026-05-07

## Visión general
Guía comprehensiva de Oracle con lineamientos de codificación segura para Java. Cubre desde principios fundamentales hasta temas avanzados como serialización, control de acceso, y seguridad en JNI. El documento se actualiza periódicamente para cubrir nuevas versiones de Java SE.

## Principios fundamentales (Sección 0)

### Filosofía de seguridad
- **Obviamente sin fallos > Sin fallos obvios**: Código que no requiere lógica clever para ver que es seguro
- **Diseñar APIs con seguridad en mente**: Es más difícil retrofitar seguridad
- **Principio de menor privilegio**: Código con mínimos permisos necesarios
- **Establecer límites de confianza**: Datos que cruzan boundaries deben ser sanitizados
- **Minimizar chequeos de seguridad**: Java es lenguaje de capacidades-objeto
- **Encapsular**: Campos privados, evitar accessors
- **Documentar información de seguridad**: Permisos, excepciones, caller sensitivity
- **Asegurar código de terceros**: Track updates, entender modelos de seguridad

## Prevención de Denial of Service (Sección 1)

### Ataques comunes
- **Zip bombs**: Archivos altamente comprimidos
- **Billion laughs attack**: Expansión de entidades XML
- **Hash collision attacks**: Forzar O(n²) en HashMap
- **Catastrophic regex backtracking**
- **Deserialización maliciosa**: Uso ilimitado de memoria/CPU
- **Integer overflow**: En chequeos de límites

### Defensas
- Usar `try-with-resources` para liberar recursos
- `Math.addExact()` para evitar overflow
- `Objects.checkFromIndexSize()` (Java 9+)
- No usar input de usuario como keys en HashMap/HashSet
- Configurar `XMLConstants.FEATURE_SECURE_PROCESSING`

## Información confidencial (Sección 2)

- **Sanitizar excepciones**: No revelar paths, nombres de usuario, layout del sistema
- **No loguear información sensible**: SSNs, passwords nunca en logs
- **Considerar purgar memoria**: Zero memory después de uso (aunque VM/OS pueden dejar copias)

## Inyección e inclusión (Sección 3)

### Tipos de inyección
- **SQL injection**: Usar `PreparedStatement` en lugar de `Statement`
- **XSS/XML Injection**: Sanitizar datos antes de incluir en HTML/XML
- **XXE attacks**: Restringir DTDs y entidades externas
- **Command line injection**: No poner datos no confiables en command line
- **Floating point injection**: Sanitizar NaN e Infinity

### APIs que ejecutan código no confiable
- Scripting API (`javax.script`)
- XSLT extensions
- JavaBeans Long Term Persistence
- RMI, LDAP, JNDI
- Annotation processors

## Mutabilidad (Sección 6)

### Problemas de mutabilidad
- Objetos mutables pueden cambiar después/durante ejecución de métodos
- TOCTOU (Time-of-check, time-of-use) exploits
- Subclasses pueden comportarse incorrectamente

### Defensas
- **Preferir inmutabilidad**: Previene problemas asociados
- **Crear copias defensivas**: De outputs mutables e inputs no confiables
- **No usar `Cloneable`**: Problemático y error-prone
- **Usar `IdentityHashMap`**: Cuando equals puede ser overrideado
- **Campos static públicos deben ser final**
- **Colecciones inmodificables**: `List.of()`, `Set.of()`, `Map.of()` (Java 9+)

## Serialización y Deserialización (Sección 8)

**Advertencia clave: Deserialización de datos no confiables es inherentemente peligrosa y debe evitarse.**

### Riesgos
- Serialización crea interfaz pública a todos los campos
- Deserialización crea instancia sin invocar constructor
- Puede bypassear chequeos de seguridad

### Defensas
- Evitar serialización en clases security-sensitive
- Usar campos `transient` para datos sensibles
- Duplicar chequeos de seguridad en `readObject`/`writeObject`
- **Serialization Filtering** (JDK 9+, mejorado en JDK 17)
- Preferir allow-lists sobre reject-lists

## Control de acceso (Sección 9)

**Nota: Security manager deprecado en Java 17, deshabilitado permanentemente en Java 24.**

### Conceptos clave
- **doPrivileged**: Ejecuta con permisos del caller, truncando stack check
- **Caller-sensitive methods**: APIs que varían comportamiento según class loader del caller inmediato
- **Transferencia de contexto**: Store AccessControlContext para uso posterior
- **Aislamiento**: Usar class loaders separados para código no confiable

### Caller-sensitive methods a evitar con código no confiable
- `Class.newInstance` (deprecated)
- `Class.forName`
- `ClassLoader.getSystemClassLoader`
- `Method.invoke`
- Reflection APIs (`setAccessible`, etc.)

## JNI Security (Apéndice A)

### Principios
- **Evitar JNI cuando sea posible**: Código nativo cae a nivel de seguridad C/C++
- **Wrapper methods**: Métodos nativos deben ser private, expuestos via wrapper Java que valida
- **Validar en ambos lados**: Java y native deben validar input
- **Secure library loading**: No cargar librerías en nombre de código no confiable
- **Manejar excepciones**: Native code debe checkear excepciones Java explícitamente

## Conexiones con conceptos existentes
- Relacionado con: [[conceptos/java]], [[conceptos/seguridad-en-software]]
- Validación cruzada con clean code: [[conceptos/codigo-limpio]], [[conceptos/deuda-tecnica]], [[conceptos/refactorizacion]], [[conceptos/code-smells]]
- Conceptos de seguridad: [[conceptos/serializacion]], [[conceptos/inmutabilidad]], [[conceptos/inyeccion]], [[conceptos/deserializacion]], [[conceptos/jni]], [[conceptos/control-de-acceso]]
- Entidades: [[entidades/oracle]]
