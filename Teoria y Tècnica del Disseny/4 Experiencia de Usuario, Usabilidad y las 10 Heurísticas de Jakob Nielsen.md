> [!note] **Tema 4 · UX, Usabilidad y Heurísticas** — Diseño Centrado en el Usuario, atributos de usabilidad, las 10 heurísticas de Jakob Nielsen, elementos de interfaz y métodos de evaluación.

# Qué es la Experiencia de Usuario (UX)

La **[[Experiencia de usuario (UX)|Experiencia de Usuario (UX)]]** abarca la percepción global que una persona tiene antes, durante y después de interactuar con un producto digital o servicio. Como define la consultora **Nielsen Norman Group** (fundada en **1998** por **Jakob Nielsen**, creador de las 10 heurísticas de usabilidad, y **Don Norman**, pionero del Diseño Centrado en el Usuario y autor de *The Design of Everyday Things*):

> [!quote] Nielsen Norman Group
> *«La experiencia de usuario abarca todos los aspectos de la interacción del usuario final con la empresa, sus servicios y sus productos.»*

Su objetivo principal es diseñar experiencias **fluidas, intuitivas y satisfactorias**, minimizando fricciones y maximizando tanto la **eficiencia** para el usuario como la **conversión** del proyecto (venta de productos/servicios, generación de *leads*, suscripciones o registros). *(Lectura clave recomendada en clase: **No me hagas pensar**, de Steve Krug).*

### Los cuatro factores de la experiencia de usuario

Una buena UX nace de la intersección de cuatro dimensiones complementarias, resumidas en cuatro preguntas clave:

![Diagrama de intersección de los cuatro factores de la UX: Utilidad, Usabilidad, Accesibilidad y Deseabilidad](./_img/04-factores-ux.png)
*Figura 4.1: Los cuatro pilares que confluyen en una experiencia de usuario satisfactoria.*

1. **Utilidad** — *¿El producto cumple su propósito y resuelve una necesidad real?*
2. **Usabilidad** — *¿Es fácil, rápido y claro de usar sin frustración?*
3. **Accesibilidad** — *¿Todas las personas, incluidas aquellas con discapacidad, pueden utilizarlo?*
4. **Deseabilidad** — *¿El usuario quiere usarlo? ¿Resulta atractivo, confiable y valioso?*

### Por qué importa la UX y sus cuatro principios básicos

En proyectos web interactivos, invertir en UX genera cinco retornos directos: **aumenta la conversión** (por ejemplo, pasarelas de pago simples en tiendas online), **reduce la tasa de rebote**, **mejora la accesibilidad**, **fortalece la lealtad** del usuario (regresa y recomienda el sitio) y **optimiza el [[SEO]]** (los buscadores premian webs rápidas, claras y con buena retención).

Para lograrlo, toda estrategia de UX se apoya en cuatro principios fundamentales:

1. **[[Diseño Centrado en el Usuario (DCU)]]** *(testando con usuarios reales antes de lanzar)*.
2. **[[Usabilidad]]** *(diseño limpio, navegación intuitiva y consistencia)*.
3. **Accesibilidad** *(cumplimiento de pautas WCAG, buen contraste, atributos `ALT`, objetivos táctiles amplios y bien espaciados)*.
4. **Interactividad** *(transiciones suaves y retroalimentación visual inmediata ante clics o envíos de formulario)*.

---
# Diseño Centrado en el Usuario (DCU)

El **[[Diseño Centrado en el Usuario (DCU)|Diseño Centrado en el Usuario (DCU / UCD)]]** es la metodología en la que todas las decisiones de diseño parten de analizar las **necesidades, expectativas, comportamientos y limitaciones** reales de las personas usuarias. Se sustenta en seis pilares operativos:

- **Conocer al usuario**: investigar mediante entrevistas, encuestas y observación en lugar de suponer.
- **Diseño intuitivo**: interfaces comprensibles sin exigir manuales complejos.
- **Retroalimentación constante**: mantener al usuario informado en todo momento (confirmaciones, estados, errores).
- **Consistencia**: emplear patrones y convenciones coherentes en toda la plataforma.
- **Accesibilidad**: garantizar el acceso a personas con capacidades diversas.
- **Test de usuarios**: validar prototipos y productos con usuarios reales para iterar de forma continua.

---
# Usabilidad: definición ISO 9241, atributos y diferencia con UX

