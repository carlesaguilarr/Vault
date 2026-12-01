Siglas de *Dynamic Host Configuration Protocol* (IETF, 1993; RFC 2131/2132 y RFC 3315): servicio [[Modelo cliente-servidor|cliente-servidor]] sobre los puertos **UDP 67 (servidor) y 68 (cliente)** que asigna automáticamente parámetros de red (IP, máscara, concesión/*lease*, puerta de enlace y [[DNS]]).

- **Modos de asignación**: **manual/estática**, **automática** y **dinámica** (temporal por alquiler, respetando intervalos de exclusión para servidores fijos).
- **Proceso DORA**: `DHCPDISCOVER` (*broadcast* del cliente) → `DHCPOFFER` (oferta del servidor) → `DHCPREQUEST` (selección del cliente) → `DHCPACK` (confirmación final), complementado con `DHCPNACK` y `DHCPRELEASE`.

*Aparece en:* [[3 Sistemas Operativos, Licencias y Arranque]], [[4 Redes de Ordenadores, TCP-IP y Servicios de Internet]].
