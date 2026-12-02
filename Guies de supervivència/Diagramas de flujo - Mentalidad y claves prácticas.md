<div class="guia-hero">
  <div class="guia-hero-meta">
    <span class="guia-badge">Guía de supervivencia</span>
    <span class="guia-pill">Introducción a la Algorítmica</span>
    <span class="guia-pill-brass">Mentalidad · Práctica visual</span>
  </div>
  <div class="guia-hero-title">Cómo preparar la mentalidad y diseñar diagramas de flujo sin bloquearse</div>
  <p>Guía práctica para pasar de un enunciado en blanco a un diagrama limpio, verificable y fiel a los 5 bloques estándar de clase. Consúltala antes de empezar una práctica, al bloquearte con un bucle o al repasar antes de un examen.</p>
  <div class="guia-kpis">
    <div><strong>5 fases</strong><span>Método mental paso a paso</span></div>
    <div><strong>5 bloques</strong><span>Vocabulario visual exacto</span></div>
    <div><strong>3 estructuras</strong><span>Control de flujo</span></div>
    <div><strong>6 trampas</strong><span>Errores de examen</span></div>
  </div>
</div>

## 1. Preparar la mentalidad: pensar como una máquina

El bloqueo al hacer un [[Diagrama de flujo|diagrama de flujo]] casi nunca viene de no recordar las formas de los bloques. El verdadero obstáculo es **mental**: el cerebro humano rellena huecos por intuición, da cosas por hechas y salta pasos intermedios; un [[Algoritmo|algoritmo]], en cambio, exige **precisión** (orden exacto), **definición** (mismo resultado ante los mismos datos) y **finitud** (terminar siempre en un número finito de pasos).

Antes de dibujar una sola flecha, conviene entrenar **cuatro cambios de enfoque**:

<div class="guia-grid-2">
<div class="guia-card-accent">
<span class="guia-label">Cambio 01 · Literalidad absoluta</span>

La máquina no «entiende lo que querías decir». Si no ==guardas un dato en una variable==, desaparece; si no preguntas una condición en un rombo, no la comprueba. Piensa que estás escribiendo instrucciones para alguien muy rápido pero **sin sentido común**.

</div>
<div class="guia-card-brass">
<span class="guia-label">Cambio 02 · Fronteras antes que flechas</span>

Nunca empieces dibujando el círculo de inicio para ver qué se te ocurre después. Primero acota el sistema: **qué entra**, **qué se transforma** y **qué sale**. Si no sabes con exactitud qué debe imprimirse al final, no puedes diseñar el camino para llegar ahí.

</div>
<div class="guia-card-accent">
<span class="guia-label">Cambio 03 · Pensar en estados, no en fotos</span>

Un diagrama no es una lista estática de deseos: es una **película de la memoria**. En cada bloque de operación, alguna [[Variables y constantes|variable]] nace o cambia de valor (`suma += n`, `n += 1`). Aprende a preguntarte constantemente: *«¿qué vale ahora mismo cada variable en este punto del dibujo?»*.

</div>
<div class="guia-card-brass">
<span class="guia-label">Cambio 04 · De lo general a lo concreto</span>

Aplica [[Divide y vencerás|divide y vencerás]] (*diseño descendente* o *top-down*). Divide el problema en 3 o 4 bloques grandes (por ejemplo: *inicializar → comprobar condición → acumular y avanzar → imprimir resultado*) y refina cada bloque por separado.

</div>
</div>

Todo diagrama bien pensado responde al **modelo Entrada → Proceso → Salida (E–P–S)**. Si tienes clara esta columna vertebral en la cabeza, el resto del dibujo encaja con naturalidad:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 0.75rem; align-items: stretch;">
  <div class="guia-box" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">1. Entrada (Lectura)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Qué necesito recibir?</strong><br />Datos del usuario (bloque de lectura), tipo de dato, rangos y valores inválidos.</p>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">2. Proceso (Operación y Decisión)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Cómo se convierte en solución?</strong><br />Inicializaciones, cálculos, decisiones lógicas y repeticiones.</p>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">3. Salida (Impresión)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Qué debo mostrar?</strong><br />Variables o mensajes exactos en el bloque de impresión, incluidos casos vacíos.</p>
  </div>
</div>
<figcaption>Esquema mental E–P–S: separa siempre la frontera de entrada, el núcleo de transformación y la entrega del resultado antes de trazar símbolos.</figcaption>
</figure>

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Mentalidad impulsiva (bloqueo seguro)</span>
    <p>Leer el enunciado por encima, dibujar el círculo de inicio al instante e ir improvisando cajas y flechas hacia atrás cada vez que aparece un detalle olvidado. Acaba en cruces imposibles y casos límite sin cubrir.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Mentalidad estructurada (control total)</span>
    <p>Dedicar los primeros 3 minutos a subrayar entradas, salidas y restricciones en borrador, listar variables con sus valores iniciales, elegir el patrón de control y solo entonces trazar un diagrama limpio y verificable.</p>
  </div>
</div>

<hr class="guia-divider" />

## 2. Método en 5 fases ante un enunciado en blanco

Cuando te enfrentes a un problema nuevo (en prácticas o en un examen), sigue siempre este recorrido en orden. El diagrama es el **paso 4**, nunca el paso 1.

```mermaid
flowchart LR
    F1["1. Diseccionar<br/>enunciado"] --> F2["2. Inventariar<br/>variables"]
    F2 --> F3["3. Elegir<br/>estructuras"]
    F3 --> F4["4. Dibujar<br/>el flujo"]
    F4 --> F5["5. Prueba de<br/>escritorio"]
    F5 --> OK{"¿Funciona en<br/>todos los casos?"}
    OK -->|No| F3
    OK -->|Sí| FIN(["Diagrama listo"])
```

