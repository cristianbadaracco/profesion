# Component Architecture

**Criticidad:** 🟠 Muy probable — especialmente para roles lead
**Técnica:** Diagrama + Coding
**Estado:** en progreso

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

### Inversion of Control (IoC)

_Sesión: 2026-03-28_

#### ¿Qué es?

Principio donde **el control del flujo lo cede el componente que lo define, y lo toma quien lo usa**. En lugar de que un componente decida internamente cómo comportarse, expone puntos de extensión para que el consumidor lo controle.

> _"Don't call us, we'll call you."_

---

#### El problema sin IoC

```tsx
// ❌ El componente decide TODO — no hay extensibilidad
function Select({ options }: { options: string[] }) {
  const [selected, setSelected] = useState(options[0]);
  return (
    <div>
      {options.map((opt) => (
        <div
          key={opt}
          onClick={() => setSelected(opt)}
          style={{ fontWeight: opt === selected ? "bold" : "normal" }}
        >
          {opt}
        </div>
      ))}
    </div>
  );
}
```

Si el consumidor quiere cambiar el estilo o el comportamiento — no puede. El componente no le da control.

---

#### Patrón 1 — Render Props

El consumidor controla cómo se renderiza una parte del componente.

```tsx
function Select({
  options,
  renderOption,
}: {
  options: string[];
  renderOption: (opt: string, isSelected: boolean) => React.ReactNode;
}) {
  const [selected, setSelected] = useState(options[0]);
  return (
    <div>
      {options.map((opt) => (
        <div key={opt} onClick={() => setSelected(opt)}>
          {renderOption(opt, opt === selected)}
        </div>
      ))}
    </div>
  );
}

// Uso
<Select
  options={["React", "Vue", "Angular"]}
  renderOption={(opt, isSelected) => (
    <span style={{ color: isSelected ? "blue" : "gray" }}>{opt}</span>
  )}
/>;
```

---

#### Patrón 2 — Compound Components

El consumidor controla la **estructura completa**. El más poderoso para design systems.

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

// Uso — el consumidor controla orden, estructura y contenido
<Select defaultValue="react">
  <Select.Option value="react">⚛️ React</Select.Option>
  <Select.Option value="vue">💚 Vue</Select.Option>
</Select>
```

---

#### Patrón 3 — Custom Hooks

El hook cede la lógica al consumidor, que decide qué hacer con ella.

```tsx
function useSelect(options: string[]) {
  const [selected, setSelected] = useState(options[0]);
  const isSelected = (opt: string) => opt === selected;
  return { selected, setSelected, isSelected };
}

function MySelect() {
  const { selected, setSelected, isSelected } = useSelect(["React", "Vue"]);
  return (
    <div>
      <p>Seleccionado: {selected}</p>
      {["React", "Vue"].map((opt) => (
        <button
          key={opt}
          onClick={() => setSelected(opt)}
          className={isSelected(opt) ? "active" : ""}
        >
          {opt}
        </button>
      ))}
    </div>
  );
}
```

---

#### Cuándo usar cada patrón

| Patrón                  | Cuándo usarlo                                                           |
| ----------------------- | ----------------------------------------------------------------------- |
| **Render props**        | Controlar cómo se renderiza una parte puntual                           |
| **Compound components** | Controlar la estructura completa, múltiples subcomponentes relacionados |
| **Custom hooks**        | Separar lógica del rendering, reusar comportamiento sin imponer UI      |

---

## Ejercicios

### Ejercicio 1 — Refactor con IoC (2026-03-28)

**Consigna:** Refactorizar `UserList` para que el consumidor controle cómo se renderiza cada item.

```tsx
// Componente original — sin IoC
function UserList({
  users,
}: {
  users: { id: number; name: string; role: string }[];
}) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          <strong>{user.name}</strong> — {user.role}
        </li>
      ))}
    </ul>
  );
}
```

**Tu solución:**

> Completar y pegar acá cuando esté lista.

```tsx
function UserList({
  users,
  renderItem,
}: {
  users: { id: number; name: string; role: string }[];
  renderItem: (user: {
    id: number;
    name: string;
    role: string;
  }) => React.ReactNode;
}) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{renderItem(user)}</li>
      ))}
    </ul>
  );
}

const Render = user => <div>{`${user.id}- ${user.name} (${user.role})`}</div>

// Uso
<UserList
  users={[
    { id: 1, name: "Cristian", role: "admin" },
    { id: 2, name: "Martin", role: "user" },
  ]}
  renderItem={<Render user={user}/>}
/>;
```
