# Principios de seguridad informática y sistemas cortafuegos

La seguridad en redes parte de máximas clásicas formuladas por **Cheswick, Bellovin y Rubin** (*Firewalls and Internet Security*):
- *«La seguridad absoluta no existe»* y *«una cadena es tan fuerte como su eslabón más débil»*.
- **Defensa en capas** (*defense in depth*) y **principio de mínimo privilegio** (no otorgar a ningún usuario o programa más permisos de los estrictamente necesarios).
- Rechazo a la «seguridad por oscuridad», prioridad a la simplicidad, integración de la seguridad desde el diseño y equilibrio entre seguridad, coste económico y comodidad.

### ¿Qué es un cortafuegos (*firewall* / *tallafocs*)?
Un **[[Cortafuegos|cortafuegos]]** es un componente de *hardware* o *software* (nacido a finales de los 80 en DEC y AT&T; primer producto comercial DEC SEAL en 1991) que actúa como **barrera entre una red interna confiable y un entorno externo hostil** (como Internet), controlando el tráfico de entrada y salida para hacer cumplir la **política de seguridad** (declaración de lo permitido y lo prohibido).

- **Tres requisitos esenciales de despliegue**:
	1. Todo el tráfico entrante y saliente debe atravesar obligatoriamente el cortafuegos.
	2. Solo puede cruzar el tráfico expresamente autorizado por la política de seguridad.
	3. El propio cortafuegos debe estar fuertemente protegido frente a ataques e intrusiones.
- **Equipos bastión**: máquinas altamente reforzadas y continuamente expuestas a ataques que ofrecen servicios públicos (web, correo, DNS) o funciones críticas de red/filtrado.
- **Limitaciones**: un cortafuegos no es una solución única ni infalible; protege mal frente a **atacantes internos**, virus en el SO o **vulnerabilidades de día cero (*zero-day*)**.

---
# Tipos de cortafuegos (tres generaciones)

Las tecnologías de cortafuegos se diferencian principalmente por la capa del [[Modelo OSI y TCP-IP|modelo OSI / TCP-IP]] en la que inspeccionan el tráfico (los equipos modernos combinan varias capas mediante ***stateful multi-layer inspection***):

### 1. Encaminadores con filtrado de paquetes (1.ª generación — Capa de red)
Un *router* compara cada paquete secuencialmente contra una lista de reglas examinando cabeceras IP, TCP y UDP (direcciones origen/destino, protocolo, *flags*, puertos y tamaño) hasta hallar la primera coincidencia. Si no coincide ninguna regla, aplica la **política por defecto**:
- **Política de denegación por defecto** (principio ***fail-safe*** o seguridad ante fallos): bloquea todo salvo lo expresamente autorizado; más costosa de administrar pero mucho más segura.
- **Política de aceptación por defecto**: permite todo salvo lo prohibido; más cómoda pero expuesta a nuevos ataques.

### 2. Pasarelas a nivel de circuito (2.ª generación — Capa de transporte)
Actúan como retransmisores (*relays*) en la **capa 4 (transporte)** estableciendo conexiones independientes con cada extremo. Retienen paquetes hasta evaluar el estado de la conexión (**inspección con estado o *stateful packet inspection***), sin analizar el contenido de capa de aplicación. Son más seguras que los filtros simples y más eficientes que los *proxies* de aplicación.

### 3. Pasarelas a nivel de aplicación / Servidores *proxy* (3.ª generación — Capa de aplicación)
Actúan como intermediarios (*proxy*) en la **capa 7** realizando **inspección profunda de paquetes (*deep packet inspection*)** y separando por completo la red interna de la externa.
- **Ventajas**: permiten **autenticación de usuarios**, habilitan exclusivamente servicios con *proxy* activo (ej. solo HTTP y DNS) y filtran **subcomandos de protocolo** (por ejemplo, bloquear la orden `PUT` en [[FTP]] permitiendo el resto).
- **Inconvenientes**: requieren configurar un *proxy* distinto por cada servicio y penalizan notablemente el rendimiento bajo alta carga (mitigable mediante ***proxy cache***). En la práctica suelen combinarse con encaminadores de filtrado de paquetes.

---
# Arquitecturas de cortafuegos

### Arquitecturas de un solo punto (*single-box*)
Separan la red interna de la externa mediante un único dispositivo: son sencillas y económicas de administrar, pero constituyen un **punto único de fallo** (si se compromete, toda la red interior queda expuesta).
- ***Screening router***: un único encaminador con filtrado de paquetes; solución económica y rápida cuando los equipos internos ya están bien protegidos.
- **Cortafuegos *dual-homed***: equipo con al menos **dos interfaces de red** que desactiva el encaminamiento directo y obliga a que toda comunicación pase por un servidor intermediario (*proxy*); mayor control pero menor rendimiento con tráfico elevado.

### Arquitecturas con redes perimetrales ([[DMZ]] / *screened subnet*)
Introducen una subred intermedia —denominada **[[DMZ|zona desmilitarizada (DMZ)]]**— entre la red externa y la interna, donde se alojan los **equipos bastión** con servicios públicos. Así, aunque un atacante comprometa un servidor en la DMZ, un segundo cortafuegos protege todavía la red interna:
1. **Encaminador exterior (*access router*)**: protege la DMZ y la red interna desde Internet (reglas menos restrictivas, a veces gestionado por el ISP).
2. **Encaminador interior (*choke router*)**: realiza el filtrado más estricto entre la red interna, la DMZ y el exterior (limitando al máximo el tráfico desde los bastiones hacia la red corporativa y separando el acceso administrativo interno del público).

---
# Más allá del filtrado de paquetes: VPN y *Port Knocking*

### Redes Privadas Virtuales ([[VPN]]) y túneles
Cuando existen cortafuegos muy restrictivos y es necesario unir dos sedes o conectar trabajadores remotos de forma segura a través de una red pública hostil (Internet), se emplean **túneles cifrados** (encapsulando un protocolo dentro de otro en origen y desencapsulándolo en destino).
- Una **[[VPN]] (*Virtual Private Network*)** combina cifrado y autenticación mediante protocolos como **IPSec**, **SSL/TLS** o **L2TP** (*Layer 2 Tunneling Protocol*), haciendo que los extremos operen como si estuvieran unidos físicamente en una misma red privada.

### *Port Knocking* y *Single Packet Authorization* (SPA)
Aparecido en 2003, el ***[[Port knocking|port knocking]]*** es un mecanismo de autenticación ante un cortafuegos que mantiene **todos los puertos cerrados por defecto**:
- El cliente envía una **secuencia secreta de intentos de conexión** (por ejemplo, paquetes TCP `SYN`) a determinados puertos; solo si la secuencia coincide con la clave compartida, el cortafuegos (como *Netfilter/iptables*) abre temporalmente el puerto del servicio protegido.
- **SPA (*Single Packet Authorization*)**: variante avanzada que sustituye la secuencia múltiple por un **único paquete cifrado** con las credenciales de autenticación.
- Ambas técnicas refuerzan el principio de **defensa en profundidad (*defense in depth*)**, reduciendo la exposición frente a vulnerabilidades *zero-day*.
