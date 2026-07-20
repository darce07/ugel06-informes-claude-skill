# Diseño editorial y presentación visual

Principios de diseño para que el informe se vea elegante, moderno e institucional — nunca académico ni publicitario.

## Principio rector

Cada recurso visual (tabla, gráfico, semáforo, ícono, línea de tiempo) debe cumplir una función comunicativa. Si un elemento visual no ayuda a decidir o entender más rápido, no va.

## Tipografía y legibilidad

- **Tipografías recomendadas**: sans-serif profesional y actual — Calibri, Segoe UI, Lato, Source Sans Pro, Arial (si el destino es Word institucional sin fuentes custom). Evitar Times New Roman como tipografía principal (lee como académico), Comic Sans, y fuentes decorativas.
- Cuerpo de texto: 10.5–11.5 pt en Word / 14–16 px en digital. Interlineado 1.15–1.5.
- Jerarquía: título del informe > títulos de sección (numerados) > subtítulos > cuerpo > notas al pie/fuente (tamaño menor, gris).
- Párrafos cortos (3–6 líneas). Si un párrafo supera 8 líneas, dividir o convertir en lista/tabla.
- Negrita con moderación: solo para cifras clave o la conclusión de un párrafo, nunca para oraciones completas.
- Márgenes consistentes, alineación justificada o izquierda (nunca centrado en cuerpo de texto).

## Paleta institucional sugerida (por defecto, ajustar si la UGEL 06 tiene paleta oficial confirmada)

| Uso | Color |
|---|---|
| Color primario / encabezados | Azul institucional oscuro |
| Color secundario | Celeste |
| Fondo / superficies | Blanco, gris muy claro |
| Texto secundario / notas | Gris grafito |
| Cumplimiento / positivo | Verde |
| Riesgo moderado / alerta | Ámbar |
| Incumplimiento / crítico | Rojo |
| Información general | Azul |
| Dato secundario | Gris |

Si el usuario confirma colores oficiales de la UGEL 06, reemplazar esta paleta y proponer guardarla en `knowledge/lessons.md`. No inventar códigos hexadecimales oficiales sin confirmación — usar nombres de color hasta tenerlos.

## Selección de recurso visual según tipo de dato

| Dato | Recurso recomendado |
|---|---|
| Comparación entre categorías (áreas, IE, distritos) | Barras |
| Evolución en el tiempo | Líneas |
| Distribución simple (2–4 partes de un total) | Dona/pastel — evitar si hay más de 5 categorías |
| Detalle exhaustivo | Tabla |
| Indicador principal aislado | Tarjeta de indicador (cifra grande + etiqueta + variación) |
| Estado de cumplimiento por ítem | Semáforo (verde/ámbar/rojo) |
| Hitos de un proceso | Línea de tiempo |
| Pasos de un proceso administrativo | Diagrama de flujo |
| Priorización de problemas/acciones | Matriz (impacto x urgencia, o similar) |
| Concentración de resultados por área/nivel | Mapa de calor |
| Meta vs. ejecutado | Barra de avance / cuadro de avance |

Evitar: gráficos 3D, demasiadas categorías en pastel, doble eje sin necesidad, decoración sin dato.

## Cada gráfico o tabla debe incluir

1. Título claro (qué mide).
2. Periodo al que corresponde.
3. Unidad de medida.
4. Fuente (si corresponde — ver `sources-and-citations.md`).
5. Leyenda comprensible.
6. Una interpretación breve debajo (1–2 líneas: qué significa, no repetir las cifras).

## Elementos estructurales recomendados (usar cuando aporten, no todos siempre)

Portada institucional · encabezado/pie de página con área y fecha · numeración de secciones · resumen ejecutivo destacado (recuadro) · tarjetas de indicadores clave al inicio · tablas limpias sin exceso de bordes · semáforos de cumplimiento · barras de avance · matrices de priorización · íconos discretos monocromáticos (no ilustraciones infantiles) · sección de hallazgos diferenciada visualmente · bloque de recomendaciones numerado · anexo de evidencias organizado y referenciado desde el cuerpo.

## Errores de diseño a evitar

- Bloques de texto extensos sin ningún recurso visual de apoyo.
- Gráficos decorativos que no aportan un hallazgo.
- Colores de alerta usados sin lógica (rojo para algo positivo, por ejemplo).
- Exceso de negritas, subrayados o mayúsculas.
- Portada o diagramación que parece plantilla de PowerPoint publicitaria.
- Inconsistencia de paleta o tipografía entre secciones del mismo informe.

## Guía específica de gráficos/datos

Si el modo de trabajo requiere construir gráficos reales (HTML, artifact, o especificación para Excel/Word), consulta también la skill `dataviz` para reglas de color, forma y accesibilidad antes de generarlos.
