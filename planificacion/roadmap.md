# Roadmap — Búsqueda de Empleo Senior/Lead Frontend

> Última actualización: 2026-03-28

---

## Rutina Diaria (Lunes a Viernes)

| Bloque | Duración | Actividad |
|--------|----------|-----------|
| **Estudio técnico** | 45 min | Tema de la semana — teoría + ejemplos |
| **Práctica** | 30 min | Ejercicio asignado al tema (coding / multiple choice / diagrama) |
| **Inglés** | 20 min | Mini entrevista diaria: 3 preguntas en inglés (warm-up, deep-dive técnico, behavioral). Desde desktop: escribir "mini entrevista" acá. Desde mobile: usar prompt en `capacitacion/english/mini-entrevistas.md`. Guardar log al terminar. |
| **Postulaciones** | 30 min | Revisar LinkedIn/Wellfound, responder mensajes, enviar aplicaciones, follow-ups |

> Si hay una entrevista agendada próxima, los bloques de estudio y práctica se redirigen al tech stack específico del JD. Ver carpeta `empresas/[empresa]/job_description.md`.

---

## Plan de 8 Semanas

> **Este plan es una base, no es fijo.** Se ajusta dinámicamente por dos razones:
> 1. **JD nuevo con entrevista agendada** → los temas del JD toman prioridad sobre el plan base de esa semana
> 2. **El usuario baja un tema** → se saca de la rotación y entra el siguiente pendiente por orden de criticidad
>
> El orden de reemplazo siempre sigue: 🔴 críticos → 🟠 muy probables → 🟡 probables → 🟢 lead

### Semana 1 — Mar 30 → Abr 3 | 🎯 SENTRA — React Hooks + TypeScript + JS Core
**Prioridad por JD activo** — entrevista el 2026-04-06, 100% en inglés
**Técnica:** Explain-it-back + Coding + Behavioral (STAR)

| Día | Tema |
|-----|------|
| Lun 30 | React hooks avanzados — useCallback, useMemo, memo |
| Mar 31 | TypeScript — generics, utility types, tipado de componentes |
| Mié 1  | JavaScript Core — event loop, closures, async/await, Promise.all |
| Jue 2  | Component Architecture — cuándo extraer hooks, diseño de APIs de componentes |
| Vie 3  | Behavioral en inglés — ownership, startup pace, trabajo con diseñadores (STAR) |

- **Inglés diario:** responder preguntas del JD de Sentra en inglés
- ⚠️ Softensity: temas (event-driven, microfrontend, GraphQL, Docker) se retoman semana 2

### Semana 2 — Abr 6 → Abr 10 | JavaScript Avanzado
**Técnica:** Coding + Explain-it-back
- Promises, async/await, manejo de errores async
- Generators e Iterators
- WeakMap, WeakSet, Map, Set
- Módulos ES6 (import/export, dynamic import)
- Patrones funcionales (currying, composition, memoization)

### Semana 3 — Abr 13 → Abr 17 | React Avanzado
**Técnica:** Coding + Explain-it-back
- Reconciliación y Virtual DOM
- React Fiber — qué es y por qué importa
- Ciclo de vida de componentes funcionales
- useCallback, useMemo, memo — cuándo y por qué
- useEffect vs useLayoutEffect

### Semana 4 — Abr 20 → Abr 24 | React Profundo
**Técnica:** Coding + Explain-it-back
- Custom hooks — diseño y casos de uso
- useRef vs useState — diferencias clave
- Error Boundaries
- Context API — cuándo sí y cuándo no
- Optimización de listas largas (virtualización)

### Semana 5 — Abr 27 → May 1 | TypeScript
**Técnica:** Coding + Multiple choice
- type vs interface — diferencias reales
- Generics (funciones, componentes, constraints)
- Utility types (Partial, Pick, Omit, Record, ReturnType, etc.)
- Conditional types y mapped types
- Type narrowing y discriminated unions
- unknown vs any vs never

### Semana 6 — May 4 → May 8 | State Management + Component Architecture
**Técnica:** Diagrama + Explain-it-back
- Cuándo usar Context vs Zustand vs Redux
- Cómo funciona TanStack Query (stale-while-revalidate, cache, invalidation)
- Patrones de componentes (compound, render props, HOC)
- Atomic design y estructura de design systems
- Controlled vs uncontrolled components

### Semana 7 — May 11 → May 15 | Performance + Testing + CI/CD
**Técnica:** Multiple choice + Coding
- Core Web Vitals (LCP, INP, CLS)
- Code splitting, lazy loading, tree shaking
- Bundle optimization
- Filosofía de testing, unit vs integration vs e2e
- Testear custom hooks y componentes
- GitHub Actions — pipeline básico de frontend
- Pre-commit hooks y linting pipelines

### Semana 8 — May 18 → May 22 | System Design + Behavioral + English intensivo
**Técnica:** Diagrama + STAR + Simulación
- Diseñar un sistema frontend escalable
- Decisiones técnicas con trade-offs
- Escenarios de liderazgo (conflicto técnico, mentoring, deuda técnica)
- Respuestas STAR a preguntas de comportamiento
- Mock interview completa en inglés

---

## Stats Semanales

> Completar cada viernes.

| Semana | Postulaciones | Respuestas | Entrevistas | Notas |
|--------|--------------|------------|-------------|-------|
| Mar 30 → Abr 3 | | | | |
| Abr 6 → Abr 10 | | | | |
| Abr 13 → Abr 17 | | | | |
| Abr 20 → Abr 24 | | | | |
| Abr 27 → May 1 | | | | |
| May 4 → May 8 | | | | |
| May 11 → May 15 | | | | |
| May 18 → May 22 | | | | |

---

## Criterios de Búsqueda

- **Rol:** Senior Frontend Engineer / Lead Frontend Engineer
- **Stack preferido:** React + TypeScript
- **Modalidad:** 100% remoto
- **Zona horaria aceptable:** GMT-5 a GMT+1 (preferencia US / Latam)
- **Plataformas activas:** LinkedIn, Wellfound

---

## Checklist Pre-Entrevista (noche anterior)

- [ ] Releer `empresas/[empresa]/job_description.md`
- [ ] Repasar los 2-3 temas más específicos del JD
- [ ] Revisar `empresas/[empresa]/seguimiento.md` — etapas previas y notas
- [ ] Preparar 3 preguntas para hacerle al entrevistador
- [ ] Repasar `capacitacion/english/frases-tecnicas.md`
