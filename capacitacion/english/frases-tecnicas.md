# Banco de Frases Técnicas para Entrevistas

> Frases reales usadas por developers nativos en entrevistas de nivel senior/lead.
> Practicar hasta que salgan naturalmente.

---

## Para introducir una respuesta

| En lugar de... | Usar... |
|---|---|
| "I think that..." | "My take on this is..." / "The way I see it..." |
| "I don't know exactly but..." | "Off the top of my head..." / "I'd have to double-check, but..." |
| "It's complicated..." | "There's a bit of nuance here..." |
| "I did..." | "What I ended up doing was..." |

---

## Errores comunes a evitar

| ❌ Evitar | ✅ Usar |
|---|---|
| "childs" | "children" / "child components" |
| "proyects" | "projects" |
| "control of all structure" | "control over the entire structure" |
| "more usefull" | "more useful" |
| "that more useful" | "which is more useful" |
| "the flux" | "the flow" — *flux* es un patrón de arquitectura, no flujo genérico |
| "at the mid time" | "at the same time" |
| "send you the component a lot of props" | "pass props to the component" — verbo correcto: *pass* |
| "stable preference" | "stable reference" |
| "grab a component" | "wrap a component" |
| "memo hook" | "React.memo" — es un HOC, no un hook |
| "steady reference" | "stable reference" |
| "we're gonna apply nothing" | "we wouldn't apply any optimization" |
| "page speed / spaCy values" | "page speed metrics" / "Core Web Vitals" |

---

## Para explicar Inversion of Control

- "Hand control to the consumer."
- "The component declares what it needs, but doesn't decide where it comes from."
- "This makes the component testable in isolation."
- "Decides how to render the data."
- "The hook owns the logic, the component only renders."

---

## Para explicar decisiones técnicas

- "The trade-off here is..."
- "We went with X because the alternative—Y—would have..."
- "At the time, the constraints were... so we decided to..."
- "In hindsight, I'd probably approach it differently by..."
- "The reason we chose X over Y comes down to..."
- "That was a deliberate decision — we wanted to optimize for..."
- "We evaluated a few options: X, Y, and Z. We ruled out Y because..."

---

## Para describir arquitectura

- "The way the system is structured is..."
- "At a high level, the data flows like this..."
- "We split it into three layers: ..."
- "The key insight behind this design is..."
- "One thing that made this tricky was..."
- "We abstracted that behind an interface so that..."

---

## Para hablar de performance

- "We were seeing re-renders on every keystroke, so we..."
- "The bottleneck turned out to be..."
- "After profiling, we identified that..."
- "We shaved about X milliseconds off the LCP by..."
- "The bundle was growing because of... so we did code splitting at the route level."
- "We implemented route-based code splitting to reduce the initial bundle size."
- "We discovered components were re-rendering even when their props didn't change."
- "We applied memoization strategically — only where we measured an actual problem."
- "The result was a significant reduction in re-renders and faster page load times."

## Para hablar de useCallback / useMemo / memo

- "wrap a component with React.memo" — ❌ no "grab"
- "pass a function as a prop" — ❌ no "bus", no "send"
- "a stable reference" — ❌ no "stable preference", no "steady reference"
- "useCallback caches a function reference."
- "useMemo caches a computed value."
- "They solve the same problem — stable references for React.memo — but for different data types."
- "React dot memo" — pronunciación correcta de React.memo

---

## Para behavioral / liderazgo

- "I noticed the team was struggling with... so I proposed..."
- "There was some disagreement on the approach, so I set up a quick meeting to align on..."
- "I made the call to... and in retrospect, it was the right move because..."
- "I took ownership of that and worked with the team to..."
- "One thing I learned from that situation was..."
- "I pushed back on that requirement because..."
- "I try to create space for junior devs to lead parts of the work, so I..."

---

## Para preguntas que no sabés responder del todo

- "That's not something I've dealt with directly, but based on what I know about..."
- "I'd have to look into that more, but my initial thought is..."
- "I'm not 100% sure about the internals, but from a practical standpoint..."
- "Great question — let me think through this out loud..."

---

## Para cerrar una respuesta

- "Does that answer your question, or would you like me to go deeper on any part?"
- "I can go into more detail on X if that's relevant."
- "That's the high-level picture — happy to drill down on any piece."

---

## Vocabulario técnico clave

| Español | Inglés (natural) |
|---------|-----------------|
| Re-renderizado innecesario | Unnecessary re-render / wasted render |
| Deuda técnica | Tech debt |
| Flujo de datos | Data flow |
| Capa de abstracción | Abstraction layer |
| Punto de entrada | Entry point |
| Caso límite | Edge case |
| Romper en producción | Break in prod / ship a regression |
| Estar bloqueado | Be blocked |
| Tomar una decisión técnica | Make a technical call |
| Iterar sobre algo | Iterate on something |
| Dar contexto | Provide context / set the context |
| Alinear al equipo | Get the team aligned / align on |
| Dar feedback | Give feedback / share feedback |

---

## Frases para iniciar una entrevista (small talk)

- "Happy to be here — looking forward to the conversation."
- "Thanks for having me — I've been looking forward to this."
- "Yeah, it's [weather/time] here in Argentina, but I'm fully awake!"
- "Absolutely, happy to walk you through my background."
