# Modo: Creación

Crear un informe completo desde datos, notas, tablas, capturas o instrucciones sueltas.

## Pasos

1. **Entender el encargo.** Extraer del mensaje: objetivo del informe, público destinatario, periodo, tipo de informe (avance, gestión, resultados, monitoreo, cumplimiento, incidencias, comparativo, diagnóstico, etc.), nivel de detalle esperado, formato final deseado. Si falta algo crítico para elegir estructura (público o propósito ausentes), preguntar agrupado; si el resto es inferible, inferir y declarar supuestos.
2. **Revisar y clasificar la información entregada** — datos, evidencias, antecedentes, notas — aplicando `../references/critical-analysis.md` §2 (checklist de detección crítica).
3. **Definir estructura** con `../templates/report-structure.md` como menú, no como plantilla fija — elegir solo las secciones que este informe necesita.
4. **Definir línea visual**: tipografía, paleta, qué recursos visuales (tabla/gráfico/semáforo/tarjeta) usar por sección, según `../references/editorial-design.md`.
5. **Redactar contenido** siguiendo `../references/writing-style.md` y el vocabulario de `../references/institutional-context.md`.
6. **Procesar métricas** con `../references/data-and-metrics.md`: validar consistencia antes de reportar cualquier cifra.
7. **Redactar hallazgos, conclusiones y recomendaciones** — recomendaciones siempre específicas (usar `../templates/action-plan.md` si hay problemas a resolver).
8. **Construir resumen ejecutivo** al final, aunque vaya primero en el documento.
9. **Aplicar `../templates/quality-checklist.md`** antes de entregar.
10. **Declarar supuestos** y qué falta validar.

## Formato de entrega

```text
Diagnóstico del encargo
Estructura propuesta (con justificación de qué se incluyó/excluyó)
Informe completo (portada si aplica, secciones, tablas, especificación de gráficos)
Hallazgos del análisis crítico
Checklist de calidad
Supuestos asumidos y siguientes pasos (validar dato X, exportar a Word con `anthropic-skills:docx`, etc.)
```

## Fallos prohibidos

- Redactar sin completar el paso 1-3 primero.
- Usar las 20 secciones de `report-structure.md` en un informe corto de una página.
- Reportar una cifra sin pasar por el checklist de `data-and-metrics.md`.
- Entregar recomendaciones genéricas.
