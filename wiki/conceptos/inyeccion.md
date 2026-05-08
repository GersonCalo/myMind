---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [seguridad, inyeccion, vulnerabilidades, clean-code]
---

# Inyección

## Visión general
Los ataques de inyección ocurren cuando datos crafted maliciosamente causan que un programa interprete información como código o instrucciones, resultando en cambios de control no anticipados.

## Tipos comunes de inyección

### SQL Injection
- **Causa**: Construir sentencias SQL dinámicas con input no confiable
- **Defensa**: Usar `PreparedStatement` o `CallableStatement`
- **Evitar**: Concatenación de strings para construir SQL

```java
// Incorrecto
String sql = "SELECT * FROM users WHERE name = '" + userInput + "'";

// Correcto
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM users WHERE name = ?"
);
stmt.setString(1, userInput);
```

### Cross-Site Scripting (XSS)
- **Causa**: Incluir datos no sanitizados en output HTML
- **Defensa**: Sanitizar/escape datos antes de incluir en HTML
- **Usar**: Bibliotecas de sanitización probadas

### XML External Entity (XXE)
- **Causa**: DTDs permiten definir entidades con URLs (archivos locales, HTTP)
- **Defensa**: 
  - Configurar `XMLConstants.FEATURE_SECURE_PROCESSING`
  - Deshabilitar DTDs o entidades externas
  - Usar configuración restrictiva del parser XML

### Command Line Injection
- **Causa**: Pasar datos no confiables en command line de procesos
- **Defensa**:
  - Usar argumentos codificados (Base64)
  - Pasar via archivos temporales
  - Usar inherited channels

### Inyección de valores flotantes excepcionales
- **Causa**: NaN o Infinity de input no confiable
- **Defensa**: Sanitizar con `Double.isNaN()` y `Double.isInfinite()`

## Principios de defensa

1. **Validar antes de usar**: Input de fuentes no confiables debe validarse
2. **Parsear y canonicalizar antes de validar**
3. **Rechazar datos inválidos**: No intentar corregir
4. **Usar bibliotecas probadas**: No código ad hoc para formatting
5. **Sanitizar en el contexto correcto**: HTML, XML, SQL tienen necesidades diferentes

Estos principios son una manifestación concreta de [[codigo-limpio]]: usar `PreparedStatement` en vez de concatenar strings hace el código más obvio y menos propenso a errores.

## APIs que pueden ejecutar código no confiable

- Scripting API (`javax.script`)
- XSLT extensions
- JavaBeans Long Term Persistence
- RMI (carga de código remoto)
- LDAP (carga de código remoto)
- JNDI lookups
- Annotation processors
- Java Sound (Soundbank loading)

## Véase también
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/serializacion]]
