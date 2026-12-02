# Guía de diseño e instrucciones para la IA · Guies de supervivència

> **Uso de este archivo:** Déjalo dentro de la carpeta `Guies de supervivència/` del repositorio `Vault` con un nombre que empiece por guion bajo (`_guia-disseny-ia.md`). La web ignora automáticamente cualquier archivo que empiece por `_`, así que **no se publicará** en la web, pero cualquier IA que trabaje en esta carpeta podrá leerlo como referencia obligatoria para maquetar apuntes `.md` en formato **Guia de supervivència**.

---

## 1. Objetivo de la transformación

Cuando el usuario te proporcione un documento `.md` de apuntes (o un borrador de temario) para convertirlo en una **Guia de supervivència** de **Apunts Interactiva (UAB)**:

1. **Conserva el 100 % del rigor y contenido útil** del documento original (fórmulas KaTeX, bloques de código, definiciones clave, `[[wikilinks]]` de Obsidian e imágenes).
2. **Transfórmalo en una guía visual, escaneable y orientada a resolver dudas rápido** (prácticas, exámenes, errores típicos, pasos claros y esquemas visuales).
3. **Respeta estrictamente la estética editorial de la web** (sobria, académica, papel/tinta, verde bosque + latón antiguo, sin colores estridentes ni emojis excesivos).
4. **Mantén compatibilidad total con modo claro y modo oscuro** usando únicamente las clases `.guia-*` y variables CSS de `tokens.css`.
5. **Respeta el idioma del documento original** (normalmente catalán en el Vault).

---

## 2. Configuración de la carpeta (`_meta.md`)

La carpeta donde viven las guías debe tener un archivo `_meta.md` como este:

```yaml
---
curs: guies-supervivencia
tags:
  - guies-supervivencia
descripcio: "Guies visuals i pràctiques sobre punts clau del grau."
---
```

---

## 3. Reglas técnicas obligatorias (pipeline `rehype-raw` + `rehype-sanitize`)

La web procesa cada `.md` en este orden exacto:
`remark-gfm` → `remark-math` → `remarkObsidianHighlight` → `rehype-raw` → `rehype-sanitize` → `rehypeSanitizeStyle` → `rehype-katex` → `rehype-highlight`.

### Qué SÍ puedes usar
- **Markdown estándar + Obsidian**: encabezados `##` / `###`, tablas GFM, listas, citas, callouts (`> [!tip]`, `> [!warning]`, `> [!note]-`), resaltado `==texto==`, matemáticas KaTeX (`$...$` y `$$...$$`), bloques de código con lenguaje, diagramas ` ```mermaid `, wikilinks `[[Nota]]` y embeds `![[img.png]]`.
- **HTML semántico permitido**: `div`, `span`, `p`, `section`, `article`, `aside`, `header`, `footer`, `figure`, `figcaption`, `details`, `summary`, `mark`, `kbd`, `dl`, `dt`, `dd`, `label`, `input` (solo `type="checkbox"`), `table`, `ul`, `ol`, `li`, `strong`, `em`, `code`, `small`, `abbr`, `time`, `a`, `img`, `hr`, `br`, `h2`–`h6`.
- **Imágenes relativas en HTML**: `<img src="./diagrama.png" alt="Descripción" />` se resuelve automáticamente contra `raw.githubusercontent.com` y conserva el zoom/lightbox de la web.
- **Checkboxes interactivos**: `<label class="guia-check-item"><input type="checkbox" /> Texto</label>` son clicables en vivo para el estudiante (opcionalmente con `checked`).
- **Estilos inline `style="..."` permitidos**: únicamente propiedades seguras de maquetación y tipografía (`display`, `grid-*`, `flex-*`, `justify-*`, `align-*`, `place-*`, `gap`, `padding*`, `margin*`, `width`/`min-width`/`max-width`, `height`/`min-height`/`max-height`, `aspect-ratio`, `color`, `background`, `background-color`, `border*`, `outline`, `box-shadow`, `font-*`, `line-height`, `letter-spacing`, `text-*`, `white-space`, `overflow*`, `opacity`, `vertical-align`, `list-style*`, `box-sizing`, `order`, `columns`).

### Qué NO debes usar nunca (será eliminado o romperá la estética)
- **NO uses `<style>...</style>` ni `<script>...</script>` ni atributos `on*`** (`onclick`, `onerror`, etc.) → serán eliminados por el sanitizador.
- **NO uses `<svg>` crudo en HTML** → para diagramas complejos usa bloques ` ```mermaid ` o imágenes; para esquemas de cajas/grids usa HTML+CSS con `.guia-stage` + `.guia-box`.
- **NO uses `position: fixed`, `position: absolute`, `position: sticky` ni `url(...)` en `style="..."`** → serán eliminados por `rehypeSanitizeStyle`.
- **NO pongas colores fijos en hexadecimal/RGB** (`#ffffff`, `#000`, `#f5f5f5`, `rgb(...)`) en `style="..."` → romperían el modo oscuro. Usa **siempre** variables CSS de la sección 5.
- **NO uses `<h1>` dentro de `.guia-hero`** → la web ya renderiza el nombre del archivo como `<h1>` principal del artículo. Dentro de `.guia-hero` usa `<div class="guia-hero-title">...</div>` para no duplicar títulos en el índice lateral (TOC).
- **Usa `##` y `###` de Markdown para las secciones** del documento para que el índice lateral (TOC) y el buscador funcionen de forma óptima.

