# Introducción a la informática y al sistema informático

El **ordenador** es la herramienta que permite procesar automáticamente la información, facilitando su organización, tratamiento, transmisión y almacenamiento. El término **informática** nace de la unión de ***infor**mación* y *auto**mática***: la ciencia que estudia el tratamiento automático de la información.

Un **sistema informático** se compone de dos grandes elementos:
- ***Hardware* (maquinaria)**: parte física del equipo (procesadores, memoria, reloj, discos, periféricos).
- ***Software* (programas)**: conjunto de programas que se ejecutan sobre el *hardware* para almacenar, procesar y recuperar información. Sin *software*, el computador resulta prácticamente inútil.

Dado que los equipos actuales son sistemas complejos con múltiples dispositivos y usuarios concurrentes, entre el *hardware* y el usuario se sitúa una capa de *software* llamada **[[Sistema operativo|sistema operativo (SO)]]**, encargada de gestionar los recursos de forma eficiente, proteger la información y ofrecer una máquina virtual sencilla de manejar.

---
# Sistemas de numeración posicionales

Un **[[Sistemas de numeración|sistema de numeración]]** se define como $N = S + R$:
- **$N$**: sistema de numeración considerado.
- **$S$**: conjunto de **símbolos** permitidos en el sistema.
- **$R$**: **reglas de generación** que determinan qué números son válidos (regla común: solo se pueden usar los símbolos permitidos en $S$). La base se indica habitualmente como subíndice, por ejemplo $125_{10}$ o $35_8$.

Los sistemas empleados en informática son **posicionales**: el valor de cada dígito depende tanto de su símbolo como de la posición que ocupa (el `0` cumple aquí un papel esencial). En un sistema de **base $n$** existen $n$ dígitos (de $0$ a $n - 1$) y cada dígito $d$ situado en la posición $i$ (contando de derecha a izquierda desde $0$) aporta $d \cdot n^i$.

### Principales sistemas utilizados
- **Decimal (base 10)**: símbolos `{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}`.
- **Binario (base 2)**: símbolos `{0, 1}`. Es el lenguaje interno de los ordenadores y suele agruparse en múltiplos de 4 bits.
- **Octal (base 8)**: símbolos `{0, 1, 2, 3, 4, 5, 6, 7}`.
- **Hexadecimal (base 16)**: símbolos `{0–9, A–F}` (donde `A=10`, `B=11`, `C=12`, `D=13`, `E=14`, `F=15`).
- **Sexagesimal (base 60)**: empleado en medidas de tiempo y ángulos.

### Tabla de equivalencias básicas (0 a 15)

| Decimal | Binario (4 bits) | Hexadecimal | Decimal | Binario (4 bits) | Hexadecimal |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | `0000` | `0` | 8 | `1000` | `8` |
| 1 | `0001` | `1` | 9 | `1001` | `9` |
| 2 | `0010` | `2` | 10 | `1010` | `A` |
| 3 | `0011` | `3` | 11 | `1011` | `B` |
| 4 | `0100` | `4` | 12 | `1100` | `C` |
| 5 | `0101` | `5` | 13 | `1101` | `D` |
| 6 | `0110` | `6` | 14 | `1110` | `E` |
| 7 | `0111` | `7` | 15 | `1111` | `F` |

---
# Conversiones entre bases

### Decimal → Binario (divisiones sucesivas por 2)
Se divide sucesivamente el número decimal entre `2` hasta que el cociente sea `0` y se leen los **restos en orden inverso** (del último al primero).
- *Ejemplo*: $12_{10} \rightarrow 1100_2$
	- $12 / 2 = 6$ (resto `0`) → $6 / 2 = 3$ (resto `0`) → $3 / 2 = 1$ (resto `1`) → $1 / 2 = 0$ (resto `1`) ⇒ `1100`.

