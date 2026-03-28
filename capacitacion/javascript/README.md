# JavaScript Core

**Criticidad:** 🔴 Crítico — siempre aparece en entrevistas senior
**Técnica:** Coding + Explain-it-back
**Estado:** pendiente

---

## Qué se evalúa en una entrevista senior/lead

En este nivel no preguntan sintaxis básica. Esperan que puedas **explicar el motor** de JavaScript: cómo ejecuta el código, cómo maneja la memoria, qué decisiones de diseño tiene el lenguaje y por qué. También que puedas detectar bugs sutiles que vienen de no entender el runtime.

---

## Preguntas típicas

### Event Loop & Async
- Explicá cómo funciona el event loop. ¿Qué es la call stack, la task queue y la microtask queue?
- ¿Cuál es la diferencia entre una macrotask y una microtask? Dame ejemplos de cada una.
- ¿Qué imprime este código y por qué?
  ```js
  console.log('1')
  setTimeout(() => console.log('2'), 0)
  Promise.resolve().then(() => console.log('3'))
  console.log('4')
  ```
- ¿Cómo funciona async/await por debajo? ¿Qué relación tiene con las Promises?
- ¿Cuál es la diferencia entre `Promise.all`, `Promise.allSettled`, `Promise.race` y `Promise.any`?

### Closures & Scope
- ¿Qué es un closure? Dame un caso de uso real donde lo hayas aplicado.
- ¿Cuál es la diferencia entre scope léxico y dinámico?
- ¿Por qué este código no funciona como se espera y cómo lo arreglás?
  ```js
  for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100)
  }
  ```

### Prototype & Herencia
- Explicá el prototype chain. ¿Cómo funciona la herencia en JS?
- ¿Cuál es la diferencia entre `__proto__` y `prototype`?
- ¿Qué hace `Object.create()`?
- ¿Cuál es la diferencia entre herencia prototípica y clases en ES6?

### `this` Binding
- ¿Cómo se determina el valor de `this` en JavaScript?
- ¿Cuál es la diferencia entre `call`, `apply` y `bind`?
- ¿Por qué las arrow functions no tienen su propio `this`?

### Otros
- ¿Qué es el hoisting? ¿Afecta igual a `var`, `let`, `const` y funciones?
- ¿Cuál es la diferencia entre `==` y `===`? ¿Cuándo usarías `==`?
- ¿Qué es la coerción de tipos? Dame un ejemplo sorprendente.
- ¿Qué son los WeakMap y WeakSet? ¿Cuándo los usarías?
- ¿Cuál es la diferencia entre `null` y `undefined`?

---

## Contenido

> Se completa progresivamente en cada conversación de estudio.

---

## Ejercicios

> Se agregan a medida que se practican.
