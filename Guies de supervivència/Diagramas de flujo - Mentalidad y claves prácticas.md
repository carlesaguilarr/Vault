<div class="guia-hero">
  <div class="guia-hero-meta">
    <span class="guia-badge">Guía de supervivencia</span>
    <span class="guia-pill">Introducción a la Algorítmica</span>
    <span class="guia-pill-brass">Mentalidad · Práctica visual</span>
  </div>
  <div class="guia-hero-title">Cómo preparar la mentalidad y diseñar diagramas de flujo sin bloquearse</div>
  <p>Guía práctica para pasar de un enunciado en blanco a un diagrama limpio, verificable y sin errores lógicos. Consúltala antes de empezar una práctica, al bloquearte con un bucle o al repasar antes de un examen.</p>
  <div class="guia-kpis">
    <div><strong>5 fases</strong><span>Método mental paso a paso</span></div>
    <div><strong>4 patrones</strong><span>Gestión de memoria</span></div>
    <div><strong>3 estructuras</strong><span>Control de flujo</span></div>
    <div><strong>6 trampas</strong><span>Errores de examen</span></div>
  </div>
</div>

## 1. Preparar la mentalidad: pensar como una máquina

El bloqueo al hacer un [[Diagrama de flujo|diagrama de flujo]] casi nunca viene de no recordar si un rombo es una decisión o un rectángulo un proceso. El verdadero obstáculo es **mental**: el cerebro humano rellena huecos por intuición, da cosas por hechas y salta pasos intermedios; un [[Algoritmo|algoritmo]], en cambio, exige **precisión** (orden exacto), **definición** (mismo resultado ante los mismos datos) y **finitud** (terminar siempre en un número finito de pasos).

Antes de dibujar una sola flecha, conviene entrenar **cuatro cambios de enfoque**:

<div class="guia-grid-2">
<div class="guia-card-accent">
<span class="guia-label">Cambio 01 · Literalidad absoluta</span>

La máquina no «entiende lo que querías decir». Si no ==guardas un dato en una variable==, desaparece; si no preguntas una condición en un rombo, no la comprueba. Piensa que estás escribiendo instrucciones para alguien muy rápido pero **sin sentido común**.

</div>
<div class="guia-card-brass">
<span class="guia-label">Cambio 02 · Fronteras antes que flechas</span>

Nunca empieces dibujando `Inicio` para ver qué se te ocurre después. Primero acota el sistema: **qué entra**, **qué se transforma** y **qué sale**. Si no sabes con exactitud qué debe salir al final, no puedes diseñar el camino para llegar ahí.

</div>
<div class="guia-card-accent">
<span class="guia-label">Cambio 03 · Pensar en estados, no en fotos</span>

Un diagrama no es una lista estática de deseos: es una **película de la memoria**. En cada caja, alguna [[Variables y constantes|variable]] nace, se lee o cambia de valor. Aprende a preguntarte constantemente: *«¿qué vale ahora mismo cada variable en este punto del dibujo?»*.

</div>
<div class="guia-card-brass">
<span class="guia-label">Cambio 04 · De lo general a lo concreto</span>

Aplica [[Divide y vencerás|divide y vencerás]] (*diseño descendente* o *top-down*). Divide el problema en 3 o 4 bloques grandes (por ejemplo: *pedir y validar datos → calcular → decidir mensaje → mostrar resultado*) y refina cada bloque por separado.

</div>
</div>

Todo diagrama bien pensado responde al **modelo Entrada → Proceso → Salida (E–P–S)**. Si tienes clara esta columna vertebral en la cabeza, el resto del dibujo encaja con naturalidad:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 0.75rem; align-items: stretch;">
  <div class="guia-box" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">1. Entrada (Insumos)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Qué necesito recibir?</strong><br />Datos del usuario, tipo de dato, unidades y qué valores son inválidos.</p>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">2. Proceso (Transformación)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Cómo se convierte en solución?</strong><br />Fórmulas, decisiones lógicas, repeticiones y variables auxiliares.</p>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.9rem;">
    <span class="guia-label">3. Salida (Resultado)</span>
    <p style="margin: 0.35rem 0 0; font-size: 0.9rem;"><strong>¿Qué debo devolver?</strong><br />Valores exactos a mostrar, mensajes en casos especiales y formato final.</p>
  </div>
</div>
<figcaption>Esquema mental E–P–S: separa siempre la frontera de entrada, el núcleo de transformación y la entrega del resultado antes de trazar símbolos.</figcaption>
</figure>

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Mentalidad impulsiva (bloqueo seguro)</span>
    <p>Leer el enunciado por encima, dibujar <code>Inicio</code> al instante e ir improvisando cajas y flechas hacia atrás cada vez que aparece un detalle olvidado. Acaba en cruces imposibles y casos límite sin cubrir.</p>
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

Lee el texto dos veces con lápiz en mano y clasifica cada frase en cuatro cubos: **entradas**, **salidas**, **restricciones** (rangos válidos, condiciones de parada, casos prohibidos como dividir por cero) y **ruido** (datos que el enunciado menciona pero que no hacen falta para el cálculo, como la hipotenusa cuando solo te piden el área de un triángulo rectángulo).

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 02 · Inventariar la memoria (variables y constantes)</span>

