> [!note] **Tema 3 · Grafismo Infográfico** — Visualización de información, planificación, anatomía gráfica, principios de la Gestalt, sistemas de retículas e infografía web.

# Qué es el grafismo infográfico y cuál es su propósito

La palabra **infografía** surge de la unión de *info* (información) + *grafía* (gráfico informativo). El diccionario **Oxford** la define como *«la representación visual de información y datos»*, y **Mario Kanno** (*Infografe*, 2013) como *«la práctica de combinar estratégicamente texto e imágenes para mejorar la comunicación»*.

El **[[Grafismo infográfico|grafismo infográfico]]** no consiste simplemente en decorar datos, sino en **organizarlos visualmente para facilitar su comprensión** según las necesidades reales del usuario. De ahí el principio rector del tema:

> [!important] **La función determina la representación**
> Nunca se empieza preguntando *«¿qué gráfico quiero dibujar?»*, sino **«¿qué necesita comprender y hacer el usuario con estos datos?»**.

### Cuatro propósitos fundamentales

1. **Claridad y síntesis de la información**: condensar grandes volúmenes de datos en piezas interpretables de un vistazo, clave en entornos digitales donde el usuario escanea rápido.
2. **Facilitar la comprensión**: visualizar es **seleccionar, simplificar, organizar y jerarquizar** (*menos esfuerzo = comprensión más rápida*). Entender bien los datos activa la cadena **Información → Comprensión → Decisión → Acción** (ejemplificado en clase con el comparador de modelos de iPhone en Apple).
3. **Comunicación efectiva**: transmitir el mensaje combinando códigos visuales complementarios (*texto + imagen + iconos + gráficos + color*, o *iconos + ilustración + secuencia + contexto = mensaje*). La eficacia no nace de acumular elementos, sino de usar **solo los necesarios**.
4. **Refuerzo del *branding***: integrar *tipografía + color + lenguaje gráfico + iconografía* propios para construir un grafismo infográfico coherente con el sistema visual de marca.

### Qué necesita hacer el usuario con los datos (elección del gráfico)

| Necesidad / tarea del usuario | Qué busca responder | Representaciones recomendadas *(ejemplos y ampliación)* |
| :--- | :--- | :--- |
| **Comparar valores** | Qué categoría es mayor o menor y en qué magnitud. | Gráfico de barras verticales u horizontales, barras agrupadas (*Moqups*). |
| **Identificar proporciones** | Cómo se reparte un 100 % entre varias partes. | Gráfico circular o de anillo (pocas categorías), barras apiladas al 100 %, *treemap* (*Data Viz Project*, *La Voz de Galicia*). |
| **Observar una evolución** | Cómo cambia una variable a lo largo del tiempo. | Gráfico de líneas, gráfico de áreas, barras temporales o *sparklines*. |
| **Localizar** | Dónde ocurre un fenómeno en el espacio. | Mapas coropléticos, mapas de símbolos proporcionales, planos interactivos (*20minutos*). |
| **Entender una jerarquía** | Qué niveles existen y qué depende de qué. | Pirámides (ej. nivel trófico), organigramas, árboles jerárquicos, *treemaps*. |
| **Seguir un proceso** | Cuál es el orden de pasos, fases o decisiones. | Diagramas de flujo, líneas temporales (*timelines*), infografías secuenciales (*LYFE Marketing*). |
| **Descubrir relaciones** | Cómo se conectan, correlacionan o fluyen entidades entre sí. | Diagramas de dispersión, grafos de red, diagramas de Venn, diagramas de Sankey (*Atlassian*). |

### Referentes históricos y visuales de clase

- **Evolución del mapa del Metro de Londres (1908 vs. 2016)**: el plano geográfico de 1908 resultaba denso y difícil de leer por seguir las distancias reales de superficie; el diseño moderno —cuyo salto conceptual introdujo **Harry Beck en 1933** al inspirarse en esquemas de circuitos eléctricos con rectas horizontales, verticales y diagonales a 45°— sacrifica la escala geográfica exacta para maximizar la **claridad topológica** de líneas y transbordos.
- **Pictogramas de Otl Aicher**: desarrollados inicialmente para los Juegos Olímpicos de Múnich (1972) y aplicados a señalética aeroportuaria y urbana, demuestran cómo una retícula geométrica compartida convierte iconos mínimos en un sistema universal sin barreras idiomáticas.

