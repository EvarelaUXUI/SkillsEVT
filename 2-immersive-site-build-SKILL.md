---
name: immersive-site-build
description: >
  Skill de construcción técnica para sitios web inmersivos, activa DESPUÉS de que
  immersive-site-discovery haya generado un SPEC.md con tier, canal de estilo y stack
  definidos. Actívala cuando el usuario diga "construyamos", "empecemos el código",
  "arma el proyecto", "setup del proyecto", o cuando ya exista un SPEC.md en el
  directorio y el usuario pida avanzar a desarrollo. Provee boilerplate, patrones de
  código y checklist de performance para Next.js + GSAP + Lenis + Spline/React Three
  Fiber. NO sustituye el discovery — si no existe SPEC.md ni contexto de proyecto,
  redirige primero a immersive-site-discovery.
---

# Immersive Site Build — Skill

## Requisito previo

Esta skill asume que ya existe un SPEC.md (generado por `immersive-site-discovery`) con:
tier, canal de estilo dominante, brand voice/motion DNA, y stack recomendado. Si no existe,
detente y sugiere correr primero esa skill — construir sin esa base es "construir por
construir", justo lo que ambas skills existen para evitar.

---

## PASO 1 — Setup base del proyecto (Next.js)

```bash
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir
npm install gsap lenis
```

Estructura de carpetas sugerida:

```
/app
  /components
    /scenes        ← escenas 3D (R3F o Spline embeds)
    /motion         ← wrappers de animación reutilizables
    /sections       ← secciones del sitio (Hero, About, etc.)
  /lib
    /gsap-config.ts ← registro de plugins, easings custom
    /lenis-config.ts
  /public
    /fonts
    /models         ← assets 3D si no vienen de Spline
```

---

## PASO 2 — Smooth scroll base (Lenis + GSAP ScrollTrigger)

```javascript
// lib/lenis-config.ts
import Lenis from 'lenis';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

export function initSmoothScroll() {
  const lenis = new Lenis({
    duration: 1.2,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  });

  lenis.on('scroll', ScrollTrigger.update);

  gsap.ticker.add((time) => {
    lenis.raf(time * 1000);
  });
  gsap.ticker.lagSmoothing(0);

  return lenis;
}
```

**Nota de Brand Voice:** el `duration` y el `easing` de Lenis, y los `ease` de tus
tweens de GSAP, deben reflejar la personalidad de movimiento definida en el SPEC.md
(Fase 2 de discovery) — snappy/preciso usa duraciones cortas y `power2.out`; lujoso/lento
usa duraciones largas y curvas custom tipo `cubic-bezier`. No uses el default sin pensarlo.

---

## PASO 3 — Canal de estilo: qué instalar según lo que diga el SPEC.md

| Canal (del SPEC.md) | Librerías adicionales |
|---|---|
| Tipografía kinética / editorial | Solo GSAP SplitText (plugin de pago) o alternativa open-source de split-text |
| 3D narrativo con Spline | `@splinetool/react-spline` |
| 3D narrativo/realista con control total | `three`, `@react-three/fiber`, `@react-three/drei` |
| Interactividad/juego con física | + `@react-three/cannon` o `cannon-es` |
| Transiciones entre páginas tipo SPA | View Transitions API nativa, o `framer-motion` para animar layout |
| Sonido de marca | `howler` |

### Setup mínimo de React Three Fiber (si el canal lo requiere)

```jsx
// components/scenes/HeroScene.tsx
import { Canvas } from '@react-three/fiber';
import { Environment, PerformanceMonitor } from '@react-three/drei';
import { Suspense, useState } from 'react';

export default function HeroScene() {
  const [dpr, setDpr] = useState(1.5);

  return (
    <Canvas
      dpr={dpr}
      camera={{ position: [0, 0, 5], fov: 45 }}
      gl={{ antialias: true, powerPreference: 'high-performance' }}
    >
      <PerformanceMonitor
        onDecline={() => setDpr(1)}
        onIncline={() => setDpr(2)}
      />
      <Suspense fallback={null}>
        <Environment preset="city" />
        {/* modelo / geometría aquí */}
      </Suspense>
    </Canvas>
  );
}
```

