# React

**Criticidad:** 🔴 Crítico — siempre aparece en entrevistas para roles React senior
**Técnica:** Coding + Explain-it-back
**Estado:** pendiente

---

## Qué se evalúa en una entrevista senior/lead

Esperan que entiendas **cómo React funciona por dentro**: el ciclo de renderizado, la reconciliación, la razón de ser de cada hook. Un senior no solo sabe *usar* React — sabe *cuándo no usarlo*, detecta renders innecesarios y conoce el costo de cada decisión. Para un lead también evalúan la capacidad de diseñar arquitecturas de componentes escalables.

---

## Preguntas típicas

### Renderizado & Reconciliación
- ¿Cómo funciona la reconciliación en React? ¿Qué es el Virtual DOM?
- ¿Qué es React Fiber y por qué fue introducido?
- ¿Cuándo re-renderiza un componente? Listá todas las razones.
- ¿Qué es el algoritmo de diffing? ¿Qué heurísticas usa?
- ¿Para qué sirve la prop `key`? ¿Qué pasa si usás el índice del array como key?

### Hooks
- ¿Cuál es la diferencia entre `useEffect` y `useLayoutEffect`? ¿Cuándo usarías cada uno?
- ¿Cuándo usás `useCallback`? ¿Y `useMemo`? ¿Y `React.memo`?
- ¿`useCallback` siempre mejora la performance? ¿Cuándo puede empeorarla?
- ¿Cuál es la diferencia entre `useRef` y `useState`?
- ¿Qué son las reglas de los hooks y por qué existen?
- ¿Cómo funciona `useReducer`? ¿Cuándo lo preferirías sobre `useState`?

### Custom Hooks
- ¿Qué hace que un custom hook sea bueno?
- Diseñá un custom hook para manejar un fetch con loading/error/data.
- ¿Cuál es la diferencia entre un custom hook y una función utilitaria?

### Performance
- ¿Cómo optimizarías una lista de 10.000 elementos en React?
- ¿Qué es la virtualización? ¿Conocés alguna librería?
- ¿Cómo detectás renders innecesarios en una app React?
- ¿Qué es el Concurrent Mode? ¿Qué son `useTransition` y `useDeferredValue`?

### Arquitectura
- ¿Cuándo usarías Context API y cuándo no?
- ¿Qué son los Error Boundaries? ¿Cómo los implementarías?
- ¿Cómo estructurarías una aplicación React grande?
- ¿Cuál es tu criterio para dividir un componente en partes más chicas?

---

## Contenido

> Se completa progresivamente en cada conversación de estudio.

---

## Ejercicios

> Se agregan a medida que se practican.