Anota en un margen todas las cajas de memoria que vas a necesitar con nombres descriptivos (`nota`, `suma`, `total`, `media`, nunca `x1`, `x2`, `a`, `b` si tienen un papel claro). Decide su [[Tipos de datos|tipo de dato]] (entero, real, lógico, cadena) y apunta cuáles deben **inicializarse antes de empezar** (contadores a `0`, acumuladores de suma a `0`, de producto a `1`).

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 03 · Identificar el esqueleto de control</span>

Traduce las palabras clave del enunciado a [[Estructuras de control|estructuras de control]]:

- *«si cumple… / en caso contrario… / según…»* → **Decisión** (simple, doble o múltiple).
- *«para los 50 empleados / del 1 al 10…»* → **Bucle `Para` (`For`)** con contador.
- *«mientras haya datos / hasta introducir -1 / volver a pedir si es incorrecto…»* → **Bucle `Mientras` (`While`) o `Repetir` (`Repeat-Until`)**.

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 04 · Trazar el flujo de arriba abajo</span>

Dibuja primero el **camino principal** en vertical (el tronco del algoritmo) y abre las ramas alternativas hacia un lado. Mantén los retornos de bucles limpios por el lateral contrario para evitar cruces de líneas.

</div>
<div class="guia-timeline-item">
<span class="guia-label">Fase 05 · Simular con prueba de escritorio (verificación)</span>

Ejecuta tu dibujo paso a paso como si fueras el procesador, apuntando el valor de cada variable en una tabla. Prueba **un caso normal**, **un caso frontera** y **un caso vacío o inválido**. Si ves que necesitas «hacer trampas» saltando una flecha, el diagrama tiene un fallo.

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
      <li>Válida si <code>0 &lt;= nota &lt;= 10</code></li>
      <li>Parada (centinela): <code>nota = -1</code></li>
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
    <span class="guia-label">Salidas posibles</span>
    <ul style="margin: 0.4rem 0 0; padding-left: 1.1rem; font-size: 0.88rem;">
      <li>Si <code>total &gt; 0</code> → mostrar <code>media</code></li>
      <li>Si <code>total = 0</code> → mostrar aviso <em>«Sin notas»</em> (evita dividir entre 0)</li>
    </ul>
  </div>
</div>
<figcaption>Cinco líneas de análisis previo detectan la trampa principal del problema (la división por cero cuando el usuario introduce -1 a la primera) antes de dibujar nada.</figcaption>
</figure>

<hr class="guia-divider" />

## 3. Vocabulario visual: los símbolos y su gramática real

Cada figura del diagrama comunica **qué tipo de operación ocurre** incluso antes de leer el texto que contiene. Mezclar formas destruye la utilidad del diagrama: un lector experimentado identifica de un vistazo dónde hay cálculos, dónde interactúa el usuario y dónde se bifurca el control.

| Símbolo | Forma estándar | Flechas (Ent. / Sal.) | Para qué sirve | Ejemplo dentro del símbolo |
| :--- | :--- | :---: | :--- | :--- |
| **Inicio / Fin** | Óvalo o cápsula | Inicio: `0 / 1`<br />Fin: `1+ / 0` | Marca el punto exacto de arranque y de terminación del algoritmo. | `Inicio` · `Fin` |
| **Entrada / Salida** | Paralelogramo | `1 / 1` | Lectura de datos desde teclado/periférico o envío de resultados genéricos. | `Leer nota` · `Escribir media` |
| **Proceso** | Rectángulo | `1 / 1` | Cualquier operación interna que **asigna o modifica valores** (inicialización, cálculo, incremento). | `suma = suma + nota`<br />`total = 0` |
| **Decisión** | Rombo | `1 / 2` | Evalúa una **expresión lógica** (`Verdadero` o `Falso`) y divide el flujo en dos caminos etiquetados. | `¿nota >= 5?`<br />`¿total > 0?` |
| **Flujo** | Flecha recta | — | Marca el **sentido obligatorio** de ejecución. Nunca dibujes líneas sin punta de flecha. | `→` · `↓` · `↑` (en bucles) |
| **Conector** | Círculo (en pág.) / Pentágono (otra pág.) | `1 / 0` y `0 / 1` | Enlaza dos puntos alejados sin cruzar líneas sobre el dibujo. Úsalo solo si no hay alternativa limpia. | `A` → `A` · `1` → `1` |
| **Pantalla / Impresora** | Símbolos específicos de salida | `1 / 1` | Opcionales en el temario cuando se quiere distinguir explícitamente salida en monitor o impresión en papel. | `Mostrar "Aprobado"` |

<div class="guia-callout-brass">

**Regla de oro de las flechas:** en un diagrama estructurado, **todos** los bloques intermedios tienen exactamente **1 flecha de entrada y 1 de salida**, excepto el **rombo de decisión** (que tiene 1 entrada y **2 salidas etiquetadas** `Sí`/`No` o `V`/`F`). Si de un rectángulo salen dos flechas, te falta un rombo; si de un rombo solo sale una, te has dejado un camino muerto.

