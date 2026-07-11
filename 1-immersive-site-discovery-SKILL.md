---
name: immersive-site-discovery
description: >
  Skill de discovery obligatorio antes de construir cualquier sitio web para clientes.
  Actívala cuando el usuario diga "nuevo proyecto", "nuevo cliente", "empecemos un sitio",
  "brief de [cliente]", o cualquier variación que indique el arranque de un proyecto web
  nuevo (freelance, agencia, o interno). NO permite saltar directo a stack técnico o código
  sin completar la Fase 0 y Fase 1 primero. Si el usuario intenta ir directo a "hazme un
  sitio con Three.js/Spline/GSAP" sin contexto de cliente, la skill debe detenerse y pedir
  el discovery antes de continuar.
---

# Immersive Site Discovery & Build — Skill

## Filosofía de esta skill

No construimos por construir. El 3D, las animaciones y los efectos son **ejecución de un
concepto**, no el concepto en sí. Esta skill fuerza una secuencia: entender → decidir →
construir. Nunca al revés.

**Regla dura, no negociable:** el impacto visual se calibra según el discovery, no se aplica
por default. Un sitio con "menos efectos pero bien dirigido" siempre le gana a un sitio con
"muchos efectos sin propósito narrativo". La usabilidad pesa tanto como la creatividad en
cualquier estándar serio de la industria — un sitio espectacular que no carga rápido en
mobile o no es navegable, no es un sitio de nivel top, es una demo técnica.

---

## Chequeo previo — ¿ya existe discovery para este proyecto?

Antes de activar la Fase 0, verifica si ya existe un SPEC.md o discovery previo para este
cliente/proyecto en la conversación o en el repo (busca `SPEC.md` en el directorio del
proyecto). Si ya existe:

- **No repitas el discovery.** Usa el contexto ya definido (tier, canal de estilo, brand
  voice, stack) y ve directo a construir.
- Si el usuario pide algo que contradice lo ya definido (ej. "ahora dale mucho 3D" cuando
  el discovery dijo tier Starter), pregunta explícitamente si cambió el alcance/objetivo
  antes de proceder — no asumas ni bloquees de más.

Solo activa la Fase 0 completa cuando: (a) es un proyecto/cliente nuevo sin SPEC.md previo,
o (b) el usuario pide explícitamente "hazme un sitio con Three.js/Spline/GSAP" **sin haber
mencionado antes qué cliente o proyecto es** — ahí sí falta contexto real y vale la pena
preguntar antes de construir a ciegas.

---

## FASE 0 — Discovery (obligatorio solo si no hay proyecto/contexto previo)

Pregunta en bloques, no todo de golpe. Espera respuesta antes de avanzar al siguiente bloque.

### Bloque 1 — Cliente e industria
- ¿A qué se dedica el cliente? ¿Es B2B o B2C?
- ¿Quién es su competencia directa y cómo se ven sus sitios hoy?
- ¿Qué tan formal/serio necesita verse vs. qué tanto puede permitirse ser disruptivo?

### Bloque 2 — Objetivo real del sitio
- ¿El sitio es para generar leads, para posicionamiento/prestigio, para vender directo,
  o para reclutar talento/inversión?
- ¿Qué acción concreta debe tomar el visitante al salir del sitio?
- ¿Hay fecha límite (lanzamiento, evento, campaña)?

### Bloque 3 — Audiencia
- ¿Quién navega esto: comprador técnico, consejo directivo, consumidor final, inversionista?
- ¿Desde qué dispositivo entra la mayoría? (esto define si el 3D pesado tiene sentido o
  mata la experiencia mobile)

### Bloque 4 — Contenido y madurez de marca
- ¿Ya existe fotografía/video profesional, copy, identidad visual definida?
- ¿Cuántas páginas/secciones se necesitan realmente (no las que el cliente "cree" que necesita)?