<div class="guia-timeline">
<div class="guia-timeline-item">
<span class="guia-label">Fase 01 · Diseccionar el enunciado (el «qué»)</span>

Lee el texto dos veces con lápiz en mano y clasifica cada frase en cuatro cubos: **entradas**, **salidas**, **restricciones** (rangos válidos, condiciones de parada, extremos inclusivos o exclusivos como *«entre 2 y 10»*, divisiones por cero) y **ruido** (datos mencionados que no intervienen en el cálculo).

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 02 · Inventariar la memoria (variables y constantes)</span>

Anota en un margen todas las variables que vas a necesitar con nombres descriptivos (`n`, `suma`, `nota`, `total`, `media`). Decide su [[Tipos de datos|tipo de dato]] (entero, real, lógico, cadena) y apunta cuáles deben **inicializarse antes de empezar** (`suma = 0`, `total = 0`, `n = 2`).

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 03 · Identificar el esqueleto de control</span>

Traduce las palabras clave del enunciado a [[Estructuras de control|estructuras de control]]:

- *«si es par / si cumple… / en caso contrario…»* → **Decisión** (simple, doble o múltiple).
- *«entre 2 y 10 / para los 50 empleados…»* → **Bucle controlado por contador** (`n += 1` + rombo de límite).
- *«mientras haya datos / hasta introducir -1 / volver a pedir si falla…»* → **Bucle condicional (`Mientras` o `Repetir`)**.

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 04 · Trazar el flujo respetando los 3 carriles</span>

Dibuja el **tronco principal en vertical** (del círculo de inicio al círculo de fin). Saca las ramas `SI` de decisiones hacia la **derecha** y sube los retornos de bucles por la **izquierda** con líneas estrictamente horizontales y verticales.

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 05 · Simular con prueba de escritorio (verificación)</span>

Ejecuta tu dibujo paso a paso como si fueras el procesador, apuntando el valor de cada variable en una tabla. Prueba **un caso normal**, **un caso frontera** (el primer y el último número del rango) y **un caso vacío o inválido**. Si ves que necesitas «hacer trampas» saltando una flecha, el diagrama tiene un fallo.

</div>
</div>

### Ejemplo visual de disección (antes de dibujar)

Imagina este enunciado: *«Calcula la media de las notas válidas (de 0 a 10) de una clase. La entrada termina al introducir -1. Si no se introduce ninguna nota válida, indícalo».* Antes de trazar una sola caja, tu borrador mental debería verse así:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 0.75rem; align-items: stretch;">
  <div class="guia-box" style="text-align: left; padding: 0.85rem;">
    <span class="guia-label">Entradas y restricciones</span>
    <ul style="margin: 0.4rem 0 0; padding-left: 1.1rem; font-size: 0.88rem;">
      <li><code>nota</code> (real, repetida)</li>
      <li>Válida si <code>nota &gt;= 0 &amp;&amp; nota &lt;= 10</code></li>
      <li>Parada (centinela): <code>nota &#61;&#61; -1</code></li>
      <li>Trampa: ¿qué pasa si el primer dato es <code>-1</code>?</li>
    </ul>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.85rem;">
    <span class="guia-label">Memoria necesaria</span>
    <ul style="margin: 0.4rem 0 0; padding-left: 1.1rem; font-size: 0.88rem;">
      <li><code>nota</code>: dato actual leído</li>
      <li><code>suma = 0</code>: acumulador de notas</li>
      <li><code>total = 0</code>: contador de válidas</li>
      <li><code>media</code>: resultado <code>suma / total</code></li>
    </ul>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.85rem;">
    <span class="guia-label">Salidas posibles (Impresión)</span>
    <ul style="margin: 0.4rem 0 0; padding-left: 1.1rem; font-size: 0.88rem;">
      <li>Si <code>total &gt; 0</code> → imprimir <code>media</code></li>
      <li>Si <code>total &#61;&#61; 0</code> → imprimir aviso <code>"Sin notas válidas"</code> (evita dividir entre 0)</li>
    </ul>
  </div>
</div>
<figcaption>Cinco líneas de análisis previo detectan la trampa principal del problema (la división por cero cuando el usuario introduce -1 a la primera) antes de dibujar nada.</figcaption>
</figure>

<hr class="guia-divider" />

## 3. Vocabulario visual: los 5 bloques estándar y su notación

Cada figura del diagrama comunica **qué tipo de operación ocurre** incluso antes de leer el texto que contiene. En la asignatura trabajamos con **cinco bloques diferenciados** —fíjate especialmente en que **lectura** (paralelogramo) e **impresión** (base ondulada) tienen formas distintas, e **Inicio / Fin** se representan con un **círculo**:

<figure>
  <img src="./df-01-simbolos.png" alt="Los 5 bloques estándar de un diagrama de flujo: círculo para Inicio/Fin, rectángulo para bloque de operación, paralelogramo para bloque de lectura, rombo para bloque de decisión y rectángulo con base ondulada para bloque de impresión." style="width: 100%; max-width: 780px; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Figura de referencia con los 5 bloques obligatorios. Respeta siempre la separación entre lectura (paralelogramo) e impresión (bloque con base ondulada).</figcaption>
</figure>

