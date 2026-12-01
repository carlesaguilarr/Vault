# Modelo OSI frente a TCP/IP

Para dominar la complejidad de las comunicaciones entre ordenadores, estas se dividen en capas según dos modelos de referencia: **[[Modelo OSI y TCP-IP|OSI]]** (estándar *de iure*, 7 capas) y **TCP/IP** (estándar *de facto*, 4 capas).

| Capa OSI | Unidad | Dirección | Dispositivos | Función principal | Equivalencia TCP/IP |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1. Física** | Bits | — | *Hub*, repetidor | Transmisión de señales eléctricas/electromagnéticas (especificación mecánica, eléctrica, funcional y de procedimiento). | Acceso a red |
| **2. Enlace de datos** | Tramas | **MAC** (Ethernet) | *Switch* (capa 2) | Fiabilidad entre nodos adyacentes: control de flujo y detección/retransmisión de errores. | Acceso a red |
| **3. Red** | Paquetes | **IP** | *Router*, *switch* capa 3 | Interconexión de más de 2 máquinas: direccionamiento y encaminamiento (conmutación de paquetes). | Internet |
| **4. Transporte** | Segmento (TCP) / Datagrama (UDP) | **Puerto** | Equipos QoS | Calidad extremo a extremo: recuperación de errores, ordenación y control de flujo. | Transporte |
| **5. Sesión** | S-PDU | — | — | Establecimiento, gestión, sincronización y recuperación transparente de sesiones entre aplicaciones. | Aplicación |
| **6. Presentación** | P-PDU | — | — | Sintaxis/semántica de datos: **compresión** (eficiencia) y **cifrado** (confidencialidad). | Aplicación |
| **7. Aplicación** | A-PDU | — | *Proxy* | Protocolos de usuario final (HTTP, DNS, DHCP, FTP, correo, acceso remoto). | Aplicación |

---
# Redes de ordenadores, topologías y escalas

Una **red de ordenadores** es un conjunto de equipos interconectados mediante cable u ondas electromagnéticas para compartir información, recursos y servicios. Se clasifican según tres criterios:

### 1. Tecnología de transmisión
- **Difusión (*broadcast*)**: un único canal compartido donde todos los equipos reciben cada paquete y solo lo procesa aquel cuya dirección coincide.
- **Punto a punto**: enlaces entre pares de nodos; los nodos intermedios (*routers*) deciden la ruta de cada paquete.

### 2. Topologías
- **Físicas** (disposición espacial):
	- **Bus**: un único cable común con resistencias de carga en los extremos; simple pero propensa a colisiones.
	- **Anillo y doble anillo**: nodos enlazados en círculo unidireccional (el doble anillo aporta tolerancia a fallos).
	- **Estrella y estrella extendida**: todos los equipos se conectan a un nodo central (*hub* o *switch*); el fallo de un cable solo afecta a su nodo, pero si cae el centro cae la red.
	- **Árbol**: enlace troncal jerárquico con múltiples ramificaciones (sin nodo central único).
	- **Malla**: cada nodo conectado con todos los demás; máxima redundancia, viable solo para redes pequeñas.
	- **Irregulares**: sin patrón fijo.
- **Lógicas**: modo en que circulan los datos (difusión como Ethernet o paso de testigo / *Token* como Token Ring o FDDI).

### 3. Escala geográfica
- **PAN (*Personal Area Network*)**: área personal de pocos metros (móviles, dispositivos personales).
- **LAN (*Local Area Network*)**: oficina, edificio o campus; alta velocidad (~1 Gbps), baja tasa de error y gestión privada. Opera compartiendo recursos entre iguales o bajo el **[[Modelo cliente-servidor|modelo cliente-servidor]]** (servidores de archivos, correo, web, aplicaciones).
- **MAN (*Metropolitan Area Network*)**: extensión urbana o corporativa de decenas de kilómetros (~10 Gbps).
- **WAN (*Wide Area Network*)**: países o continentes sobre líneas públicas compartidas; altísima capacidad (~1 Tbps) pero mayores tasas de error.

---
# Cableado y conectores