![Comparativa entre el mapa geográfico del Metro de Londres de 1908 y el plano esquemático de 2016](./_img/03-metro-londres-evolucion.png)
*Figura 3.1: Reducción de la carga cognitiva mediante esquematización: mapa geográfico (1908) frente al plano diagramático contemporáneo del Metro de Londres (2016).*

![Sistema de pictogramas modulares de señalización diseñados por Otl Aicher](./_img/03-pictogramas-otl-aicher.png)
*Figura 3.2: Pictogramas de señalización de Otl Aicher: geometría, grosor y estilo constantes al servicio de la comprensión inmediata.*

---
# Planificación y anatomía de una infografía

Diseñar una infografía **no comienza dibujando**, sino decidiendo qué información es relevante y cómo debe ordenarse. El proceso se estructura en **7 pasos**:

1. **Definir el tema** y acotar su alcance.
2. **Identificar al público objetivo** (nivel de conocimiento previo, contexto de lectura).
3. **Definir el objetivo** comunicativo (informar, comparar, guiar una compra, explicar un proceso).
4. **Recopilar y seleccionar la información** fiable y estrictamente pertinente.
5. **Organizar y jerarquizar** los bloques de información de lo general a lo concreto.
6. **Diseñar la representación visual** (retícula, tipo de gráfico, iconografía, tipografía y color).
7. **Desarrollar y comprobar** la legibilidad, precisión de datos y comprensión real.

### Elementos visuales y textuales como sistema único

En un grafismo infográfico, texto e imagen **no son dos capas independientes**: forman un único sistema informativo compuesto por dos familias de piezas:

![Anatomía comentada de una infografía real señalando título, subtítulo, encabezado, gráficos, datos, etiquetas, ilustraciones, iconos, leyenda y fuente](./_img/03-anatomia-infografia.png)
*Figura 3.3: Partes visuales y textuales integradas en una infografía (*The global cosmetics market*).*

#### 1. Elementos visuales
- **Gráficos y visualizaciones de datos**: traducen magnitudes numéricas para comparar e interpretar. Su nivel de complejidad depende de la **cantidad de datos**, el **público objetivo** y el **objetivo comunicativo**:
  - *Complejidad media / baja*: menor densidad, convenciones muy familiares (barras, líneas, círculos), lectura inmediata para audiencias amplias.
  - *Complejidad alta*: mayor densidad informativa y convenciones especializadas (como gráficos de barras radiales o gráficos polares, ejemplificados con obras de Evgenia Dolzhenko, Susa Memo, Linda Tokarczyk o Atlassian); requieren más tiempo de lectura y público familiarizado.
- **Iconos y símbolos**: representaciones simplificadas que *eliminan información accesoria sin perder reconocimiento*. Reducen espacio y carga visual, pero **solo funcionan sin etiqueta de texto cuando su significado es universalmente reconocible** (ej. lupa de búsqueda, usuario/cuenta, cesta de la compra, menú). Para que un conjunto de iconos funcione como sistema unitario (ilustrado en clase con una serie de **Jihyun Song**) debe mantener **6 factores de consistencia**: *consistencia global, grosor de trazo, geometría, escala, nivel de detalle y estilo*.
- **Ilustraciones**: representaciones creadas mediante dibujo, pintura o ilustración vectorial digital que contextualizan o explican procesos, objetos o situaciones difíciles de expresar solo con datos numéricos.

![Serie de 16 iconos ecológicos de Jihyun Song mostrando unidad visual](./_img/03-consistencia-iconos.png)
*Figura 3.4: Familia iconográfica consistente (Jihyun Song): igualdad de grosor de trazo, geometría, escala, nivel de detalle y estilo.*

#### 2. Elementos textuales
1. **Títulos y subtítulos**: anclan el tema y resumen la tesis principal.
2. **Textos explicativos / encabezados**: contextualizan secciones o interpretan hallazgos.
3. **Datos y etiquetas**: valores concretos, porcentajes o unidades anclados directamente junto a cada dato.
4. **Leyendas**: clave que traduce colores, símbolos o patrones cuando no pueden etiquetarse directamente.
5. **Fuentes**: citan el origen de los datos y aportan rigor, credibilidad y verificabilidad.

---
# Principios de la Gestalt aplicados al diseño

