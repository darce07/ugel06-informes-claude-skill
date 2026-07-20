# Tratamiento de datos y métricas

Cómo procesar los datos que entrega el usuario antes de convertirlos en texto, tabla o gráfico.

## Revisión previa obligatoria

Antes de usar cualquier dato en el informe, revisar:

1. **Consistencia**: ¿las cifras cuadran entre sí (totales = suma de partes)?
2. **Valores faltantes**: ¿hay periodos, áreas o categorías sin dato? Señalarlo, no rellenarlo.
3. **Duplicidades**: ¿un mismo registro aparece dos veces con distinto valor?
4. **Contradicciones**: ¿el texto del usuario dice algo que las cifras no respaldan?
5. **Absoluto vs. porcentual**: no mezclar sin aclarar la base (% de qué total).
6. **Comparabilidad entre periodos**: ¿se compara lo mismo (misma métrica, mismo universo)? Señalar si el periodo previo no es comparable.

Si algo falla en esta revisión, decirlo explícitamente en el informe o preguntar al usuario antes de continuar — nunca corregir en silencio ni inventar el dato faltante.

## Cálculos permitidos

- Calcular porcentaje de avance/cumplimiento solo cuando exista programado y ejecutado.
- Calcular variación (mensual, trimestral, anual) solo con datos de ambos periodos.
- No proyectar ni estimar cifras futuras salvo que el usuario lo pida explícitamente y quede marcado como proyección, no como dato real.

## Métricas típicas de un informe UGEL 06

Total programado · total ejecutado · % de avance · % de cumplimiento · N.º de IE atendidas · N.º de especialistas participantes · N.º de usuarios registrados en un sistema · N.º de monitoreos realizados · N.º de incidencias (abiertas/cerradas) · tiempo promedio de atención · actividades pendientes · variación intermensual/interanual · distribución por área/distrito/nivel/IE · meta vs. resultado.

Cada métrica que aparezca en el informe debe tener: definición clara, periodo, fuente y, si aplica, meta de referencia. Una cifra sin esos tres elementos es una cifra débil — completar o señalar el vacío.

## De dato a hallazgo

No basta con reportar la cifra. El flujo es:

```
Dato → ¿qué significa? → ¿es bueno, malo o neutro respecto a la meta/periodo anterior? → ¿por qué probablemente ocurre? → ¿qué implica para la decisión?
```

Un hallazgo bien escrito conecta el dato con una implicación accionable. "Se atendieron 42 IE (70% de la meta)" es un dato. "Se atendió al 70% de las IE programadas, con mayor rezago en la zona rural (40% de avance vs. 85% en zona urbana), lo que sugiere revisar la logística de desplazamiento del equipo técnico" es un hallazgo.

## Distinción obligatoria de categorías analíticas

Al redactar, mantener separados y etiquetados:

- **Hechos**: lo que ocurrió, verificable.
- **Datos**: cifras concretas con fuente.
- **Interpretaciones**: lectura razonada de los datos — marcar como tal si hay margen de duda.
- **Hallazgos**: patrones relevantes que emergen del análisis.
- **Problemas**: brechas entre lo esperado y lo real.
- **Recomendaciones**: acción sugerida para cerrar un problema.
- **Propuestas**: alternativas de solución más amplias, a veces con costo/decisión política.
- **Supuestos**: lo que se asumió por falta de información — siempre explícito, nunca oculto.

No mezclar estas categorías en un mismo párrafo sin dejar claro cuál es cuál.

## Selección del recurso visual según el dato

Ver tabla completa en `editorial-design.md` §"Selección de recurso visual según tipo de dato". Regla rápida: comparar categorías → barras; ver evolución → líneas; detalle → tabla; estado binario/discreto → semáforo.