| Bloque | Forma estándar | Flechas (Ent. / Sal.) | Qué se escribe dentro | Ejemplos correctos |
| :--- | :--- | :---: | :--- | :--- |
| **Inicio / Fin** | **Círculo** | Inicio: `0 / 1`<br />Fin: `1+ / 0` | Suele ir **vacío** (arriba indica inicio y abajo indica fin); opcionalmente `Inicio` / `Fin`. | ○ *(arriba)* · ○ *(abajo)* |
| **Bloque de operación** | **Rectángulo** | `1 / 1` | Asignaciones, inicializaciones, cálculos e incrementos de variables. | `n = 2` · `suma = 0`<br />`suma += n` · `n += 1` |
| **Bloque de lectura** | **Paralelogramo** | `1 / 1` | Exclusivamente el nombre de la variable (o variables) que se piden al usuario. | `nota` · `base, altura` |
| **Bloque de decisión** | **Rombo** | `1 / 2` | Una **expresión lógica** sin palabrería. Sus dos salidas se etiquetan **`SI`** y **`NO`**. | `n % 2 == 0`<br />`n <= 10` · `nota >= 5` |
| **Bloque de impresión** | **Base ondulada** | `1 / 1` | Exclusivamente la variable o el texto literal que se muestra como salida. | `suma` · `"Aprobado"`<br />`total, aprobados, media` |
| **Flujo** *(líneas)* | **Flecha recta (90°)** | — | Solo segmentos horizontales y verticales con punta de flecha clara. | `→` · `↓` · `↑` |

<div class="guia-callout-brass">

**Regla de oro de las flechas:** en un diagrama estructurado, **todos** los bloques intermedios tienen exactamente **1 flecha de entrada y 1 de salida**, excepto el **bloque de decisión (rombo)**, que tiene 1 entrada y **2 salidas etiquetadas** (`SI` y `NO`). Si de un rectángulo salen dos flechas, te falta un rombo; si de un rombo solo sale una, te has dejado un camino muerto. *(Si un diagrama muy grande te obligara a saltar de zona sin cruzar líneas, puedes enlazar mediante un conector pequeño etiquetado con una letra, pero úsalo solo como último recurso.)*

</div>

### Notación concisa dentro de los bloques

Escribir expresiones compactas estilo código hace los bloques más pequeños, claros y fáciles de traducir luego a [[Pseudocódigo|pseudocódigo]] o a cualquier lenguaje (ver [[7 Tipos de Datos, Variables, Expresiones y Funciones]]):

<div class="guia-grid-2">
<div class="guia-card">
<span class="guia-label">En bloques de operación</span>

- `suma += n` equivale a `suma = suma + n`
- `n += 1` equivale a `n = n + 1` (y `n -= 1` descuenta 1)
- `precio *= 0.9` equivale a `precio = precio * 0.9`
- Usa `=` simple **solo para asignar** un valor a una variable.

</div>
<div class="guia-card">
<span class="guia-label">En bloques de decisión</span>

- `==` comprueba **igualdad** (`n % 2 == 0`); `!=` (o `<>`) comprueba **desigualdad**.
- `%` (o `mod`) devuelve el **resto** de la división entera (`n % 2 == 0` → `n` es par).
- `&&` (`AND`), `||` (`OR`) y `!` (`NOT`) combinan varias condiciones en un mismo rombo.

</div>
</div>

### Leyenda viva: los 5 bloques conectados en acción

Observa cómo encajan los cinco símbolos en un algoritmo mínimo pero completo (leer una nota, sumar `0.5` de bonificación e imprimir `"Aprobado"` o `"Suspenso"`):

<figure>
  <img src="./df-02-leyenda-viva.png" alt="Diagrama de flujo mínimo combinando los 5 bloques estándar: círculo de inicio, bloque de lectura nota, bloque de operación nota_final igual a nota más 0.5, bloque de decisión nota_final mayor o igual a 5 con salida SI a la derecha y NO abajo, dos bloques de impresión con base ondulada convergiendo al círculo de fin." style="width: 100%; max-width: 720px; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Los cinco bloques en su sitio: la lectura entra por el paralelogramo, el cálculo ocurre en el rectángulo, el rombo bifurca en SI/NO y los resultados salen por bloques de impresión ondulados antes de converger en el círculo final.</figcaption>
</figure>

<hr class="guia-divider" />

## 4. Pensar el estado: los 4 patrones de memoria que aparecen siempre

Muchos bloqueos en diagramas no tienen que ver con las flechas, sino con **no saber qué variable crear para recordar cosas entre pasos**. Recuerda que una asignación (`suma = suma + n` o `suma += n`) calcula primero el resultado y **sobrescribe** el valor anterior de la variable (ver [[7 Tipos de Datos, Variables, Expresiones y Funciones]]).

Casi todos los ejercicios de algorítmica básica se resuelven combinando cuatro roles de variable:

<div class="guia-grid-2">
<div class="guia-card-accent">
<span class="guia-label">Patrón 01 · Contador</span>

Cuenta **cuántas veces** ocurre un evento o recorre un rango paso a paso.

- **Inicialización (fuera del bucle):** `total = 0` o `n = 2`.
- **Actualización (dentro):** `total += 1` o `n += 1` (o `-= 1` si descuenta).
- **Ejemplo:** contar aprobados o recorrer los números del `2` al `10`.

</div>
<div class="guia-card-brass">
<span class="guia-label">Patrón 02 · Acumulador</span>

Va sumando o multiplicando valores variables para construir un **total progresivo**.

- **Inicialización (fuera del bucle):** `suma = 0` (neutro de la suma) o `prod = 1` (neutro del producto).
- **Actualización (dentro):** `suma += n` o `prod *= x`.
- **Ejemplo:** sumar todos los pares del 2 al 10 o acumular la suma de notas.

</div>
<div class="guia-card-accent">
<span class="guia-label">Patrón 03 · Bandera (Flag)</span>

