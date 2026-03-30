# React

**Criticidad:** 🔴 Crítico — siempre aparece en entrevistas para roles React senior
**Técnica:** Coding + Explain-it-back
**Estado:** en progreso

---

## Qué se evalúa en una entrevista senior/lead

Esperan que entiendas **cómo React funciona por dentro**: el ciclo de renderizado, la reconciliación, la razón de ser de cada hook. Un senior no solo sabe _usar_ React — sabe _cuándo no usarlo_, detecta renders innecesarios y conoce el costo de cada decisión. Para un lead también evalúan la capacidad de diseñar arquitecturas de componentes escalables.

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

### useCallback, useMemo y memo

_Estudiado: 2026-03-30_

El error más común es explicar _qué hacen_ sin poder explicar _cuándo realmente importan_.

#### El problema: re-renders innecesarios

React re-renderiza un componente cuando cambia su estado o sus props. Eso incluye re-crear funciones y objetos en cada render:

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  // ❌ Nueva referencia en cada render
  const handleClick = () => console.log("clicked");

  return <Child onClick={handleClick} />;
}
```

Si `Child` está envuelto en `memo`, igual se re-renderiza porque `handleClick` es una referencia nueva cada vez.

#### `memo` — evitar re-render de un componente hijo

```tsx
const Child = memo(function Child({ onClick }: { onClick: () => void }) {
  console.log("Child rendered");
  return <button onClick={onClick}>Click</button>;
});
```

`memo` hace comparación superficial de props. Si las props no cambiaron (por referencia), no re-renderiza. **Solo funciona si las props son estables.**

#### `useCallback` — estabilizar referencias de funciones

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  // ✅ Misma referencia mientras no cambien las dependencias
  const handleClick = useCallback(() => {
    console.log("clicked");
  }, []); // sin dependencias → se crea una sola vez

  return <Child onClick={handleClick} />;
}
```

**La trampa de las dependencias (stale closure):**

```tsx
const handleSubmit = useCallback(() => {
  sendData(userId); // si userId cambia, la función debe actualizarse
}, [userId]); // userId va en el array — si se omite, cierra sobre el valor viejo
```

#### `useMemo` — estabilizar referencias de valores calculados

```tsx
function ProductList({ products, filter }: Props) {
  // ❌ Se recalcula en cada render
  const filtered = products.filter((p) => p.category === filter);

  // ✅ Solo se recalcula cuando products o filter cambian
  const filtered = useMemo(
    () => products.filter((p) => p.category === filter),
    [products, filter],
  );

  return (
    <ul>
      {filtered.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

También sirve para estabilizar objetos que se pasan como prop:

```tsx
// ❌ Nuevo objeto en cada render → rompe memo del hijo
const config = { theme: "dark", size: "lg" };

// ✅
const config = useMemo(() => ({ theme: "dark", size: "lg" }), []);
```

#### Cuándo NO usarlos

| Situación                                       | ¿Usar?                            |
| ----------------------------------------------- | --------------------------------- |
| Componente simple que raramente re-renderiza    | No — overhead innecesario         |
| Función que no se pasa como prop                | No — `useCallback` no aporta nada |
| Cálculo trivial (sumar dos números)             | No — `useMemo` tiene costo propio |
| Lista grande con filtrado/ordenamiento complejo | Sí — `useMemo` vale               |
| Función pasada a hijo con `memo`                | Sí — `useCallback` tiene sentido  |
| Objeto/array que se pasa como prop              | Sí — estabilizar la referencia    |

> **Regla práctica:** medí primero con React DevTools Profiler. Optimizá después, no antes.

---

## Ejercicios

### Ejercicio 1 — Identificar re-renders innecesarios (2026-03-30)

Dado este componente, identificar qué optimizaciones aplicar y por qué:

```tsx
function Dashboard({ userId }: { userId: string }) {
  const [theme, setTheme] = useState("light");
  const config = { userId, theme };
  const handleLogout = () => logout(userId);

  return (
    <>
      <Header config={config} onLogout={handleLogout} />
      <button
        onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}
      >
        Toggle theme
      </button>
    </>
  );
}

const Header = memo(function Header({
  config,
  onLogout,
}: {
  config: { userId: string; theme: string };
  onLogout: () => void;
}) {
  return <header>...</header>;
});
```

**Problema:** cada vez que cambia `theme`, `Header` se re-renderiza aunque `memo` está aplicado, porque `config` y `handleLogout` son referencias nuevas en cada render.

**Solución:**

```tsx
function Dashboard({ userId }: { userId: string }) {
  const [theme, setTheme] = useState("light");

  const config = useMemo(() => ({ userId, theme }), [userId, theme]);
  const handleLogout = useCallback(() => logout(userId), [userId]);

  return (
    <>
      <Header config={config} onLogout={handleLogout} />
      <button
        onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}
      >
        Toggle theme
      </button>
    </>
  );
}
```

Ahora `Header` solo re-renderiza cuando `userId` o `theme` cambian efectivamente.

> **¿Por qué el onClick del botón no usa `useCallback`?**
> Porque se pasa a un `<button>` nativo del DOM, no a un componente con `memo`. Los elementos nativos no hacen comparación referencial — el navegador no sabe ni le importa si la referencia cambió. `useCallback` solo tiene efecto útil cuando la función llega como prop a un componente React que use `memo`.

> **¿`useCallback` funciona sin `memo`?**
> No. Sin `memo`, el componente hijo se re-renderiza siempre que el padre lo haga, independientemente de si las props cambiaron. `useCallback` estabiliza la referencia, pero si nada usa esa estabilidad para decidir si re-renderizar, es overhead sin beneficio. `memo` y `useCallback` funcionan en par:
> - `memo` sin `useCallback` → la función siempre es nueva → el hijo igual re-renderiza
> - `useCallback` sin `memo` → la referencia es estable → pero nadie la aprovecha → el hijo igual re-renderiza