`PerformanceMonitor` ajusta automáticamente la resolución de render según el FPS real
del dispositivo — esto es lo que separa a un sitio 3D pulido de uno que se traba en
celulares de gama media.

### Setup mínimo de Spline embed

```jsx
import Spline from '@splinetool/react-spline';

export default function HeroScene() {
  return (
    <Spline
      scene="https://prod.spline.design/TU_ESCENA/scene.splinecode"
      onLoad={(spline) => {
        // referencia para animar objetos desde GSAP si hace falta
      }}
    />
  );
}
```

---

## PASO 4 — Performance budget (no negociable, sin importar el tier)

Antes de animar nada, define y respeta:

- **LCP** (Largest Contentful Paint) objetivo: < 2.5s incluso con hero 3D — usa poster
  image/skeleton mientras carga la escena real
- **Peso total de modelos 3D**: comprime con Draco o gltf-pipeline; si un modelo pesa
  más de 3-5MB, replantear el asset, no el internet del usuario
- **Mobile fallback obligatorio si el canal es 3D pesado**: detecta dispositivo/gama
  (`navigator.hardwareConcurrency`, viewport) y sirve una versión con partículas/geometría
  reducida, o una imagen/video estático como reemplazo en gama muy baja
- **Lazy load de escenas 3D**: nunca cargues Three.js/Spline en el critical path si no
  es el hero — usa `dynamic import` con `ssr: false`

```javascript
const HeroScene = dynamic(() => import('@/components/scenes/HeroScene'), {
  ssr: false,
  loading: () => <HeroSkeleton />,
});
```

---

## PASO 5 — Patrón de "momento hero" (el punto de impacto diseñado)

Del SPEC.md ya sale definido cuál es el momento hero del sitio. Estructura de código
sugerida para ese momento (scroll-triggered reveal):

```javascript
gsap.timeline({
  scrollTrigger: {
    trigger: '#hero-moment',
    start: 'top top',
    end: '+=100%',
    scrub: 1,
    pin: true,
  },
})
  .to('.hero-3d-object', { scale: 1.4, ease: 'power2.inOut' })
  .to('.hero-text', { opacity: 0, y: -50 }, '<')
  .to('.hero-reveal-text', { opacity: 1, y: 0 }, '-=0.3');
```

El resto del sitio no debe competir en intensidad con este momento — usa animaciones
más sutiles (fade + slide) en el resto de las secciones.

---

## PASO 6 — Checklist previo a entrega/deploy

- [ ] Probado en mobile real (no solo devtools) — gama media y baja
- [ ] Navegable con teclado (tab, focus states visibles)
- [ ] LCP y CLS dentro de rango en Lighthouse/PageSpeed
- [ ] Fallback visible si WebGL no está disponible (algunos navegadores corporativos lo bloquean)
- [ ] Meta tags, OG image, favicon — lo básico no se salta por estar enfocado en el 3D
- [ ] SEO: si el contenido crítico vive dentro de Canvas/WebGL, asegurar que existe
      versión en HTML semántico para crawlers (SSR del texto, no solo canvas)
- [ ] Dominio + hosting configurados (Vercel recomendado para Next.js)
- [ ] Analytics instalado (GA4 o alternativa) antes del lanzamiento, no después

---

## Ejemplo de invocación

```
Usuario: "Ya tengo el SPEC.md de DREOMA, construyamos"
→ Skill lee el SPEC.md, confirma tier/canal/stack
→ Genera estructura base del proyecto según Paso 1
→ Instala librerías según canal de estilo (Paso 3)
→ Aplica performance budget desde el inicio (Paso 4)
→ Construye el momento hero como pieza central (Paso 5)
→ Antes de dar por terminado, corre el checklist del Paso 6
```

Palabras clave que activan esta skill:
`construyamos`, `empecemos el código`, `arma el proyecto`, `setup del proyecto`,
`avancemos a desarrollo`
