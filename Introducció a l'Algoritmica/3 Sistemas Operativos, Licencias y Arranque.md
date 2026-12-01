# Concepto e historia de los sistemas operativos

El **[[Sistema operativo|sistema operativo (SO)]]** es el *software* básico del ordenador: el conjunto de programas, servicios y funciones que gestionan y coordinan el *hardware* y el *software*, sirviendo de base para las aplicaciones y actuando como intermediario entre la máquina y el usuario.

### De sistemas monolíticos a modulares y generaciones de computadores
- **Sistemas monolíticos** (primeros SO): bloque único casi imposible de modificar sin reconfigurar el sistema completo.
- **Sistemas abiertos y segmentados** (actuales): divididos en bloques/módulos fáciles de actualizar o ampliar (por ejemplo, añadir un nuevo dispositivo de almacenamiento sin reescribir todo el SO).
- Ya **Charles Babbage** definió la secuencia esencial del tratamiento automático: **Entrada → Procesamiento → Salida**.

| Generación | Periodo | Hitos tecnológicos y de SO |
| :--- | :--- | :--- |
| **1.ª Generación** | 1945–1955 | **Válvulas de vacío**, programación en lenguaje máquina, enorme tamaño y consumo, tarjetas perforadas. |
| **2.ª Generación** | 1956–1965 | **Transistores**, reducción de tamaño/consumo, aparición del **procesamiento por lotes** y concepto de periférico. |
| **3.ª Generación** | 1966–1970 | **Circuitos integrados**, ejecución concurrente de múltiples procesos. |
| **4.ª Generación** | 1981–Actualidad | **Miniaturización e integración** compleja, memorias de semiconductores, almacenamiento externo económico y **SO de máquina virtual** (emulación de *hardware* con memoria independiente por proceso). |

---
# Organización en capas y clasificación de los SO

Aplicando el principio de **[[Divide y vencerás|*Divide and Conquer*]]**, los sistemas operativos se estructuran en **cinco capas**:
1. **Capa 1 — Gestión del procesador**: administra la CPU y asigna prioridades de ejecución.
2. **Capa 2 — Gestión de memoria**: asigna memoria a los procesos y protege cada zona frente a accesos indebidos.
3. **Capa 3 — Gestión de procesos**: inicia, pausa y finaliza procesos según órdenes del SO o del usuario.
4. **Capa 4 — Gestión de almacenamiento y periféricos de E/S**: coordina la interacción con dispositivos externos.
5. **Capa 5 — Gestión de la información**: administra nombres lógicos de archivos, directorios, atributos y operaciones de creación/modificación/borrado.

### Formas de explotación
- **Procesamiento por lotes (*batch*)**: sin intervención del usuario durante el cálculo; datos, proceso y salida se encadenan secuencialmente mediante soportes externos (en desuso).
- **Procesamiento en tiempo real**: el propio usuario introduce los datos, lanza el proceso y recibe respuesta inmediata en el mismo sistema.

### Clasificación según cuatro criterios
1. **Por número de usuarios**:
	- **Monousuario**: un solo usuario dispone de todo el *hardware* hasta finalizar.
	- **Multiusuario**: varios usuarios comparten recursos simultáneamente (terminales o clientes conectados a servidor: Unix, Linux, Windows Server, IBM AS/400).
2. **Por número de procesos**:
	- **Monoprogramado / Monotarea**: solo ejecuta un programa cada vez (MS-DOS, Windows 3.x/9x); puede atender varios usuarios de forma secuencial mediante colas de prioridad.
	- **Multiprogramado / Multitarea**: ejecuta varios procesos concurrentemente repartiendo el tiempo de CPU (Unix, Linux, Windows NT y modernos); la multitarea real requiere más de un procesador.
3. **Por número de procesadores**:
	- **Monoproceso**: gestiona un único procesador.
	- **Multiproceso** (2 o más procesadores):
		- **SMP (*Symmetrical Multiprocessing*)**: todos los procesadores se reparten el trabajo por igual y simultáneamente.
		- **AMP (*Asymmetrical Multiprocessing*)**: cada procesador asume tareas asignadas de forma fija (uno para el SO, otro para usuario, etc.).
4. **Por tiempo de respuesta**:
	- **Tiempo real**: respuesta prácticamente inmediata tras iniciar el proceso.
	- **Tiempo compartido**: los procesos se reparten ciclos de CPU hasta completarse.

---
# Componentes lógicos y clasificación básica de datos

Todo sistema informático distingue tres componentes lógicos:
- **Sistema operativo**: permite que los datos se procesen controlando el *hardware*.
- **Aplicaciones informáticas**: programas externos al núcleo del SO para tareas específicas del usuario.
- **Datos**: información introducida y procesada por las aplicaciones.

Los datos pueden clasificarse según:
- **Origen / fase**: de **entrada** (periféricos de entrada), **intermedios** (procesamiento) y de **salida** (resultados).
- **Variación**: **fijos** (**constantes**) y **variables** (ver [[Variables y constantes]]).
- **Formato**: **numéricos** (0–9), **alfabéticos** (a–z, A–Z) y **alfanuméricos** (combinación más caracteres especiales).

