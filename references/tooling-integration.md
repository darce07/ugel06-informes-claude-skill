# Integración con otras skills y herramientas

Esta skill produce contenido, estructura y especificación de diseño de informes. Para materializar el archivo final o procesar insumos, se apoya en skills especializadas ya instaladas — no reimplementa esas capacidades.

| Necesidad | Skill/herramienta a usar | Cómo se integra |
|---|---|---|
| Generar el informe como archivo Word (.docx) editable | `anthropic-skills:docx` | Esta skill entrega el contenido ya estructurado (títulos, tablas, texto) listo para pasar a esa skill, con instrucciones de diseño (tipografía, paleta) de `editorial-design.md`. |
| Exportar a PDF | `anthropic-skills:pdf` | Se usa después de tener el .docx o el HTML final; esta skill no genera el PDF directamente. |
| Analizar hojas de cálculo con los datos fuente | `anthropic-skills:xlsx` | Cuando el usuario entrega datos en Excel/CSV, usar esa skill para leer/limpiar antes de aplicar `data-and-metrics.md`. |
| Construir gráficos (imagen, HTML, Chart.js) | `dataviz` (y `slides`/`design-system` si el entregable es una presentación) | Consultar sus reglas de color y forma antes de generar cualquier gráfico; esta skill decide QUÉ graficar, `dataviz` decide CÓMO se ve bien. |
| Revisión ortográfica y de estilo final | Revisión manual con `writing-style.md`; si existe una skill dedicada de corrección, usarla como pasada final. | — |
| Naturalizar redacción (quitar "olor a IA") | `humanizer:humanizer` | Pasada final sobre el borrador ya construido, no sustituye la redacción institucional de `writing-style.md`. |
| Procesar imágenes/capturas de evidencia | Herramientas de imagen disponibles en el entorno | Cada evidencia se numera, titula y describe según `templates/annex-index.md` antes de insertarse. |
| Diagramación de una presentación derivada del informe | `slides` o `design-system` | Usar el modo `presentation` de `workflows/presentation.md` para adaptar contenido antes de pasarlo a esas skills. |

## Regla de integración

Esta skill nunca asume que otra skill ya hizo su parte — si el usuario pide "el Word final", primero se construye el contenido completo con esta skill y luego se invoca explícitamente la skill de generación de documentos correspondiente. No prometer un archivo binario si no se va a generar en el mismo turno.