### Regla clave de CommonMark (Markdown dentro de HTML)
Si quieres usar sintaxis Markdown (`**negrita**`, `` `código` ``, `==resaltado==`, `$fórmula$`, `[[wikilink]]`, listas) **dentro** de un bloque HTML (`<div>`, `<section>`, `<details>`):
1. **Deja una línea en blanco** tras la etiqueta de apertura y otra antes de la de cierre.
2. **NO indentes esas líneas con 4 o más espacios**, porque CommonMark las interpretaría como un bloque de código (`<pre><code>`). Déjalas sin indentación (0–2 espacios).

```markdown
<div class="guia-card">

Texto con **negrita**, ==resaltado== y fórmula $O(n \log n)$.

</div>
```

Si NO dejas líneas en blanco dentro del `<div>`, escribe HTML normal (`<strong>`, `<code>`, `<p>`).

---

## 4. Catálogo de clases editoriales (`.guia-*`)

Todas estas clases están definidas en `src/styles/guides.css`, son responsive (pasan a 1 columna en móvil `<= 720px`) y se adaptan automáticamente a modo claro y oscuro.

### A. Cabecera visual y resumen rápido (Hero + KPIs)
Úsalo al principio de cada guía para situar al estudiante en 5 segundos.

```html
<div class="guia-hero">
  <div class="guia-hero-meta">
    <span class="guia-badge">Guia de supervivència</span>
    <span class="guia-pill">Nivell: Essencial</span>
    <span class="guia-pill-brass">Tema / Assignatura</span>
  </div>
  <div class="guia-hero-title">Subtítol o síntesi de la guia</div>
  <p>Frase breu explicant què resoldrà l'estudiant amb aquesta guia i quan consultar-la.</p>
  <div class="guia-kpis">
    <div><strong>3 passos</strong><span>Flux base</span></div>
    <div><strong>5 errors</strong><span>A evitar a l'examen</span></div>
    <div><strong>10 min</strong><span>Repàs ràpid</span></div>
  </div>
</div>
```

### B. Etiquetas, badges y rótulos
- `.guia-badge`: etiqueta editorial principal en tono latón y mayúsculas.
- `.guia-pill`: píldora en verde bosque (`--accent-primary`).
- `.guia-pill-brass`: píldora en latón (`--accent-brass`).
- `.guia-pill-good`: píldora de acierto/recomendado.
- `.guia-pill-bad`: píldora de error/evitar.
- `.guia-label`: rótulo monoespaciado en mayúsculas encima del contenido de una tarjeta.

### C. Grids y tarjetas (Bento / 2 o 3 columnas)
Contenedores:
- `.guia-grid` / `.guia-grid-2` / `.guia-bento`: 2 columnas en escritorio, 1 en móvil.
- `.guia-grid-3`: 3 columnas en escritorio, 1 en móvil.

Variantes de tarjeta:
- `.guia-card`: tarjeta limpia sobre fondo papel con borde fino.
- `.guia-card-accent`: tarjeta con borde superior verde bosque (concepto clave).
- `.guia-card-brass`: tarjeta con borde superior latón (matiz, criterio o excepción).
- `.guia-card-subtle`: tarjeta con fondo tintado suave (`--bg-callout`).

```html
<div class="guia-grid-2">
  <div class="guia-card-accent">
    <span class="guia-label">Opció A · Quan usar-la</span>
    <p>Explicació concisa del primer cas d'ús.</p>
  </div>
  <div class="guia-card-brass">
    <span class="guia-label">Opció B · Quan usar-la</span>
    <p>Explicació concisa del segon cas d'ús.</p>
  </div>
</div>
```

