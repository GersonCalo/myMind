---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-07
fuentes: ["[[fuentes/java-core-libraries-oracle-2021]]", "[[fuentes/java-secure-coding-guidelines-oracle]]"]
etiquetas: [lenguaje-de-programacion, plataforma, oracle]
---

# Java

## Visión general
Java es un lenguaje de programación orientado a objetos y una plataforma de computo desarrollada por Oracle. Se caracteriza por su filosofía "escribe una vez, ejecuta en cualquier lugar" (WORA) gracias a la Máquina Virtual Java (JVM).

## Características principales
- **Orientado a objetos**: Todo en Java es un objeto (excepto tipos primitivos)
- **Independiente de plataforma**: Bytecode que se ejecuta en cualquier JVM
- **Fuertemente tipado**: El tipo de cada variable se conoce en tiempo de compilación
- **Recolección de basura automática**: Gestión automática de memoria
- **Seguro**: Verificación de bytecode, gestión de permisos, sandboxing

## Ecosistema
- **JDK** (Java Development Kit): Herramientas para desarrollar en Java
- **JRE** (Java Runtime Environment): Entorno para ejecutar aplicaciones Java
- **JVM** (Java Virtual Machine): Máquina virtual que ejecuta bytecode Java

## Bibliotecas core
Java incluye un amplio conjunto de bibliotecas estándar (core libraries) que proporcionan funcionalidad esencial:

- **Java Collections Framework**: Arquitectura unificada para colecciones de objetos
- **Java NIO**: Nuevas E/S de alto rendimiento
- **Java Networking**: Funcionalidad para comunicación en redes
- **Java Concurrency API**: Utilidades para programación concurrente
- **Java Logging**: Sistema de registro de eventos
- **Java Preferences API**: Gestión de preferencias de aplicación
- **Java Process API**: Gestión de procesos del sistema operativo
- **Foreign Function & Memory API**: Interoperación con código nativo
- **Serialization Filtering**: Protección contra vulnerabilidades de deserialización
- **Internationalization (i18n)**: Soporte para múltiples idiomas y regiones

## Ediciones
- **Java SE** (Standard Edition): Edición básica para aplicaciones de escritorio y servidores
- **Java EE** (Enterprise Edition): Edición para aplicaciones empresariales (ahora Jakarta EE)
- **Java ME** (Micro Edition): Edición para dispositivos embebidos y móviles

## Historial de versiones
- Java 1.0 (1996): Lanzamiento inicial
- Java 5 (2004): Introducción de genéricos, anotaciones, enum, varargs, foreach
- Java 8 (2014): Lambdas, Streams API, fecha y hora mejorada
- Java 9 (2017): Sistema de módulos (Project Jigsaw)
- Java 11 (2018): Versión LTS con eliminación de algunos módulos
- Java 17 (2021): Versión LTS actual
- Java 21 (2023): Última versión LTS con características como virtual threads, pattern matching, registros, sealed classes

## Relaciones
- **Implementaciones**: OpenJDK (referencia), Oracle JDK, Azul Zulu, Amazon Corretto
- **Lenguajes relacionados**: Kotlin, Scala, Groovy, Clojure (ejecutan en JVM)
- **Frameworks populares**: Spring, Hibernate, Struts, JavaServer Faces

## Véase también
- [[conceptos/java-collections-framework]]
- [[conceptos/java-nio]]
- [[conceptos/java-networking]]
- [[conceptos/concurrencia]]
- [[conceptos/foreign-function-memory]]
- [[conceptos/scoped-values]]
- [[conceptos/core-libraries]]
- [[conceptos/seguridad-en-software]]
- [[conceptos/serializacion]]
- [[conceptos/deserializacion]]
- [[conceptos/inmutabilidad]]
- [[conceptos/inyeccion]]
- [[conceptos/jni]]
- [[conceptos/control-de-acceso]]
- [[entidades/oracle]]
- [[entidades/openjdk]]