# State Management

**Criticidad:** 🟠 Muy probable
**Técnica:** Diagrama + Explain-it-back
**Estado:** pendiente

---

## Qué se evalúa en una entrevista senior/lead

Esperan que puedas **justificar decisiones de arquitectura de estado**: por qué elegiste una herramienta sobre otra, qué trade-offs implica, cómo escala. No es memorizar APIs — es demostrar que entendés los problemas que cada solución resuelve y sus limitaciones.

---

## Preguntas típicas

### Decisiones de arquitectura
- ¿Cuándo usarías Context API, Zustand, Redux o TanStack Query?
- ¿Cuáles son los problemas del prop drilling? ¿Cómo los resolvés?
- ¿Qué problemas tiene Context API para estado global que cambia frecuentemente?
- ¿Por qué migraste de Context a Zustand en Intelitrex? ¿Qué ganaste?

### Zustand
- ¿Cómo funciona Zustand internamente?
- ¿Cómo evitás re-renders innecesarios con Zustand?
- ¿Cómo estructurás stores en una app grande? ¿Un store o múltiples?
- ¿Cómo manejarías estado derivado en Zustand?

### TanStack Query
- ¿Cómo funciona TanStack Query? ¿Qué problema resuelve?
- Explicá el concepto de stale-while-revalidate.
- ¿Cuál es la diferencia entre `staleTime` y `cacheTime`?
- ¿Cuándo usarías `invalidateQueries` vs `setQueryData`?
- ¿Cómo manejarías mutaciones optimistas?

### Redux
- ¿Cuáles son los principios de Redux? ¿Cuándo tiene sentido usarlo?
- ¿Qué es Redux Toolkit y qué problemas resuelve frente a Redux vanilla?
- ¿Qué es el patrón flux?

### Estado de formularios
- ¿Cómo manejarías el estado de un formulario complejo con validaciones?
- ¿Usarías React Hook Form, Formik o estado local? ¿Por qué?

---

## Contenido

> Se completa progresivamente en cada conversación de estudio.

---

## Ejercicios / Diagramas

> Se agregan a medida que se practican.
