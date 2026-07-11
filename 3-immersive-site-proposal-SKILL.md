---
name: immersive-site-proposal
description: >
  Skill de generación de propuesta comercial y cotización, activa DESPUÉS de que
  immersive-site-discovery haya generado un SPEC.md con tier, canal de estilo y objetivo
  definidos. Actívala cuando el usuario diga "arma la propuesta", "cotiza esto", "genera
  la cotización", "mándale la propuesta al cliente", o cuando ya exista un SPEC.md y el
  usuario pida pasar a la parte comercial. Produce un documento de propuesta con precio,
  entregables, timeline y términos — no reemplaza el discovery ni la construcción técnica,
  vive entre ambas.
---

# Immersive Site Proposal — Skill

## Requisito previo

Requiere un SPEC.md existente (de `immersive-site-discovery`) con tier, objetivo, audiencia
y canal de estilo ya definidos. Sin eso, la cotización es un número inventado — pide primero
correr el discovery.

---

## PASO 1 — Traducir el SPEC.md a alcance cotizable

Extrae del SPEC.md:
- Tier (Starter / Pro / Experience)
- Número de secciones/páginas reales (no las que el cliente "cree" que quiere)
- Canal de estilo dominante (define cuánto trabajo técnico especializado hay)
- ¿Requiere CMS? ¿Requiere automatización (WhatsApp/n8n)? ¿Requiere sonido/3D custom?
- ¿Es sitio nuevo o rediseño? (rediseño suma trabajo de auditoría/migración)

## PASO 2 — Rango de precio por tier (referencia, ajustar según cliente y mercado)

| Tier | Rango sugerido MXN | Qué incluye |
|---|---|---|
| Starter | $8,000 – $15,000 | 1 página, motion básico (GSAP/Lenis), sin 3D, responsive |
| Pro | $35,000 – $70,000 | Multi-sección, motion cuidado, CMS, automatización WhatsApp |
| Experience | $90,000 – $250,000+ | 3D/WebGL, momento hero diseñado, sonido, scrollytelling completo |

Ajustes sobre el rango base:
- **+15-30%** si es rediseño con migración de SEO/contenido complejo
- **+20%** si el timeline es urgente (menos de 4 semanas)
- **-10-15%** si es cliente piloto/referido estratégico (úsalo con intención, no por default)
- Retainer de mantenimiento aparte: $3,000 – $15,000/mes, nunca incluido "gratis" en el
  proyecto inicial

## PASO 3 — Costos operativos a incluir o cotizar por separado (ser transparente)

Sé explícito con el cliente sobre qué corre por su cuenta y qué por la tuya:

| Rubro | Costo aprox. anual | ¿Quién lo paga? |
|---|---|---|
| Dominio | $200 – $800 MXN | Cliente (a su nombre, siempre) |
| Hosting (Vercel u otro) | $0 – $250 USD/año según tráfico | Cliente o incluido en retainer |
| Correo corporativo | $1,200 – $3,600 MXN/buzón | Cliente |
| CMS (si aplica) | Usualmente gratis en tier básico | — |
| Mantenimiento continuo | $3,000 – $25,000 MXN/mes | Retainer aparte |

**Regla de transparencia:** nunca ofrecer "hosting gratis de por vida" — siempre tiene
costo, y ocultarlo genera desconfianza cuando aparece la renovación.

## PASO 4 — Estructura del documento de propuesta

Genera la propuesta con estas secciones, en este orden:

1. **Entendimiento del proyecto** (2-3 líneas, tomado del objetivo del SPEC.md — muestra
   que escuchaste, no que copy-pegaste un template)
2. **Propuesta de valor / diferenciador** — por qué este approach (canal de estilo elegido)
   y no un sitio genérico; conecta con el objetivo de negocio del cliente, no con la
   tecnología en sí
3. **Alcance** — secciones/páginas, funcionalidades, qué SÍ incluye y qué NO incluye
   explícitamente (evita scope creep después)
4. **Proceso y timeline** — fases (discovery ya hecho → diseño → desarrollo → QA →
   lanzamiento), con fechas o semanas estimadas
5. **Inversión** — precio total, forma de pago (sugerido: 40% anticipo / 30% a mitad /
   30% contra entrega), qué incluye y qué es costo aparte (dominio/hosting)
6. **Mantenimiento post-lanzamiento** (opcional, como upsell claro, no forzado)
7. **Siguiente paso** — CTA claro (firma/anticipo para arrancar)

## PASO 5 — Tono del documento

Refleja el mismo Brand Voice detectado para el propio proyecto de Eddy (no el del cliente):
directo, seguro, sin lenguaje de venta agresiva. Evita frases genéricas de agencia
("soluciones innovadoras a la medida") — usa lenguaje concreto anclado en lo que el
discovery reveló sobre el objetivo real del cliente.

---

## Ejemplo de invocación

```
Usuario: "Ya tengo el SPEC.md de [cliente], arma la propuesta"
→ Skill extrae tier, alcance y objetivo del SPEC.md
→ Calcula rango de precio con ajustes (Paso 2)
→ Define costos operativos y quién los paga (Paso 3)
→ Genera documento de propuesta completo (Paso 4)
```

Palabras clave que activan esta skill:
`arma la propuesta`, `cotiza esto`, `genera la cotización`, `mándale la propuesta`,
`arma el presupuesto`