</div>

### Leyenda viva: todos los símbolos conectados en su sitio

Observa cómo cada forma cumple un rol distinto en un algoritmo mínimo pero completo (determinar si una nota es aprobada o suspensa):

```mermaid
flowchart TD
    INI(["Inicio"]) --> ENT[/Leer nota/]
    ENT --> PROC["nota_final = nota + 0.5"]
    PROC --> DEC{"¿nota_final ≥ 5?"}
    DEC -->|Sí| OK[/Mostrar Aprobado/]
    DEC -->|No| KO[/Mostrar Suspenso/]
    OK --> FIN(["Fin"])
    KO --> FIN
```

Fíjate en tres detalles clave del dibujo anterior:
1. La lectura (`Leer nota`) y las salidas (`Mostrar ...`) usan **paralelogramo**, mientras que el cálculo (`nota_final = ...`) usa **rectángulo**.
2. El rombo formula una **pregunta cerrada** con operador relacional (`>=`), y sus dos salidas llevan etiqueta explícita (`Sí` y `No`).
3. Ambas ramas **vuelven a converger** hacia el mismo cierre (`Fin`), manteniendo el diagrama ordenado y predecible.

<hr class="guia-divider" />

## 4. Pensar el estado: los 4 patrones de memoria que aparecen siempre

Muchos bloqueos en diagramas no tienen que ver con las flechas, sino con **no saber qué variable crear para recordar cosas entre pasos**. Recuerda que una asignación (`A = B + 1`) calcula primero la derecha y **sobrescribe** el valor anterior de la izquierda (ver [[7 Tipos de Datos, Variables, Expresiones y Funciones]]).

Casi todos los ejercicios de algorítmica básica se resuelven combinando cuatro roles de variable:

<div class="guia-grid-2">
<div class="guia-card-accent">
<span class="guia-label">Patrón 01 · Contador</span>

Cuenta **cuántas veces** ocurre un evento o en qué vuelta del bucle estás.

- **Inicialización (antes del bucle):** `cont = 0` (o `1` si empiezas enumerando en 1).
- **Actualización (dentro):** `cont = cont + 1` (o `- 1` si descuenta).
- **Ejemplo:** contar cuántos aprobados hay o controlar 50 empleados.

</div>
<div class="guia-card-brass">
<span class="guia-label">Patrón 02 · Acumulador</span>

Va sumando o multiplicando valores variables para obtener un **total progresivo**.

- **Inicialización (antes del bucle):** `suma = 0` (neutro de la suma) o `prod = 1` (neutro del producto).
- **Actualización (dentro):** `suma = suma + salario` o `prod = prod * n`.
- **Ejemplo:** calcular la nómina total o la suma del 1 al 10.

</div>
<div class="guia-card-accent">
<span class="guia-label">Patrón 03 · Bandera (Flag)</span>

Variable booleana (`VERDADERO` / `FALSO`) que recuerda si **alguna condición ya se ha cumplido**.

- **Inicialización:** `encontrado = FALSO` (o `seguir = VERDADERO`).
- **Actualización:** solo cambia cuando ocurre el evento (`encontrado = VERDADERO`).
- **Ejemplo:** saber si ha aparecido algún suspenso en una lista o si el usuario quiere continuar.

</div>
<div class="guia-card-brass">
<span class="guia-label">Patrón 04 · Centinela</span>

Valor especial acordado de antemano que **no puede ser un dato real** e indica el final de la entrada.

- **Regla clave:** realiza una ==primera lectura antes del bucle== (lectura anticipada) y la ==siguiente lectura al final del bucle==.
- **Ejemplo:** pedir precios hasta introducir `0`, o notas hasta introducir `-1`.

</div>
</div>

### El ciclo de vida obligatorio de una variable en un bucle

Cuando una variable participa en una repetición, respeta siempre esta secuencia de cuatro zonas. Si cambias el orden de alguna caja, el algoritmo calcula mal o entra en bucle infinito:

<figure>
<div class="guia-stage" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 0.6rem; align-items: stretch;">
  <div class="guia-box" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 1 · Antes</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Inicializar</strong><br /><code>suma = 0</code><br /><code>i = 1</code></p>
  </div>
  <div class="guia-box-accent" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 2 · Rombo</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Comprobar</strong><br /><code>¿i &lt;= 10?</code></p>
  </div>
  <div class="guia-box-brass" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 3 · Dentro</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Procesar y avanzar</strong><br /><code>suma = suma + i</code><br /><code>i = i + 1</code></p>
  </div>
  <div class="guia-box" style="text-align: left; padding: 0.75rem;">
    <span class="guia-label">Zona 4 · Después</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Usar resultado</strong><br /><code>Mostrar suma</code></p>
  </div>
