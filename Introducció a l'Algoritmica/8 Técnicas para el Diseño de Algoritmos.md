# De la programación empírica a la Ingeniería del Software

Frente a los inicios empíricos de la programación, la **Ingeniería del Software** sistematizó principios, reglas y estrategias generales para diseñar [[Algoritmo|algoritmos]] eficientes ante distintos tipos de problemas.

---
# Algoritmos voraces (*Greedy*)

Los **[[Algoritmos voraces|algoritmos voraces]]** (también llamados *miopes* o *glotones*) construyen la solución paso a paso eligiendo en cada etapa el **óptimo local** con la información inmediata, **sin reconsiderar nunca decisiones pasadas**.
- **Ventaja**: son muy rápidos y adecuados cuando el árbol de decisiones es enorme.
- **Inconveniente**: no garantizan el óptimo global y pueden quedar atrapados en callejones sin salida.

> [!example] Ejemplo clásico: devolver el cambio
> Con monedas `{1, 4, 6}` para devolver `8`:
> - **Solución voraz**: toma `6`, luego `1`, luego `1` → **3 monedas**.
> - **Solución óptima (no voraz)**: toma `4` + `4` → **2 monedas**.

- **Otros problemas clásicos**: **Árbol de extensión mínima (Algoritmo de Kruskal)**, **Problema del Agente Viajante (PAV)** y planificación óptima de paradas de combustible en ruta.

---
# Divide y vencerás (*Dividir y conquistar*)

La técnica de **[[Divide y vencerás|dividir y conquistar]]** resuelve un problema descomponiéndolo recursivamente en subproblemas más simples (menor complejidad) o más pequeños (menor cardinalidad) hasta llegar a casos triviales, para después **combinar** sus soluciones parciales en la solución global.

> [!info] Precaución: la sinergia
> Como advierte la teoría de sistemas (*«el todo es mayor que la suma de las partes»*), esta técnica no siempre es aplicable si existen dependencias entre subproblemas que no pueden resolverse por separado.

- **Esquema general**: si el problema $x$ es trivial, devolver su solución directa; si no, dividir en $x_1, \dots, x_n$, resolver recursivamente cada $x_i$ y combinar los resultados.
- **Problemas clásicos**:
	- **Búsqueda binaria** (en conjuntos ordenados, reduciendo a la mitad el espacio en cada paso, examinando $\lfloor n/2 \rfloor$) y **búsqueda ternaria**.
	- **Permutaciones** de $n$ elementos ($n!$).
	- **Torres de Hanói**: mover $n-1$ discos de A a B, mover el mayor de A a C, mover $n-1$ de B a C.
	- **Exponenciación** rápida ($a^n$), **Máximo Común Divisor (MCD)**, elemento mayoritario ($>n/2$), subsecuencia de suma máxima y cálculo de la mediana sin ordenar.

---
# Algoritmos exhaustivos y Vuelta Atrás (*Backtracking*)

Los algoritmos exhaustivos exploran de forma sistemática todo el espacio de búsqueda garantizando encontrar solución (o la óptima) si existe. Su técnica más extendida es la **[[Backtracking|vuelta atrás (*backtracking*)]]**:
- Opera como un **recorrido en profundidad** sobre un **árbol de expansión implícito** (se construye dinámicamente sin almacenarse entero), donde cada nivel $k$ añade una etapa a la solución parcial.
- Requiere dos funciones clave: **`factible`** (comprueba si la secuencia parcial cumple las restricciones) y **`solución`** (comprueba si está completa).
- Si llega a un **nodo fracaso** (camino sin salida), **retrocede** deshaciendo la última decisión y prueba otra rama alternativa. Su principal riesgo es el **crecimiento exponencial** del árbol.
- **Problemas clásicos**: **las 8 (o $n$) reinas** (colocarlas en un tablero sin que se amenacen en filas, columnas ni diagonales), **el salto del caballo**, **problema de la mochila**, caminos mínimos en grafos (**Floyd**), recorridos del rey de ajedrez y **parejas estables**.