El cableado supone alrededor del **6 %** de la inversión, pero origina el **70 %** de los fallos de red.
- **Cable de par trenzado** (8 hilos de cobre en 4 pares trenzados para cancelar interferencias electromagnéticas):
	- **UTP** (*Unshielded*): sin apantallar, barato y flexible (conectores **RJ45** / RJ11). Cable **directo** para conectar a *switch*/*router* y **cruzado** para unir dos PCs directamente.
	- **STP** (*Shielded*): apantallado por pares y globalmente con toma a tierra (conector **RJ49**).
	- **FTP** (*Foiled*): malla metálica global sin apantallado individual (conector **RJ45**).
	- **Categorías**: Cat 1 (voz), Cat 2 (4 Mbps), Cat 3 (10 Mbps Ethernet / 4 Mbps Token Ring), Cat 4 (16 Mbps), Cat 5 (100 Mbps), Cat 6 (1 Gbps), Cat 7 (10 Gbps).
- **Cable coaxial**: conductor central, aislante dieléctrico, malla exterior y cubierta; 10–100 Mbps, 80–400 MHz, conector **BNC** (TV, telefonía, LAN clásicas).
- **Fibra óptica**: transmite pulsos de luz (fuentes **láser** o **LED**) mediante reflexión interna; inmune a interferencias electromagnéticas, mínima atenuación y gran alcance ($10^{14}$–$10^{15}$ Hz).
	- **Monomodo** (5–8 $\mu$m, viaje axial, sin dispersión): más rápida, usada en **WAN**.
	- **Multimodo** (30–50 $\mu$m, rebotes internos): más económica, usada en **LAN**.
	- Conectores: **FC, ST, SC, E2000** y ortoclip.

---
# Direccionamiento IPv4 y máscaras de subred

En **[[Direccionamiento IPv4 y subredes|IPv4]]**, cada dirección consta de **32 bits** (4 octetos separados por puntos, ej. `192.168.0.25`) divididos en **identificador de red** e **identificador de *host***.

### Direccionamiento con clases (*classful*)

| Clase | Bits iniciales | Bits red / host | Rango decimal | Máscara por defecto | Uso |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **A** | `0` | 7 / 24 *(126 redes útiles)* | `0.0.0.0` – `127.255.255.255` | `255.0.0.0` (`/8`) | Redes muy grandes |
| **B** | `10` | 14 / 16 *(16.384 redes)* | `128.0.0.0` – `191.255.255.255` | `255.255.0.0` (`/16`) | Redes medianas |
| **C** | `110` | 21 / 8 *(2.097.152 redes)* | `192.0.0.0` – `223.255.255.255` | `255.255.255.0` (`/24`) | Redes pequeñas |
| **D** | `1110` | 20 / 8 | `224.0.0.0` – `239.255.255.255` | — | *Multicast* |
| **E** | `1111` | 20 / 8 | `240.0.0.0` – `255.255.255.0` | — | Experimental |

### Máscaras de red, operación AND y direcciones reservadas
- **Máscara de red**: secuencia de 32 bits con `1` en la parte de red y `0` en la de *host*. Aplicando un **AND lógico** (ver [[Puertas lógicas]]) entre la IP y la máscara se obtiene la **dirección de red** (por ejemplo, `169.167.202.2 AND 255.255.0.0 = 169.167.0.0`), permitiendo comprobar si dos *hosts* pertenecen a la misma red.
- **Direcciones reservadas**:
	- **Dirección de red**: todos los bits de *host* a `0` (ej. `200.100.100.0`).
	- **`0.0.0.0`**: equipo sin IP asignada todavía (habitual al iniciar con DHCP).
	- **Red `127.0.0.0` (`127.0.0.1`)**: dirección de ***loopback*** (devuelve el paquete al propio equipo).
	- **Bits de *host* a `1` (`255`)**: dirección de ***broadcast*** para todos los *hosts* de la red (ej. `192.165.3.255/24`; `255.255.255.255` no atraviesa *routers*).
- **Puerta de enlace predeterminada (*gateway*)**: dirección IP del *router* o *proxy* que da salida hacia otras redes e Internet.

---
# Resolución de nombres (DNS) y configuración automática (DHCP)

### Sistema de Nombres de Dominio ([[DNS]])
Diseñado por **Paul Mockapetris (1983)** como base de datos distribuida que sustituyó al archivo `hosts` manual (espacio de nombres plano) por un **espacio de nombres jerárquico** descentralizado (alternativa histórica en redes Windows locales: **NetBIOS / WINS** con protocolo NBNS).
- **Elementos clave**: *hostname*, *Domain Name* en estructura de árbol y **FQDN** (*Fully Qualified Domain Name*, máx. 255 caracteres alfanuméricos y guiones, ej. `pc1.secretaria.uab.edu`).
- **Niveles y tipos de dominios**:
	- **Primer nivel (TLD)**: **gTLD** (`.com`, `.net`, `.org`, `.info`, `.edu`, `.gov`, `.mil`, `.biz`, `.pro`…), **sTLD** patrocinados (`.aero`, `.museum`, `.travel`), **mTLD** (`.mobi`), lingüísticos (`.cat`) y **ccTLD** geográficos (`.es`, `.eu`, `.uk`).
	- **Segundo nivel (SLD)**, **IDN** (conversión de alfabetos no latinos a ASCII) y **tercer nivel** (subdominios).
	- **Delegación**: gestionada globalmente por **ICANN** (y en España por **Red.es**).
- **Funcionamiento (puerto 53)**:
	- **Consulta recursiva**: el servidor DNS consulta en cadena hacia arriba hasta el servidor autoritativo y devuelve la respuesta final al cliente.
	- **Consulta iterativa**: cada servidor devuelve la referencia del siguiente servidor DNS al que debe preguntar el servidor local hasta dar con el autoritativo.
	- **Resolución inversa**: obtiene el nombre de dominio a partir de una IP (históricamente relacionada con RARP).
- **Tipos de servidores DNS** (software más común: **BIND**, junto con bibliotecas *resolvers*): **primario (*master*)**, **secundario (*slave*, copia de solo lectura redundante)**, **caché (*hint*)** y **reenviador (*forward*)**.

### Configuración dinámica de red ([[DHCP]])
Creado en 1993 por el IETF (RFC 2131/2132 para IPv4; RFC 3315 para IPv6) sobre los puertos **UDP 67 (servidor) y 68 (cliente)**. Asigna automáticamente IP, máscara, concesión (*lease*), renovación y opcionalmente *gateway*, DNS o WINS.
- **Tres modos de asignación**: **manual/estática** (IP fija para servidores/impresoras), **automática** (IP permanente al primer acceso) y **dinámica** (alquiler temporal o *lease* con intervalos de exclusión para IPs fijas).
- **Proceso de concesión (DORA)**:
	1. **`DHCPDISCOVER`**: *broadcast* del cliente con su dirección MAC buscando servidores activos.
	2. **`DHCPOFFER`**: cada servidor responde ofertando una IP disponible y parámetros.
	3. **`DHCPREQUEST`**: el cliente elige una oferta y la confirma (el resto la retira).
	4. **`DHCPACK`**: el servidor registra y confirma la asignación (el cliente valida con `arp` que no haya duplicados).
	- Mensajes adicionales: **`DHCPNACK`** (concesión expirada o IP inválida) y **`DHCPRELEASE`** (liberación voluntaria).

---
# Servicios Web (HTTP/HTTPS), criptografía y FTP

### Protocolo [[Protocolo HTTP y HTTPS|HTTP]]
Creado en el **CERN en 1990** (RFC 1945 y RFC 2616 para HTTP/1.1) sobre el **puerto 80** bajo arquitectura **[[Modelo cliente-servidor|cliente-servidor]]** (navegador ↔ servidores como **NCSA HTTPd**, **Apache** o **IIS**).
- **Rasgos esenciales**: comunicaciones de texto de 8 bits, **unitarias** (una conexión por objeto solicitado) y **sin estado** (no recuerda conexiones previas; para mantener sesión se emplean ***cookies***, RFC 2109).
- **URL completa**: `protocolo://dominio_o_IP:puerto/recurso` (ej. `http://www.debian.org:80/index.html`).
- **Formato del mensaje**: línea de inicio + encabezados (generales, de solicitud, de respuesta y de entidad) + separador `CR-LF` + cuerpo.
- **Métodos de petición**: **GET** (obtener recurso), **HEAD** (solo cabeceras), **POST** (enviar datos), y en HTTP/1.1 **PUT**, **DELETE** y **OPTIONS**.
- **Códigos de respuesta**: **1xx** (informativos), **2xx** (éxito, ej. `200 OK`), **3xx** (redirección), **4xx** (error cliente, ej. `404 Not Found`, `405 Method Not Allowed`) y **5xx** (error servidor).
- **Tipos MIME** (IANA, RFC 2045–2049): pares `tipo/subtipo` (`text/html`, `application/pdf`, `multipart/form-data` para formularios POST) usados en `Content-Type` y negociación de contenido.

### Protocolos seguros: SSL, HTTPS, [[Criptografía y firma digital|criptografía y firma digital]]
- **SSL y HTTPS**: diseñado por Netscape (capa de sesión OSI), aporta **autenticación, integridad y confidencialidad**. Durante el ***handshake*** el cliente verifica la identidad del servidor mediante su clave pública y genera una **clave de sesión** única para cifrar la transacción (**HTTPS** = HTTP sobre SSL).
- **Cifrado simétrico vs. asimétrico**:
	- **Simétrico**: emisor y receptor comparten la **misma clave** (riesgo al transmitirla).
	- **Asimétrico**: cada usuario tiene una **clave pública** (para cifrar) y una **clave privada** (secreta, para descifrar sin viajar por la red).
- **Firma digital y certificados**:
	- La **firma electrónica** básica puede basarse en criptografía simétrica; la **firma digital** usa **criptografía asimétrica + función *hash*** (**MD5**, **SHA-1/SHA-2**): el emisor genera el resumen (*hash*) del mensaje y lo cifra con su **clave privada**; el receptor lo descifra con la **clave pública** del emisor y compara el *hash*, garantizando **autenticación, integridad y no repudio**.
	- **Autoridades Certificadoras (CA)** (FNMT-CERES, FESTE, IPSCA, VeriSign) verifican identidades y emiten certificados digitales (**B1** correo temporal, **B2** personal con DNI, **B3** acreditación presencial completa).

### Servicio de transferencia de archivos ([[FTP]])
Definido en el **RFC 959**, usa arquitectura cliente-servidor con dos puertos: **puerto 21 (control/comandos)** y **puerto 20 (datos)**.
- Admite cuentas locales o usuario genérico **`anonymous`** (con acceso restringido a su directorio), comandos `get` (descarga) y `put` (subida), y dos modos de transferencia: **ASCII** (texto plano) y **binario** (`.exe`, imágenes, audio/vídeo). Clientes gráficos habituales: **FileZilla** y **gFTP**.
- **Debilidad crítica**: transmite credenciales y datos en **texto plano** (capturables con *sniffers* como Wireshark), motivo por el cual se sustituye en entornos seguros por **SFTP** (cifrado).
