# Estructura física y Unidad Central de Proceso (CPU)

Los componentes físicos básicos de un ordenador se agrupan en: **CPU**, **memoria**, **unidades de entrada/salida (E/S)**, **controladores**, **[[Bus del sistema|buses]]** y **periféricos**.

La **[[CPU y arquitectura interna|Unidad Central de Proceso (CPU)]]** o procesador controla y ejecuta todas las operaciones del sistema. Se divide en **Unidad de Control (CU)**, **Unidad Aritmético-Lógica (ALU)** y **registros internos**.

### Unidad de Control (CU)
Es el «cerebro» que gobierna el ordenador: traslada las instrucciones desde la memoria externa a la RAM y las interpreta y ejecuta en el orden correcto. Dispone de:
- **Registros clave**:
	- **IR (*Instruction Register*)**: almacena la instrucción que se está ejecutando en ese instante.
	- **PC (*Program Counter*)**: contiene la dirección de memoria de la **siguiente** instrucción a ejecutar.
- **Reloj**: genera impulsos eléctricos a intervalos constantes; en cada ciclo se ejecuta una instrucción. Su frecuencia se mide en **MHz** (ej. 100 MHz = 100 millones de impulsos por segundo).

### Unidad Aritmético-Lógica (ALU)
Ejecuta las operaciones **aritméticas** (suma, resta, multiplicación…) y **lógicas** (comparaciones). Sus componentes principales son:
- **Circuito combinacional / operacional**: realiza el cálculo.
- **MAR (*Memory Address Register*)**: indica la dirección de memoria donde leer o escribir el dato.
- **MBR (*Memory Buffer Register*)**: interfaz de intercambio entre la memoria y la CPU.
- **AC (Registro Acumulador)**: guarda el resultado de las operaciones (y suele aportar un operando).
- **ST (Registro de Estado)**: almacena las condiciones o banderas del resultado anterior.
- **Registros de entrada**: contienen los operandos de la operación.

---
# Jerarquía de memoria

Los programas y datos se almacenan según una **[[Jerarquía de memoria|jerarquía de memoria]]** donde a mayor velocidad de acceso corresponde menor capacidad (y mayor coste):

$$\text{Registros (CPU)} \leftrightarrow \text{Caché (L1, L2)} \leftrightarrow \text{Memoria principal (RAM / ROM)} \leftrightarrow \text{Memoria secundaria (Disco)}$$

### Tipos de memoria
- **Memoria externa o secundaria**: almacenamiento masivo, **no volátil** (conserva los datos sin corriente eléctrica) y más lento (discos duros, CD, DVD, Blu-ray, SSD).
- **Memoria caché**: memoria ultrarrápida integrada dentro de la CPU (niveles L1 y L2) intermedia entre la RAM y el procesador para almacenar datos e instrucciones de uso frecuente.
	- *Búsqueda de datos*: Registros → Caché L1 → Caché L2 → RAM → Disco duro.
	- *Desalojo por desuso*: Registros → L1 → L2 → RAM (y al guardar se copia al disco permaneciendo en RAM).
- **Memoria RAM (*Random Access Memory*)**: memoria principal de acceso aleatorio y **volátil** donde se cargan los programas al ejecutarse (pasando a denominarse **procesos**) y que se libera al cerrarlos.
	- Está formada por **celdas** (1 celda = 1 bit; bloques de 8 celdas = 1 byte) que actúan como condensadores (`1` si están cargados, `0` si no) y requieren **refresco o actualización** periódica:
	- **DRAM**: gran capacidad; se refresca cada ciclo de reloj.
	- **SRAM**: menor capacidad, más rápida y cara; no necesita refresco.
	- **SDRAM**: capacidad de DRAM con velocidad de SRAM y mayor intervalo de refresco.
	- **DDR / DDR2 / DDR3 / DDR4 / DDR5 / DDR6**: familia SDRAM de doble tasa de transferencia (*Double Data Rate*), reduciendo consumo y aumentando capacidad y velocidad por generación.