### Binario → Decimal (potencias de 2)
Se multiplica cada bit por $2^{\text{posición}}$ (empezando por la posición `0` a la derecha) y se suman todos los productos.
- *Ejemplo*: $01001_2 \rightarrow 0\cdot 2^4 + 1\cdot 2^3 + 0\cdot 2^2 + 0\cdot 2^1 + 1\cdot 2^0 = 8 + 1 = 9_{10}$.

### Binario ↔ Hexadecimal (grupos de 4 bits)
- **Binario → Hexadecimal**: se agrupa el número binario en bloques de **4 bits** de derecha a izquierda y se sustituye cada bloque por su dígito hexadecimal.
	- *Ejemplo*: `01010111`₂ → `0101` (`5`) y `0111` (`7`) ⇒ `57`₁₆.
- **Hexadecimal → Binario**: proceso inverso, convirtiendo cada dígito hexadecimal en su bloque equivalente de 4 bits.
	- *Ejemplo*: `A4`₁₆ → `A` (`1010`) y `4` (`0100`) ⇒ `10100100`₂.

### Hexadecimal ↔ Decimal
- **Hexadecimal → Decimal**: se multiplica cada dígito por $16^{\text{posición}}$ y se suman los resultados.
	- *Ejemplo*: $\text{E5}_{16} = 14\cdot 16^1 + 5\cdot 16^0 = 224 + 5 = 229_{10}$.
- **Decimal → Hexadecimal**: divisiones sucesivas entre `16` (la parte entera continúa dividiéndose; el resto —o parte decimal multiplicada por 16— proporciona los dígitos hexadecimales de atrás hacia delante).
	- *Ejemplo*: $650_{10} \rightarrow 650 / 16 = 40$ (resto `10` = `A`) → $40 / 16 = 2$ (resto `8`) → $2 / 16 = 0$ (resto `2`) ⇒ `28A`₁₆.

---
# Operaciones y puertas lógicas

Los ordenadores realizan operaciones binarias elementales (invertir, sumar, multiplicar y sus combinaciones) mediante pequeños circuitos electrónicos denominados **[[Puertas lógicas|puertas lógicas]]**.

### Inversor (NOT)
Invierte el valor del bit de entrada (`0` → `1`, `1` → `0`).

| Entrada | Sortida / Salida |
| :---: | :---: |
| 0 | 1 |
| 1 | 0 |

### Puertas de dos o más entradas (AND, OR, NAND, NOR) y exclusivas (XOR, XNOR)

| A | B | **AND** *(producto lógico)* | **OR** *(suma lógica)* | **NAND** *(AND + NOT)* | **NOR** *(OR + NOT)* | **XOR** *(solo 2 entradas)* | **XNOR** *(XOR + NOT)* |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

> [!info] **Reglas rápidas de lectura**
> - **AND**: salida `1` solo si **todas** las entradas son `1`.
> - **OR**: salida `0` solo si **todas** las entradas son `0`.
> - **NAND / NOR**: salidas invertidas respecto a AND y OR.
> - **XOR**: salida `1` si las dos entradas son **distintas** (`0` si son iguales). **XNOR** es su inversa (`1` si son iguales).

---
# Medidas de información

El **bit** (*binary digit*) es la unidad mínima de información (`0` o `1`). Sus múltiplos habituales crecen en potencias de $2^{10} = 1024$:

| Unidad | Símbolo | Equivalencia |
| :--- | :---: | :--- |
| **Bit** | b | Unidad mínima (`0` o `1`) |
| **Nibble** *(cuarteto)* | — | 4 bits |
| **Byte** *(octeto)* | B | 8 bits |
| **Kilobyte** | KB | 1024 bytes |
| **Megabyte** | MB | 1024 KB |
| **Gigabyte** | GB | 1024 MB |
| **Terabyte** | TB | 1024 GB |
| **Petabyte** | PB | 1024 TB |
| **Exabyte** | EB | 1024 PB |
| **Zettabyte** | ZB | 1024 EB |
| **Yottabyte** | YB | 1024 ZB |
