# Bitácora de uso de IA

La evaluación exige **justificar el uso, modificación o descarte** del código y las recomendaciones de IA.
Registrar aquí cada sugerencia relevante; sirve como evidencia para el informe y la defensa individual.

**Decisión:** Aceptada / Modificada / Descartada

| Fecha | Integrante | Herramienta | Qué se pidió / sugirió | Decisión | Justificación técnica |
|---|---|---|---|---|---|
| 2026-12-15 | Rafael | Claude Code | Estructura del repositorio en capas (modelos / datos / servicios / ui) y uso de SQLite + bcrypt | Aceptada | Separar capas facilita dividir el trabajo y probar cada parte; SQLite viene en la librería estándar; bcrypt es librería oficial de PyPI para hash de contraseñas con sal |
| 2026-12-15 | Muñoz | Claude Code | Relación paquete–destino: en Python el paquete guarda una lista de objetos `Destino`; en la BD se usa la tabla intermedia `paquete_destino` (id_paquete, id_destino) con claves foráneas | Aceptada | Es una relación muchos a muchos: una columna no puede guardar varios destinos. Con objetos, el modelo calcula el costo sin hacer SQL (respeta las capas); las claves foráneas impiden borrar un destino usado en un paquete |
| 2026-12-15 | Muñoz | Claude Code | Guardar los costos como `int` en pesos chilenos en lugar de `float` | Aceptada | `float` tiene errores de redondeo con dinero (0.1 + 0.2 = 0.30000000000000004); el peso chileno no usa decimales |
| 2026-12-15 | Muñoz | Claude Code | Costo total del paquete: suma simple de los costos de sus destinos o costo por día multiplicado por la duración | Aceptada: suma simple | Cumple el requerimiento "calcular costos en base a destinos seleccionados" y es más simple de implementar, probar y explicar |