### D. Comparativa "Error típico vs. Solución limpia"
Ideal para dudas frecuentes de exámenes y prácticas.

```html
<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típic</span>
    <p>Descripció de l'error habitual o antipatró.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solució neta</span>
    <p>Com resoldre-ho correctament i per què funciona millor.</p>
  </div>
</div>
```

### E. Pasos numerados y líneas de tiempo
- **Pasos en bloque destacado (`.guia-steps`):**

```html
<div class="guia-steps">
  <div class="guia-step">
    <span class="guia-step-num">1</span>
    <div><strong>Primer pas:</strong> acció concreta i directa.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">2</span>
    <div><strong>Segon pas:</strong> verificació o següent decisió.</div>
  </div>
</div>
```

- **Línea de tiempo vertical (`.guia-timeline`):**

```html
<div class="guia-timeline">
  <div class="guia-timeline-item">
    <span class="guia-label">Fase 01 · Abans de començar</span>
    <p>Preparació prèvia del projecte o anàlisi de l'enunciat.</p>
  </div>
  <div class="guia-timeline-item">
    <span class="guia-label">Fase 02 · Execució</span>
    <p>Desenvolupament i comprovacions intermèdies.</p>
  </div>
</div>
```

### F. Escenarios de esquemas visuales hechos con HTML + CSS
Perfecto para ilustrar layouts, cajas, arquitecturas simples o relaciones visuales sin depender de imágenes externas.

- Contenedores: `.guia-stage`, `.guia-flex-demo`, `.guia-grid-demo` (fondo elevado con borde discontinuo).
- Piezas: `.guia-box` (neutro), `.guia-box-accent` (verde bosque), `.guia-box-brass` (latón).

```html
<div class="guia-stage" style="display: grid; grid-template-columns: 2fr 1fr; gap: 0.6rem;">
  <div class="guia-box-accent">Contingut principal (2fr)</div>
  <div class="guia-box-brass">Barra lateral (1fr)</div>
</div>
```

### G. Checklist interactivo final
Excelente para cerrar la guía con puntos verificables antes de una entrega o examen.

```html
<div class="guia-checklist">
  <div class="guia-checklist-title">Checklist abans d'entregar</div>
  <label class="guia-check-item"><input type="checkbox" /> Comprovar que no hi ha errors a la consola</label>
  <label class="guia-check-item"><input type="checkbox" /> Revisar la vista en mòbil (375px)</label>
  <label class="guia-check-item"><input type="checkbox" /> Validar el contrast en mode fosc</label>
</div>
```

### H. Desplegables, callouts y elementos nativos ya estilizados
- **`<details>` + `<summary>`**: estilizados automáticamente como acordeones editoriales (perfecto para soluciones de ejercicios o chuletas largas).
- **`.guia-callout` / `.guia-callout-brass` / `.guia-callout-danger`**: avisos en verde, latón o rojo editorial (o bien callouts nativos de Obsidian `> [!tip]`, `> [!warning]`, `> [!danger]`, `> [!note]-`).
- **`<kbd>`**: teclas y atajos (`<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>`).
- **`<dl>` / `<dt>` / `<dd>`**: glosarios breves de términos.
- **`<figure>` + `<figcaption>`**: imágenes o esquemas con pie de figura editorial.
- **`<hr class="guia-divider" />`**: separador sutil entre bloques mayores.

---

## 5. Variables CSS oficiales (`tokens.css`)

Si añades algún ajuste en `style="..."`, usa **únicamente** estas variables para garantizar contraste perfecto en modo claro y oscuro:

| Categoría | Variables disponibles |
| --- | --- |
| Fondos | `var(--bg-page)`, `var(--bg-surface)`, `var(--bg-elevated)`, `var(--bg-subtle)`, `var(--bg-callout)` |
| Texto | `var(--text-ink)`, `var(--text-body)`, `var(--text-secondary)`, `var(--text-muted)` |
| Bordes | `var(--border-hairline)`, `var(--border-strong)` |
| Acentos | `var(--accent-primary)`, `var(--accent-primary-soft)`, `var(--accent-primary-fg)`, `var(--accent-brass)`, `var(--accent-brass-soft)` |
| Estados | `var(--status-accepted-bg)`, `var(--status-accepted-fg)`, `var(--status-rejected-bg)`, `var(--status-rejected-fg)`, `var(--status-review-bg)`, `var(--status-review-fg)`, `var(--status-pending-bg)`, `var(--status-pending-fg)` |
| Tipografía | `var(--font-display)`, `var(--font-editorial)`, `var(--font-sans)`, `var(--font-mono)` |
| Radios | `var(--radius-xs)`, `var(--radius-sm)`, `var(--radius-md)` |

