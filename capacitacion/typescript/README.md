# TypeScript

**Criticidad:** 🔴 Crítico — base de cualquier rol frontend moderno
**Técnica:** Coding + Multiple choice
**Estado:** pendiente

---

## Qué se evalúa en una entrevista senior/lead

No esperan que memorices todos los utility types. Esperan que entiendas el **sistema de tipos de TS**: cuándo es estructural, cómo funciona la inferencia, cómo modelar dominios complejos con tipos. Para un senior/lead también importa demostrar que usás TypeScript para prevenir bugs reales, no solo para satisfacer el compilador.

---

## Preguntas típicas

### Fundamentos
- ¿Cuál es la diferencia entre `type` e `interface`? ¿Cuándo usás cada uno?
- ¿Qué es el structural typing? ¿Cómo difiere del nominal typing?
- ¿Cuál es la diferencia entre `unknown`, `any` y `never`?
- ¿Qué es el type narrowing? Mostrá un ejemplo con `typeof`, `instanceof` y type guards.
- ¿Qué es un discriminated union? Dame un caso de uso real.

### Generics
- ¿Qué son los generics y para qué sirven?
- ¿Cómo agregarías constraints a un generic?
- Escribí una función genérica `pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K>`.
- ¿Cómo hacés un componente React genérico en TypeScript?

### Utility Types
- Explicá y mostrá ejemplos de: `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `ReturnType`, `Parameters`.
- ¿Cuándo usarías `Partial` en un formulario?

### Tipos avanzados
- ¿Qué son los conditional types? Escribí un ejemplo.
- ¿Qué son los mapped types? Construí uno custom.
- ¿Qué es `infer`? ¿Para qué sirve?
- ¿Qué son los template literal types?
- ¿Qué son los declaration files (`.d.ts`) y cuándo los escribís vos?

### En la práctica
- ¿Cómo tipás una respuesta de API que puede variar?
- ¿Cómo evitás el `as any` cuando TS no infiere bien el tipo?
- ¿Cómo tipás un componente que acepta diferentes variantes con props distintas?

---

## Multiple Choice — Ejemplos

> Se agregan preguntas de opción múltiple a medida que se estudia el tema.

---

## Contenido

> Se completa progresivamente en cada conversación de estudio.

---

## Ejercicios

> Se agregan a medida que se practican.
