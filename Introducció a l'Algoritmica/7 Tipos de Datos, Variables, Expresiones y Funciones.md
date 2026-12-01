# Dato, información y tipos de datos

La palabra **dato** proviene del latín *datum* («lo dado»). En informática, un dato es un símbolo (número, letra, signo) que describe características de las entidades sobre las que operan los [[Algoritmo|algoritmos]]. Por sí solos los datos no comunican significado; necesitan asociarse dentro de un **contexto** para transformarse en **información** útil para tomar decisiones.

Un **[[Tipos de datos|tipo de dato]]** es la propiedad de un valor que determina su **dominio** (valores permitidos), las **operaciones** aplicables y su **representación interna** en el computador.

### Clasificación de tipos de datos
- **Datos simples (sin estructura)**:
	- **Numéricos**:
		- **Enteros**: subconjunto finito de números enteros positivos, negativos y cero (ej. `465`, `-387`, `99`).
		- **Reales** *(flotantes)*: incluyen parte fraccionaria/decimal con precisión limitada (ej. `17725.87`, `-35.58788`).
	- **Lógicos (booleanos)**: únicamente dos valores, **Verdadero (`V`)** o **Falso (`F`)**, para condiciones sí/no.
	- **Carácter**:
		- **Carácter (`char`)**: un único símbolo reconocido por el sistema (letras A–Z/a–z, dígitos 0–9 o símbolos como `@`, `#`, `%`).
		- **Cadena (`string`)**: secuencia finita de caracteres entrecomillada (ej. `"Reporte Anual"`).
- **Datos estructurados (compuestos)**:
	- **Arreglos (*arrays*)**: vectores y matrices.
	- **Registros (*records*)**.
	- **Archivos (*files*)**.
	- **Apuntadores (*pointers*)**.

---
# Constantes y variables

Los datos se almacenan en memoria mediante **[[Variables y constantes|constantes y variables]]**:
- **Constante**: dato cuyo valor permanece **inalterable** durante toda la ejecución del algoritmo o programa (ej. `PI = 3.1416`, `PAIS = "COLOMBIA"`). Existen constantes de todos los tipos (enteras, reales, carácter, cadena, booleanas).
- **Variable**: espacio reservado en memoria cuyo valor **puede cambiar** durante la ejecución. Al declararse una variable, el sistema reserva una posición de memoria etiquetada con su identificador.

### Atributos básicos
1. **Nombre (identificador)**: debe reflejar el contenido almacenado (ej. `EDAD`, `TOTAL`, `SUELDO`). Como regla general no debe empezar por números ni símbolos ni contener espacios en blanco.
2. **Tipo**: define la naturaleza del dato almacenado y sus operaciones válidas (entero, real, carácter, alfanumérico, lógico).

---
# Expresiones, asignación y operadores

Una **[[Expresiones y operadores|expresión]]** combina **operandos** (constantes, variables, otras expresiones o funciones) y **operadores** para producir un resultado.
- **Expresiones simples**: asignaciones directas de un valor (`A = 6`, `B = "DEFINITIVO"`).
- **Expresiones compuestas**: combinan valores y operadores (`SUELDO = DIASTRAB * SDIARIO`).
- **Asignación (`variable = expresión`)**: la variable de la izquierda recibe el valor resultante de la derecha, sobrescribiendo el valor anterior.

### 1. Expresiones aritméticas
Operan sobre valores numéricos y devuelven un número (entero si ambos operandos son enteros y no es división; real si al menos uno es real).

| Operador | Algoritmo | Ejemplo (`A=10, B=13`) | Resultado |
| :--- | :---: | :---: | :---: |
| Suma | `+` | `A + B` | `23` |
| Resta | `-` | `A - B` | `-3` |
| Multiplicación | `*` | `A * B` | `130` |
| División | `/` | `A / B` | `0,76…` |
| Exponenciación | `**` o `^` | `A ** 2` | `100` |
| División entera y residuo | `div`, `mod` | `13 div 10`, `13 mod 10` | `1`, `3` |

- **Autoincremento (`++`) y autodecremento (`--`)**:
	- **Postincremento (`NT = T2++`)**: primero se asigna el valor actual de `T2` y después se incrementa `T2`.
	- **Preincremento (`NT = ++T2`)**: primero se incrementa `T2` y después se asigna el nuevo valor a `NT`.
- **Jerarquía de operaciones** (salvo paréntesis `()`, que se evalúan siempre primero desde el más interno al más externo):
	1. Exponenciación (`**`).
	2. Multiplicación y división (`*`, `/`).
	3. Suma y resta (`+`, `-`).
	4. División entera y módulo (`div`, `mod`).

### 2. Expresiones relacionales (de comparación)
Comparan dos valores y devuelven siempre un **resultado lógico (`VERDADERO` o `FALSO`)** para construir condiciones:

| Operador | Significado | Ejemplo (`A=10, B=13`) | Resultado |
| :---: | :--- | :---: | :---: |
| `>` | Mayor que | `A > B` | `FALSO` |
| `<` | Menor que | `A < B` | `VERDADERO` |
| `>=` | Mayor o igual que | `A >= B` | `FALSO` |
| `<=` | Menor o igual que | `A <= B` | `VERDADERO` |
| `=` | Igual | `A = B` | `FALSO` |
| `<>` | Diferente | `A <> B` | `VERDADERO` |

### 3. Expresiones lógicas (booleanas)
Combinan condiciones siguiendo las reglas del álgebra booleana (directamente relacionadas con las [[Puertas lógicas|puertas lógicas]]):
- **`A AND B`**: verdadero solo si ambos son verdaderos.
- **`A OR B`**: verdadero si al menos uno de los dos es verdadero.
- **`NOT B`**: invierte el valor lógico de `B`.
- **`A == B` / `A <> B`**: igualdad o desigualdad lógica.

---
# Funciones predefinidas

Los lenguajes de programación incorporan **funciones internas** que reciben uno o varios **argumentos** entre paréntesis y devuelven un **resultado** utilizable dentro de cualquier expresión:

| Función | Operación | Función | Operación |
| :--- | :--- | :--- | :--- |
| `abs(x)` | Valor absoluto | `exp(x)` | Exponencial ($e^x$) |
| `cos(x)` | Coseno | `ln(x)` | Logaritmo neperiano ($\ln x$) |
| `sin(x)` | Seno | `log(x)` | Logaritmo decimal ($\log_{10} x$) |
| `cuadrado(x)` | Cuadrado ($x^2$) | `raiz(x)` | Raíz cuadrada ($\sqrt{x}$) |
| `ent(x)` | Parte entera | `redondeo(x)` | Redondeo al entero próximo |