La norma internacional **ISO 9241** (parte 11) define la **[[Usabilidad|usabilidad]]** como:

> [!quote] ISO 9241
> *«La medida en que un producto puede ser utilizado por usuarios específicos para alcanzar objetivos con efectividad, eficiencia y satisfacción.»*

### Cinco características clave de la usabilidad

1. **Eficiencia**: cuánto tiempo, pasos y esfuerzo necesita el usuario para completar la tarea.
2. **Eficacia**: si logra completar sus objetivos correctamente y sin errores.
3. **Satisfacción**: si la interacción resulta agradable y libre de frustración.
4. **Aprendizaje (*learnability*)**: cuán fácil resulta entender y usar la interfaz la primera vez.
5. **Memorabilidad**: si tras un tiempo sin usar el producto el usuario recuerda cómo manejarlo sin reaprender desde cero.
*(Nota teórica complementaria: en la literatura de Jakob Nielsen, la **baja tasa de errores** y facilidad de recuperación suelen estudiarse también junto a estos cinco atributos).*

### Usabilidad vs. Experiencia de Usuario (UX)

| Dimensión | Usabilidad | Experiencia de Usuario (UX) |
| :--- | :--- | :--- |
| **Alcance** | Es un **componente específico dentro de la UX**. | Abarca la **experiencia completa** de principio a fin. |
| **Foco principal** | Facilidad de uso, eficiencia y ausencia de errores en la interfaz. | Utilidad, facilidad de uso, emociones, accesibilidad, marca y percepción de valor. |
| **Ejemplo práctico** | Un formulario de reserva hotelera con pocos campos claros y pasos cortos reduce abandonos. | Toda la vivencia desde buscar el hotel, reservar sin fricciones, recibir confirmación y gestionar el viaje. |

En diseño web y móvil, descuidar la usabilidad dispara el abandono: por ejemplo, exigir demasiados **campos obligatorios** en un formulario hunde la captación de *leads*, mientras que simplificar pasos y formularios eleva de inmediato la conversión y la fidelización.

---
# Las 10 heurísticas de usabilidad de Jakob Nielsen (1994)

Publicadas por **Jakob Nielsen** en 1994 en el marco de la interacción humano-computadora, las **[[Diez heurísticas de Jakob Nielsen|10 heurísticas de usabilidad]]** son principios generales (*reglas empíricas*, no directrices rígidas) para diseñar y **auditar interfaces digitales**. Su aplicación sistemática mejora la usabilidad, reduce la tasa de rebote y aumenta la conversión.

| N.º | Heurística | Idea esencial en una frase |
| :---: | :--- | :--- |
| **1** | Visibilidad del estado del sistema | Informar siempre al usuario de qué está ocurriendo en un tiempo razonable. |
| **2** | Relación entre el sistema y el mundo real | Hablar el lenguaje familiar del usuario y seguir convenciones del mundo físico. |
| **3** | Control y libertad del usuario | Ofrecer salidas claras, cancelar y deshacer/rehacer para no quedar atrapado. |
| **4** | Consistencia y estándares | Mantener coherencia interna y seguir convenciones externas del sector. |
| **5** | Prevención de errores | Diseñar para evitar que el fallo ocurra antes que limitarse a mostrar un error. |
| **6** | Reconocimiento en lugar de recuerdo | Hacer visibles opciones, acciones e información sin sobrecargar la memoria. |
| **7** | Flexibilidad y eficiencia de uso | Servir igual de bien al usuario novato y al experto mediante atajos y personalización. |
| **8** | Diseño estético y minimalista | Eliminar información y adornos irrelevantes que compiten con lo esencial. |
| **9** | Ayudar a reconocer, diagnosticar y corregir errores | Explicar qué falló en lenguaje claro (sin códigos técnicos) y dar solución directa. |
| **10** | Ayuda y documentación | Proveer ayuda contextual, buscable y orientada a pasos concretos cuando haga falta. |

### 1. Visibilidad del estado del sistema

El diseño debe mantener **siempre informados** a los usuarios sobre qué está pasando mediante retroalimentación adecuada y rápida. Conocer el estado actual permite saber el resultado de interacciones previas, anticipar el siguiente paso y generar **confianza** en el producto (ninguna acción con consecuencias debe ejecutarse sin aviso).