Variable booleana (`VERDADERO` / `FALSO`) que recuerda si **alguna condición ya se ha cumplido**.

- **Inicialización:** `encontrado = FALSO` (o `seguir = VERDADERO`).
- **Actualización:** solo cambia cuando ocurre el evento (`encontrado = VERDADERO`).
- **Ejemplo:** saber si ha aparecido algún suspenso en una lista o si el usuario desea continuar.

</div>
<div class="guia-card-brass">
<span class="guia-label">Patrón 04 · Centinela</span>

Valor especial acordado de antemano que **no puede ser un dato real** e indica el final de la entrada.

- **Regla clave:** coloca un ==bloque de lectura antes del bucle== (lectura anticipada) y otro ==bloque de lectura al final del bucle==.
- **Ejemplo:** leer precios hasta introducir `0`, o notas hasta introducir `-1`.

</div>
</div>

### El ciclo de vida obligatorio de una variable en un bucle

Cuando una variable participa en una repetición, respeta siempre esta secuencia de cuatro zonas. Si cambias el orden de alguna caja, el algoritmo calcula mal o entra en bucle infinito:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 0.6rem; align-items: stretch;">
  <div class="guia-box" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 1 · Antes</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Inicializar fuera</strong><br /><code>n = 2</code><br /><code>suma = 0</code></p>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 2 · Dentro</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Procesar y avanzar</strong><br /><code>suma += n</code><br /><code>n += 1</code></p>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 3 · Rombo</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Comprobar límite</strong><br /><code>n &lt;= 10</code></p>
  </div>
  <div class="guia-box" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 4 · Después</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Imprimir total</strong><br />Bloque impresión: <code>suma</code></p>
  </div>
</div>
<figcaption>Anatomía de un bucle sano: las inicializaciones quedan siempre por encima de la flecha de retorno, la variable de control avanza en cada vuelta y la impresión ocurre solo al salir.</figcaption>
</figure>

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error clásico: retorno demasiado arriba</span>
    <p>Hacer que la flecha de retorno del bucle vuelva <strong>por encima</strong> de <code>n = 2</code> y <code>suma = 0</code>. Cada vuelta borra lo acumulado y reinicia el contador: el programa queda atrapado en un bucle infinito.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta: retorno justo debajo de la inicialización</span>
    <p>La flecha de retorno siempre entra en el tronco vertical <strong>por debajo</strong> del bloque de inicialización (justo encima del primer rombo o bloque que debe repetirse).</p>
  </div>
</div>

<hr class="guia-divider" />

## 5. Las 3 estructuras de control vistas como piezas encajables

Según la programación estructurada ([[10 Estructuras Básicas o de Control]]), **cualquier algoritmo** se construye ensamblando únicamente tres tipos de bloques: **secuencia**, **decisión** y **repetición**. Lo más importante para tu mentalidad es que cada estructura funciona como una pieza cerrada con **una única entrada arriba y una única salida abajo**: puedes encajar una decisión dentro de un bucle o un bucle dentro de una decisión sin romper nunca el flujo.

### 5.1 Secuencia y Decisiones (simple, doble y múltiple)

- **Secuencia:** las instrucciones se ejecutan linealmente de arriba abajo (Lectura → Operación → Impresión). El orden importa: no puedes calcular `area` antes de leer `base, altura`.
- **Decisión simple (`SI`):** solo actúas cuando la condición es verdadera. En la estructura limpia de clase, la rama `NO` baja recta por el tronco y la rama `SI` sale a la **derecha**, ejecuta su operación y vuelve a unirse en ángulo recto al tronco.
- **Decisión doble (`SI` / `NO`):** dos caminos excluyentes que siempre **vuelven a converger** antes del bloque siguiente.
- **Decisión múltiple (`En caso` / cascada):** cuando hay 3 o más alternativas (menús, tramos de notas), encadena rombos de la condición más restrictiva a la más general y deja siempre un caso por defecto.

<figure>
  <img src="./df-03-secuencia-decisiones.png" alt="Comparativa visual de las tres estructuras básicas no repetitivas: 1. Secuencia (área del triángulo), 2. Decisión simple (descuento si precio supera 100 con SI a la derecha y NO recto abajo), 3. Decisión doble (bono según edad mayor o igual a 18 con dos ramas que convergen antes de imprimir)." style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Secuencia, decisión simple y decisión doble dibujadas con los 5 bloques estándar y líneas ortogonales de 90°. Fíjate en cómo la rama SI de la decisión simple vuelve a incorporarse en T sobre la línea vertical.</figcaption>
</figure>

<div class="guia-callout">

**Cómo redactar buenas condiciones dentro del rombo:** escribe siempre una comparación booleana verificable (`n % 2 == 0`, `precio > 100`, `nota >= 0 && nota <= 10`). Evita preguntas ambiguas como *«¿es válido?»*. Cuando encadenes varios filtros en secuencia, coloca **primero la condición más determinante o general**.

</div>

### 5.2 Repetición (bucles): cómo elegir y dibujar el adecuado

Los [[Bucles e iteración|bucles]] repiten un conjunto de pasos hasta cumplir una condición de parada. Antes de dibujarlo, usa este **árbol de decisión rápida**:

```mermaid
flowchart TD
    Q1{"¿Sabes de antemano<br/>exactamente cuántas<br/>vueltas darás?"}
    Q1 -->|Sí| FOR["Usa PARA (For)<br/>Contador de inicio a límite"]
    Q1 -->|No| Q2{"¿El bloque debe<br/>ejecutarse al menos<br/>una vez siempre?"}
    Q2 -->|No, puede ser 0 veces| WH["Usa MIENTRAS (While)<br/>Rombo de condición ARRIBA"]
    Q2 -->|Sí, mínimo 1 vez| REP["Usa REPETIR (Condición abajo)<br/>Rombo de condición ABAJO"]
```

