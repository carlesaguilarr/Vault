Siglas de *File Transfer Protocol* (RFC 959): protocolo estándar [[Modelo cliente-servidor|cliente-servidor]] para transferir archivos entre máquinas remotas usando el **puerto 21** para órdenes de control y el **puerto 20** para datos.

- **Funcionamiento**: admite cuentas locales o usuario **`anonymous`**, comandos básicos `get` (descarga) y `put` (subida) y dos modos de transferencia: **ASCII** (texto plano) y **binario** (ejecutables, imágenes, multimedia).
- **Seguridad**: transmite contraseñas y archivos en **texto plano** (vulnerables a *sniffers* como Wireshark); por ello en entornos seguros se sustituye por **SFTP** o se filtra mediante pasarelas de aplicación ([[Cortafuegos]]).

*Aparece en:* [[4 Redes de Ordenadores, TCP-IP y Servicios de Internet]], [[5 Seguridad en Redes y Cortafuegos]].
