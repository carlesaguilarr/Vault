Técnica de búsqueda exhaustiva y sistemática (*vuelta atrás* o ensayo y error) para problemas resolubles por etapas (especialmente de optimización) que explora en profundidad un **árbol de expansión implícito** garantizando hallar solución si existe.

- **Mecánica**: construye soluciones parciales verificando en cada paso con `factible` y `solución`; al llegar a un **nodo fracaso** (sin salida), **retrocede** retirando la última decisión para explorar otras ramas. Su riesgo principal es el crecimiento exponencial.
- **Problemas clásicos**: **las 8 ($n$) reinas**, el salto del caballo, el problema de la mochila, recorridos del rey de ajedrez y las parejas estables.

*Aparece en:* [[8 Técnicas para el Diseño de Algoritmos]].
