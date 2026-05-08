---
tipo: concepto
creado: 2026-05-08
actualizado: 2026-05-08
fuentes: ["[[fuentes/refactoring-guru]]", "[[fuentes/java-secure-coding-guidelines-oracle]]"]
etiquetas: [deuda-tecnica, refactoring, ingenieria-de-software, seguridad]
---

# Deuda Técnica (Technical Debt)

La metáfora de la "deuda técnica" fue originalmente sugerida por **Ward Cunningham**.

## La Metáfora

Si obtienes un préstamo bancario, puedes hacer compras más rápido. Pagas extra por acelerar el proceso — no solo el principal, sino también intereses. Puedes acumular tanto interés que exceda tus ingresos totales, haciendo imposible el pago completo.

Lo mismo puede pasar con el código. Puedes acelerar temporalmente sin escribir tests para nuevas funcionalidades, pero esto gradualmente ralentizará tu progreso cada día hasta que eventualmente pagues la deuda escribiendo tests.

## Causas de la Deuda Técnica

### Presión de negocio
Circunstancias de negocio fuerzan a lanzar funcionalidades antes de que estén completamente terminadas. Aparecen parches y kludges para ocultar partes inacabadas.

### Falta de comprensión de las consecuencias
El empleador/management puede no entender que la deuda técnica tiene "intereses" en cuanto ralentiza el ritmo de desarrollo con el tiempo. Esto dificulta dedicar tiempo del equipo al refactoring porque no se percibe su valor.

### Fallo en combatir la coherencia estricta de componentes
Cuando el proyecto parece un monolito en vez de un producto de módulos individuales. Cualquier cambio en una parte afecta a otras. El desarrollo en equipo se dificulta porque es difícil aislar el trabajo de miembros individuales.

### Falta de tests
La falta de feedback inmediato fomenta workarounds rápidos pero riesgosos. En el peor caso, cambios se despliegan directo a producción sin testing previo. Las consecuencias pueden ser catastróficas (emails erróneos a miles de clientes, corrupción de base de datos).

### Falta de documentación
Ralentiza la incorporación de nuevas personas y puede detener el desarrollo si personas clave abandonan el proyecto.

### Falta de interacción entre miembros del equipo
Si la base de conocimiento no está distribuida en la empresa, la gente termina trabajando con entendimiento desactualizado. Se exacerba cuando desarrolladores junior son entrenados incorrectamente por sus mentores.

### Desarrollo simultáneo prolongado en varias ramas
Lleva a acumulación de deuda técnica que se incrementa al hacer merge. Cuantos más cambios aislados, mayor la deuda.

### Refactoring retrasado
Los requisitos del proyecto cambian constantemente. Partes del código se vuelven obsoletas y deben rediseñarse. Mientras más se retrasa el refactoring, más código dependiente habrá que retrabajar.

### Falta de monitoreo de cumplimiento
Cuando cada persona escribe código como le parece (igual que en su proyecto anterior).

### Incompetencia
Cuando el desarrollador simplemente no sabe escribir código decente.

## Deuda técnica y seguridad

La deuda técnica también se manifiesta en el dominio de la seguridad. Oracle Guideline 0-1 advierte:

> "Retrofitting security into existing APIs is more difficult and error-prone."

Posponer consideraciones de seguridad es una forma de deuda técnica que acumula interés: mientras más se retrasa, más código dependiente hay que retrabajar, y más vulnerabilidades potenciales se introducen. La [[seguridad-en-software]] y el [[codigo-limpio]] comparten este principio fundamental.

## Relación con otros conceptos
- [[codigo-limpio]] — el objetivo que la deuda técnica nos aleja de alcanzar
- [[refactorizacion]] — la herramienta principal para pagar la deuda técnica
- [[code-smells]] — indicadores visibles de deuda técnica en el código
- [[seguridad-en-software]] — la seguridad es también víctima de la deuda técnica