---
# Algoritmos paralelos y distribuidos

Frente a los algoritmos secuenciales, un **[[Algoritmos paralelos|algoritmo paralelo]]** divide la tarea en partes que se ejecutan simultáneamente en **múltiples unidades de procesamiento** (ej. cálculo de números primos o de $\pi$).
- **Límites de la paralelización**:
	- Existen problemas **inherentemente secuenciales** (método iterativo de Newton, problema de los tres cuerpos) o difíciles de paralelizar (búsqueda en profundidad en grafos).
	- Toda tarea paralela conserva una parte secuencial que genera un **punto de saturación**: añadir más procesadores más allá de ese límite solo eleva coste y disipación de calor.
- **Paradigmas de comunicación entre procesadores**:
	1. **Memoria compartida**: requiere **cerrojos (*locks*)** para evitar escrituras simultáneas conflictivas (genera ciclos desperdiciados y serialización parcial).
	2. **Paso de mensajes**: usa canales y colas de mensajes (añade tráfico al bus, memoria extra y latencia).
- **Algoritmos distribuidos**: subclase diseñada para *clusters* y computación distribuida en red.

---
# Algoritmos probabilísticos

Los **[[Algoritmos probabilísticos|algoritmos probabilísticos]]** incorporan decisiones aleatorias para lograr un mejor rendimiento promedio (e incluso devolver distintas soluciones válidas en ejecuciones diferentes).

> [!info] Datillo: el ejemplo del botín
> Dos emplazamientos a 5 días de viaje; el botín $x$ pierde $y$ cada día. Calcular la ruta exacta cuesta 4 días ($x - 9y$); comprar el dato cuesta 3 días ($x - 8y$). Elegir **al azar** da $x - 5y$ si acierta y $x - 10y$ si falla, pero en **promedio obtiene $x - 7{,}5y$**, superando a ambas estrategias deterministas.

### Cuatro categorías de algoritmos probabilísticos

| Categoría | Garantía de corrección | Comportamiento y uso |
| :--- | :--- | :--- |
| **Numéricos** | Aproximada (con intervalo de confianza) | Útiles cuando la solución exacta es inviable (ej. integrales complejas); más tiempo = mayor precisión. |
| **Monte Carlo** | Alta probabilidad (puede errar sin saberlo) | Siempre devuelve una respuesta; repetir ejecuciones reduce la probabilidad de error. |
| **Las Vegas** | **Nunca da respuesta incorrecta** | Si no halla solución lo admite (puede no terminar); se puede reintentar con los mismos datos. |
| **Sherwood** | **Siempre devuelve respuesta exacta** | Usa el azar para igualar el peor caso con el caso medio de un algoritmo determinista. |

---
# Algoritmos deterministas y no deterministas

Un **[[Algoritmos deterministas y no deterministas|algoritmo determinista]]** calcula una función matemática: ante una misma entrada produce siempre exactamente la **misma salida** recorriendo la **misma secuencia de estados** (en términos de una **máquina de estados**, el estado actual determina unívocamente el siguiente).

- **Qué provoca el no determinismo**:
	1. Dependencia de **estado externo** (entrada del usuario, variables globales, temporizadores *hardware*, valores aleatorios o datos en disco).
	2. **Sensibilidad al tiempo y concurrencia**: múltiples procesadores escribiendo simultáneamente sobre los mismos datos (**condiciones de carrera** e **interbloqueos** en procesadores *multicore*).
	3. **Fallos de *hardware*** que alteran inesperadamente el estado.
- **Límites prácticos del determinismo**:
	- En ciertos problemas (como los tests de **primalidad**), los algoritmos probabilísticos son mucho más rápidos que los deterministas.
	- En juegos en línea (ej. póker *online*) y en **[[Criptografía y firma digital|criptografía]]**, la previsibilidad de un generador pseudoaleatorio determinista es una vulnerabilidad crítica; se requieren generadores pseudoaleatorios criptográficamente seguros.