---

## 6. Criterios de diseño editorial (qué hace buena una guía)

1. **Jerarquía clara, sin saturar:** No envuelvas todo el documento en cajas HTML. Alterna bloques visuales (`.guia-hero`, `.guia-grid-2`, `.guia-compare`, `.guia-steps`) con texto Markdown limpio, listas y tablas para que la página respire.
2. **Escaneable en 30 segundos:** Un estudiante nervioso antes de un examen o entrega debe poder leer los `##` + tarjetas + comparativa y entender lo esencial sin leer muros de texto.
3. **Un patrón para cada tipo de contenido:**
   - Comparar 2–3 conceptos → `.guia-grid-2` o `.guia-grid-3`
   - Decidir qué hacer / procedimiento → `.guia-steps` o `.guia-timeline`
   - Errores frecuentes vs. buena práctica → `.guia-compare`
   - Diagramas de flujo o arquitectura → bloque ` ```mermaid `
   - Esquemas simples de proporciones/cajas → `.guia-stage` + `.guia-box-*`
   - Ejercicios con solución o tablas largas → `<details><summary>...</summary>...</details>`
   - Cierre práctico → `.guia-checklist`
4. **Soberanía del contenido:** Si el apunte original incluye fórmulas, fragmentos de código o enlaces `[[...]]`, intégralos sin perder precisión técnica.

---

## 7. Plantilla completa de referencia

Usa esta estructura como punto de partida al convertir un `.md` en una **Guia de supervivència**:

```markdown
<div class="guia-hero">
  <div class="guia-hero-meta">
    <span class="guia-badge">Guia de supervivència</span>
    <span class="guia-pill">Nom de l'assignatura o àrea</span>
    <span class="guia-pill-brass">Repàs ràpid</span>
  </div>
  <div class="guia-hero-title">Idea central de la guia en una línia</div>
  <p>Resum breu del problema que resol aquesta guia i en quin moment del temari convé tenir-la a mà.</p>
  <div class="guia-kpis">
    <div><strong>3 conceptes</strong><span>Nucli del tema</span></div>
    <div><strong>4 passos</strong><span>Mètode de resolució</span></div>
    <div><strong>2 trampes</strong><span>Errors d'examen</span></div>
  </div>
</div>

## Mapa ràpid de conceptes

<div class="guia-grid-2">
<div class="guia-card-accent">
<span class="guia-label">Concepte A</span>

Definició breu amb ==paraula clau== i quan aplicar-lo.

</div>
<div class="guia-card-brass">
<span class="guia-label">Concepte B</span>

Definició breu i diferència fonamental respecte a A.

</div>
</div>

## Procediment pas a pas

<div class="guia-steps">
  <div class="guia-step">
    <span class="guia-step-num">1</span>
    <div><strong>Analitza el cas:</strong> identifica dades d'entrada i restriccions.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">2</span>
    <div><strong>Aplica el criteri:</strong> tria l'eina o fórmula adequada.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">3</span>
    <div><strong>Verifica el resultat:</strong> comprova casos límit abans de tancar.</div>
  </div>
</div>

## Errors típics vs. bona pràctica

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Evita això</span>
    <p>Descripció clara de l'error més freqüent.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Fes-ho així</span>
    <p>Alternativa correcta i recomanada.</p>
  </div>
</div>

## Exemple resolt

<details>
<summary>Veure exemple complet pas a pas</summary>

Aquí pots escriure **Markdown normal**, blocs de codi o fórmules KaTeX ($a + b = c$) gràcies a les línies en blanc sense indentació de 4 espais.

</details>

## Checklist final

<div class="guia-checklist">
  <div class="guia-checklist-title">Abans d'entregar o tancar l'exercici</div>
  <label class="guia-check-item"><input type="checkbox" /> He revisat tots els casos límit</label>
  <label class="guia-check-item"><input type="checkbox" /> Les definicions i unitats són coherents</label>
  <label class="guia-check-item"><input type="checkbox" /> He enllaçat els apunts relacionats si cal</label>
</div>
```
