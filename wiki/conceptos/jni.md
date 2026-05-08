---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [java, jni, native-code, seguridad, clean-code]
---

# JNI (Java Native Interface)

## Visión general
JNI es la interfaz de programación que permite a código Java interactuar con código nativo (C, C++, assembler). Permite llamar funciones nativas y embeber una JVM en aplicaciones nativas.

## Riesgos de seguridad

### Caída a nivel de seguridad C/C++
- Código nativo no tiene protección automática de Java
- Vulnerable a buffer overflows, heap corruption
- No tiene bounds-checking automático
- Pointer arithmetic explícito

### Viola reglas de visibilidad de Java
- Código nativo puede acceder a cualquier memoria
- No limitado por access controls de Java
- Puede registrar native methods y rebind bindings
- Puede subvertir integridad del proceso JRE

## Mejores prácticas de seguridad

### JNI-1: Solo usar JNI cuando necesario
- Identificar alternativas en Java primero
- Mantener código nativo mínimo para reducir attack surface
- JNI burdens development chain completo

### JNI-2: Entender threat model de C/C++
- Usar herramientas de heap checking (valgrind, guardmalloc)
- Prevenir memory leaks con symmetrical alloc/free
- Conocer exploitabilidad de native antipatterns

### JNI-3: Esperar violación de visibilidad
- Código nativo puede acceder a archivos, memoria, sockets
- No confiar en isolation de Java una vez en native code
- Revisar dependencias por security issues

### JNI-4: Asegurar desde lado Java
- Métodos nativos deben ser `private`
- Exponer via wrapper methods que validan input
- Sanitizar datos antes de pasar a JNI
- Mantener native memory addresses en campos private

```java
public final class NativeMethodWrapper {
    private native void nativeOperation(byte[] data, int offset, int len);
    
    public void doOperation(byte[] data, int offset, int len) {
        data = data.clone(); // Copiar input mutable
        
        // Validar con overflow check
        int test = Math.addExact(offset, len);
        if (offset < 0 || len < 0 || test > data.length) {
            throw new IllegalArgumentException();
        }
        
        nativeOperation(data, offset, len);
    }
}
```

### JNI-5: Testear acceso concurrente
- Aplicar sincronización apropiada
- Prefer atomics sobre locks
- Minimizar critical sections
- Prevenir race conditions y memory corruption

### JNI-6: Secure library loading
- No invocar `loadLibrary` en nombre de código no confiable
- No colocar en bloques privilegiados
- Evitar RPATH relativo
- Inspeccionar con herramientas como checksec

### JNI-7: Validar en language boundary
- Revalidar input en lado nativo
- Usar `-Xcheck:jni` para catching issues
- Bloquear valores negativos en parámetros primitivos
- Type-confusion es riesgo (todo es `jobject`)

### JNI-8: Manejar excepciones
- Native code no tiene soporte directo para excepciones Java
- Checkear explícitamente después de operaciones
- Muchas JNI APIs retornan NULL en excepción
- Checkear en loops largos

### JNI-9: Seguir secure development practices
- Enable stack cookies
- Address Space Layout Randomization (ASLR)
- Non-executable (NX) memory pages
- Pure 64-bit builds cuando sea posible

### JNI-10: Bundled JVMs actualizados
- Regularmente actualizar con critical patch updates
- Minimizar customización de JRE directory
- Seguir secure baselines de Java

## Véase también
- [[conceptos/seguridad-en-software]]
- [[conceptos/codigo-limpio]]
- [[conceptos/java]]