- **Ejemplos**: mapas de *«Usted está aquí»* en centros comerciales; barras de progreso en flujos de pago (*Info > Shipping > Payment > Review*); respuesta visual o háptica al tocar un botón; indicadores animados de *«Cargando...»* (*loading*) para evitar abandonos; avisos claros de confirmación tras registrarse.

![Heurística 1: Visibilidad del estado del sistema con ejemplos de mapa, flujo de pago, toque táctil y estado de carga](./_img/04-heuristica-01-visibilidad.png)
*Figura 4.2: Heurística 1 — Visibilidad del estado del sistema (Nielsen Norman Group / dossier de clase).*

### 2. Relación entre el sistema y el mundo real

La interfaz debe hablar el **mismo lenguaje** que sus usuarios específicos —sin jerga interna ni tecnicismos— utilizando palabras, metáforas y secuencias lógicas familiares del mundo físico.

- **Ejemplos**: mandos de cocina alineados con la disposición real de los quemadores; usar *«coche»* en lugar de *«automóvil»* si así lo busca el público; iconos con metáfora clara como el **carrito de compras**, el **menú hamburguesa** o las **migas de pan (*breadcrumbs* / *fil d'Ariadna*)** para situar la ruta recorrida.

![Heurística 2: Relación entre el sistema y el mundo real con ejemplos de mandos, lenguaje natural, carrito y menú](./_img/04-heuristica-02-mundo-real.png)
*Figura 4.3: Heurística 2 — Relación entre el sistema y el mundo real.*

### 3. Control y libertad del usuario

Los usuarios ejecutan acciones por equivocación y necesitan una **«salida de emergencia» clara** para retroceder, deshacer o cancelar sin tener que reiniciar un proceso largo.

- **Ejemplos**: señales físicas de *EXIT*; botones **Deshacer / Rehacer** tras borrar un elemento; botón visible de **Cancelar** antes de confirmar una eliminación; iconos de papelera para vaciar productos, o botones de *«Seguir comprando»* y *«Modificar»* dentro del carrito (como en los ejemplos móviles de clase y en foros web).

![Heurística 3: Control y libertad del usuario con señal EXIT, Deshacer/Rehacer y botón Cancelar](./_img/04-heuristica-03-control-libertad.png)
*Figura 4.4: Heurística 3 — Control y libertad del usuario.*

### 4. Consistencia y estándares

Los usuarios no deberían dudar de si palabras, iconos o acciones distintas significan lo mismo. Esta heurística se apoya directamente en la **Ley de Jakob**: *los usuarios pasan la mayor parte de su tiempo en otros productos digitales*, por lo que trasladan sus expectativas previas a tu web.

- **Doble coherencia obligatoria**:
  - **Coherencia interna**: mantener la misma paleta, tipografía, componentes, iconos y diseño de notificaciones dentro del mismo producto o familia de productos (sistema de diseño).
  - **Coherencia externa**: respetar convenciones asentadas del sector (por ejemplo, en una cabecera web clásica —como *Observatori de la Ràdio a Catalunya*— situar el logotipo corporativo a la izquierda para ir a inicio, el menú en posición visible y el buscador a la derecha).

![Heurística 4: Consistencia y estándares con mostrador de hotel, sistema de diseño y notificaciones](./_img/04-heuristica-04-consistencia.png)
*Figura 4.5: Heurística 4 — Consistencia y estándares.*

### 5. Prevención de errores

Aunque los mensajes de error son útiles, el mejor diseño **evita que el error ocurra en primer lugar**, eliminando condiciones propensas a fallos o solicitando confirmación antes de acciones irreversibles o costosas.

- **Dos tipos de error humano que conviene distinguir**:
  - **Lapsus (*slips*)**: errores inconscientes por distracción o desliz motor (se evitan con confirmaciones, deshacer y restricciones claras).
  - **Errores conscientes (*mistakes*)**: desajuste entre el modelo mental del usuario y el funcionamiento del diseño (se evitan mediante buenos valores predeterminados, pistas claras y pruebas de usuario).
- **Ejemplos**: guardarraíles en carreteras de montaña; pantalla de **revisión antes de pagar** en aerolíneas; selectores de calendario o mapa de asientos (como en vuelos o *Levi's*) que **desactivan fechas o plazas no disponibles**.

![Heurística 5: Prevención de errores con barandillas, revisión previa al pago y calendario con fechas bloqueadas](./_img/04-heuristica-05-prevencion-errores.png)
*Figura 4.6: Heurística 5 — Prevención de errores.*

### 6. Reconocimiento en lugar de recuerdo

La memoria humana a corto plazo es limitada. Las interfaces deben mantener **visibles o fácilmente recuperables** las opciones, acciones y datos de contexto para que el usuario **reconozca** lo que necesita en vez de tener que **memorizar** pasos entre pantallas (es mucho más fácil responder *«¿Es Lisboa la capital de Portugal?»* que *«¿Cuál es la capital de Portugal?»*).

- **Ejemplos**: **tablas comparativas** que muestran diferencias lado a lado sin obligar a saltar entre pestañas; **historiales y consultas visibles** junto a los resultados de búsqueda (como buscadores de tiendas o catálogos tipo *Levi's*).

![Heurística 6: Reconocimiento en lugar de recuerdo con tabla comparativa y resultados de búsqueda visibles](./_img/04-heuristica-06-reconocimiento.png)
*Figura 4.7: Heurística 6 — Reconocimiento en lugar de recuerdo.*

### 7. Flexibilidad y eficacia de uso

Un buen diseño debe resultar claro para quien llega por primera vez, pero ofrecer **aceleradores ocultos para el usuario experto** y opciones de **personalización** para agilizar tareas frecuentes.

- **Ejemplos**: atajos en mapas conocidos por locales; **atajos de teclado** (`Ctrl+C`, `Ctrl+V` o comandos rápidos en aplicaciones); **doble toque** para dar «Me gusta» en redes sociales; filtros rápidos o autocompletado contextual (ejemplos de *Zara Home* en clase).

![Heurística 7: Flexibilidad y eficacia de uso con atajos de teclado y gestos rápidos](./_img/04-heuristica-07-flexibilidad.png)
*Figura 4.8: Heurística 7 — Flexibilidad y eficacia de uso.*

### 8. Diseño estético y minimalista

*«Comunica, no adornes.»* Las interfaces no deben contener información irrelevante ni elementos decorativos superfluos, porque **cada unidad visual extra compite por atención** y reduce la visibilidad de lo que realmente importa. Minimalismo no significa obligatoriamente «diseño plano», sino centrar contenido y estética en lo esencial para los objetivos del usuario (ejemplo de *Nike* en clase).

![Heurística 8: Diseño estético y minimalista comparando tetera ornamentada vs. sencilla e interfaz desordenada vs. organizada](./_img/04-heuristica-08-minimalismo.png)
*Figura 4.9: Heurística 8 — Diseño estético y minimalista.*

### 9. Ayudar a los usuarios a reconocer, diagnosticar y corregir errores

Cuando un fallo ocurre inevitablemente, el mensaje debe expresarse en **lenguaje sencillo (sin códigos crípticos)**, señalar visualmente dónde está el problema (por ejemplo, texto e icono en rojo y negrita), explicar con precisión qué falló y **ofrecer una solución constructiva inmediata**.

- **Ejemplos**: señales de sentido prohibido en carretera; páginas de sin conexión que explican qué comprobar; **páginas de búsqueda sin resultados** que proponen sugerencias o búsquedas relacionadas; formularios como *Mailchimp* o *Google* que indican exactamente qué campo falló (usuario vs. contraseña) con enlace directo para recuperarlo.

![Heurística 9: Ayudar a reconocer, diagnosticar y corregir errores con señal de tráfico, fallo de red y búsqueda sin resultados](./_img/04-heuristica-09-diagnostico-errores.png)
*Figura 4.10: Heurística 9 — Ayudar a los usuarios a reconocer, diagnosticar y corregir errores.*

### 10. Ayuda y documentación

Lo ideal es que el producto pueda utilizarse sin explicaciones adicionales; no obstante, cuando el usuario necesite soporte, la ayuda debe ser **fácil de encontrar, buscable, concisa, contextual** y **estructurada en pasos concretos** centrados en la tarea.

- **Ejemplos**: mostradores de información en aeropuertos; secciones de **Preguntas Frecuentes (FAQs)** claras (como *Vrbo* o *Zara Home*); **iconos informativos (`i`) con *tooltips*** que explican términos junto al campo exacto donde surge la duda; chats de ayuda accesibles.

![Heurística 10: Ayuda y documentación con punto de información, página de FAQs e icono informativo contextual](./_img/04-heuristica-10-ayuda.png)
*Figura 4.11: Heurística 10 — Ayuda y documentación.*

> [!info] **11.ª dimensión en el dossier de clase: Accesibilidad**
> El dossier de ejemplos de clase añade tras la 10.ª heurística una ficha puente dedicada a la **Accesibilidad** —entendida como requisito transversal inseparable de la usabilidad (contraste suficiente, subtítulos, texto alternativo `ALT` y soporte a barreras visuales, auditivas, motoras y cognitivas)—, desarrollada en profundidad en el Tema 5.

---
# Elementos de usabilidad en una web y herramientas de evaluación

Toda interfaz web usable se apoya en **cuatro pilares operativos**:

1. **Estructura y [[Arquitectura de la Información y Card Sorting|Arquitectura de la Información (AI)]]**: la AI organiza, estructura y etiqueta el contenido respondiendo *¿dónde debe ubicarse cada dato?*, *¿cómo estructurarlo para facilitar su búsqueda?* y *¿qué etiquetas entiende mejor el usuario?*. Exige **jerarquía clara**, **agrupación lógica**, **consistencia** entre páginas y **uso correcto de encabezados** (`H1`, `H2`, `H3`) para facilitar el escaneo.
2. **Navegación**: permite moverse sin perderse mediante **menús claros y visibles** (preferiblemente superiores o laterales, ej. *Nike*), **enlaces descriptivos** (evitar «haz clic aquí» genéricos), ***breadcrumbs* / migas de pan**, **botones de acción (CTA) bien visibles** (*Comprar ahora*, *Registrarse*) y **acceso directo a la *Home*** desde el logotipo.
3. **Diseño visual**: orientado a facilitar la interacción mediante **contraste adecuado**, **tipografía legible**, **uso coherente del color**, **espacios en blanco** y **botones claramente diferenciados**.
4. **Feedback (respuesta del sistema)**: confirma que cada acción fue reconocida mediante mensajes de confirmación, indicadores de carga, alertas claras y transiciones o estados visuales (`hover`, `active`, éxito/error).

### Tres herramientas fundamentales para evaluar la usabilidad

| Técnica | Qué mide y cómo funciona | Claves prácticas de uso |
| :--- | :--- | :--- |
| **Card Sorting** *(ordenación de tarjetas)* | Evalúa la **Arquitectura de la Información** pidiendo a participantes que agrupen y etiqueten tarjetas temáticas según su lógica mental. | **Modalidades (ampliación)**: *Abierto* (el usuario crea categorías), *Cerrado* (agrupa en categorías predefinidas) e *Híbrido* (combina ambos). |
| **Test de Usuarios** *([[Test de usuarios y mapas de calor]])* | Observa a **usuarios reales** realizando tareas sobre un prototipo o web para detectar bloqueos, errores y mejoras. | Puede ser **Moderado / No Moderado**, **Presencial** (captura lenguaje corporal) / **Remoto** (mayor escala), y **Cualitativo** (el *cómo* y *por qué*) / **Cuantitativo** (tiempos, tasas de éxito y error). *(Regla práctica de Nielsen: en pruebas cualitativas, **5 usuarios** suelen bastar para detectar ~85 % de los problemas principales).* |
| **Mapas de Calor** *(*Heatmaps*)* | Representa gráficamente las zonas con mayor interacción mediante **colores cálidos** (mucha actividad) y **colores fríos** (poca o ninguna). | Permite detectar patrones de atención, verificar si los CTA reciben atención real o si elementos no clicables distraen *(como en el caso NN/g «Encuentra la joya compuesta por perlas»)*. Tipos habituales: clics, movimiento, *scroll* y seguimiento ocular (*eye-tracking*). |

![Sesión presencial de Card Sorting organizando categorías con tarjetas y notas adhesivas](./_img/04-arquitectura-card-sorting.png)
*Figura 4.12: Card Sorting presencial para validar la Arquitectura de la Información y el etiquetado de menús.*

![Mapa de calor de Nielsen Norman Group sobre una página de joyería buscando la joya de perlas](./_img/04-mapa-calor-heatmap.png)
*Figura 4.13: Mapa de calor (Heatmap) analizando zonas de atención cálidas y frías durante una tarea de búsqueda visual (Fuente: NN/g).*
