# Study Guide

Consolidated reference of all studied topics. Use this for quick review before interviews.
Each topic links back to its full file for deeper reading.

---

## Table of Contents

- [Inversion of Control in React](#inversion-of-control-in-react)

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