---
# Licencias de software

Una **[[Licencias de software|licencia de software]]** es un contrato entre el licenciante (autor o titular de derechos) y el licenciatario (usuario) que regula los derechos de uso, copia, distribución, garantías y restricciones.

### Licencias de Microsoft (software propietario)
1. **Individuales (en caja)**: derecho de instalación en un único equipo (usuarios domésticos o pymes de 1–3 ordenadores).
2. **OEM (*Original Equipment Manufacturer*)**: *software* preinstalado en un PC o servidor nuevo por el fabricante; más económico y ligado al equipo.
3. **Por volumen**: acuerdos diseñados para organizaciones, empresas e instituciones educativas con entre 2 y miles de ordenadores.

### Licencias Creative Commons (CC)
ONG sin ánimo de lucro fundada por **Lawrence Lessig** (Stanford) para reducir barreras legales a la creatividad sin eliminar el *copyright*. Se construyen combinando **cuatro condiciones**:
1. **Reconocimiento (BY)**: citar siempre al autor original.
2. **No comercial (NC)**: uso restringido a fines no comerciales.
3. **Sin obras derivadas (ND)**: no se autoriza transformar la obra.
4. **Compartir igual (SA)**: las obras derivadas deben distribuirse bajo la misma licencia.

### GNU, GPL y Software Libre
Impulsado por **Richard Stallman** (y Eben Moglen en el proyecto GNU), el **software libre** (*free software*) se refiere a **libertad** (*free speech*) y no necesariamente a precio (*free beer*): libertad de **ejecutar, copiar, distribuir, estudiar, modificar y mejorar** el programa.
- **GNU GPL (*General Public License*)**: permite copiar, distribuir (gratis o cobrando) y modificar el código, siempre que las modificaciones se publiquen bajo la misma licencia GPL y acompañadas del **código fuente** (ejemplo más extendido: **Linux**).
- **GNU FDL**: licencia libre equivalente destinada a la documentación del *software* libre.

---
# Gestores de arranque (*Booting*)

La secuencia de arranque (*booting*) inicializa el equipo y carga el sistema operativo al encender el PC mediante un **[[Gestores de arranque|gestor de arranque (*boot loader*)]]**: programa ligero (como **GNU GRUB / GRUB2**, **LILO** en Linux, o **NTLDR** y `bcdedit` en Windows) que prepara el entorno, permite elegir entre varios SO (arranque dual) y pasar parámetros al núcleo.

### MBR frente a GPT (UEFI)
- **MBR (*Master Boot Record*)**: situado en el **sector 0** (512 bytes) del disco duro; contiene el código de arranque y la tabla de particiones. Limitaciones: discos de hasta **2 TB** y máximo **4 particiones primarias**.
	- **IPL (*Initial Program Loader* / *stage 1*)**: primeros **446 bytes** del MBR con el código hexadecimal mínimo que lee la tabla de particiones y apunta a la siguiente fase (*stage 2*).
	- **Tabla de particiones**: ocupa **64 bytes** a partir del byte 446 (4 registros de 16 bytes con indicador de arranque, formato, tamaño y sector de inicio).
	- En **GRUB**, existe además un ***stage 1.5*** opcional en los primeros 21 sectores de la primera pista para interpretar múltiples sistemas de archivos antes de cargar ***stage 2*** (que lee `/boot/grub/menu.lst` y muestra el menú).
- **GPT (*GUID Partition Table*)**: alternativa moderna asociada a **UEFI** (Windows modernos de 64 bits, Linux, Apple); usa identificadores únicos globales, admite discos muy superiores a 2 TB, permite hasta **128 particiones** en Windows y mantiene copia de seguridad de los datos de partición para recuperación ante corrupción.

---
# Consideraciones previas a la instalación de un SO

Antes de instalar un sistema operativo (libre o propietario) deben verificarse cinco bloques de requisitos:
1. **Requisitos de *hardware***: arquitectura (32/64 bits), memoria RAM mínima, espacio libre en disco, **partición de intercambio (*swap*)** como extensión de la RAM en Linux, tarjeta gráfica y ratón si se usa entorno gráfico (X-Windows).
2. **Requisitos de *software***: medios de instalación y herramientas de particionado/preparación de disco (`fdisk`, `defrag`, gestores de particiones).
3. **Información de dispositivos y vídeo**: fabricante y modelo de discos, periféricos, tarjeta gráfica (*chipset*, memoria), monitor (frecuencias de refresco horizontal/vertical) y zona horaria.
4. **Configuración de red**: nombre del equipo, asignación de IP (estática o [[DHCP]]), dominio, máscara de subred, puerta de enlace (*gateway*) y [[DNS]].
5. **Actualización, copias de seguridad y licencias**: respaldo previo de ficheros críticos (en Linux las configuraciones previas pueden guardarse como `.rpmsave`) y claves/activación de licencias.
