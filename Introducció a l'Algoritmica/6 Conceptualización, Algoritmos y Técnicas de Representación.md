# Programación, lógica y concepto de algoritmo

El objetivo principal de los sistemas computacionales es resolver problemas mediante el desarrollo de *software*, concretado en **programas** (series ordenadas de instrucciones que transforman unos datos de entrada en una solución).

- **Programación**: proceso de idear, diseñar y codificar un programa en un [[Lenguaje de programación|lenguaje de programación]] (como C++, Java o Python) para luego traducirlo (compilación/interpretación) a **lenguaje máquina** ejecutable por el microprocesador. La **metodología de la programación** enseña a resolver problemas de manera rigurosa y sistemática.
- **Lógica**: método de razonamiento mediante el cual las ideas y pasos se encadenan de forma coherente y sin contradicciones.

### Definición e historia de los algoritmos
Un **[[Algoritmo|algoritmo]]** es un método o secuencia ordenada de instrucciones que conduce a la solución de un problema determinado.
- **Origen histórico**: la palabra deriva de **Mohammed al-Khowârizmi** (matemático persa del siglo IX, latinizado como *algorismus*), creador de las reglas paso a paso para operar con números decimales. Junto a **Euclides** (siglo IV a. C., creador del método para el máximo común divisor), se le considera padre de la **algoritmia**.
- **Independencia del lenguaje y de la máquina**: un algoritmo es más fundamental que cualquier lenguaje o computadora (al igual que una receta de cocina puede escribirse en distintos idiomas manteniendo los mismos pasos). Al expresarlo en un lenguaje de programación para que lo ejecute un ordenador se convierte en **programa**.

---
# Características y partes de un algoritmo

### Tres características fundamentales
Todo algoritmo debe cumplir:
1. **Precisión**: indica el orden exacto de realización de cada paso.
2. **Definición**: los pasos son exactos y consistentes; ejecutado dos veces con los mismos datos, debe arrojar siempre el mismo resultado.
3. **Finitud**: consta de un número razonable y finito de pasos que garantizan la terminación en tiempo finito.

### Partes de un algoritmo (modelo de sistema)
Todo algoritmo obedece a la estructura **Entrada → Proceso → Salida**:
- **Entrada**: insumos o datos iniciales necesarios (ej. valores `A` y `B`, o ingredientes de una torta).
- **Proceso**: secuencia de pasos u operaciones que transforman los datos (ej. `Suma = A + B`).
- **Salida**: resultados obtenidos como solución del problema (ej. imprimir `Suma`).

---
# Metodología para la solución de problemas

La resolución sistemática de problemas con computadora consta de **tres fases**:

1. **Análisis del problema** (*qué* hace): definición exacta del objetivo, especificaciones detalladas de entradas, restricciones y salidas esperadas.
2. **Diseño del algoritmo** (*cómo* lo hace):
	- Basado en **[[Divide y vencerás|divide y vencerás]]**: descomponer un problema complejo en subproblemas cada vez más simples hasta poder implementarlos.
	- Esta estrategia recibe el nombre técnico de **diseño descendente (*top-down*)** y el proceso de detallar progresivamente cada nivel se denomina **refinamiento sucesivo**.
	- **Programación modular**: un programa principal llama a **módulos (subprogramas)** independientes —cada uno con **un solo punto de entrada y un solo punto de salida**— que pueden diseñarse, codificarse y depurarse por separado.
3. **Verificación del algoritmo**: comprobación formal de que el pseudocódigo carece de errores (distinta de la simple prueba o depuración, ya que persigue demostrar corrección y mejorar la comprensión y fiabilidad).

---
# Técnicas de representación de algoritmos

### 1. [[Diagrama de flujo]]
Representación **gráfica** de un algoritmo mediante símbolos estándar conectados por líneas que muestran el orden de ejecución (flujo secuencial o flujo condicionado):

| Símbolo | Función |
| :--- | :--- |
| **Inicio / Fin** | Marca el comienzo, término o parada programada del algoritmo. |
| **Proceso** | Representa una instrucción u operación que modifica valores. |
| **Entrada / Salida** | Lectura o escritura de información mediante periféricos. |
| **Decisión** *(rombo)* | Evalúa una condición o expresión lógica y ramifica el flujo. |
| **Conector** *(en página / fuera de página)* | Enlaza dos partes del diagrama dentro de la misma página o entre páginas distintas. |
| **Flujo del programa** *(flechas)* | Indica el sentido secuencial de las operaciones. |
| **Salida impresa / Pantalla** | Representa impresión en papel o visualización en monitor. |

- **Reglas de diseño**: usar solo líneas horizontales y verticales; lectura de arriba abajo y de izquierda a derecha; sin líneas sueltas; texto claro dentro de cada símbolo; conectores solo cuando sea necesario.

### 2. [[Pseudocódigo]]
Según **Joyanes (2003)**, es un lenguaje de especificación de algoritmos que mezcla lenguaje natural con estructuras propias de la programación estructurada para facilitar su posterior codificación.
- **Palabras reservadas habituales**: `Inicio`, `Fin`, `Leer`, `Escribir`, `Si`, `Sino`, `Fin Si`, `Para`, `Fin Para`, `Mientras`, `Fin Mientras`, `Repetir`, `Hasta`, `Regresar`.
- **Estructura recomendada** (siempre con indentación consistente): cabecera/identificación → declaración de variables → cuerpo de acciones.

> [!example] Ejemplo de pseudocódigo (mayor de dos valores distintos)
> ```text
> Inicio
>     A = 0, B = 0
>     Leer A, B
>     Mientras A = B hacer
>         Leer A, B
>     Fin_Mientras
>     Si A > B Entonces
>         Escribir A, "es el mayor"
>     Sino
>         Escribir B, "es el mayor"
>     Fin_Si
> Fin
> ```

### 3. Scratch
Entorno visual de aprendizaje de programación desarrollado en 2007 por el grupo *Kindergarten* del **MIT Media Lab** bajo la dirección de **Mitchel Resnick** (implementado inicialmente en **Squeak/Smalltalk-80** y reescrito en ActionScript a partir de la versión 2.0).
- Permite a principiantes programar, jugar y crear encajando bloques gráficos sin sufrir errores de sintaxis; su nombre evoca el *scratching* de los DJ por la facilidad para reutilizar y combinar objetos, gráficos, sonidos y secuencias de comandos.