| Bucle | Posición del rombo | Cuándo vuelve a repetir | Mínimo de vueltas | Uso típico |
| :--- | :--- | :--- | :---: | :--- |
| **`Mientras` (`While`)** | **Arriba** (antes del cuerpo) | Mientras la condición sea **`SI`** (sale con `NO`) | **0** | Leer hasta centinela (`dato != -1`), procesar si quedan elementos. |
| **`Repetir` (post-condición)** | **Abajo** (después del cuerpo) | Mientras deba seguir repitiendo (`SI` sube por la izquierda; `NO` sale abajo)* | **1** | Recorrer rangos con inicio garantizado (`2..10`), validar contraseñas o menús. |
| **`Para` (`For`)** | **Arriba** (con contador explícito) | Mientras el contador no supere el límite (`i <= 10`) | **Exacto ($N$)** | Recorrer exactamente 50 empleados, sumar del 1 al 10. |

*\*Nota: en pseudocódigo `Repetir ... Hasta` la condición se redacta como condición de parada (termina cuando es verdadera); en diagramas de flujo de clase es muy habitual redactar el rombo inferior como condición de permanencia (`n <= 10`, `clave != 1234`), de modo que `SI` sube por la izquierda para repetir y `NO` baja recto para salir.*

Observa **dónde se sitúa el rombo** y **hacia qué punto sube la flecha del carril izquierdo** en los tres patrones:

<figure>
  <img src="./df-04-bucles.png" alt="Comparativa visual de los tres bucles estándar: Mientras (condición arriba dato distinto de -1 con lectura previa y lectura al final), Repetir (condición abajo clave distinta de 1234 ejecutando primero la lectura y retornando por la izquierda) y Para (contador i de 1 hasta 10 con cuerpo e incremento)." style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Los tres bucles con la notación de clase: en todos ellos las inicializaciones quedan fuera y arriba, el retorno sube limpio por la izquierda y la salida lleva hacia el bloque de impresión ondulado.</figcaption>
</figure>

### Cómo decidir cuándo termina un bucle de entrada de datos

En los problemas reales existen **4 estrategias estándar** para cerrar un bucle que lee datos ([[10 Estructuras Básicas o de Control]]):

<div class="guia-grid-2">
<div class="guia-card">
<span class="guia-label">1. Tamaño conocido al inicio</span>

El problema te da `N` fijo (ej. 50 obreros) o el usuario introduce primero cuántos datos escribirá. Ideal para contador (`i = 1` hasta `i <= N`).

</div>
<div class="guia-card">
<span class="guia-label">2. Valor centinela al final</span>

La serie se cierra con un valor imposible como dato real (`-1`, `0`, `"FIN"`). Ideal para **`Mientras`** con lectura anticipada antes del rombo y nueva lectura al final del cuerpo.

</div>
<div class="guia-card">
<span class="guia-label">3. Preguntar al usuario</span>

Al final de cada vuelta lees una respuesta (`seguir`: `S`/`N`). Útil en menús cortos; tedioso en listas largas.

</div>
<div class="guia-card">
<span class="guia-label">4. Agotar la fuente de datos</span>

Se repite *mientras queden datos disponibles* en el fichero o flujo de entrada (fin de archivo / EOF).

</div>
</div>

### Combinar varios bucles sin romper la estructura

Cuando un algoritmo necesita más de un ciclo, solo existen **dos formas válidas** y **una prohibida**:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(185px, 1fr)); gap: 0.7rem; align-items: stretch;">
  <div class="guia-box-accent" style="text-align: left; padding: 0.85rem;">
    <span class="guia-label">✓ Independientes</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.86rem;">Termina por completo el <strong>Bucle A</strong> y solo después empieza el <strong>Bucle B</strong>.<br /><code>[ A ] → [ B ]</code></p>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.85rem;">
    <span class="guia-label">✓ Anidados</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.86rem;">El <strong>Bucle B</strong> vive entero dentro de <strong>A</strong>: se completa B entero en cada vuelta de A.<br /><code>[ A [ B ] ]</code></p>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.85rem; border-style: dashed;">
    <span class="guia-label">✕ Cruzados (Prohibido)</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.86rem;">B empieza dentro de A pero cierra fuera de A. Provoca pérdida total de control.<br /><code>[ A [ B ] A ]</code></p>
  </div>
</div>
<figcaption>Regla de encaje de bucles: igual que los paréntesis en matemáticas, un bucle abierto dentro de otro debe cerrarse completamente antes de cerrar el exterior.</figcaption>
</figure>

<hr class="guia-divider" />

## 6. Estructura modelo y reglas de oro de maquetación

Un diagrama desordenado no es solo «feo»: **oculta errores lógicos** y te impide hacer la traza en un examen. Antes de dibujar en papel o en tu herramienta de diagramas, reserva siempre **tres carriles verticales**:

<figure>
<div class="guia-stage" style="display: flex; flex-wrap: wrap; gap: 0.65rem; align-items: stretch;">
  <div class="guia-box" style="flex: 1 1 155px; padding: 0.85rem; display: flex; flex-direction: column; justify-content: center;">
    <span class="guia-label">Carril izquierdo</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Retornos de bucles ↑</strong><br />Flechas limpias a 90° que suben sin cruzar el tronco.</p>
  </div>
  <div class="guia-box-accent" style="flex: 2 1 220px; padding: 0.85rem;">
    <span class="guia-label">Carril central · Tronco principal</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.86rem;">Círculo Inicio → Inicialización → Rombos y operaciones principales → Impresión → Círculo Fin</p>
  </div>
  <div class="guia-box-brass" style="flex: 1 1 155px; padding: 0.85rem; display: flex; flex-direction: column; justify-content: center;">
    <span class="guia-label">Carril derecho</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Ramas condicionales →</strong><br />Desvíos <code>SI</code>, avisos de error y salidas alternativas que se reincorporan en T.</p>
  </div>
