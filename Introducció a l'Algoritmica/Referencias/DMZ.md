Siglas de *Demilitarized Zone* (zona desmilitarizada o subred filtrada / *screened subnet*): subred perimetral situada entre la red interna de una organización y una red externa hostil (Internet) dentro de una arquitectura avanzada de [[Cortafuegos|cortafuegos]].

- **Función**: aloja los **equipos bastión** que ofrecen servicios públicos (web, correo, DNS) aislándolos de la red corporativa interna.
- **Doble barrera**: protegida hacia fuera por un **encaminador exterior (*access router*)** y separada de la red interna por un **encaminador interior (*choke router*)** mucho más restrictivo, evitando que comprometer un bastión dé acceso directo al interior.

*Aparece en:* [[5 Seguridad en Redes y Cortafuegos]].
