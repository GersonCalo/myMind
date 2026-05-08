---
tipo: concepto
creado: 2026-05-07
actualizado: 2026-05-08
fuentes: ["[[fuentes/java-secure-coding-guidelines-oracle]]", "[[fuentes/refactoring-guru]]"]
etiquetas: [seguridad, java, desarrollo, clean-code]
---

# Seguridad en Software

## Visión general
La seguridad en software es la práctica de desarrollar programas que protejan contra accesos no autorizados, ataques maliciosos, y comportamientos inesperados. En Java, la plataforma proporciona mecanismos de seguridad integrados, pero seguir mejores prácticas de codificación es esencial.

## Principios fundamentales

### Obviamente sin fallos > Sin fallos obvios
El código seguro no debe requerir lógica clever para verificar que es seguro. Diseño claro y simple es preferible.

### Principio de menor privilegio
Código debe ejecutarse con los mínimos permisos necesarios para funcionar. Esto limita el daño potencial de cualquier vulnerabilidad.

### Establecer límites de confianza
- Datos que cruzan boundaries de confianza deben ser sanitizados y validados
- Código que asegura integridad de boundaries debe tener su propia integridad asegurada
- No confiar en comportamiento de sistemas externos para seguridad

### Encapsulamiento
- Campos de objetos deben ser privados
- Accessors deben evitarse cuando sea posible
- Interfaces deben formar conjuntos coherentes de comportamientos

## Seguridad en Java

### Ventajas inherentes
- **Type-safe**: Previene ciertos tipos de errores
- **Gestión automática de memoria**: Reduce riesgos de buffer overflow
- **Bounds-checking en arrays**: Previene accesos fuera de límites
- **Resistente a stack-smashing**: Comparado con C/C++

### Áreas de atención
- [[conceptos/serializacion]] y [[conceptos/deserializacion]]
- [[conceptos/inmutabilidad]]
- [[conceptos/inyeccion]]
- [[conceptos/control-de-acceso]]
- [[conceptos/jni]]

## Mejores prácticas generales

1. Validar inputs de fuentes no confiables
2. Sanitizar outputs antes de mostrar
3. Usar bibliotecas bien probadas en lugar de código ad hoc
4. Mantener dependencias actualizadas con security patches
5. Documentar información de seguridad en APIs
6. Evitar duplicación de código y datos

## Seguridad y Código Limpio

Varios principios de seguridad coinciden directamente con principios de [[codigo-limpio]], reforzando que el clean code no es solo mantenibilidad — es también seguridad:

| Principio de seguridad (Oracle) | Principio de clean code |
|---|---|
| **0-2: Avoid duplication** — código duplicado causa inconsistencia cuando cambios no se aplican a todas las copias | El código limpio **no contiene duplicación** — cada cambio en código duplicado requiere recordar cada instancia |
| **0-0: Prefer obviously no flaws** — no debe requerir lógica clever para verificar que es seguro | El código limpio **es obvio para otros programadores** |
| **0-6: Encapsulate** — campos private, accessors evitados, interfaces coherentes | El código limpio tiene un **número mínimo de clases y partes móviles** |
| **6-1: Prefer immutability** — objetos inmutables previenen modificaciones inesperadas | Menos estado mutable = menos bugs = código más limpio |

> "Retrofitting security into existing APIs is more difficult and error-prone." — Oracle Guideline 0-1

Esto es [[deuda-tecnica]] aplicada a seguridad: posponer seguridad = acumular interés que ralentiza el desarrollo futuro. Cada code smell es también un potencial vector de ataque o punto ciego de seguridad.

## Véase también
- [[conceptos/java]]
- [[conceptos/codigo-limpio]]
- [[conceptos/deuda-tecnica]]
- [[conceptos/refactorizacion]]
- [[conceptos/code-smells]]
- [[fuentes/java-secure-coding-guidelines-oracle]]
- [[fuentes/refactoring-guru]]