- **Memoria ROM (*Read Only Memory*) y CMOS**:
	- **ROM**: memoria **no volátil** de solo lectura que contiene los programas de arranque e inicialización del *hardware* (**BIOS**, *Basic Input Output System*). Evolución: **ROM** (inmodificable) → **PROM** (programable una vez) → **EPROM** (borrable con luz ultravioleta) → **EEPROM** (borrable y reprogramable eléctricamente).
	- **CMOS**: memoria de bajísimo consumo que guarda opciones lógicas (fecha, hora, discos y configuración de periféricos). Es **volátil** y se mantiene activa mediante una pila en la placa base.

---
# Unidad de E/S, buses, DMA y periféricos

### Buses del sistema
Un **[[Bus del sistema|bus]]** es un conjunto de hilos físicos que transmiten señales entre los componentes del ordenador.
- **Según arquitectura**:
	- **Bus único**: trata memoria y periféricos como posiciones de memoria; **no permite DMA**.
	- **Bus dedicado**: separa memoria y periféricos como componentes independientes; **permite controladores DMA**.
- **Según función**:
	- **Bus de datos**: transporta la información entre CPU, memoria y periféricos.
	- **Bus de direcciones**: indica el dispositivo o posición de memoria de origen/destino.
	- **Bus de control (o de sistema)**: coordina, redirige y gestiona el direccionamiento.
- **Rendimiento y cuello de botella**: la capacidad de un bus depende de su **anchura** (número de hilos = bits transmitidos en paralelo = **palabra del sistema**) y de su **frecuencia** (MHz del reloj). Si se mejora CPU o RAM sin mejorar el bus, aparece un **cuello de botella**.

### Evolución de la E/S y DMA
El sistema de E/S evolucionó en 6 etapas: (1) control directo por la CPU → (2) controlador/módulo de E/S → (3) uso de interrupciones → (4) incorporación de **[[DMA]]** → (5) módulo de E/S como procesador independiente → (6) módulo de E/S con memoria local propia.

- **[[DMA]] (*Direct Memory Access*)**: unidad capaz de tomar el control del bus del sistema para transferir bloques completos entre un periférico y la memoria sin ocupar a la CPU. La CPU solo indica operación (lectura/escritura), dirección del dispositivo, dirección inicial de memoria y número de palabras; al terminar, el DMA avisa mediante una **interrupción**.

### Periféricos, puertos y soportes
- **Periféricos** (por sentido del flujo): **entrada** (teclado, ratón, escáner), **salida** (monitor, impresora) y **E/S** (discos duros, *routers*, memorias flash, CD/DVD-RW).
- **Periféricos** (por función): **interfaces** (ratón), **soportes de almacenamiento** (*pendrive*, disco USB) y **componentes de transmisión** (tarjetas de red, *routers*).
- **Puertos y conectores**: los periféricos se enlazan a la unidad de E/S mediante conectores insertados en puertos. Conviene no confundir el **periférico** (ej. unidad lectora de DVD) con el **soporte de información** (el disco DVD).

---
# Almacenamiento: discos duros, SSD e interfaces

### Estructura y rendimiento de los discos duros magnéticos (HDD)
Formados por platos de aluminio recubiertos de material magnético (antiguamente óxido de hierro, hoy cobalto) de 2,5", 3,5" o 5,5", girando sobre un eje con cabezales flotantes (separados 3-4 micropulgadas por un colchón de aire).
- **Geometría lógica**: **pista** (círculo concéntrico), **sector** (unidad mínima direccionable, normalmente 512 bytes; 100–300 por pista), **cilindro** (pistas alineadas verticalmente entre platos) y ***cluster*** (agrupación de sectores). Densidad medida en **bpi** (*bits per inch*) y **tpi** (*tracks per inch*).
- **Factores de rendimiento**:
	- **Velocidad de rotación ($V_r$)**: 4.500 / 7.200 / 14.400 rpm (más velocidad implica más ruido y calor).
	- **Sectores por pista ($S_{pp}$)**, **tiempo de búsqueda** (1–12 ms) y **latencia rotacional** (2–4 ms).
	- **Tasa de transferencia interna ($T_{ti}$)** y **tiempo medio entre fallos (MTBF)**: 200.000–500.000 horas.
