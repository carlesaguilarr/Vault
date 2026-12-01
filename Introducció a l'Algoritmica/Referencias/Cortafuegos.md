Componente de *hardware* o *software* (*firewall* / *tallafocs*) que actúa como barrera entre una red interna confiable y una externa hostil (Internet), filtrando el tráfico de entrada y salida para hacer cumplir la **política de seguridad**.

- **Tres generaciones según capa [[Modelo OSI y TCP-IP|OSI]]**: (1) **encaminadores con filtrado de paquetes** (cabeceras IP/TCP/UDP; política *fail-safe* de denegación por defecto), (2) **pasarelas de circuito** (*stateful packet inspection* en capa 4) y (3) **pasarelas de aplicación / *proxy*** (*deep packet inspection*, autenticación y filtrado de subcomandos en capa 7).
- **Arquitecturas y refuerzos**: configuraciones *single-box* (*screening router*, *dual-homed*) o perimetrales con **[[DMZ]]** y equipos bastión, complementables con [[VPN]] y [[Port knocking]].

*Aparece en:* [[5 Seguridad en Redes y Cortafuegos]].