</div>
<figcaption>Anatomía de un bucle sano: se inicializa fuera, se evalúa en la puerta, se actualiza dentro para acercarse a la salida y se muestra el total al salir.</figcaption>
</figure>

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error clásico: retorno demasiado arriba</span>
    <p>Hacer que la flecha de retorno del bucle vuelva <strong>encima</strong> de <code>suma = 0</code> o de <code>i = 1</code>. Cada vuelta borra lo acumulado y reinicia el contador: el programa nunca termina.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta: retorno justo al rombo</span>
    <p>La flecha de retorno de un <code>Mientras</code> siempre regresa <strong>justo antes de la condición del bucle</strong>, dejando todas las inicializaciones fuera y por encima.</p>
  </div>
</div>

<hr class="guia-divider" />

## 5. Las 3 estructuras de control vistas como piezas encajables

Según la programación estructurada ([[10 Estructuras Básicas o de Control]]), **cualquier algoritmo** se construye ensamblando únicamente tres tipos de bloques: **secuencia**, **decisión** y **repetición**. Lo más importante para tu mentalidad es que cada estructura funciona como una caja cerrada con **una única entrada arriba y una única salida abajo**: puedes encajar un bucle dentro de una decisión o una decisión dentro de un bucle sin romper nunca el flujo.

### 5.1 Secuencia (flujo lineal)

Se ejecuta instrucción tras instrucción en orden estricto, sin saltos. Sigue casi siempre el guion: **Inicio → Inicialización → Lectura → Cálculo → Salida → Fin**. El orden importa: no puedes calcular `area = base * altura / 2` antes de haber leído `base` y `altura`.

```mermaid
flowchart LR
    A(["Inicio"]) --> B[/Leer base y altura/]
    B --> C["area = (base * altura) / 2"]
    C --> D[/Mostrar area/]
    D --> E(["Fin"])
```

### 5.2 Decisión (selección simple, doble y múltiple)

Las decisiones bifurcan el flujo según una [[Expresiones y operadores|expresión lógica]] que devuelve únicamente `VERDADERO` o `FALSO`. Antes de dibujar una decisión, distingue qué variante necesitas:

<div class="guia-grid-3">
<div class="guia-card-accent">
<span class="guia-label">Simple (Si)</span>

Solo haces algo si la condición es **verdadera**. Si es falsa, saltas ese bloque y continúas sin hacer nada extra.

*Ej.: aplicar un 10 % de descuento solo si `compra > 100`.*

</div>
<div class="guia-card-brass">
<span class="guia-label">Doble (Si / Sino)</span>

Hay **dos caminos excluyentes**: o ocurre A o ocurre B, nunca ambos. Las dos ramas siempre convergen después.

*Ej.: si `edad >= 18` bono del 50 %, si no, bono del 40 %.*

</div>
<div class="guia-card-subtle">
<span class="guia-label">Múltiple (En caso / Cascada)</span>

Hay **3 o más opciones** (menús, días de la semana, tramos de notas). Ordena de la condición más restrictiva a la más general y añade una rama *Otro caso*.

</div>
</div>

Observa la diferencia visual clave entre una **decisión simple** (una rama vacía que baja directa) y una **decisión doble** (acciones en ambos lados que convergen en el mismo punto antes del paso siguiente):

```mermaid
flowchart TD
    subgraph S1["Condicional simple (Si)"]
        direction TB
        A1["total = precio"] --> D1{"¿precio > 100?"}
        D1 -->|Sí| P1["total = precio * 0.90"]
        D1 -->|No| C1[/Mostrar total/]
        P1 --> C1
    end
    subgraph S2["Condicional doble (Si / Sino)"]
        direction TB
        A2[/Leer edad y salario/] --> D2{"¿edad ≥ 18?"}
        D2 -->|Sí| P2A["bono = salario * 0.50"]
        D2 -->|No| P2B["bono = salario * 0.40"]
        P2A --> C2["total = salario + bono"]
        P2B --> C2
    end
```

<div class="guia-callout">

**Cómo redactar buenas condiciones dentro del rombo:** escribe siempre una comparación verificable con operadores relacionales (`>`, `<`, `>=`, `<=`, `=`, `<>`) y lógicos (`AND`, `OR`, `NOT`). Cambia preguntas vagas como *«¿es un dato bueno?»* por expresiones exactas como **`nota >= 0 AND nota <= 10`**. Si una condición encadenada filtra requisitos en secuencia (por ejemplo, varios filtros eliminatorios), coloca **primero el filtro más general o determinante**.

</div>

### 5.3 Repetición (bucles): cómo elegir el adecuado en 10 segundos

Los [[Bucles e iteración|bucles]] repiten un bloque mientras haga falta. Elegir mal el tipo de bucle hace el diagrama artificialmente enrevesado. Usa este **árbol de decisión rápida**:

```mermaid
flowchart TD
    Q1{"¿Sabes de antemano<br/>exactamente cuántas<br/>vueltas darás?"}
    Q1 -->|Sí| FOR["Usa PARA (For)<br/>Contador automático de inicio a fin"]
    Q1 -->|No| Q2{"¿El bloque debe<br/>ejecutarse al menos<br/>una vez siempre?"}
    Q2 -->|No, puede ser 0 veces| WH["Usa MIENTRAS (While)<br/>Evalúa la condición ANTES de entrar"]
    Q2 -->|Sí, mínimo 1 vez| REP["Usa REPETIR (Repeat-Until)<br/>Evalúa la condición AL FINAL"]
```

