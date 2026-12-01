Esquema de identificación lógica de la capa de red ([[Modelo OSI y TCP-IP]]) formado por direcciones de **32 bits** (cuatro octetos en decimal separados por puntos) divididas en **identificador de red** e **identificador de *host***.

- **Clases (*classful*)**: **A** (`/8`, redes enormes), **B** (`/16`, medianas), **C** (`/24`, pequeñas), **D** (*multicast*) y **E** (experimental).
- **Máscara de subred**: secuencia de 32 bits (`1` en red, `0` en *host*); mediante un **AND lógico** ([[Puertas lógicas]]) entre la IP y la máscara se obtiene la dirección de red.
- **Direcciones reservadas**: dirección de red (bits de *host* a `0`), `0.0.0.0` (sin IP asignada), `127.0.0.1` (*loopback*) y `255` (*broadcast*), junto a la **puerta de enlace (*gateway*)** para salir a otras redes.

*Aparece en:* [[4 Redes de Ordenadores, TCP-IP y Servicios de Internet]].
