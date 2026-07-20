# Plantilla: Matriz de hallazgos

Para informes con varios hallazgos (auditorías, diagnósticos, monitoreos amplios) — evita que los hallazgos queden dispersos en prosa.

| N.º | Hallazgo | Evidencia/fuente | Tipo (avance / problema / riesgo / oportunidad) | Área afectada | Relevancia (Alta/Media/Baja) | Recomendación asociada |
|---|---|---|---|---|---|---|
| 1 | {{hallazgo redactado como afirmación verificable}} | {{documento, dato o captura que lo sustenta}} | {{tipo}} | {{área/IE/proceso}} | {{relevancia}} | {{referencia a fila de `action-plan.md` si corresponde}} |

## Reglas

- Un hallazgo por fila; no mezclar dos observaciones distintas en una misma fila.
- Todo hallazgo de tipo "problema" o "riesgo" debe tener una recomendación asociada en `action-plan.md`, o quedar explícitamente marcado como pendiente de análisis.
- Ordenar por relevancia descendente al presentar.
