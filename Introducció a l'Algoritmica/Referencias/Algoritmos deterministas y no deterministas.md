Clasificación de los [[Algoritmo|algoritmos]] según la previsibilidad de su secuencia de estados y resultados ante una misma entrada.

- **Determinista**: calcula una función matemática; ante la misma entrada siempre recorre idéntica secuencia de estados (en una **máquina de estados**) y devuelve la misma salida.
- **No determinista**: su comportamiento puede variar por **estado externo** (temporizadores, variables globales, azar, E/S), **concurrencia** en procesadores *multicore* (condiciones de carrera e interbloqueos) o fallos *hardware*.
- En ámbitos como los tests de primalidad o la [[Criptografía y firma digital|criptografía]] (generación segura de claves), los enfoques deterministas puros resultan lentos o peligrosamente predecibles (ver [[Algoritmos probabilísticos]]).

*Aparece en:* [[8 Técnicas para el Diseño de Algoritmos]].
