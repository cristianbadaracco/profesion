# Event-Driven Systems en el Frontend

**Criticidad:** 🟠 Muy probable — especialmente para Softensity y roles de arquitectura
**Técnica:** Explain-it-back + Coding
**Estado:** en progreso

---

## Qué se evalúa en una entrevista senior/lead

Que conozcas el patrón pub/sub, que puedas implementar un EventEmitter desde cero, y que expliques cuándo tiene sentido usarlo en React vs otras alternativas (Context, Zustand). También que sepas el riesgo de memory leaks si no hacés cleanup.

---

## Preguntas típicas

- ¿Qué es el patrón pub/sub? ¿Cómo lo implementarías en JavaScript?
- ¿Cuándo usarías un event bus en React en lugar de Context o Zustand?
- ¿Qué es un custom event del DOM? ¿Cómo lo emitís y escuchás?
- ¿Qué problema tienen los event listeners si no hacés cleanup en React?
- ¿Cómo comunicarías dos microfrontends sin que se conozcan mutuamente?

---

## Concepto central

Es un patrón de arquitectura donde los componentes/módulos se comunican a través de **eventos** en lugar de llamarse directamente. El que emite no sabe quién escucha, y el que escucha no sabe quién emite. Esto desacopla el código.

```
Emitter → [ event bus ] → Subscriber A
                        → Subscriber B
```

Es el mismo principio que IoC: cedés el control del flujo.

---

## Pub/Sub pattern — EventEmitter en JS puro

```js
class EventEmitter {
  constructor() {
    this.events = {};
  }

  on(event, listener) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(listener);
    return this; // permite chaining
  }

  emit(event, ...args) {
    if (this.events[event]) {
      this.events[event].forEach(listener => listener(...args));
    }
    return this;
  }

  off(event, listener) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(l => l !== listener);
    }
    return this;
  }
}

// Uso
const bus = new EventEmitter();

bus.on('user:login', (user) => console.log(`Welcome, ${user.name}`));
bus.emit('user:login', { name: 'Cristian' }); // → Welcome, Cristian
```

---

## Custom Events del DOM

El navegador tiene su propio sistema. Podés crear eventos custom y dispatcharlos en el DOM sin ninguna librería:

```js
// Emitir
const event = new CustomEvent('cart:updated', {
  detail: { itemCount: 3 },
  bubbles: true, // sube por el DOM
});
document.dispatchEvent(event);

// Escuchar
document.addEventListener('cart:updated', (e) => {
  console.log(e.detail.itemCount); // → 3
});
```

`bubbles: true` hace que el evento suba por el árbol del DOM. `detail` es el payload.

---

## En React — EventEmitter como singleton

Útil cuando necesitás comunicar componentes sin relación directa en el árbol y sin elevar estado al root:

```js
// eventBus.js — singleton compartido
class EventEmitter { /* igual que arriba */ }
export const eventBus = new EventEmitter();
```

```tsx
// ComponenteA.tsx — emite desde cualquier lado del árbol
import { eventBus } from './eventBus';

function Sidebar() {
  return <button onClick={() => eventBus.emit('sidebar:toggle')}>Toggle</button>;
}
```

```tsx
// ComponenteB.tsx — escucha desde otro lado del árbol
import { eventBus } from './eventBus';

function Layout() {
  const [open, setOpen] = useState(false);

  useEffect(() => {
    const handler = () => setOpen(prev => !prev);
    eventBus.on('sidebar:toggle', handler);
    return () => eventBus.off('sidebar:toggle', handler); // ⚠️ cleanup obligatorio
  }, []);

  return <div className={open ? 'open' : 'closed'}>...</div>;
}
```

**El `return` del `useEffect` es crítico** — sin él acumulás listeners en cada re-render y creás memory leaks.

---

## Trade-offs

| Ventaja | Desventaja |
|---------|------------|
| Desacopla componentes que no deberían conocerse | Difícil de rastrear quién emite y quién escucha |
| No necesita prop drilling | Sin tipado fuerte → errores silenciosos |
| Ideal para comunicación entre microfrontends | Memory leaks si no hacés cleanup |
| No requiere librerías externas | El estado no es reactivo ni persistente como en Zustand |

---

## Cuándo usarlo vs alternativas

| Situación | Solución recomendada |
|-----------|---------------------|
| Comunicación padre-hijo | Props / callbacks |
| Estado compartido entre varios componentes | Context API o Zustand |
| Componentes sin relación directa (same app) | EventEmitter / event bus |
| Microfrontends o módulos desacoplados | Custom DOM events o EventEmitter |
| Notificaciones globales (toast, modal) | EventEmitter o Context |

---

## Ejercicio propuesto

Implementar un sistema de notificaciones globales (toast) usando un EventEmitter:
- `eventBus.emit('toast:show', { message: '...', type: 'success' })`
- Un `<ToastContainer>` escucha el evento y muestra la notificación
- El componente que dispara el toast no sabe nada de `<ToastContainer>`