| Bucle | Cuándo evalúa | Sale del bucle cuando… | Mínimo de vueltas | Uso típico |
| :--- | :--- | :--- | :---: | :--- |
| **`Mientras` (`While`)** | **Antes** del cuerpo | La condición pasa a ser **Falsa** | **0** | Leer hasta centinela, validar datos, procesar mientras quede saldo. |
| **`Repetir` (`Repeat-Until`)** | **Después** del cuerpo | La condición pasa a ser **Verdadera** | **1** | Mostrar un menú al menos una vez, pedir contraseña hasta acertar. |
| **`Para` (`For`)** | Contador automático | El contador supera el límite final | **Exacto ($N$)** | Recorrer 75 empleados, sumar enteros del 1 al 10. |

Fíjate en **dónde se coloca el rombo** y **hacia dónde sube la flecha de retorno** en los tres bucles. En un diagrama estándar, el bucle `Para` (`For`) se dibuja como un `Mientras` con inicialización, condición límite e incremento del contador explícitos (si el profesor usa el hexágono de preparación, sustituye esos tres bloques por un único hexágono):

```mermaid
flowchart TD
    subgraph W["MIENTRAS (While) · Condición arriba"]
        direction TB
        W0[/Leer dato/] --> WD{"¿dato ≠ -1?"}
        WD -->|Sí| WP["Procesar dato"]
        WP --> W1[/Leer siguiente dato/]
        W1 --> WD
        WD -->|No| WOUT["Seguir tras el bucle"]
    end
    subgraph R["REPETIR (Repeat-Until) · Condición abajo"]
        direction TB
        R0["Inicio del bloque"] --> RP[/Leer clave/]
        RP --> RD{"¿clave = 1234?"}
        RD -->|No| RP
        RD -->|Sí| ROUT["Acceso concedido"]
    end
    subgraph F["PARA (For) · Contador de 1 a 10"]
        direction TB
        F0["i = 1"] --> FD{"¿i ≤ 10?"}
        FD -->|Sí| FP["Procesar paso i"]
        FP --> FINC["i = i + 1"]
        FINC --> FD
        FD -->|No| FOUT["Fin del recorrido"]
    end
```

### Cómo decidir cuándo termina un bucle de entrada de datos

En los problemas reales, existen **4 estrategias estándar** para cerrar un bucle que lee datos ([[10 Estructuras Básicas o de Control]]):

<div class="guia-grid-2">
<div class="guia-card">
<span class="guia-label">1. Tamaño conocido al inicio</span>

El problema te da `N` fijo (ej. 50 obreros) o el usuario introduce primero cuántos datos va a escribir. Ideal para **`Para`** o **`Mientras` con contador**.

</div>
<div class="guia-card">
<span class="guia-label">2. Valor centinela al final</span>

La serie se cierra con un valor imposible como dato real (`-1`, `0`, `"FIN"`). Ideal para **`Mientras`** con lectura previa antes del rombo y lectura nueva al final del cuerpo.

</div>
<div class="guia-card">
<span class="guia-label">3. Preguntar al usuario</span>

Al final de cada vuelta preguntas *«¿Deseas introducir otro dato? (S/N)»*. Útil en menús o pocos datos; tedioso en listas largas.

</div>
<div class="guia-card">
<span class="guia-label">4. Agotar la fuente de datos</span>

Se repite *mientras queden datos disponibles* en el archivo o flujo de entrada (fin de fichero / EOF).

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

## 6. Reglas de oro de limpieza y maquetación gráfica

Un diagrama desordenado no es solo «feo»: **oculta errores lógicos** y te impide seguir el trazo en un examen. Aplica estas siete reglas gráficas en todos tus dibujos ([[6 Conceptualización, Algoritmos y Técnicas de Representación]]):

<div class="guia-steps">
  <div class="guia-step">
    <span class="guia-step-num">1</span>
    <div><strong>Lectura natural (arriba → abajo, izquierda → derecha):</strong> haz que el flujo principal baje recto formando una columna vertebral clara. Reserva los laterales para las ramas secundarias y los retornos de bucles.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">2</span>
    <div><strong>Solo líneas horizontales y verticales:</strong> usa ángulos rectos de 90°. Evita líneas diagonales o curvas improvisadas que dificulten distinguir de dónde viene cada flecha.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">3</span>
    <div><strong>Cero líneas sueltas y cero cruces innecesarios:</strong> toda flecha debe conectar dos símbolos (o converger en otra flecha hacia un destino). Si dos líneas se cruzan, mueve una caja de lado; usa conectores circulares solo cuando sea estrictamente necesario.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">4</span>
    <div><strong>Flechas siempre con punta y ramas etiquetadas:</strong> sin punta de flecha no se sabe si el flujo baja o retorna; sin etiquetas <code>Sí</code>/<code>No</code> (o <code>V</code>/<code>F</code>) en un rombo, el diagrama es ilegible.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">5</span>
    <div><strong>Una responsabilidad clara por bloque:</strong> no metas una lectura, un cálculo y una decisión dentro del mismo rectángulo. Escribe expresiones cortas y precisas (<code>total = total + 1</code> mejor que <em>«le sumamos uno al total de personas»</em>).</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">6</span>
    <div><strong>Un único <code>Inicio</code> y cierre convergente en <code>Fin</code>:</strong> evita desperdigar varios óvalos <code>Fin</code> por la hoja, porque es facilísimo olvidar imprimir un resumen final en una de las ramas.</div>
  </div>
  <div class="guia-step">
    <span class="guia-step-num">7</span>
    <div><strong>Separa la validación del cálculo:</strong> si un dato debe cumplir una regla (ej. <code>A &lt;&gt; B</code> o <code>nota</code> entre 0 y 10), asegúrate primero de que el dato es válido antes de pasar al bloque que opera con él.</div>
  </div>
