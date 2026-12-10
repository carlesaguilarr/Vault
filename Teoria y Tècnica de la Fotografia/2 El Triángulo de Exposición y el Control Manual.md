> [!note] **Bloque 2 · Clase 2** — Técnica fotográfica: exposición y control manual.

# Exposición equivalente y decisión creativa

Exponer correctamente consiste en entregar al sensor o película la cantidad exacta de luz que requiere la escena, ni más ni menos. Sin embargo, **no existe una única exposición correcta**, sino una familia de combinaciones equivalentes entre tres controles: **apertura**, **velocidad de obturación** e **ISO** (el **[[Triángulo de exposición|triángulo de exposición]]**).

Elegir una combinación u otra es siempre una **decisión creativa**. Tres fotografías con idéntica cantidad de luz cuentan historias completamente distintas:

| Combinación equivalente | Efecto sobre el fondo | Efecto sobre el movimiento |
| :--- | :--- | :--- |
| $f/2 \cdot 1/1000\text{ s} \cdot \text{ISO } 100$ | Fondo fuera de foco (desenfocado) | Gesto completamente congelado |
| $f/5.6 \cdot 1/125\text{ s} \cdot \text{ISO } 100$ | Fondo legible | Leve arrastre de movimiento |
| $f/11 \cdot 1/30\text{ s} \cdot \text{ISO } 100$ | Todo el plano nítido | Movimiento arrastrado (estela) |

---
# Los tres controles y los pasos (*stops*)

La moneda de cambio entre los tres parámetros son los **pasos (*stops*)**: moverse **1 paso** en cualquiera de las tres escalas **duplica o reduce a la mitad** la cantidad de luz que entra o se amplifica en el sensor, permitiendo compensar un paso ganado en un control restando un paso en otro.

### 1. Apertura de diafragma (*cuánta luz entra a la vez*)
- Se expresa mediante el **número $f$**, que representa una fracción: por ello un número menor ($f/2$) indica una abertura **mayor** que un número alto ($f/11$).
- **Escala estándar de pasos completos**: `f/1.4`, `f/2`, `f/2.8`, `f/4`, `f/5.6`, `f/8`, `f/11`, `f/16` (cada paso hacia la derecha deja pasar la mitad de luz que el anterior).
- **Efecto creativo — [[Profundidad de campo]]**: decide cuánto del mundo aparece nítido detrás del sujeto. Con mayor abertura ($f/2$) el fondo desaparece desenfocado; con menor abertura ($f/16$) el fondo gana nitidez y compite visualmente con el sujeto.

### 2. Velocidad de obturación (*cuánto tiempo entra la luz*)
- Un obturador abierto el doble de tiempo deja pasar el doble de luz.
- **Escala estándar de pasos**: `1/1000`, `1/500`, `1/250`, `1/125`, `1/60`, `1/30`, `1/15`, `1/8` s.
- **Efecto creativo — registro del movimiento**: las velocidades rápidas (`1/1000 s`) congelan el gesto; las velocidades lentas (`1/15 s`) transforman el movimiento en rastro o estela.

> [!tip] **Regla de seguridad a pulso**
> Para disparar a mano alzada sin trepidación, no debe bajarse de una velocidad de obturación de:
> $$\text{Velocidad mínima} = \frac{1}{\text{distancia focal (mm)}}$$
> Por ejemplo, con un objetivo de **50 mm**, no conviene disparar a pulso por debajo de **`1/50 s`**.

### 3. Sensibilidad ISO (*cuánta luz necesita el sensor*)
- **Escala estándar de pasos**: `100`, `200`, `400`, `800`, `1600`, `3200`, `6400` (doblar el valor duplica la sensibilidad efectiva).
- **Límite físico**: el ISO **no añade luz real**, sino que amplifica electrónicamente la señal existente junto con su **ruido** o grano digital.
- **Criterio de uso**: aunque el grano puede asumirse de forma consciente como textura expresiva, la norma técnica indica subir el ISO **solo como último recurso**, cuando ya no queden opciones de apertura o antes de descender por debajo de la velocidad mínima de seguridad a pulso.

---
# Verificación mediante el histograma

Dado que el brillo de la pantalla LCD de la cámara engaña según la luz ambiente, la comprobación objetiva de la exposición se realiza mediante el **[[Histograma|histograma]]**:

- **Subexpuesta**: la información tonal se acumula y se pega al **borde izquierdo** (sombras empastadas).
- **Correcta**: la distribución tonal ocupa el rango disponible sin cortes abruptos en los extremos.
- **Sobreexpuesta**: las luces se cortan contra el **borde derecho** (altas luces quemadas e irrecuperables).

---
# Método ordenado de decisión en modo manual (5 pasos)

El fotómetro solo indica si hay luz suficiente, pero **no sabe qué fotografía se quiere hacer**. Para traducir la intención visual en parámetros concretos antes de disparar, se aplica este flujo en cinco pasos:

1. **Definir la intención**: decidir qué debe ocurrir con el movimiento y con el fondo.
2. **Fijar el parámetro prioritario**: velocidad si prima el control del tiempo; apertura si prima el control del fondo.
3. **Equilibrar con el segundo parámetro**: ajustar el otro control hasta llevar el fotómetro a `0`.
4. **Recurrir al ISO solo si falta luz**: subir el ISO únicamente si la luz no alcanza con los dos controles anteriores.
5. **Disparar, revisar el [[Histograma|histograma]] y corregir** si es necesario.

---
# Aplicación práctica: Práctica 1

El método en cinco pasos se ejecuta en la **Práctica 1** (en grupos, durante dos horas con cámaras de laboratorio):
- **Modo manual completo** (incluido el ISO, verificable en los metadatos **EXIF**).
- Disparo en formato **JPEG** (sin RAW).
- Rotación de los **cinco retos** entre los integrantes del grupo, anotando los parámetros en el momento.
- **Entregables**: los cinco archivos (`GrupoNN_Reto1.jpg` a `GrupoNN_Reto5.jpg`) junto con la hoja de registro `GrupoNN_Registro.pdf`.
