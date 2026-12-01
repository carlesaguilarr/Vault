# Las estructuras básicas de control

En el diseño de [[Algoritmo|algoritmos]], las **[[Estructuras de control|estructuras de control]]** ordenan el flujo de ejecución de las operaciones (asignación, condiciones, alternativas, iteraciones y entrada/salida). Se clasifican en tres grandes familias:
1. **Secuenciales**: ejecutan instrucciones una tras otra en estricto orden.
2. **De selección o decisión (condicionales)**: ejecutan unas instrucciones u otras según se cumpla o no una [[Expresiones y operadores|expresión lógica]].
3. **De repetición o iteración (bucles)**: repiten un bloque de instrucciones un número determinado o indeterminado de veces.

---
# Estructuras secuenciales

Las instrucciones se ejecutan linealmente de principio a fin, de modo que la salida de cada paso sirve de entrada al siguiente. Siguen el esquema general: **Inicio → Definición e inicialización de variables → Lectura de datos → Asignación y cálculo → Totalización → Salida → Fin**.

### Decisiones en secuencia
Variante en la que se evalúan varias condiciones encadenadas sin contemplar una rama alternativa (`Sino`), situando primero la condición más determinante o general. Cada `Si` acumula o habilita el paso hacia el siguiente únicamente cuando la condición resulta verdadera.

---
# Estructuras de selección o decisión (condicionales)

Evalúan una expresión lógica (verdadero/falso) para decidir qué rama del algoritmo ejecutar:

### 1. Condicional simple (`Si-Entonces` / `If-Then`)
Si la condición es verdadera ejecuta el bloque de acciones; si es falsa, no realiza ninguna acción y continúa el programa.
```text
Si <Condición> Entonces
    <Acciones>
Fin_Si
```

### 2. Condicional doble o alternativa (`Si-Entonces-Si no` / `If-Then-Else`)
Contempla dos caminos excluyentes: si la condición se cumple ejecuta el bloque A; en caso contrario, ejecuta el bloque B.
```text
Si Edad >= 18 Entonces
    Bono = Salario * 0.50
Si no
    Bono = Salario * 0.40
Fin_Si
```

### 3. Condicional anidada y selección múltiple (`En caso` / `Case`)
Cuando existen **más de dos alternativas posibles** ($1, 2, \dots, n$), la **instrucción selectiva (`Case` / `En caso`)** evalúa una expresión y ejecuta únicamente el bloque correspondiente al valor coincidente (con una rama opcional `Else` por defecto):
```text
En caso Dia_Semana
    "Lunes":    Realizar actividades 1
    "Martes":   Realizar actividades 2
    ...
    "Domingo":  Salir del proceso
Fin_Caso
```

---
# Estructuras de repetición o iteración (bucles)

Las estructuras repetitivas —también llamadas **[[Bucles e iteración|bucles, ciclos o lazos]]**— ejecutan reiteradamente un conjunto de instrucciones. Cada ejecución completa del cuerpo se denomina **iteración**.
- **Ciclos finitos frente a infinitos**: todo bucle bien diseñado debe incluir una condición de parada alcanzable; omitirla o no actualizar la variable de control provoca un **bucle infinito**.
- **Combinación de bucles**:
	- **Ciclos independientes**: un bucle finaliza por completo antes de comenzar el siguiente.
	- **Ciclos anidados**: un bucle interno se ejecuta íntegramente dentro de cada iteración de un bucle externo.
	- **Bucles cruzados** *(desaconsejados)*: se solapan interrumpiendo un ciclo antes de terminarlo, provocando pérdida de control y errores.
- **Formas de terminar un bucle según los datos de entrada**: (a) preguntar al usuario antes de cada iteración (*«¿existen más datos?»*, tedioso en listas grandes), (b) encabezar la lista con su tamaño, (c) cerrar la lista con un valor especial de fin (*centinela*) o (d) comprobar que se han agotado los datos de entrada.

### Los tres bucles fundamentales

| Estructura | Inglés | Cuándo evalúa la condición | Condición de parada | Mínimo de ejecuciones |
| :--- | :---: | :--- | :--- | :---: |
| **Mientras** | `While` | Al **principio** | Cuando la condición pasa a ser **Falsa** | **0 veces** (puede no entrar) |
| **Repetir** | `Repeat-Until` | Al **final** | Cuando la condición pasa a ser **Verdadera** | **Al menos 1 vez** |
| **Para** | `For` | Automática (contador) | Al superar el valor final prefijado | Número **predeterminado** |

- **Mientras (`While`)**: según **Joyanes (2003)**, el cuerpo del bucle se repite *mientras* la condición sea verdadera. Útil cuando el número de repeticiones no se conoce de antemano y depende de una condición previa.
- **Repetir (`Repeat-Until`)**: ejecuta el bloque primero y comprueba la condición al final, repitiéndolo *hasta* que la expresión lógica resulte verdadera (garantizando al menos una iteración).
- **Para (`For`)**: idóneo cuando se conoce exactamente el **número predeterminado de repeticiones**; gestiona automáticamente una variable contador desde un valor inicial hasta un valor final con incremento o decremento:
```text
Para Cuenta = 1 hasta 20 hacer
    <Instrucciones>
Fin_Para
```