- **Discos de estado sólido (SSD) y NVMe**: sustituyen los platos mecánicos por bancos de memoria *flash* no volátil, eliminando el desgaste mecánico y ofreciendo accesos mucho más rápidos (mediante SATA II/III o el bus PCI Express con el estándar **NVMe**).

### Interfaces y controladoras de disco
La controladora (con microprocesador propio, caché y *firmware* en ROM) gestiona el disco y lo conecta al bus mediante estándares como:
- **IDE / PATA (ATA / ATAPI)**: cable paralelo de 40 hilos (máx. 40 cm), hasta 2 dispositivos por cable configurados por *jumpers* como **Master / Slave**.
- **SATA (*Serial ATA*)**: transmisión en serie, conexión **punto a punto** (sin Master/Slave), cables hasta 1 m y velocidades muy superiores (SATA I, II y III).
- **SCSI y SAS**: estándar profesional independiente del bus del sistema (acceso simultáneo, hasta 7 o 15 dispositivos identificados por ID binario y terminador final). Sustituido desde 2004 por **SAS** (hasta 12 Gbps en SAS3, sin el límite de 16 dispositivos).
- **NVMe**: protocolo de alto rendimiento sobre **PCI Express** para unidades de memoria no volátil.

---
# Centros de Procesamiento de Datos (CPD)

Un **[[CPD]]** (*Data Center*) es la ubicación física donde se concentran todos los recursos informáticos, de almacenamiento y comunicaciones de una organización para garantizar la **continuidad y disponibilidad del servicio 24/7**.

> [!info] **Principio estratégico**
> *«Si no hay CPD, no hay información. Si no hay información, no hay conocimiento. Sin conocimiento, no se existe».*

### Requisitos de diseño
Espacio y carga estructural, ubicación geoestratégica, máxima capacidad eléctrica y de refrigeración, cableado estructurado (cobre/fibra), sistemas antiincendios e ignífugos, seguridad física (CCTV, control de accesos), suelo técnico flotante, generadores y **SAI redundantes** (Sistemas de Alimentación Ininterrumpida), control de temperatura/humedad/polvo, diseño hidrófugo, comunicaciones en alta disponibilidad y copias de seguridad.

### Niveles de disponibilidad: estándar TIA-942 (TIER)
Buscan eliminar **puntos únicos de fallo** aumentando la redundancia y la tolerancia a fallos:

| Nivel | Nombre | Infraestructura y tolerancia |
| :---: | :--- | :--- |
| **TIER 1** | Básico | Una única ruta eléctrica y de refrigeración **sin redundancia**; vulnerable a paradas planificadas y no planificadas. |
| **TIER 2** | Componentes redundantes | Una única ruta pero con **componentes redundantes**; menor exposición, aunque el mantenimiento de la ruta crítica obliga a parar. |
| **TIER 3** | Mantenimiento simultáneo | **Múltiples rutas** (una activa); permite cualquier mantenimiento planificado sin interrumpir el servicio, pero los fallos imprevistos aún afectan. |
| **TIER 4** | Tolerante a fallos | **Al menos dos rutas activas simultáneas** y equipos con doble entrada de potencia; soporta mantenimiento planificado y al menos un fallo grave imprevisto sin corte. |

### *Housing* frente a *Hosting*
- ***Housing***: alquiler de espacio físico dentro de un CPD externo (suministro eléctrico, refrigeración, conectividad) para alojar un **servidor propiedad del cliente**.
- ***Hosting*** (alojamiento web): el proveedor alquila espacio lógico y recursos dentro de sus propios servidores para almacenar webs, aplicaciones o contenidos accesibles por Internet.

### El CPD verde y la Ley de Moore
Según la **Ley de Moore**, cada ~18 meses se duplica el número de transistores por circuito integrado (equipos más potentes, pequeños y baratos). Sin embargo, concentrar muchos más servidores en el mismo *rack* disparó la densidad calorífica y el consumo eléctrico (pasando de ~2,1 kW por *rack* en 1992 a 14 kW en 2006, con más de 30 millones de servidores en CPDs a nivel mundial), haciendo imprescindible la eficiencia energética y la refrigeración sostenible (**CPD verde**).
