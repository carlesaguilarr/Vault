Técnica de diseño de [[Algoritmo|algoritmos]] (*greedy*, también llamados *miopes* o *glotones*) que construye la solución paso a paso eligiendo en cada etapa la mejor opción local disponible sin volver atrás ni reconsiderar decisiones anteriores.

- **Fortaleza y límite**: destacan por su gran rapidez cuando el espacio de búsqueda es enorme, pero **no garantizan el óptimo global** (ej. al devolver cambio de `8` con monedas `{1, 4, 6}`, el algoritmo voraz elige 3 monedas `6+1+1` frente al óptimo `4+4`).
- **Problemas representativos**: devolución de cambio, árbol de extensión mínima (**Kruskal**), Problema del Agente Viajante (PAV) y paradas en ruta.

*Aparece en:* [[8 Técnicas para el Diseño de Algoritmos]].