</div>

### Distribución espacial recomendada en papel o pizarra

Antes de dibujar en un folio de examen, reserva mentalmente **tres carriles verticales**. Dejar espacio en los laterales evita quedarte sin sitio al dibujar un bucle de vuelta:

<figure>
<div class="guia-stage" style="display: flex; flex-wrap: wrap; gap: 0.65rem; align-items: stretch;">
  <div class="guia-box" style="flex: 1 1 155px; padding: 0.85rem; display: flex; flex-direction: column; justify-content: center;">
    <span class="guia-label">Carril izquierdo</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Retornos de bucles ↑</strong><br />Flechas limpias que suben sin cruzar el tronco.</p>
  </div>
  <div class="guia-box-accent" style="flex: 2 1 220px; padding: 0.85rem;">
    <span class="guia-label">Carril central · Tronco principal</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.86rem;"><code>Inicio</code> → Inicialización → Entrada → Rombos principales → Proceso → Salida → <code>Fin</code></p>
  </div>
  <div class="guia-box-brass" style="flex: 1 1 155px; padding: 0.85rem; display: flex; flex-direction: column; justify-content: center;">
    <span class="guia-label">Carril derecho</span>
    <p style="margin: 0.3rem 0 0; font-size: 0.85rem;"><strong>Desvíos y excepciones →</strong><br />Ramas <code>No</code>, avisos de error y casos alternativos.</p>
  </div>
</div>
<figcaption>Regla de los tres carriles: mantener libre el margen izquierdo para retornos y el derecho para ramas alternativas elimina el 90 % de los cruces de líneas.</figcaption>
</figure>

<hr class="guia-divider" />

## 7. Los 6 errores típicos de examen (y cómo evitarlos)

Repasa esta galería antes de entregar cualquier ejercicio: casi todos los puntos que se pierden en diagramas de flujo salen de uno de estos seis fallos.

### Error 1 · Crear un bucle infinito sin darse cuenta

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Poner la condición <code>¿i &lt;= 10?</code> pero olvidar la caja <code>i = i + 1</code> dentro del bucle, o en un bucle con centinela olvidar volver a leer <code>nota</code> al final de cada vuelta.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Comprueba siempre esta regla: <strong>toda variable que aparece en la condición de un bucle debe modificarse dentro del cuerpo del bucle</strong> para garantizar que algún día podrá salir.</p>
  </div>
</div>

### Error 2 · Validar datos con un `Si` en lugar de un bucle

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Si el enunciado pide dos números distintos (<code>A &lt;&gt; B</code>), comprobar <code>¿A = B?</code>, volver a leer una vez y seguir adelante. Si el usuario vuelve a escribirlos iguales, el programa falla.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Toda validación de entrada es un <strong>bucle</strong>: tras volver a leer el dato, la flecha debe <strong>regresar al mismo rombo de validación</strong> hasta que el usuario introduzca un valor permitido.</p>
  </div>
</div>

### Error 3 · Fallo de frontera (*off-by-one*: `<` vs. `<=`)

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Inicializar <code>empleados = 0</code> y repetir mientras <code>empleados &lt;= 75</code>, incrementando al final. Eso procesa del <code>0</code> al <code>75</code>: <strong>76 empleados</strong> en vez de 75.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Sé coherente con tu punto de partida: si empiezas en <code>0</code> usa estrictamente <code>&lt; 75</code> (valores 0..74 = 75 vueltas); si empiezas en <code>1</code> usa <code>&lt;= 75</code> (valores 1..75 = 75 vueltas).</p>
  </div>
</div>

### Error 4 · Inicializar tarde o usar variables sin valor previo

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Escribir <code>suma = suma + precio</code> sin haber puesto antes <code>suma = 0</code> (¿cuánto valía <code>suma</code> en la primera vuelta?), o meter <code>suma = 0</code> dentro del bucle reiniciándola cada vez.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Agrupa en un bloque de proceso justo tras <code>Inicio</code> todos los contadores y acumuladores (<code>suma = 0</code>, <code>total = 0</code>) <strong>fuera y antes</strong> de entrar en cualquier bucle.</p>
  </div>
</div>

