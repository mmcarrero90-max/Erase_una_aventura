# Érase — una aventura · Contexto de proyecto

Contexto para construir la **landing**. Léelo antes de escribir código o copy.
Fuente de verdad visual: `erase-tokens.css` y `erase-tokens.json` (en el repo).
**No inventes colores, tamaños ni radios: úsalos desde los tokens.**

---

## Estado del proyecto · build & deploy (act. 2026-06-26)

**La landing está construida y EN PRODUCCIÓN.**

- **Código:** `site/index.html` — un único HTML estático con los design tokens
  **inlineados** en `<style>` (color, tipografía, espaciado, efectos).
  ⚠️ El `erase-tokens.css` / `erase-tokens.json` que menciona este doc **nunca
  existió** en el repo; los tokens reales llegaron en el zip del design system
  (`_handoff/rase-design-system/project/tokens/*.css`) y de ahí se inlinearon.
- **Assets:** en `site/assets/` (`logos/`, `illustrations/`, `textures/`, `icons/`).
- **Deploy:** GitHub `mmcarrero90-max/Erase_una_aventura` → Vercel
  `https://erase-una-aventura.vercel.app`. `vercel.json` (raíz) sirve la carpeta
  `site/`; `.vercelignore` excluye `_handoff` y archivos no-web. Flujo: `git push`
  a `main` → Vercel republica solo.
- **Header:** lockup centrado = wordmark coral (`erase-wordmark.svg`) + "una
  aventura" en texto (Nunito Sans, mayúsculas espaciadas) debajo.
- **"Muy pronto":** iconos Lucide (CDN) en color por familia + sparkle mostaza.
  **Nada de emoji** (la marca los prohíbe).
- **Fondos:** crema de base; algunas secciones con lavado de color. Dirección
  acordada con el usuario: **crema general y destacar PUNTUALMENTE con verde y
  amarillo**, no un color distinto por sección (pendiente de afinar).

### Decisiones y aprendizajes (no repetir errores)
- **Logo:** el `wordmark-color.svg` original traía un **rectángulo de fondo crema
  horneado** + era un lockup apilado con padding → se fundía con el header crema y
  salía diminuto. Sustituido por `erase-wordmark.svg` (wordmark "Érase",
  **fondo transparente**). Regla: comprobar si un SVG de logo trae fondo propio
  antes de usarlo (test: ponlo sobre fondo oscuro; si aparece una caja, tiene fondo).
- **Coral como texto:** coral-500 sobre crema = 2.68:1 → **FALLA** (incluso texto
  grande, mín. 3.0). Para acentos grandes (titular hero, citas) usar
  **coral-600 #C8543C ≈ 3.8:1**, que pasa AA *solo* por ser texto grande. Coral
  jamás en texto pequeño.
- **Textura "Solo chispas":** existe en el design system del usuario pero **no se
  exportó** en el zip (solo `confetti.png` = chispas + alguna galea, y
  `helmets.png` = galeas). "Muy pronto" usa `confetti.png` de momento. Pendiente:
  que el usuario exporte la trama solo-chispas.
- **Conectar a Claude Design:** `DesignSync` requiere `/design-login` interactivo,
  **no disponible en este entorno**. Vía válida: el usuario adjunta los archivos
  (PNG/SVG) o reexporta el zip del design system.

### Imágenes
Los 5 slots de foto ya tienen imagen **real** (ver tabla de slots abajo, ahora con
tamaños de export). El usuario las entrega nombradas por su sección; se copian con
nombre web-safe al slot. ⚠️ `hero.svg` y `mundo-roma.svg` pesan ~3 MB (imagen
embebida en base64) → **pendiente optimizar** a JPG/WebP sueltos (~200–400 KB).

### Pendiente / próximo
- **Sección de captación de leads** — solicitada por el usuario (excepción
  explícita al copy congelado). Enfoque acordado: **NO venta**; tono suave tipo
  *"¿quieres saber más de nuestros productos?"* (interés / newsletter), no
  "compra ahora". Proveedor: **placeholder por ahora** (formulario maquetado +
  TODO de conexión, sin guardar todavía). Al añadirla, apuntar los CTA existentes
  (hero, Roma, CTA final, hoy en `#`) a esa sección.
