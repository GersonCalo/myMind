---
tipo: fuente
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: []
etiquetas: [java, core-libraries, jdk-21, oracle-documentation]
---

# Resumen: Java Core Libraries (Java SE 21)

## Información de la fuente
- **Título**: Core Libraries
- **Fuente**: https://docs.oracle.com/en/java/javase/21/core/java-core-libraries1.html
- **Fecha de publicación**: 2025-10-20
- **Fecha de acceso**: 2026-05-07
- **Descripción**: Documentación oficial de Oracle sobre las bibliotecas core de Java SE 21

## Puntos clave

### Visión general
Las core libraries consisten en clases utilizadas por muchas partes del JDK, con funcionalidad cercana a la VM que no está explícitamente incluida en otras áreas (como seguridad). Proporcionan información actualizada para usar algunas de las core libraries.

### Bibliotecas y APIs principales

#### 1. Serialization Filtering
- Mecanismo para prevenir vulnerabilidades de deserialización
- Permite definir filtros basados en patrones o crear filtros personalizados

#### 2. Enhanced Deprecation
- La semántica de deprecación incluye si una API puede ser eliminada en un futuro cercano

#### 3. XML Catalog API
- Permite implementar un catálogo XML local

#### 4. Java Collections Framework
- Arquitectura unificada para representar y manipular colecciones
- Permite manipular colecciones independientemente de los detalles de su representación
- Ejemplo: ArrayList representa un grupo de objetos

#### 5. Process API
- Permite iniciar, recuperar información y gestionar procesos nativos del sistema operativo

#### 6. Preferences API
- Permite a las aplicaciones gestionar datos de preferencia y configuración

#### 7. Java Logging Overview
- Visión general del sistema de logging de Java

#### 8. Java NIO
- Nuevas E/S de Java para operaciones de entrada/salida de alto rendimiento

#### 9. Java Networking
- Proporciona clases para funcionalidad de redes
- Incluye direccionamiento, clases para usar URLs y URIs, clases de socket para conectar a servidores
- Funcionalidad de seguridad de redes
- Consiste en diversos paquetes y módulos

#### 10. Pseudorandom Number Generators
- Los generadores de números aleatorios en Java SE son más precisamente llamados PRNGs
- Crean una serie de números basada en un algoritmo determinista

#### 11. Foreign Function and Memory API (FFM)
- Permite a los programas Java interoperar con código y datos fuera del runtime de Java
- Permite llamar a bibliotecas nativas y procesar datos nativos sin JNI
- Invoca funciones extranjeras, código fuera de la JVM, y accede de forma segura a memoria extranjera

#### 12. Scoped Values
- Valores que pueden compartirse de forma segura y eficiente a métodos sin usar parámetros de método

#### 13. Concurrency
- API poderosas y extensibles para utilidades de hilos de alto rendimiento
- Incluye pools de hilos y colas bloqueantes
- Proporciona primitivas de bajo nivel para programación concurrente avanzada
- Libera al programador de la necesidad de crear estas utilidades manualmente (similar al Collections Framework)

#### 14. Internationalization Overview
- Visión general de la internacionalización en Java Platform, Standard Edition

#### 15. RMI (Remote Method Invocation)
- Recomendaciones de seguridad para RMI
- Uso de fábricas de sockets personalizadas con Java RMI

#### 16. JAXP
- Java API for XML Processing (sección incompleta en la fuente)

## Conexiones con conceptos existentes
- Relacionado con: [[conceptos/java]], [[conceptos/seguridad-en-software]]
- **Serialization Filtering** → [[conceptos/serializacion]], [[conceptos/deserializacion]]
- **FFM API** → alternativa moderna a [[conceptos/jni]]
- **Process API** → relevante para [[conceptos/inyeccion]] (command line injection)
- **Java Logging** → relevante para seguridad (Guideline 2-2: no loguear datos sensibles)
- **Concurrency** → relacionado con [[conceptos/inmutabilidad]] (thread-safety)
- **RMI Security** → relacionado con [[conceptos/deserializacion]]
- **Clean Code**: Las core libraries bien diseñadas son ejemplo de [[conceptos/codigo-limpio]] aplicado a nivel de plataforma — APIs con interfaces coherentes (Guideline 0-6: Encapsulate)
- Entidades: [[entidades/oracle]]