### Error 5 · Rombos mal formados (sin etiquetas, con 1 o con 3 salidas)

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Dejar un rombo sin poner <code>Sí</code>/<code>No</code>, dejar la rama <code>No</code> colgando sin destino, o sacar 3 flechas de un rombo binario (<code>&lt; 0</code>, <code>= 0</code>, <code>&gt; 0</code>) cuando solo debe responder verdadero/falso.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Cada rombo tiene <strong>exactamente 2 salidas etiquetadas</strong>. Si hay 3 casos (negativo, cero, positivo), encadena <strong>dos rombos</strong>: primero <code>¿n &gt; 0?</code> y en su rama <code>No</code> pregunta <code>¿n = 0?</code>.</p>
  </div>
</div>

### Error 6 · Olvidar el caso vacío o la división por cero

<div class="guia-compare">
  <div class="guia-compare-bad">
    <span class="guia-label">✕ Error típico</span>
    <p>Calcular directamente <code>media = suma / total</code> al salir de un bucle con centinela. Si el usuario introduce el centinela en el primer dato, <code>total</code> vale <code>0</code> y el algoritmo explota.</p>
  </div>
  <div class="guia-compare-good">
    <span class="guia-label">✓ Solución neta</span>
    <p>Antes de cualquier división por una variable acumulativa, añade un rombo guardián: <code>¿total &gt; 0?</code>. Solo si es verdadero calcula la media; si no, muestra un mensaje informativo.</p>
  </div>
</div>

<hr class="guia-divider" />

## 8. Verificar antes de entregar: la prueba de escritorio (traza)

Diseñar el diagrama es solo la mitad del trabajo; la fase final de la metodología algorítmica es la **verificación** ([[6 Conceptualización, Algoritmos y Técnicas de Representación]]). La forma más rápida y fiable de verificar un diagrama de flujo en papel es hacer una **prueba de escritorio** (o *traza*).

### Cómo hacer una traza en 2 minutos

1. Dibuja una tabla pequeña en un margen con **una columna por cada variable**, una columna para las **decisiones** y otra para las **salidas en pantalla**.
2. Pon el dedo sobre `Inicio` y **sigue las flechas literalmente**, obedeciendo *solo lo que está dibujado* (no lo que tienes en la cabeza).
3. Cada vez que pases por un rectángulo de asignación o una lectura, apunta el nuevo valor en la fila correspondiente.

Para que la prueba detecte errores de verdad, no basta con probar un ejemplo «bonito». Pasa siempre **tres juegos de prueba**:

<div class="guia-grid-3">
<div class="guia-card-accent">
<span class="guia-label">Prueba 1 · Caso normal</span>

3 o 4 datos típicos que ejerciten todas las ramas principales (por ejemplo, una nota aprobada y otra suspensa). Comprueba que el resultado coincide con tu cálculo a mano.

</div>
<div class="guia-card-brass">
<span class="guia-label">Prueba 2 · Casos frontera</span>

Los valores exactos donde cambia una condición: `0`, `10`, `5` (si el aprobado es `>= 5`), el primer elemento y el último de un contador. Aquí se cazan los fallos de `<` vs. `<=`.

</div>
<div class="guia-card-subtle">
<span class="guia-label">Prueba 3 · Caso vacío o inválido</span>

Introducir el centinela a la primera, repetir un dato erróneo dos veces seguidas o meter dos valores iguales. Aquí se detectan bucles infinitos y divisiones por cero.

</div>
</div>

<hr class="guia-divider" />

## 9. Caso práctico completo: del enunciado al diagrama y su traza

Pongamos **todo lo anterior en acción** sobre un problema completo de nivel examen que combina entrada con centinela, validación de rango, contador, acumulador, decisión interna y protección ante caso vacío.

> [!note] Enunciado del ejercicio
> Diseña un diagrama de flujo que lea las notas de una clase (valores válidos entre `0` y `10`). La lectura finaliza cuando se introduce `-1`. Si una nota está fuera de rango (y no es `-1`), se debe avisar por pantalla e ignorarla sin contarla. Al terminar, muestra cuántas notas válidas se han procesado, cuántos aprobados (`>= 5`) hay y la media final (o un aviso si no se introdujo ninguna nota válida).

### Paso previo: mapa mental del problema

- **Entradas:** `nota` (real, leída en cada iteración; `-1` actúa como centinela de parada).
- **Memoria inicializada antes del bucle:** `total = 0` (contador de válidas), `aprobados = 0` (contador condicional), `suma = 0` (acumulador).
- **Estructuras necesarias:** un bucle **`Mientras`** principal (`nota <> -1`), una **decisión doble** de validación dentro (`nota >= 0 AND nota <= 10`), una **decisión simple** para contar aprobados (`nota >= 5`) y una **decisión doble final** para evitar dividir entre cero (`total > 0`).
- **Clave del centinela:** lectura anticipada de `nota` **antes** del rombo del bucle y lectura de la siguiente `nota` **al final** del bucle, común tanto para datos válidos como inválidos.

### Diagrama de flujo resuelto

