Técnica de autenticación ante un [[Cortafuegos|cortafuegos]] (introducida en 2003) en la que todos los puertos permanecen completamente cerrados por defecto hasta recibir una **secuencia secreta de intentos de conexión** (por ejemplo, paquetes TCP `SYN`) que sirve como clave para abrir temporalmente el servicio protegido.

- **SPA (*Single Packet Authorization*)**: evolución que envía la autenticación cifrada dentro de un **único paquete**.
- Refuerza la **defensa en profundidad (*defense in depth*)** y reduce la exposición frente a vulnerabilidades de día cero (*zero-day*).

*Aparece en:* [[5 Seguridad en Redes y Cortafuegos]].
