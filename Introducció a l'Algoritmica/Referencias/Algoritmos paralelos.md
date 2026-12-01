[[Algoritmo|Algoritmos]] diseñados para dividirse en partes ejecutables **simultáneamente** en múltiples unidades de procesamiento (frente a los algoritmos secuenciales), acelerando grandes tareas de cálculo (ej. números primos o cálculo de $\pi$).

- **Limitaciones**: existen problemas inherentemente secuenciales (método de Newton, tres cuerpos) y toda tarea paralela conserva una fracción secuencial que impone un **punto de saturación**.
- **Comunicación y subclase**: operan mediante **memoria compartida** (con cerrojos/*locks*) o **paso de mensajes** por canales; en entornos en red (*clusters*) dan lugar a los **algoritmos distribuidos**.

*Aparece en:* [[8 Técnicas para el Diseño de Algoritmos]].
