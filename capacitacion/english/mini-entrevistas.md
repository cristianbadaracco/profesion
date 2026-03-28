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
