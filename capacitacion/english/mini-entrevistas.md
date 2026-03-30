# Mini-Entrevistas Diarias

**Frecuencia:** Diaria (dentro del bloque de Inglés — 20 min)
**Disparador:** Escribir "mini entrevista" al inicio de una sesión con Claude

---

## Protocolo

Cada sesión tiene **3 preguntas fijas** con mix predefinido:

| # | Tipo | Fuente |
|---|------|--------|
| Q1 | Warm-up — frase técnica en contexto | Rota de `frases-tecnicas.md` |
| Q2 | Technical deep-dive — tema de la semana | Según `planificacion/roadmap.md` semana actual |
| Q3 | Behavioral / leadership | Formato STAR, de `capacitacion/behavioral/` |

**Flujo de sesión:**
1. Claude lee el tema activo del día en `registro.md` y `roadmap.md`
2. Hace las 3 preguntas **en inglés**, una a la vez — espera respuesta entre cada una
3. Después de cada respuesta evalúa:
   - **Correctness** — ¿el contenido técnico es correcto?
   - **Fluency** — ¿se entiende bien? ¿errores comunes? (childs→children, etc.)
   - **Vocabulary** — ¿usó frases técnicas bien? ¿alternativas más naturales?
   - **Structure** — STAR para behavioral, explicación clara para técnicas
4. Al finalizar las 3 preguntas: guarda una entrada en el log de abajo

---

## Log de sesiones

### Sesión 1 · 2026-03-28 · Tema: IoC en React

**Puntuación por pregunta:**

| Pregunta | Técnico | Fluidez | Vocabulario | Estructura | Nota general |
|---|---|---|---|---|---|
| Q1 — Warm-up | ✅ Bueno | ⚠️ Hesitaciones | ⚠️ Mejorable | ✅ Buena | Sólido, pulir el inglés |
| Q2 — Deep-dive | ⚠️ Circular | ⚠️ Hesitaciones | ⚠️ Mejorable | ⚠️ Incompleta | Concepto correcto, falta profundidad |
| Q3 — Behavioral | ✅ Bueno | ⚠️ Hesitaciones | ✅ Bueno | ✅ Buena | La mejor respuesta de la sesión |

**Lo que estuvo bien:**
- Identificó correctamente los tres patrones de IoC: render props, compound components, custom hooks
- Respuestas con estructura numerada y clara
- Conectó IoC con beneficios concretos (testabilidad, reusabilidad, separación de responsabilidades)
- Usó ejemplos reales (`useFetch`, `useUser`) — genera credibilidad
- Q3 grounded en experiencia real, no abstracto

**Lo que estuvo incompleto o confuso:**
- Razonamiento circular en Q2 — faltó explicar *quién tiene el control* y *qué se delega exactamente*
- Sin frase de cierre con impacto en Q1 y Q3
- Compound component quedó incompleto — no explicó cómo el Context conecta hijos con padre internamente

**Errores de inglés detectados:**

| Lo que dijo | Lo correcto | Nota |
|---|---|---|
| `children's` | `children` | Sin apóstrofe ni "s" extra |
| `how do you show` | `how to show` / `how the parent shows` | Estructura de infinitivo |
| `the flux` | `the flow` | *Flux* es un patrón de arquitectura |
| `inversion of Coulter` | `inversion of control` | Pronunciación — practicar en voz alta |
| `handle your... the own behavior` | `handle the component's own behavior` | Claridad posesiva |
| `at the mid time` | `at the same time` | No existe "mid time" en inglés |
| `send you the component a lot of props` | `pass props to the component` | Verbo correcto: *pass* |
| `the the`, `to to`, `or or` | — | Pausa breve en lugar de repetir |

**Próximos pasos:**
- Practicar compound components completo: Context interno + children + conexión
- Agregar siempre frase de cierre con impacto: *"The result was that components became testable without mocking the network."*
- Practicar en voz alta: *"inversion of control"*, *"hand control to the consumer"*
- Reemplazar repetición de palabras por pausa de 1-2 segundos

---

### Sesión 2 · 2026-03-30 · Tema: useCallback, useMemo y React.memo

**Puntuación por pregunta:**

| Pregunta | Técnico | Fluidez | Vocabulario | Estructura | Nota general |
|---|---|---|---|---|---|
| Q1 — Warm-up (stable reference) | ✅ Correcto | ⚠️ Hesitaciones | ⚠️ Mejorable | ✅ Buena | Concepto bien entendido, vocabulario impreciso |
| Q2 — Deep-dive (useMemo vs useCallback) | ✅ Correcto | ⚠️ Run-together | ⚠️ Pronunciación | ⚠️ Sin estructura clara | Idea correcta, necesita separación clara de conceptos |
| Q3 — Behavioral (performance en Intelitrex) | ✅ Excelente | ⚠️ Repetición bajo presión | ✅ Bueno | ✅ Metodología clara | Mejor respuesta de la sesión |

**Lo que estuvo bien:**
- Concepto central de stable reference correcto en Q1 y Q2
- Ejemplo real con Intelitrex en Q3 — creíble y concreto
- Metodología clara en Q3: profiling → identificación → solución → impacto
- Regla de optimización bien articulada: "si es simple, no optimizar; si se pasa como prop, usar useCallback"
- Impacto medible al cerrar Q3 ("reduced unnecessary renders, improved page speed")

**Lo que estuvo incompleto o confuso:**
- Q2 run-together — faltó separar claramente useMemo vs useCallback con estructura paralela
- "React.memo" pronunciado como "React Nimbo" — distinción crítica en entrevista
- No queda clara la diferencia en Q2: `useCallback` = funciones, `useMemo` = valores calculados

**Errores de inglés detectados:**

| Lo que dijo | Lo correcto | Nota |
|---|---|---|
| `stable preference` | `stable reference` | Reference, no preference |
| `grab a component` | `wrap a component` | Verbo técnico correcto |
| `your bus to the child` | `you pass to the child` | Pass, no bus |
| `memo hook` | `React.memo` (HOC) | No es un hook |
| `steady reference` | `stable reference` | Stable, no steady |
| `React Nimbo` | `React.memo` | Pronunciación — practicar en voz alta |
| `use Mimo` | `useMemo` | Pronunciación — practicar en voz alta |
| `use CallBox` | `useCallback` | Pronunciación |
| `a probe` | `a prop` | Prop, no probe |
| `the chat` | `the child` | Pronunciación |
| `we use use use Memo` | `we used useMemo` | Eliminar repetición + tiempo pasado |
| `we're gonna apply nothing` | `we wouldn't apply any optimization` | Más formal |
| `our spaCy's side values` | `page speed metrics` / `Core Web Vitals` | Vocabulario técnico correcto |
| `IntelliTracks` | `Intelitrex` | Nombre correcto de la empresa |

**Progreso vs Sesión 1:**
- ✅ Menos hesitación general
- ✅ Mejor conexión entre conceptos y trabajo real
- ⚠️ Repetición bajo presión ("we use use use") — sigue igual que sesión 1
- ⚠️ Pronunciación de nombres técnicos (useMemo, React.memo, useCallback) — área clave a trabajar

**Próximos pasos:**
- Practicar en voz alta: *"useCallback"*, *"useMemo"*, *"React dot memo"*, *"wrap a component"*
- Reemplazar repetición con pausa de 1-2 segundos — hábito a eliminar
- Estructura para Q tipo deep-dive: Concepto → Para qué sirve → Ejemplo → Regla de cuándo usarlo
- Respuesta modelo Q2: *"useCallback caches a function reference. useMemo caches a computed value. They solve the same problem — stable references for React.memo — but for different data types."*