### Bloque 5 — Señales de alcance
- ¿Es su primer sitio o un rediseño?
- ¿Van a administrar contenido ellos (necesitan CMS) o el mantenimiento lo das tú?

**Bandera roja:** si hay urgencia de fecha + el contenido no está listo → recomendar fase 1
simple ahora, upgrade inmersivo después cuando el contenido madure. Nunca construir algo
"wow" sobre contenido débil.

### Bloque 6 — Solo si es REDISEÑO (sitio ya existente)

Esta skill sirve tanto para negocios/industrias sin sitio previo como para empresas que
ya tienen uno y quieren subir de nivel — pero un rediseño tiene riesgos que un sitio nuevo
no tiene, y hay que preguntarlos antes de proponer nada:

- ¿Qué tráfico/SEO tiene hoy el sitio actual? (nunca proponer un rediseño que resetee
  posicionamiento orgánico sin plan de migración de URLs/redirects)
- ¿Qué partes del sitio actual SÍ funcionan y no se deben tocar? (formularios que
  convierten bien, páginas con tráfico fuerte, integraciones ya operando)
- ¿Por qué quieren cambiar — la marca evolucionó, se ve anticuado, no convierte, la
  competencia los rebasó? La razón del cambio define cuánto hay que conservar vs. reinventar
- ¿Hay resistencia interna al cambio? (stakeholders que "le tienen cariño" al sitio actual) —
  si la hay, el pitch necesita mostrar comparativo antes/después, no solo el resultado final
- ¿El dominio/hosting/CMS actual se conserva o también se migra?

**Diferencia clave en el pitch:** para sitio nuevo vendes visión; para rediseño vendes
evidencia + visión — mostrar qué está fallando en el sitio actual (datos, no opinión)
antes de proponer el cambio.

---

## FASE 1 — Árbol de decisión (tier + canal de estilo dominante)

Con las respuestas de la Fase 0, aplica esta lógica:

```
SI objetivo = captar leads rápido
   Y audiencia = consumidor local
   Y sin urgencia de diferenciación fuerte
→ TIER STARTER — landing 1 página, GSAP básico, sin 3D

SI objetivo = posicionamiento/prestigio
   Y industria = compite contra players grandes
   Y audiencia = decisores B2B / inversionistas / consejo directivo
→ TIER EXPERIENCE — canal narrativo fuerte (ver canales abajo)

SI objetivo = venta directa / e-commerce
   Y contenido = catálogo, fotografía de producto lista
→ TIER PRO — motion cuidado, CMS, foco en conversión, 3D opcional puntual

SI hay urgencia + contenido no maduro
→ bandera roja: fase simple ahora, upgrade después
```

### Canal de estilo dominante (elige UNO como protagonista, los demás como apoyo)

| Canal | Cuándo usarlo | Referencia |
|---|---|---|
| **Tipografía kinética / editorial** | Marca con copy fuerte, branding creativo, poco presupuesto de 3D | Obys Agency |
| **3D narrativo (WebGL con cámara/storytelling)** | Lanzamiento de producto, marca tech/entretenimiento | Active Theory |
| **3D realista en tiempo real (shaders, física, luz)** | Cliente quiere sentirse "de otro nivel", lujo, tech de punta | Lusion |
| **Interactividad juguetona / experimental** | Marca con personalidad divertida, campañas | Resn |
| **Híbrido corporativo-creativo** (motion moderado + 3D puntual, foco en conversión) | Clientes B2B serios que también quieren verse modernos — **tu caso más común** | Basic/Dept, Hello Monday, Zajno |

**Regla de restricción:** máximo 3-4 técnicas por sitio, muy pulidas. Nunca 10 efectos
mediocres. Cada sitio necesita UN "momento hero" diseñado para el impacto — el resto del
sitio sostiene ese momento, no compite con él.

---

## FASE 2 — Brand Voice & Motion DNA