</div>
<figcaption>Regla de los tres carriles: mantener libre el margen izquierdo para retornos y el derecho para ramas alternativas elimina prácticamente todos los cruces de líneas.</figcaption>
</figure>

### Ejemplo modelo de clase: suma de pares comprendidos entre 2 y 10

> [!note] Enunciado modelo
> *«Realiza el diagrama de flujo para resolver el problema de la suma de los números pares comprendidos entre 2 y 10.»*

Observa en este diagrama cómo se aplican **todas las reglas estructurales a la vez**: el círculo superior arranca el tronco central, las inicializaciones (`n = 2`, `suma = 0`) quedan **por encima** del retorno del bucle, la decisión `n % 2 == 0` saca su rama `SI` hacia la **derecha** y se reincorpora en T a 90°, el avance `n += 1` garantiza la finitud, el retorno `SI` del bucle sube limpio por la **izquierda** y la salida sale por un **bloque de impresión ondulado** antes del círculo final:

<figure>
  <img src="./df-05-ejemplo-pares.png" alt="Diagrama de flujo modelo para sumar los números pares comprendidos entre 2 y 10: círculo de inicio, rectángulo n = 2 y suma = 0, rombo de paridad (n módulo 2 igual a 0) con SI a la derecha hacia suma += n reincorporándose al tronco y NO recto abajo, rectángulo n += 1, rombo n menor o igual que 10 con SI subiendo por la izquierda justo debajo de la inicialización y NO bajando al bloque de impresión suma y círculo de fin." style="width: 100%; max-width: 720px; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Estructura modelo de referencia: tres carriles perfectamente separados, líneas únicamente ortogonales (90°), expresiones concisas y condición de frontera inclusiva (n &lt;= 10) para incluir el 10 y obtener suma = 30.</figcaption>
</figure>

<div class="guia-callout-brass">

**Ojo con la condición de frontera (`n <= 10` frente a `n != 10`):** si pusieras `n != 10` en el rombo inferior, al pasar de `n = 9` a `n = 10` con `n += 1`, la condición `10 != 10` daría `NO` y saldrías del bucle **sin llegar a comprobar ni sumar el 10** (`suma = 20` en lugar de `30`). Con `n <= 10`, cuando `n` vale `10` vuelve a entrar una última vez, suma `10`, incrementa a `11` y entonces sale con `suma = 30`. *(Si además quieres evitar iterar por impares, también podrías incrementar directamente `n += 2` sin necesidad del rombo `n % 2 == 0`.)*

</div>

### Las 7 reglas gráficas obligatorias

<div class="guia-steps">
  <div class="guia-step">
    <span class="guia-step-num">1</span>
    <div><strong>Lectura natural (arriba → abajo, izquierda → derecha):</strong> haz que el flujo principal baje recto formando una columna vertebral clara entre el círculo de inicio y el círculo de fin.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">2</span>
    <div><strong>Solo líneas horizontales y verticales:</strong> usa ángulos rectos de 90°. Evita líneas diagonales o curvas improvisadas que dificulten distinguir de dónde viene cada flecha.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">3</span>
    <div><strong>Cero líneas sueltas y cero cruces innecesarios:</strong> toda flecha conecta dos símbolos o se incorpora en T a otra línea vertical hacia su destino. Si dos líneas se cruzan, reorganiza el carril.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">4</span>
    <div><strong>Flechas siempre con punta y ambas salidas del rombo etiquetadas:</strong> sin punta de flecha no se sabe si el flujo baja o sube; pon siempre <code>SI</code> y <code>NO</code> en cada rombo (también en la salida hacia abajo del rombo de bucle).</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">5</span>
    <div><strong>Respeta el bloque exacto de cada acción:</strong> lectura siempre en paralelogramo, operaciones en rectángulo, decisiones en rombo e impresión siempre en bloque de base ondulada.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">6</span>
    <div><strong>Un único círculo de inicio y cierre convergente en el círculo final:</strong> evita desperdigar varios cierres por la hoja, porque es muy fácil olvidar una impresión en alguna rama.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">7</span>
    <div><strong>Separa la validación del cálculo:</strong> si un dato debe cumplir una regla (ej. <code>A != B</code> o <code>nota</code> entre 0 y 10), compruébalo antes de acumular o dividir con él.</div>
  </div>
</div>

<hr class="guia-divider" />

## 7. Los 6 errores típicos de examen (y cómo evitarlos)

Repasa esta galería antes de entregar cualquier ejercicio: casi todos los puntos que se pierden en diagramas de flujo salen de uno de estos seis fallos.

### Error 1 · Crear un bucle infinito sin darse cuenta

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Poner la condición <code>n &lt;= 10</code> pero olvidar la caja <code>n += 1</code> dentro del bucle, o en un bucle con centinela olvidar volver a leer <code>nota</code> al final de cada vuelta.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Comprueba siempre esta regla: <strong>toda variable que aparece en la condición de un bucle debe modificarse dentro del cuerpo del bucle</strong> para garantizar que algún día podrá salir.</p>
  </div>
</div>

