# Study Guide

Consolidated reference of all studied topics. Use this for quick review before interviews.
Each topic links back to its full file for deeper reading.

---

## Table of Contents

- [Inversion of Control in React](#inversion-of-control-in-react)
- [Event-Driven Systems in the Frontend](#event-driven-systems-in-the-frontend)
- [useCallback, useMemo and memo](#usecallback-usememo-and-memo)

---

## Inversion of Control in React

*Studied: 2026-03-28 | Full notes: [component-architecture/README.md](component-architecture/README.md)*

### What is it?

IoC is a principle where **the component that defines behavior gives up control to whoever uses it**. Instead of deciding internally how to behave, it exposes extension points so the consumer can take control.

> *"Don't call us, we'll call you."*

### The problem without IoC

```tsx
// ❌ The component decides everything — no extensibility
function Select({ options }: { options: string[] }) {
  const [selected, setSelected] = useState(options[0])
  return (
    <div>
      {options.map(opt => (
        <div
          key={opt}
          onClick={() => setSelected(opt)}
          style={{ fontWeight: opt === selected ? 'bold' : 'normal' }}
        >
          {opt}
        </div>
      ))}
    </div>
  )
}
```

If the consumer wants to change the style or behavior — they can't. The component gives them no control.

### Pattern 1 — Render Props

The consumer controls how part of the component is rendered.

```tsx
function Select({
  options,
  renderOption,
}: {
  options: string[]
  renderOption: (opt: string, isSelected: boolean) => React.ReactNode
}) {
  const [selected, setSelected] = useState(options[0])
  return (
    <div>
      {options.map(opt => (
        <div key={opt} onClick={() => setSelected(opt)}>
          {renderOption(opt, opt === selected)}
        </div>
      ))}
    </div>
  )
}

// Usage
<Select
  options={['React', 'Vue', 'Angular']}
  renderOption={(opt, isSelected) => (
    <span style={{ color: isSelected ? 'blue' : 'gray' }}>{opt}</span>
  )}
/>
```

### Pattern 2 — Compound Components

The consumer controls the **entire structure**. Most powerful pattern for design systems.

```tsx
const SelectContext = React.createContext<{
  selected: string
  setSelected: (v: string) => void
} | null>(null)

function Select({ children, defaultValue }: { children: React.ReactNode; defaultValue: string }) {
  const [selected, setSelected] = useState(defaultValue)
  return (
    <SelectContext.Provider value={{ selected, setSelected }}>
      <div>{children}</div>
    </SelectContext.Provider>
  )
}

function Option({ value, children }: { value: string; children: React.ReactNode }) {
  const ctx = React.useContext(SelectContext)!
  return (
    <div
      onClick={() => ctx.setSelected(value)}
      style={{ fontWeight: ctx.selected === value ? 'bold' : 'normal' }}
    >
      {children}
    </div>
  )
}

Select.Option = Option

// Usage — consumer controls order, structure and content
<Select defaultValue="react">
  <Select.Option value="react">⚛️ React</Select.Option>
  <Select.Option value="vue">💚 Vue</Select.Option>
</Select>
```

### Pattern 3 — Custom Hooks

The hook gives logic to the consumer, who decides what to do with it.

```tsx
function useSelect(options: string[]) {
  const [selected, setSelected] = useState(options[0])
  const isSelected = (opt: string) => opt === selected
  return { selected, setSelected, isSelected }
}

function MySelect() {
  const { selected, setSelected, isSelected } = useSelect(['React', 'Vue'])
  return (
    <div>
      <p>Selected: {selected}</p>
      {['React', 'Vue'].map(opt => (
        <button key={opt} onClick={() => setSelected(opt)} className={isSelected(opt) ? 'active' : ''}>
          {opt}
        </button>
      ))}
    </div>
  )
}
```

### When to use each pattern

| Pattern | When to use |
|---------|-------------|
| **Render props** | Control how a specific part is rendered |
| **Compound components** | Control the full structure, multiple related subcomponents |
| **Custom hooks** | Separate logic from rendering, reuse behavior without imposing UI |

### Interview answer (practiced 2026-03-28)

**Your answer:**
> *"Inversion of Control is a principle where you give control to the consumer instead of handling behavior internally in the component. I apply it in three ways in my projects. First, render props — when I want the consumer to control how each item gets rendered, like in a list of users. Second, compound components with Context — when I need more control over the entire structure, which is more useful for complex components with child elements inside, like a Select with Options. And third, custom hooks — the most powerful way to separate logic from the UI, keeping components clean and focused. The trade-off is that the more flexibility you give, the more the consumer needs to understand about how the component works internally."*

**Reference answer:**
> *"IoC in React is about giving the consumer control over behavior instead of hardcoding it inside the component. The three main ways I apply it are render props — when I want to let the consumer decide how something renders — compound components — when I want them to control the full structure — and custom hooks — when I want to separate logic from UI entirely. The trade-off is flexibility vs complexity: the more control you give, the more the consumer has to know about how the component works."*

**What went well:** solid structure, correct use of all three patterns, clear real-world examples.
**To improve:** "proyects→projects", "childs→children", "control of all structure→control over the entire structure". Remember to always close with the trade-off.

---

## Event-Driven Systems in the Frontend

*Studied: 2026-03-30 | Full notes: [event-driven/README.md](event-driven/README.md)*

### What is it?

An architectural pattern where components communicate through **events** instead of calling each other directly. The emitter doesn't know who's listening. The listener doesn't know who emitted. This decouples the code.

```
Emitter → [ event bus ] → Subscriber A
                        → Subscriber B
```

### EventEmitter from scratch

```js
class EventEmitter {
  constructor() { this.events = {}; }

  on(event, listener) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(listener);
    return this;
  }

  emit(event, ...args) {
    this.events[event]?.forEach(listener => listener(...args));
    return this;
  }

  off(event, listener) {
    this.events[event] = this.events[event]?.filter(l => l !== listener);
    return this;
  }
}

export const eventBus = new EventEmitter(); // singleton
```

### Custom DOM Events

```js
// Emit
document.dispatchEvent(new CustomEvent('cart:updated', {
  detail: { itemCount: 3 },
  bubbles: true,
}));

// Listen
document.addEventListener('cart:updated', (e) => console.log(e.detail.itemCount));
```

### In React — always clean up

```tsx
useEffect(() => {
  const handler = () => setOpen(prev => !prev);
  eventBus.on('sidebar:toggle', handler);
  return () => eventBus.off('sidebar:toggle', handler); // prevents memory leaks
}, []);
```

### When to use vs alternatives

| Situation | Recommended |
|-----------|------------|
| Parent-child communication | Props / callbacks |
| Shared state across components | Context or Zustand |
| Unrelated components (same app) | EventEmitter / event bus |
| Microfrontends or decoupled modules | Custom DOM events or EventEmitter |

### Key trade-offs

- **Pro:** decouples components that shouldn't know each other, no prop drilling, no external library needed
- **Con:** hard to trace who emits/listens, no strong typing, memory leaks if cleanup is skipped

### Interview answer (reference)

> *"Event-driven systems use the pub/sub pattern: one part of the app emits an event, another part listens — without either knowing about the other. In JavaScript, you can implement this with a simple EventEmitter class. In the browser, you can also use custom DOM events with `CustomEvent` and `dispatchEvent`. In React, the most common use case is communicating between components that don't share a parent without adding global state — for example, a sidebar toggle triggered from a completely different part of the tree. The key thing in React is always cleaning up in `useEffect`'s return function, otherwise you accumulate listeners on every render and create memory leaks."*

---

## useCallback, useMemo and memo

*Studied: 2026-03-30 | Full notes: [react/README.md](react/README.md)*

### What is the problem they solve?

React re-renders a component when state or props change — which means functions and objects are re-created on every render with new references. This breaks `memo` optimizations on child components.

### `memo` — skip re-render when props haven't changed

```tsx
const Child = memo(function Child({ onClick }: { onClick: () => void }) {
  return <button onClick={onClick}>Click</button>;
});
```

Shallow comparison of props. Only works if the props are stable references.

### `useCallback` — stabilize function references

```tsx
const handleClick = useCallback(() => {
  sendData(userId);
}, [userId]); // re-created only when userId changes
```

Use when passing a function to a `memo`-wrapped child. Watch out for stale closures — missing dependencies mean the function closes over an old value.

### `useMemo` — stabilize computed values and object references

```tsx
// Expensive computation
const filtered = useMemo(
  () => products.filter(p => p.category === filter),
  [products, filter]
);

// Stable object reference for memo'd child
const config = useMemo(() => ({ userId, theme }), [userId, theme]);
```

### When NOT to use them

| Situation | Use? |
|-----------|------|
| Simple component, rarely re-renders | No — unnecessary overhead |
| Function not passed as prop | No — `useCallback` adds nothing |
| Trivial calculation | No — `useMemo` has its own cost |
| Large list with complex filtering/sorting | Yes |
| Function passed to `memo`-wrapped child | Yes |
| Object/array passed as prop | Yes |

> **Rule of thumb:** measure first with React DevTools Profiler. Optimize after, not before.

### Interview answer (reference)

> *"`useCallback`, `useMemo` and `memo` are all about referential stability. React re-creates functions and objects on every render, which gives them new references each time. If you pass those to a child wrapped in `memo`, the child re-renders anyway because `memo` does a shallow comparison. `useCallback` stabilizes function references, `useMemo` stabilizes computed values and objects, and `memo` tells React to skip re-rendering the child if its props haven't changed. The important thing is knowing when not to use them — each one has its own overhead. I always measure with the Profiler first instead of adding them preemptively."*

---