Antes de tocar diseño visual, extrae el ADN de marca — usa un método determinista de
extracción (no solo "gusto" del diseñador): colores dominantes reales del sitio/materiales
actuales (computado, no adivinado), tipografía ya en uso, tono de comunicación existente
en su copy/redes. La IA solo se usa para interpretar tono y sugerir tagline, no para
inventar la identidad visual desde cero. Amplía ese análisis a tono y movimiento:

- **Tono de copy**: ¿autoridad técnica seria, innovador disruptivo, cercano/humano,
  lujo/exclusivo?
- **Personalidad de movimiento**: ¿snappy y preciso (marca tech/eficiente) o lento y
  lujoso (marca premium)? Esto define las curvas de easing custom, no el default de GSAP.
- **Paleta de sonido** (si aplica): ¿silencio total, sonido ambiental sutil, feedback
  sonoro en interacciones?
- **Estilo visual dominante**: tipográfico / fotográfico / 3D / ilustrativo — debe salir
  de este análisis, no de gusto personal del diseñador.

Output de esta fase: 4-6 líneas que describen la "voz" del sitio, sirven de norte para
todo el copy y las decisiones de motion que siguen.

---

## FASE 3 — Selección de stack técnico (resultado del discovery, no punto de partida)

| Necesidad detectada | Stack recomendado |
|---|---|
| Landing simple, sin 3D | Next.js + GSAP/ScrollTrigger + Lenis |
| Motion cuidado + un momento 3D puntual | Next.js + Spline (hero) + GSAP + Lenis + Framer Motion |
| 3D narrativo profundo, control total | Next.js + React Three Fiber + drei + shaders GLSL custom + GSAP |
| Interactividad/juego | R3F + Cannon.js (física) + GSAP |
| CMS necesario | + Sanity o Contentful |
| Automatización de contacto | + WhatsApp Business API (Twilio) o n8n/Make |
| Sonido de marca | + Howler.js |

**No negociable en ningún tier:** mobile-first desde el día uno (no retrofit al final),
performance budget definido antes de animar (Core Web Vitals), navegación funcional con
teclado. Un sitio espectacular en desktop que se traba en mobile no es un sitio top —
es un fracaso de scope.

---

## FASE 4 — Output de la skill

Al terminar las 4 fases, entrega:

1. **Tier recomendado** (Starter / Pro / Experience) con justificación en 2-3 líneas
2. **Canal de estilo dominante** elegido y por qué
3. **Brand Voice & Motion DNA** (resumen de Fase 2)
4. **Stack técnico** específico con librerías
5. **Borrador de SPEC.md** poblado con todo lo anterior, listo para pasar a CLAUDE.md
   y empezar construcción
6. **Bandera de riesgo** si detecta mismatch entre expectativa y presupuesto/tiempo
   (ej. cliente pide "como Apple" con presupuesto de landing)

---

## Reglas técnicas críticas

- Nunca saltar de discovery directo a stack sin pasar por Fase 1 y 2
- Nunca recomendar 3D pesado si Bloque 3 (audiencia) indica mayoría mobile de gama media/baja
  sin plan de fallback (device detection, escenas reducidas)
- El "momento hero" se diseña primero como concepto narrativo, luego se decide qué
  tecnología lo ejecuta — no al revés
- Documentar el discovery en el SPEC.md: protege al diseñador si el cliente después
  pide algo que contradice lo que él mismo definió como objetivo

---

## Ejemplo de invocación

```
Usuario: "Nuevo proyecto, cliente de seguros que quiere destacar"
→ Skill activa Fase 0, pregunta por bloques
→ Con respuestas, corre árbol de decisión (Fase 1)
→ Extrae Brand Voice & Motion DNA (Fase 2)
→ Recomienda stack (Fase 3)
→ Entrega SPEC.md borrador (Fase 4)
```

Palabras clave que activan esta skill:
`nuevo proyecto`, `nuevo cliente`, `empecemos un sitio`, `brief de`, `discovery de`,
`arranquemos el proyecto`
