Siglas de *Direct Memory Access* (Acceso Directo a Memoria): controlador especializado capaz de tomar el control del [[Bus del sistema|bus del sistema]] para transferir bloques completos entre dispositivos de E/S y la memoria principal sin ocupar a la [[CPU y arquitectura interna|CPU]].

- **Funcionamiento**: la CPU delega la operación indicando lectura/escritura, dirección del dispositivo, dirección inicial de memoria y número de palabras; el módulo DMA ejecuta la transferencia y avisa al finalizar mediante una **interrupción**.
- Requiere una arquitectura de **bus dedicado**.

*Aparece en:* [[2 Hardware, Arquitectura de Computadores y CPD]].
