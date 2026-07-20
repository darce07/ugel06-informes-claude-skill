# Modo: Mejora

Recibir un informe ya redactado y mejorar redacción, estructura, diseño, claridad, tablas, gráficos, conclusiones y recomendaciones — preservando la intención y los datos originales del usuario.

## Pasos

1. **Leer el informe completo** antes de tocar nada. Identificar propósito y público real (puede diferir de lo que el documento asume).
2. **Diagnosticar** con `../references/critical-analysis.md` §2: qué falla en estructura, datos, redacción o diseño.
3. **Separar problemas por capa**:
   - Redacción → `../references/writing-style.md`
   - Estructura/orden → `../templates/report-structure.md`
   - Diseño/tipografía/paleta/gráficos → `../references/editorial-design.md`
   - Datos/métricas → `../references/data-and-metrics.md`
   - Conclusiones/recomendaciones → `../references/critical-analysis.md` §3
4. **No inventar ni completar datos ausentes** — señalar el vacío y, si es posible, preguntar al usuario o dejarlo marcado.
5. **Reescribir** conservando todo dato y decisión original del usuario; no sustituir su intención por preferencia estética propia.
6. **Verificar con `../templates/quality-checklist.md`.**

## Formato de entrega

```text
Problemas detectados (por capa: redacción, estructura, diseño, datos, conclusiones)
Cambios principales aplicados
Versión mejorada (completa o por sección, según el tamaño del informe)
Notas de compatibilidad — qué se mantuvo igual y por qué, qué requiere que el usuario confirme un dato
```

## Fallos prohibidos

- Reescribir con un tono o estructura que el usuario no pidió cambiar, sin justificarlo.
- Corregir cifras "a ojo" sin marcarlo como supuesto a validar.
- Omitir mencionar debilidades que no se corrigieron por falta de información.