### Error 2 · Validar datos con un `SI` en lugar de un bucle

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Si el enunciado pide dos números distintos (<code>A != B</code>), comprobar <code>A &#61;&#61; B</code>, volver a leer una vez y seguir adelante. Si el usuario vuelve a escribirlos iguales, el programa falla.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Toda validación de entrada es un <strong>bucle</strong>: tras volver a leer el dato, la flecha debe <strong>subir por la izquierda al mismo rombo de validación</strong> hasta recibir un valor permitido.</p>
  </div>
</div>

### Error 3 · Fallo de frontera (*off-by-one*: `!=`, `<` vs. `<=`)

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Usar <code>n != 10</code> al final del bucle después de <code>n += 1</code> cuando el enunciado dice <em>«entre 2 y 10»</em> (se queda en <code>n = 8</code> y nunca suma el <code>10</code>), o iniciar en <code>0</code> con <code>&lt;= 75</code> (da 76 vueltas).</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Haz una traza rápida del <strong>primer valor y del último</strong>: para incluir del 2 al 10 con <code>n += 1</code> usa <code>n &lt;= 10</code>; si empiezas un contador en <code>0</code> para 75 elementos usa <code>&lt; 75</code>, y si empiezas en <code>1</code> usa <code>&lt;= 75</code>.</p>
  </div>
</div>

### Error 4 · Inicializar tarde o meter inicializaciones dentro del bucle

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Escribir <code>suma += n</code> sin haber puesto antes <code>suma = 0</code>, o dirigir la flecha de retorno del bucle por encima de <code>n = 2</code> y <code>suma = 0</code> reiniciándolas en cada vuelta.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Agrupa en un bloque de operación justo tras el círculo de inicio todos los contadores y acumuladores (<code>n = 2</code>, <code>suma = 0</code>) <strong>fuera y por encima</strong> de la entrada del retorno.</p>
  </div>
</div>

### Error 5 · Confundir bloques o dibujar rombos sin ambas etiquetas

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Usar un paralelogramo (lectura) para imprimir resultados, olvidar escribir <code>NO</code> en la salida inferior del rombo de bucle, o sacar 3 flechas de un mismo rombo binario.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Impresión siempre en <strong>bloque de base ondulada</strong> y lectura en <strong>paralelogramo</strong>. Cada rombo lleva exactamente <strong>2 salidas etiquetadas (<code>SI</code> y <code>NO</code>)</strong>; si hay 3 casos, encadena dos rombos.</p>
  </div>
</div>

### Error 6 · Olvidar el caso vacío o la división por cero

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Calcular directamente <code>media = suma / total</code> al salir de un bucle con centinela. Si el usuario introduce el centinela en el primer dato, <code>total</code> vale <code>0</code> y el algoritmo falla.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Antes de cualquier división por una variable acumulativa, añade un rombo guardián: <code>total &gt; 0</code>. Solo en la rama <code>SI</code> calcula la media; en la rama <code>NO</code> imprime un aviso.</p>
  </div>
</div>

<hr class="guia-divider" />

## 8. Verificar antes de entregar: la prueba de escritorio (traza)

Diseñar el diagrama es solo la mitad del trabajo; la fase final de la metodología algorítmica es la **verificación** ([[6 Conceptualización, Algoritmos y Técnicas de Representación]]). La forma más rápida y fiable de verificar un diagrama de flujo en papel es hacer una **prueba de escritorio** (o *traza*).

### Cómo hacer una traza en 2 minutos

1. Dibuja una tabla pequeña en un margen con **una columna por cada variable**, una columna para las **decisiones** y otra para las **impresiones**.
2. Pon el dedo sobre el círculo de inicio y **sigue las flechas literalmente**, obedeciendo *solo lo que está dibujado* (no lo que tienes en la cabeza).
3. Cada vez que pases por un bloque de lectura u operación, apunta el nuevo valor en la fila correspondiente.

Para que la prueba detecte errores de verdad, pasa siempre **tres juegos de prueba**:

<div class="guia-grid-3">
<div class="guia-card-accent">
<span class="guia-label">Prueba 1 · Caso normal</span>

3 o 4 datos típicos que ejerciten las ramas principales (por ejemplo, una nota aprobada y otra suspensa). Comprueba que el resultado impreso coincide con tu cálculo a mano.

</div>
<div class="guia-card-brass">
<span class="guia-label">Prueba 2 · Casos frontera</span>

Los valores exactos donde cambia una condición: `2` y `10` en un rango, `0`, `5` y `10` en notas, o la última vuelta de un contador. Aquí se cazan al instante los fallos de `!=`, `<` y `<=`.

</div>
<div class="guia-card-subtle">
<span class="guia-label">Prueba 3 · Caso vacío o inválido</span>

Introducir el centinela a la primera (`-1`), meter datos fuera de rango o repetir un valor erróneo dos veces seguidas. Aquí se detectan bucles infinitos y divisiones por cero.

</div>
</div>

<hr class="guia-divider" />

## 9. Caso práctico completo: del enunciado al diagrama y su traza

Pongamos **todo lo anterior en acción** sobre un problema completo de nivel examen que combina los **5 bloques estándar**, entrada con centinela, validación de rango, contador, acumulador, decisión interna y protección ante caso vacío.

> [!note] Enunciado del ejercicio
> Diseña un diagrama de flujo que lea las notas de una clase (valores válidos entre `0` y `10`). La lectura finaliza cuando se introduce `-1`. Si una nota está fuera de rango (y no es `-1`), se debe imprimir un aviso e ignorarla sin contarla. Al terminar, imprime cuántas notas válidas se han procesado, cuántos aprobados (`>= 5`) hay y la media final (o un aviso si no se introdujo ninguna nota válida).

### Paso previo: mapa mental del problema