La **psicología de la Gestalt** surge a principios del siglo XX en Alemania (impulsada por **Max Wertheimer**, **Wolfgang Köhler** y **Kurt Koffka**) para estudiar cómo el cerebro organiza estímulos visuales aislados en **conjuntos coherentes**. Como resumió Kurt Koffka: *«El todo es diferente de la suma de sus partes»* (*The whole is other than the sum of the parts*).

Aplicar los **[[Principios de la Gestalt|7 principios de la Gestalt]]** al diseño infográfico y de interfaces aporta **claridad visual**, **jerarquía y organización** y **facilidad de interpretación**.

![Seis principios de la Gestalt en acción: cierre, proximidad, continuidad, semejanza, dirección común y simetría](./_img/03-gestalt-principios-visuales.png)
*Figura 3.5: Demostración visual de los principios de cierre, proximidad, continuidad, semejanza, dirección común y simetría.*

![Principio de figura y fondo aplicado al logotipo de Pittsburgh Zoo & Aquarium y al espacio negativo de FedEx](./_img/03-gestalt-figura-fondo.png)
*Figura 3.6: Principio de figura–fondo en identidades célebres: doble lectura en Pittsburgh Zoo & Aquarium y flecha oculta en el espacio negativo de FedEx.*

| Principio | Mecanismo perceptivo | Aplicación práctica en infografía e interfaces |
| :--- | :--- | :--- |
| **1. Cierre** | La mente completa contornos o formas incompletas para percibir unidades cerradas. | Permite diseñar iconos y pictogramas sintéticos sugiriendo formas sin sobrecargar de líneas. |
| **2. Proximidad** | Los elementos cercanos entre sí se perciben como un mismo grupo (*menor distancia = mayor relación*). | Agrupar tarjetas relacionadas, etiquetas junto a su dato o controles de un mismo módulo separándolos con aire de otros bloques. |
| **3. Continuidad** | El ojo sigue trazos o elementos alineados que describen una trayectoria fluida (ej. *Toyota GP Long Beach*, Alex Trochut). | Conectar pasos de un proceso, líneas temporales o flujos de lectura evitando quiebros bruscos. |
| **4. Semejanza** | Elementos que comparten color, forma o tamaño se perciben como pertenecientes a una misma categoría. | Unificar series de datos, categorías en leyendas, estados de botones o enlaces mediante códigos visuales repetidos. |
| **5. Figura y fondo** | Separamos visualmente al protagonista (**figura**) del contexto que lo rodea (**fondo**). | Garantizar contraste claro entre elementos interactivos/datos y el fondo, o aprovechar el espacio negativo (*Pittsburgh Zoo*, flecha entre `E` y `x` en *FedEx*). |
| **6. Dirección común** | Elementos orientados o en movimiento hacia una misma dirección se perciben como grupo relacionado. | Indicadores de ordenación, flechas en diagramas, menús desplegables o secuencias de recorrido en la interfaz. |
| **7. Simetría** | Las formas simétricas respecto a un eje se perciben como ordenadas, estables y unitarias (JJOO, Chanel, McDonald's, Starbucks, Google). | Crear equilibrio, estabilidad y coherencia estructural en composiciones, mapas de asientos o comparativas. |

### Síntesis aplicada en una interfaz real: Teatre Victòria

En una interfaz real como el mapa interactivo de localidades del *Teatre Victòria*, varios principios operan a la vez para que el usuario entienda la sala al instante:

![Análisis de principios de la Gestalt aplicados al selector de localidades del Teatre Victòria](./_img/03-gestalt-teatre-victoria.png)
*Figura 3.7: Convivencia de simetría axial, figura–fondo, proximidad por bloques de patio/anfiteatro, semejanza cromática de precios y dirección común en el Teatre Victòria.*

---
# Sistemas de retículas

Si la Gestalt explica **cómo percibe y agrupa** el usuario, la **[[Sistemas de retículas|retícula]]** es la herramienta constructiva que proporciona la estructura física para **organizar, alinear, jerarquizar, relacionar y mantener coherencia** en toda la composición. Su uso se remonta a los primeros libros impresos (como la Biblia de Gutenberg, 1455) y alcanza su sistematización moderna en la escuela suiza con obras fundamentales como *Sistemas de retículas* de **Josef Müller-Brockmann** *(lectura recomendada en clase junto con la exposición de M. C. Escher en el Museu Marítim de Barcelona)*.

![Comparativa entre retícula de 1, 2 y 3 columnas y retícula modular aplicada a una infografía compleja](./_img/03-reticulas-columnas-modular.png)
*Figura 3.8: Estructura vertical mediante retícula de columnas (izquierda) frente a la retícula modular de filas y columnas aplicada a una infografía compleja (derecha).*

### Anatomía y tipos principales de retícula

> [!info]- **Componentes básicos de una retícula (ampliación de maquetación)**
> Toda retícula se construye combinando **márgenes** (aire exterior que separa el contenido del borde), **columnas** (divisiones verticales), **medianiles o *gutters*** (espacio en blanco entre columnas o filas para que no choquen), **filas** (divisiones horizontales) y **módulos** (celdas resultantes del cruce entre columnas y filas).

- **Retícula de columnas**: divide el espacio verticalmente (1, 2, 3 o más columnas). Resulta ideal para organizar bloques de texto continuo, artículos, comparativas lineales e interfaces *responsive* (por ejemplo, 12 columnas en escritorio que colapsan a 4 o 1 en móvil).
- **Retícula modular**: cruza **filas y columnas** creando una matriz de **módulos**. Aporta gran **versatilidad** y permite establecer **jerarquía visual** combinando varios módulos para destacar gráficos principales frente a leyendas o notas secundarias, guiando primero el boceto de **media fidelidad** (*wireframe* gris) antes de pasar al diseño de **alta fidelidad**.

---
# El grafismo infográfico en la web: UX, usabilidad y accesibilidad

En el entorno web e interactivo, una infografía bien diseñada trasciende lo estético: mejora la **experiencia de usuario**, reduce el esfuerzo cognitivo y favorece la **conversión** (venta de un producto/servicio o captación de *leads* mediante registros o formularios), como ocurre en mapas interactivos de selección de entradas (ej. *Palau de la Música*).

### Tres características clave de la infografía web

1. **Adaptativo (*Responsive*)**: debe reorganizarse y escalar correctamente en distintas resoluciones de pantalla (escritorio, tableta, móvil) sin que los textos queden diminutos ni se solapen etiquetas.
2. **Interactivo**: permite que el usuario explore los datos a demanda mediante:
   - ***Hover*** (mostrar detalles adicionales o *tooltips* al pasar el cursor).
   - ***Zoom*** (ampliar zonas densas, como un mapa o plano de localidades).
   - **Filtros** (personalizar qué series o áreas se muestran).
   - **Selección** (comparar elementos específicos o reservar una posición).
3. **Sintético**: priorizar, simplificar y eliminar todo dato o adorno que no contribuya a comprender el mensaje.

### Aportes a la usabilidad y requisitos de accesibilidad

La infografía optimizada refuerza la **usabilidad** en cuatro frentes: **facilita la comprensión** de datos complejos, actúa como **guía visual** hacia lo prioritario reduciendo la sobrecarga cognitiva, aporta **organización y estructura** lógica, y **mejora la toma de decisiones** rápidas.

Para que esa pieza sea **accesible** para personas con discapacidad **visual, auditiva, motriz o cognitiva**, debe cumplir seis requisitos esenciales:

1. **Contrastes adecuados** entre elementos gráficos, textos y fondo (siguiendo criterios WCAG).
2. **No depender únicamente del color** para transmitir información: combinar siempre el color con **texto, iconos, formas, patrones o etiquetas** para que personas con daltonismo o baja visión interpreten igual cada categoría.
3. **Iconos comprensibles** y reconocibles (acompañados de etiqueta textual cuando exista ambigüedad).
4. **Texto alternativo (`ALT`) para gráficos**: describir en la alternativa textual el contenido o conclusión clave del gráfico para que los lectores de pantalla puedan transmitirlo.
5. **Redimensionamiento sin pérdida de claridad**: los gráficos web deben poder ampliarse sin pixelarse ni cortarse (en este punto resulta muy recomendable el uso de gráficos vectoriales **SVG** frente a imágenes rasterizadas de baja resolución).
6. **Diseño simplificado y claro**: evitar la sobrecarga visual de colores, estilos y gráficos acumulados que bloquean a usuarios con dificultades cognitivas o de atención.