- Optimizar pesos de imágenes (SVG embebidos del hero y "Cómo empieza la magia").
- Integrar la trama "solo chispas" cuando el usuario la exporte.

---

## Boot Sequence (run silently before responding)

1. Read `principles.md` — non-negotiables.
2. Read `TASTE.md` — observed corrections. Consult before any copy.
3. Read `campaign-map.md` — launch sequence + what's shipped.
4. Read `brand.md` — voice, audience, positioning. If it doesn't exist yet, use
   the **Voz y copy** + **Qué es la marca** sections inline below as the source of truth.
5. Identify the next unshipped piece. Propose it with context.

(Skip any file that doesn't exist yet — the pointer stays valid. Don't read an
empty or missing file; fall back to the inline sections of this document.)

---

## Routing

| When I say… | Do this |
|---|---|
| "write a post" | Read `brand.md` (or inline brand below), then draft. One piece, draft → review → ship. |
| "build my landing page" | Usa la estructura + copy de la sección CONGELADO (orden, slots y tokens). Maqueta, no redactes. |
| "enrich this list" | Run lead-enrichment, free sources only. |
| "what's next" | Read `campaign-map.md`, propose next unshipped piece. |

If nothing matches, help directly, then note what you did.

(If a referenced command or plugin — e.g. `/safe-install`, landing-page-builder —
isn't installed yet, say so and proceed manually; the routing rule stays valid.)

---

## Rules

- Single-piece flow: draft → review → ship → next. **Never batch.**
- **Landing copy is FROZEN.** Para la landing, usa el copy de la sección
  *Estructura y copy de la landing (CONGELADO)* tal cual. No reescribas ni generes
  copy nuevo salvo que yo lo pida explícitamente.
- Read `TASTE.md` before drafting any copy.
- Closed em-dashes only (word—word), never spaced. ⚠️ *Ojo: el copy de marca
  inline usa puntos suspensivos y guiones con aire ("Roma, Pekín, un misterio…").
  Esta regla aplica a guiones largos en prosa, no rompe esos ejemplos.*
- Never invent testimonials, stats, names. Mark gaps `[PLACEHOLDER]`.
- Route package installs through `/safe-install`. Never `npm install` directly.
- NEVER commit `.env`, credentials, or subscriber data.

---

## Gotchas (Add these from real friction. Symptom → fix.)

- "Copy sounds generic" → `brand.md` (o la sección inline) no se leyó. Léela, redraft.
- "Wrong folder" → route by domain, never project root.
- "Suena a SaaS / a PDF" → ver **Voz y copy** abajo. Vende la tarde, no el archivo.
- "El logo no se ve / sale diminuto" → el SVG del logo trae fondo crema horneado
  y/o es un lockup apilado. Usa `erase-wordmark.svg` (transparente) y dale tamaño.
- "Coral ilegible como texto" → coral-500 falla AA sobre crema. Solo coral-600 y
  solo en texto grande (titulares, citas).
- "No puedo conectar a Claude Design" → `DesignSync` necesita login interactivo no
  disponible aquí; pide al usuario los archivos o el zip reexportado.
- "El sitio no carga en Vercel / 404" → Vercel sirve `site/` vía `vercel.json`; no
  muevas el `index.html` fuera de `site/`.

---

## Audience, voice, offer

Vive en archivos externos cuando existan; mientras tanto, en las secciones inline
de este documento:
- `brand.md` — voice + audience + positioning (fallback: **Voz y copy** + **Qué es la marca**).
- `references/offer.md` — offer, pricing, objections.

Read them when a task needs them, not every turn.

---

## Qué es la marca

Érase vende **aventuras temáticas descargables para vivir en familia en casa**:
cada entrega convierte una tarde cualquiera en el salón en una pequeña aventura
(Roma, Pekín, un misterio…) con juegos, retos y un hilo narrativo. El producto
real no es el archivo: es **la tarde compartida y el recuerdo**.

Concepto madre: **"una página del álbum de la infancia"**. Cada aventura es un
recuerdo que se colecciona; la suscripción es ese álbum llenándose con los años.

Lectora de la landing: **Alba**, madre, profesional, sensibilidad emocional.
Compra para resolver una emoción suya (el recuerdo, "¿qué recordarán mis hijos?"),
y el regalo a los niños es el vehículo.

---

## Voz y copy (crítico — que NO suene a SaaS)

- **Doble registro Pixar:** divertida en la superficie (para el niño), emocional
  en el fondo (para Alba). Cálida, cercana, con iniciativa.
- **Vende la tarde y el recuerdo, NUNCA el archivo.** Prohibido posicionar como
  "un PDF", "descargable" o "plantilla" en cualquier punto visible.
- **REGLA DE ORO:** aliviar la culpa de Alba, jamás explotarla. Nada de "no le
  dedicas tiempo a tus hijos". Sí: "ya eres suficiente; nosotros lo ponemos fácil".
- Español de España, sentence case, verbos planos, sin relleno ni cliché startup.

Frases de marca aprobadas (úsalas o inspírate, no las contradigas):
- "Esto no se les olvida."
- "Una tarde que recordarán de mayores."
- "El plan del finde, ya montado. Solo tenéis que vivirlo."
- "No es una manualidad. Es entrar en otro mundo."

CTA: orientado a acción e inmediatez ("Empieza esta misma tarde"), nunca
"Descargar PDF".

---

## Tokens y accesibilidad (guardarraíles)

Importa `erase-tokens.css` y usa las variables. Reglas que NO se rompen:

- **Acción = terracota** (`--action`, texto blanco). Todos los CTA.
- **Coral = solo marca/hero/decorativo.** NUNCA texto. NUNCA fondo de botón con
  texto pequeño. (Coral sobre crema = 2.68, falla.)
- **Texto sobre crema:** solo tinta `--text` (cuerpo) o `--text-muted`. Enlaces
  con `--link` (#A8472F). Mostaza/verde/coral son decorativos, jamás texto.
- **Botón acento** = mostaza con texto tinta (`--text-on-gold`), no blanco.
- Contraste mínimo **AA** en todo texto. Si dudas, usa tinta sobre crema/blanco.

---

## Tipografía

- Títulos (`h1–h3`): **Fraunces** (`--font-display`), eje cálido de cuento.
- Texto/UI: **Nunito Sans** (`--font-body`).
- Emoción en la serif, claridad en la sans. Nunca al revés.
- Escala y line-heights ya en tokens (`--text-hero`…`--leading-*`). Eyebrows con
  `.eyebrow` (mayúsculas, `--tracking-label`), eco del "u n a  a v e n t u r a".

---

## Componentes base

Ya definidos en el CSS: `.btn--primary`, `.btn--accent`, `.btn--ghost`, `.card`,
`.eyebrow`, enlaces y `:focus-visible`. Reúsalos; no crees variantes nuevas de
color sin comprobar contraste.

- Radios generosos (marca muy redondeada): botones `--radius-pill`, cards `--radius-xl`.
- Sombras suaves y cálidas (`--shadow-*`). **Prohibido el hard-offset shadow.**

---

## Sistema color-por-aventura

Cada aventura tiñe una sección sin tocar el marco. Pon `data-adventure="roma"`
(o `pekin`, `espacio`, `bosque`) en la sección y cambian `--adventure` /
`--adventure-on`. Mapa legible ya resuelto en el CSS. Roma es la aventura-hero.

---

## Estructura y copy de la landing (CONGELADO)

Copy ya trabajado y aprobado. **Úsalo literal en Claude Code.** No reescribas, no
adornes, no añadas secciones ni cambies el orden sin que yo lo pida. Si un hueco
falta (precio, etc.), márcalo `[PLACEHOLDER]`, no lo inventes.

Orden de secciones: Hero → La promesa → Cómo empieza la magia → ¿Qué hacemos esta
tarde? → Grid "muy pronto" → Para quién es Érase → FAQ → CTA final.

### 1. Hero · `data-adventure="roma"`
- **Eyebrow:** Una aventura para vivir en familia
- **H1:** Hay tardes que se olvidan. Otras se recuerdan toda la vida.
- **Sub:** No sabemos qué recordarán tus hijos cuando sean mayores. Pero sí
  sabemos que los recuerdos que permanecen casi nunca empiezan delante de una
  pantalla. Empiezan con un "¿y si hoy viajamos a Roma?".
- **CTA (`.btn--primary`):** Quiero empezar nuestra primera aventura
- **Micro bajo CTA:** Empieza hoy mismo.

### 2. La promesa
- **Eyebrow:** La promesa
- **H2:** Un sábado puede convertirse en una historia que recordaréis durante años.
- **Cuerpo:** Hay planes que entretienen. Y hay planes que, sin darte cuenta,
  acaban formando parte de la infancia. En Érase cada aventura transforma una
  tarde cualquiera en un mundo diferente. Hoy puede ser Roma, mañana otro lugar.
  Lo importante no es la aventura. Es que, dentro de unos años, alguien diga:
- **Cierre (destacado):** "¿Te acuerdas de aquella tarde…?"

### 3. Cómo empieza la magia
- **Eyebrow:** Cómo empieza la magia
- **H2:** Todo está preparado para que vosotros solo tengáis que vivirlo.
- **Cuerpo:** Cada aventura es diferente. Unas empiezan con un vídeo. Otras con
  una carta inesperada. Puede que cocinéis. Puede que decoréis la mesa. Puede que
  resolváis un misterio. O que acabéis bailando una canción que ya nunca
  olvidaréis. Nunca sabréis exactamente cómo empieza. Pero siempre termina igual.
  Con una familia que ha vivido algo juntos.

### 4. ¿Qué hacemos esta tarde? · `data-adventure="roma"`
- **Eyebrow:** ¿Qué hacemos esta tarde?
- **H2:** Hoy la aventura os lleva a Roma.
- **Cuerpo:** Una ciudad llena de historias, sabores, juegos y pequeñas misiones
  que iréis descubriendo paso a paso. No hace falta salir de casa para vivir algo
  que se sienta especial y diferente.
- **CTA (`.btn--primary`):** Quiero viajar a Roma

### 5. Grid "muy pronto"
- **Eyebrow / título corto:** Muy pronto…
- **Items (próximas aventuras, sin enlace todavía):** Japón · Piratas · Espacio ·
  Dinosaurios · Detectives
- **Cierre:** Cada nueva aventura será una página más en vuestro álbum familiar.
- *Nota: iconos decorativos OK; nada de coral en texto. No prometas fechas.*

### 6. Para quién es Érase
- **Eyebrow:** Para quién es Érase
- **H2:** Para familias que disfrutan haciendo cosas juntas.
- **Lista:** Para quienes prefieren un recuerdo a un juguete más. · Para quienes
  saben que las mejores cosas de la vida no son cosas. · Y para quienes quieren
  llenar la infancia de momentos que merezca la pena recordar.

### 7. FAQ (acordeón, `.card`)
1. **¿Qué es exactamente Érase?** — Érase crea aventuras temáticas para vivir en
   familia desde casa. Cada una propone una historia diferente con pequeñas
   sorpresas, retos y momentos compartidos para transformar una tarde cualquiera
   en un recuerdo especial.
2. **¿Todas las aventuras son iguales?** — No. Cada una tiene su propia
   personalidad y su propia forma de sorprenderos. Algunas incluyen música, otras
   recetas, otras pequeños retos, elementos para ambientar la casa o recursos
   audiovisuales. Lo único que siempre se mantiene es la historia que une toda la
   experiencia.
3. **¿Cuánto dura una aventura?** — Depende de vuestro ritmo. Hay familias que la
   viven en un par de horas y otras que convierten toda la tarde en una pequeña
   celebración. No hay prisa.
4. **¿Para qué edades está pensado?** — Principalmente para familias con niños
   entre 4 y 10 años, aunque muchas actividades pueden adaptarse para que hermanos
   mayores o pequeños también participen.
5. **¿Necesitamos preparar muchas cosas?** — No. La idea es precisamente quitaros
   trabajo. Solo tendréis que seguir la aventura y disfrutar juntos del camino.
6. **¿Hace falta comprar materiales?** — En la mayoría de aventuras utilizaréis
   cosas habituales que ya hay en casa. Si alguna necesita algo específico,
   siempre lo sabréis antes de empezar.
7. **¿Y si mis hijos ya no creen en la magia?** — No pasa nada. Érase no depende
   de que crean en la magia, sino de que quieran jugar, imaginar y compartir
   tiempo juntos. De hecho, muchos niños que ya no creen en la magia disfrutan aún
   más porque se implican en la historia, proponen ideas y se convierten en parte
   activa de la aventura. No se trata de hacerles creer algo. Se trata de vivir
   algo juntos.
8. **¿Habrá nuevas aventuras?** — Sí. Roma es solo el comienzo. Ya estamos
   preparando nuevas aventuras y nuevas historias para que siempre tengáis una
   nueva experiencia que vivir juntos.
9. **¿Qué incluye cada aventura?** — Cada aventura incluye todo lo necesario para
   guiaros paso a paso: una historia, propuestas de actividades, ideas para
   ambientar el espacio y pequeños momentos pensados para sorprenderos. No tenéis
   que inventar nada. Solo seguir la historia y dejaros llevar.
10. **¿Puedo regalar una aventura?** — Sí. Es un regalo pensado para compartirse.
    Porque, al final, no se regala un objeto. Se regala una tarde en familia.

### 8. CTA final
- **H2:** Dentro de unos años habrá cientos de sábados que nadie recordará.
- **Sub:** Ojalá este sea uno de los que sí.
- **CTA (`.btn--primary`):** Empieza vuestra primera aventura.

---



Las imágenes ya están sustituidas por las **definitivas** (el usuario las entrega
nombradas por su sección; se copian con nombre web-safe al slot). Export
recomendado = **2× del tamaño mostrado**, JPG calidad ~80 o WebP.
`aventura-pekin` hoy son tarjetas de icono (sin foto).

| Slot | Sección | Ratio | Export (2×) | Archivo actual |
|---|---|---|---|---|
| `hero` | Hero (Roma) | 3:2 | 2480×1654 | `hero.svg` ⚠️ ~3 MB |
| `emocion-roma` | La promesa | 2:3 | 1080×1620 | `emocion-roma.png` |
| `mundo-roma` | Cómo empieza la magia | 3:2 | 1120×746 | `mundo-roma.svg` ⚠️ ~3 MB |
| `alegria` | ¿Qué hacemos esta tarde? | 2:3 | 1080×1620 | `alegria.png` |
| `aventura-pekin` | Grid "muy pronto" | 4:5 | 800×1000 | (iconos, sin foto) |
| `producto` | Para quién es Érase | 2:3 | 1080×1620 | `producto.png` |

El hero deja el tercio izquierdo despejado para el titular. (Los `.svg` marcados
llevan la imagen embebida y pesan ~3 MB; conviene exportarlos sueltos en JPG/WebP.)

---

## NO (líneas rojas)

- Nada de neón ni primarios saturados "de cole" (rojo-azul-amarillo juguetería).
- Que NUNCA parezca un PDF/archivo: ni copy, ni diseño, ni descripción.
- Coral con texto. Hard-offset shadows. Valores de color/tamaño inventados fuera
  de los tokens.
- **Sin bloque de testimonios todavía** (no hay familias reales; no inventes ni
  uses caras IA como prueba social — quema la credibilidad).
- Sin IP de terceros (Disney/Pixar/marcas). Aventuras y personajes originales.

---

## Definition of done

Responsive hasta móvil · foco de teclado visible · `prefers-reduced-motion`
respetado · todo el texto en AA · cero valores hardcodeados fuera de los tokens ·
copy que pasa el termómetro: *"¿haría esto que una madre diga 'esto no se les
olvida'?"*
