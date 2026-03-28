# Component Architecture

**Criticidad:** 🟠 Muy probable — especialmente para roles lead
**Técnica:** Diagrama + Coding
**Estado:** pendiente

---

## Qué se evalúa en una entrevista senior/lead

Para un lead, esta es una de las áreas más importantes. Esperan que puedas **diseñar sistemas de componentes** que escalen: que sean reutilizables sin ser over-engineered, que tengan APIs claras, y que otros developers puedan usarlos sin leer el código fuente. También que conozcas los trade-offs de cada patrón.

---

## Preguntas típicas

### Patrones de componentes
- ¿Qué patrones de componentes conocés? Explicá compound components, render props y HOCs.
- ¿Cuándo usarías cada patrón? ¿Cuáles son sus limitaciones?
- ¿Qué es el patrón de componentes controlados vs no controlados?
- ¿Cómo harías un componente que sea flexible sin ser demasiado genérico?

### Design Systems
- ¿Cómo diseñarías una librería de componentes desde cero?
- ¿Qué es atomic design? ¿Lo aplicarías tal cual o lo adaptarías?
- ¿Cómo documentarías componentes? ¿Qué rol tiene Storybook?
- ¿Cómo manejarías el versionado de una librería de componentes?
- ¿Cómo garantizarías consistencia visual entre equipos?

### Estructura de proyectos
- ¿Cómo estructurarías un proyecto React grande? (carpetas, módulos, features)
- ¿Cuál es tu criterio para separar un componente en partes más chicas?
- ¿Cuándo un componente es demasiado grande?
- ¿Cómo evitás la dependencia circular entre módulos?

### APIs de componentes
- ¿Cómo diseñarías la API de un componente `<Select>` flexible?
- ¿Cómo manejarías la extensibilidad con `className` y `style` props?
- ¿Qué es el patrón de "slots" en componentes?

### SOLID en frontend / React
- Explicá los 5 principios SOLID. ¿Cuáles aplican más en frontend?
- ¿Cómo aplicarías el Single Responsibility Principle a un componente React?
- ¿Qué es el Open/Closed Principle? Dame un ejemplo con componentes.
- ¿Cómo aplicarías el Dependency Inversion Principle en React?
- ¿Cuándo SOLID puede ser over-engineering en frontend?

### Inversion of Control en React
- ¿Qué es Inversion of Control (IoC)? ¿Cómo se aplica en React?
- ¿Cómo el patrón de compound components implementa IoC?
- ¿Cómo los custom hooks implementan IoC?
- ¿Cuál es la diferencia entre IoC y dependency injection?
- Mostrá un ejemplo concreto de IoC en un componente React antes y después.

---

## Contenido

> Se completa progresivamente en cada conversación de estudio.

---

## Ejercicios / Diagramas

> Se agregan a medida que se practican.
