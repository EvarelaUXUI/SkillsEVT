---
name: immersive-site-casestudy
description: >
  Skill de documentación de case study para portafolio, activa cuando un proyecto ya está
  terminado o cerca de lanzarse. Actívala cuando el usuario diga "documenta este proyecto",
  "arma el case study", "esto va al portafolio", o cuando confirme que un sitio ya se
  lanzó. Toma el SPEC.md original, las decisiones tomadas durante discovery y construcción,
  y el resultado final, y los convierte en un case study de portafolio que muestra proceso,
  no solo resultado — el diferenciador que separa un portafolio genérico de uno de nivel
  estudio top.
---

# Immersive Site Case Study — Skill

## Por qué existe esta skill

Los estudios de referencia (Obys, Active Theory, Lusion, Hello Monday, etc.) no solo
muestran el sitio terminado — muestran el razonamiento detrás. Eso es lo que genera
percepción de valor y justifica precio en la siguiente cotización. Esta skill convierte
el trabajo ya documentado en SPEC.md (discovery, decisiones, brand voice) en la narrativa
de portafolio, en vez de que Eddy tenga que reconstruir esa historia de memoria después.

---

## Requisito previo

Idealmente existe: SPEC.md original (discovery + decisiones), y el sitio ya construido
o cerca de lanzamiento. Si falta el SPEC.md, reconstruye el proceso preguntando directamente
al usuario los puntos clave (ver Paso 1) en vez de bloquear.

---

## PASO 1 — Recolectar los puntos de la narrativa

Del SPEC.md y de la conversación del proyecto, extrae:

- **El reto real** (no genérico): ¿qué problema de negocio tenía el cliente, no solo
  "quería un sitio bonito"? Esto sale del Bloque 2 del discovery original (objetivo real)
- **Por qué ese canal de estilo** y no otro — la decisión, no solo el resultado
- **El "momento hero"** diseñado — qué se buscó lograr con él y cómo se ejecutó
- **Un reto técnico o de proceso real** que se resolvió (performance, mobile, contenido
  tardío del cliente, etc.) — esto humaniza el case study y muestra criterio, no solo
  habilidad técnica
- **Resultado**, si hay datos disponibles (conversión, feedback del cliente, tiempo de
  entrega) — si no hay métricas duras, usa resultado cualitativo honesto, nunca inventes cifras

## PASO 2 — Estructura del case study

1. **Hook visual** — el momento hero o la imagen más fuerte del proyecto, primero
2. **Contexto en 2-3 líneas** — quién es el cliente, qué reto de negocio tenía
3. **El approach** — por qué se eligió ese canal de estilo/tier, conectado al objetivo
   real (no "elegimos 3D porque se ve cool" sino "elegimos X porque el cliente necesitaba Y")
4. **Proceso** — 3-4 momentos clave de decisión (discovery → brand voice → stack → build),
   con 1-2 imágenes/mockups intermedios si existen, no solo el resultado final
5. **El detalle técnico que vale la pena mencionar** — algo específico y real (ej. "el hero
   usa PerformanceMonitor de R3F para no sacrificar mobile"), da credibilidad técnica sin
   volverse un manual
6. **Resultado** — cualitativo o cuantitativo, honesto
7. **Cierre** — una línea que conecte con la filosofía de trabajo de Eddy (spec-driven,
   discovery antes que construcción), no solo con el proyecto puntual

## PASO 3 — Reglas de honestidad

- Nunca inventar métricas de conversión/tráfico que no existan
- Si el proyecto tuvo un problema real (deadline apretado, cliente cambió de opinión a
  mitad), se puede mencionar con madurez — muestra proceso real, no un caso de estudio
  de infomercial
- El tono debe ser el mismo Brand Voice de Eddy como profesional (directo, técnico,
  sin lenguaje inflado de agencia)

## PASO 4 — Output

Entrega el case study en formato listo para portafolio (markdown o estructura para
copiar a la herramienta que use — Framer, sitio propio, etc.), más una versión corta
de 2-3 líneas para usar como preview/thumbnail en el listado de proyectos.

---

## Ejemplo de invocación

```
Usuario: "DREOMA ya se lanzó, documenta este proyecto"
→ Skill lee el SPEC.md original de DREOMA
→ Extrae reto real, decisión de canal de estilo, momento hero, reto técnico resuelto
→ Genera case study estructurado (Paso 2) + versión corta para preview
```

Palabras clave que activan esta skill:
`documenta este proyecto`, `arma el case study`, `esto va al portafolio`, `ya se lanzó`