- **Entradas (bloque de lectura):** `nota` (real; `-1` actúa como centinela de parada).
- **Memoria inicializada fuera del bucle:** `total = 0` (contador de válidas), `aprobados = 0` (contador condicional), `suma = 0` (acumulador).
- **Estructuras necesarias:** bucle **`Mientras`** principal (`nota != -1`), decisión de validación (`nota >= 0 && nota <= 10`), decisión simple de aprobados (`nota >= 5`) y decisión final de protección (`total > 0`).
- **Clave del centinela:** lectura anticipada de `nota` **antes** del rombo del bucle y lectura de la siguiente `nota` **al final** del bucle, común para datos válidos, aprobados e inválidos.

### Diagrama de flujo resuelto

<figure>
  <img src="./df-06-caso-notas.png" alt="Diagrama de flujo completo para gestionar notas de una clase con centinela -1: círculo de inicio, inicialización de total, aprobados y suma a 0, lectura anticipada de nota, bucle mientras nota sea distinta de -1, validación de rango entre 0 y 10 con aviso en bloque de impresión, suma de totales, decisión de aprobado para notas desde 5, lectura de siguiente nota con retorno por la izquierda, y al salir protección contra división por cero, bloques de impresión ondulados y círculo final." style="width: 100%; max-width: 780px; height: auto; display: block; margin: 0 auto;" />
  <figcaption>Caso completo aplicando la estructura de tres carriles: los tres caminos internos (inválida, suspensa y aprobada) convergen en un único bloque de lectura antes de retornar por el carril izquierdo al rombo principal.</figcaption>
</figure>

### Prueba de escritorio paso a paso

<details>
<summary>Ver traza completa: Prueba A (caso normal con error intermedio) y Prueba B (caso vacío)</summary>

**Prueba A · Secuencia de entrada:** `7`, `12` *(inválida)*, `4`, `5` *(frontera)*, `-1` *(centinela)*

| Paso | `nota` | `nota != -1` | `nota >= 0 && nota <= 10` | `total` | `aprobados` | `suma` | Impresión / Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Init | — | — | — | `0` | `0` | `0` | Inicialización fuera del bucle |
| 1 | `7` | SI | SI | `1` | `1` | `7` | `7 >= 5` (SI) → `aprobados += 1` |
| 2 | `12` | SI | **NO** | `1` | `1` | `7` | Imprime `"Nota inválida"` (no altera totales) |
| 3 | `4` | SI | SI | `2` | `1` | `11` | `4 >= 5` (NO) |
| 4 | `5` | SI | SI | `3` | `2` | `16` | `5 >= 5` (SI) → frontera correcta |
| 5 | `-1` | **NO** | — | `3` | `2` | `16` | Sale del bucle por el carril derecho |
| Fin | — | — | — | `3` | `2` | `16` | `total > 0` (SI) → `media = 16 / 3 = 5.33` → Imprime `3, 2, 5.33` |

**Prueba B · Secuencia de entrada (caso vacío):** `-1` a la primera

| Paso | `nota` | `nota != -1` | `total` | `aprobados` | `suma` | Impresión / Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Init | — | — | `0` | `0` | `0` | Inicialización fuera del bucle |
| 1 | `-1` | **NO** | `0` | `0` | `0` | Sale del bucle sin entrar (0 vueltas) |
| Fin | — | — | `0` | `0` | `0` | `total > 0` (**NO**) → Imprime `"Sin notas válidas"` (sin división por 0) |

</details>

<hr class="guia-divider" />

## 10. Checklist rápida antes de entregar

Repasa estos puntos en 30 segundos antes de dar tu diagrama por terminado:

<div class="guia-checklist">
  <div class="guia-checklist-title">Verificación final del diagrama de flujo</div>
  <label class="guia-check-item"><input type="checkbox" /> He identificado entradas, salidas, restricciones y posibles datos irrelevantes antes de dibujar.</label>
  <label class="guia-check-item"><input type="checkbox" /> Todos los contadores y acumuladores se inicializan fuera y por encima de cualquier flecha de retorno.</label>
  <label class="guia-check-item"><input type="checkbox" /> Uso exactamente los 5 bloques estándar: círculo (Inicio/Fin), rectángulo (operación), paralelogramo (solo lectura), rombo (decisión) y bloque de base ondulada (solo impresión).</label>
  <label class="guia-check-item"><input type="checkbox" /> Todas las líneas son horizontales o verticales (90°) con punta de flecha, y cada rombo tiene exactamente dos salidas etiquetadas (<code>SI</code> y <code>NO</code>).</label>
  <label class="guia-check-item"><input type="checkbox" /> En cada bucle, la variable de la condición cambia dentro del cuerpo y el retorno sube limpio por la izquierda sin repetir inicializaciones.</label>
  <label class="guia-check-item"><input type="checkbox" /> Las validaciones de entrada usan un bucle y no un simple condicional.</label>
  <label class="guia-check-item"><input type="checkbox" /> No quedan caminos sueltos ni bucles cruzados, y todas las ramas convergen limpiamente hacia el círculo final.</label>
  <label class="guia-check-item"><input type="checkbox" /> He hecho una prueba de escritorio con un caso normal, un caso frontera (comprobando <code>&lt;</code>, <code>&lt;=</code>, <code>!=</code>) y un caso vacío o inválido.</label>
</div>

<div class="guia-callout">

**Apuntes relacionados del Vault:** [[6 Conceptualización, Algoritmos y Técnicas de Representación]] · [[7 Tipos de Datos, Variables, Expresiones y Funciones]] · [[10 Estructuras Básicas o de Control]] · [[Diagrama de flujo]] · [[Estructuras de control]] · [[Bucles e iteración]] · [[Pseudocódigo]].

</div>
