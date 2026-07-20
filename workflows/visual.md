# Modo: Diseño visual

Foco exclusivo en diagramación, estructura editorial, tipografía, paleta, tablas, gráficos y distribución del contenido — el texto ya existe o se toca lo mínimo.

## Pasos

1. Leer el informe/contenido a diagramar.
2. Aplicar íntegro `../references/editorial-design.md`: tipografía, paleta, jerarquía, elementos estructurales.
3. Revisar cada tabla y gráfico existente contra la tabla "Selección de recurso visual según tipo de dato" — reemplazar los que no correspondan al tipo de dato.
4. Especificar, sección por sección, qué recurso visual usar y por qué (no solo "poner un gráfico aquí").
5. Si el destino final es Word/PDF, dejar instrucciones de diseño explícitas y accionables (fuente, tamaño, color, estructura de tabla) para pasar a `anthropic-skills:docx`/`anthropic-skills:pdf` (ver `../references/tooling-integration.md`).

## Formato de entrega

```text
Diagnóstico visual del informe actual
Línea visual propuesta (tipografía, paleta, jerarquía)
Especificación por sección (qué recurso visual, con qué datos, y por qué)
Instrucciones de diseño listas para exportación
```

## Fallos prohibidos

- Añadir recursos visuales decorativos que no correspondan a un dato real.
- Cambiar el contenido textual sustancialmente (eso es modo Mejora).
- Prometer un archivo Word/PDF terminado sin haber invocado la skill correspondiente.
