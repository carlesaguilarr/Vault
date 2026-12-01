# Concepto, origen y niveles de los lenguajes de programación

Un **[[Lenguaje de programación|lenguaje de programación]]** es un sistema formal con reglas **sintácticas** (estructura) y **semánticas** (significado) diseñado para expresar [[Algoritmo|algoritmos]] y controlar el comportamiento de una computadora. Sus elementos centrales incluyen [[Variables y constantes|variables]], vectores, [[Bucles e iteración|bucles]], condicionales, sintaxis y semántica estática.

- **Origen histórico**: **Ada Lovelace** está considerada la primera programadora de la historia al diseñar las instrucciones de cálculo para la máquina analítica de **Charles Babbage** (en su honor recibió su nombre el lenguaje **Ada**).
- **Codificación y traducción**:
	- El paso de [[Pseudocódigo|pseudocódigo]] a un lenguaje de programación se llama **codificación**, y el resultado es el **código fuente**.
	- Dado que la computadora solo entiende **lenguaje máquina** (código binario, muy complejo para las personas), el código fuente escrito en **lenguajes de alto nivel** (C, C++, Java, C#, Python, PHP, JavaScript, COBOL, FORTRAN, Pascal, BASIC) necesita programas **traductores** para ejecutarse.

---
# Formas de ejecución: compilados frente a interpretados

Según cómo traducen el código fuente a lenguaje máquina, se distinguen principalmente dos modelos ([[Compiladores e intérpretes]]):

### 1. Lenguajes compilados
- Un **compilador** traduce de una sola vez todo el código fuente a **código objeto / lenguaje máquina** antes de ejecutar el programa.
- El programa no se ejecuta mientras existan errores de compilación.
- **Ventaja**: ejecución mucho más **rápida** en producción, ya que el binario queda generado permanentemente.

### 2. Lenguajes interpretados
- Un **intérprete** lee y traduce cada instrucción del código fuente a lenguaje máquina **sobre la marcha** durante la ejecución, sin generar código objeto permanente.
- **Ventaja**: más ágil en **tiempo de diseño y depuración** (no hay que recompilar todo tras cada cambio).
- **Inconveniente**: ejecución más **lenta** (en un bucle, cada instrucción vuelve a interpretarse en cada iteración).

*(Algunos lenguajes, como **Java** o **LISP**, emplean un enfoque **intermedio** —por ejemplo, bytecode ejecutado en una máquina virtual— para lograr portabilidad multiplataforma.)*

---
# Panorama de lenguajes y tecnologías de programación

### Desarrollo web del lado del servidor (*server-side*)
- **ASP.NET**: *framework* web de Microsoft (2002, sucesor de ASP) sobre **.NET Framework** y el *Common Language Runtime* (CLR), apto para webs dinámicas, aplicaciones y servicios XML.
- **PHP**: lenguaje interpretado de alto rendimiento muy difundido para crear páginas web dinámicas en servidor (también utilizable por consola o con interfaces Qt/GTK+).
- **VB.NET (Visual Basic)**: evolución de BASIC creada por Alan Cooper para Microsoft (1991); lenguaje **dirigido por eventos** (la ejecución depende de sucesos del usuario o del sistema) con entorno gráfico.
- **Ruby y Ruby on Rails (RoR)**: Ruby (1995) es un lenguaje dinámico cuya tecnología insignia es el *framework* web de código abierto Rails (sistema de paquetes *gem*).
- **Perl**: lenguaje interpretado flexible, veterano en *open source*, muy potente en procesamiento de cadenas y grandes volúmenes de datos en servidor.

### Desarrollo web del lado del cliente (*client-side*)
Interpretados directamente por el navegador del usuario:
- **HTML**: lenguaje de marcado para estructurar el contenido visible de las páginas web (ver [[Protocolo HTTP y HTTPS]]).
- **JavaScript**: lenguaje de programación *client-side* más usado en navegadores modernos (validación de formularios, *cookies*, interactividad y diseño dinámico).
- **AJAX** (*Asynchronous JavaScript and XML*): técnica basada en el objeto **`XMLHttpRequest`** que permite intercambiar datos con el servidor en segundo plano y actualizar partes de la página **sin recargarla**.

### Bases de datos y propósito general
- **SQL (*Structured Query Language*)**: lenguaje **declarativo** basado en el álgebra y cálculo relacional para consultar y modificar bases de datos relacionales (MySQL, Oracle, SQL Server).
- **C**: lenguaje de «nivel medio» que combina estructuras de alto nivel con control de bajo nivel; base sintáctica de C++, Java y C#.
- **C# (*C Sharp*)**: lenguaje orientado a objetos de Microsoft para .NET, diseñado por **Anders Hejlsberg** (creador de Turbo Pascal y Delphi) combinando la potencia de C/C++ con la agilidad de Visual Basic.
- **Java**: lenguaje de propósito general, orientado a objetos y concurrente, creado bajo el principio **WORA (*Write Once, Run Anywhere*)** para ejecutarse en múltiples plataformas sin recompilar (muy usado en entornos [[Modelo cliente-servidor|cliente-servidor]] y web; distinto de JavaScript).

### Tabla resumen comparativa

| Lenguaje | Área principal de aplicación | Forma de ejecución |
| :--- | :--- | :--- |
| **Ada** | Sistemas en tiempo real | Compilado |
| **BASIC** | Fines educativos | Interpretado |
| **C / C++** | Programación de sistemas (C++ orientado a objetos) | Compilado |
| **COBOL** | Gestión y administración | Compilado |
| **Fortran** | Cálculo científico | Compilado |
| **Java** | Aplicaciones multiplataforma e Internet | Intermedio |
| **LISP** | Inteligencia artificial | Intermedio |
| **MATLAB** | Cálculos matemáticos | Interpretado |
| **Pascal** | Educación | Compilado |
| **PHP** | Sitios web dinámicos | Interpretado |
| **Perl** | Procesamiento de cadenas y *scripting* | Interpretado |