```mermaid
flowchart TD
    INI(["Inicio"]) --> INIT["total = 0<br/>aprobados = 0<br/>suma = 0"]
    INIT --> R1[/Leer nota/]
    R1 --> LOOP{"¿nota ≠ -1?"}

    LOOP -->|Sí| VAL{"¿nota ≥ 0 AND<br/>nota ≤ 10?"}
    VAL -->|No| ERR[/Mostrar Nota inválida/]
    VAL -->|Sí| ACC["total = total + 1<br/>suma = suma + nota"]
    ACC --> APR{"¿nota ≥ 5?"}
    APR -->|Sí| INC["aprobados = aprobados + 1"]
    APR -->|No| R2[/Leer siguiente nota/]
    INC --> R2
    ERR --> R2
    R2 --> LOOP

    LOOP -->|No| CHK{"¿total > 0?"}
    CHK -->|Sí| MED["media = suma / total"]
    MED --> OUT1[/Mostrar total · aprobados · media/]
    CHK -->|No| OUT2[/Mostrar No hay notas válidas/]
    OUT1 --> FIN(["Fin"])
    OUT2 --> FIN
```

Observa lo limpio que queda el diseño gracias a la convergencia: tanto si la nota fue inválida (`ERR`), como si suspendió (`APR -> No`), como si aprobó (`INC`), los tres caminos **se unen en una única caja `Leer siguiente nota`** antes de subir al rombo `¿nota ≠ -1?`. Así evitas duplicar lecturas y garantizas que el bucle siempre avanza.

### Prueba de escritorio paso a paso

<details>
<summary>Ver traza completa: Prueba A (caso normal con error intermedio) y Prueba B (caso vacío)</summary>

**Prueba A · Secuencia de entrada:** `7`, `12` *(inválida)*, `4`, `5` *(frontera)*, `-1` *(centinela)*

| Paso | `nota` | `¿nota <> -1?` | `¿0 <= nota <= 10?` | `total` | `aprobados` | `suma` | Salida / Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Init | — | — | — | `0` | `0` | `0` | Inicialización |
| 1 | `7` | Sí | Sí | `1` | `1` | `7` | `7 >= 5` → suma aprobado |
| 2 | `12` | Sí | **No** | `1` | `1` | `7` | Muestra *"Nota inválida"* (no altera totales) |
| 3 | `4` | Sí | Sí | `2` | `1` | `11` | `4 >= 5` es Falso |
| 4 | `5` | Sí | Sí | `3` | `2` | `16` | `5 >= 5` es Verdadero (frontera correcta) |
| 5 | `-1` | **No** | — | `3` | `2` | `16` | Sale del bucle |
| Fin | — | — | — | `3` | `2` | `16` | `total > 0` → `media = 16 / 3 = 5.33` → Muestra `3`, `2`, `5.33` |

**Prueba B · Secuencia de entrada (caso vacío):** `-1` a la primera

| Paso | `nota` | `¿nota <> -1?` | `total` | `aprobados` | `suma` | Salida / Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Init | — | — | `0` | `0` | `0` | Inicialización |
| 1 | `-1` | **No** | `0` | `0` | `0` | Sale del bucle sin entrar (0 vueltas) |
| Fin | — | — | `0` | `0` | `0` | `¿total > 0?` es **No** → Muestra *"No hay notas válidas"* (sin división por 0) |

</details>

<hr class="guia-divider" />

## 10. Checklist rápida antes de entregar

Repasa estos puntos en 30 segundos antes de dar tu diagrama por terminado:

<div class="guia-checklist">
  <div class="guia-checklist-title">Verificación final del diagrama de flujo</div>
  <label class="guia-check-item"><input type="checkbox" /> He identificado entradas, salidas, restricciones y posibles datos irrelevantes antes de dibujar.</label>
  <label class="guia-check-item"><input type="checkbox" /> Todos los contadores y acumuladores se inicializan antes (y fuera) de cualquier bucle.</label>
  <label class="guia-check-item"><input type="checkbox" /> Cada símbolo corresponde a su función (óvalo, paralelogramo, rectángulo, rombo) y todas las líneas llevan punta de flecha.</label>
  <label class="guia-check-item"><input type="checkbox" /> Todos los rombos contienen una expresión lógica exacta (Sí/No) y exactamente dos salidas etiquetadas.</label>
  <label class="guia-check-item"><input type="checkbox" /> En cada bucle, la variable de la condición cambia dentro del cuerpo y la flecha de retorno apunta al punto correcto (sin repetir inicializaciones).</label>
  <label class="guia-check-item"><input type="checkbox" /> Las validaciones de entrada usan un bucle y no un simple condicional.</label>
  <label class="guia-check-item"><input type="checkbox" /> No quedan caminos sueltos ni bucles cruzados, y todas las ramas convergen limpiamente hacia <code>Fin</code>.</label>
  <label class="guia-check-item"><input type="checkbox" /> He hecho una prueba de escritorio con un caso normal, un caso frontera y un caso vacío o inválido (comprobando divisiones por cero).</label>
</div>

<div class="guia-callout">

**Apuntes relacionados del Vault:** [[6 Conceptualización, Algoritmos y Técnicas de Representación]] · [[7 Tipos de Datos, Variables, Expresiones y Funciones]] · [[10 Estructuras Básicas o de Control]] · [[Diagrama de flujo]] · [[Estructuras de control]] · [[Bucles e iteración]] · [[Pseudocódigo]].

</div>
