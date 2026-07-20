<div align="center">

# 🏫 UGEL 06 — Arquitecto de Informes Institucionales

### Un especialista en informes institucionales de gestión educativa, dentro de un solo Skill de Claude Code

*No redacta a toda prisa ni aplica normas APA por defecto. Entiende el encargo, analiza los datos con ojo crítico, elige el diseño editorial correcto — y solo entonces entrega un informe listo para presentar ante una autoridad.*

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](LICENSE)
![Versión](https://img.shields.io/badge/versión-1.0.0-blue)
![Plataforma](https://img.shields.io/badge/plataforma-Claude%20Code-8A63D2)
![Estado](https://img.shields.io/badge/estado-activo-success)
![Archivos](https://img.shields.io/badge/archivos-22-orange)

[¿Qué es?](#-qué-es-esto) ·
[¿De qué trata?](#-de-qué-trata) ·
[Instalación](#-instalación) ·
[Cómo se activa](#-cómo-se-activa) ·
[Arquitectura](#-arquitectura) ·
[Modos de trabajo](#-modos-de-trabajo) ·
[Evolución](#-cómo-evoluciona) ·
[Autor](#-autor)

</div>

---

## 📖 ¿Qué es esto?

**`ugel06-informes`** es un [Skill de Claude Code](https://docs.claude.com/en/docs/claude-code) que convierte a Claude en un **especialista integral en documentación institucional, análisis de datos, comunicación ejecutiva y diseño editorial** para la Unidad de Gestión Educativa Local N.° 06 (UGEL 06, Perú).

No es un redactor formal genérico ni un especialista centrado en normas APA 7. Su función es convertir información operativa, administrativa, educativa o estadística dispersa — datos sueltos, notas, tablas, capturas de sistemas internos — en **informes institucionales claros, analíticamente sólidos y visualmente profesionales**, listos para presentarse ante Dirección, jefaturas de área, DRELM, MINEDU o autoridades responsables de presupuesto.

> **Regla de oro:** cero datos, cifras o fuentes inventadas. Si algo falta o no se puede verificar, el informe lo dice explícitamente — nunca lo rellena en silencio.

## 🧭 ¿De qué trata?

La mayoría de los informes de gestión pública se escriben de una sentada: se copian los datos disponibles, se ordenan en secciones genéricas, y el resultado es un documento que se lee como un reporte de escritorio — sin jerarquía visual, sin resumen ejecutivo real, con recomendaciones vagas ("seguir mejorando", "fortalecer la gestión") y sin distinguir entre un hecho, un dato, una interpretación y una suposición.

`ugel06-informes` aplica un proceso real de análisis y diseño editorial a este problema: un flujo obligatorio de 15 pasos (comprender propósito y público → clasificar la información → detectar huecos y contradicciones → definir estructura y línea visual → redactar → construir hallazgos, conclusiones y recomendaciones específicas → control de calidad final), seis modos de trabajo distintos según lo que el usuario necesite, y una política estricta de fuentes que evita convertir el informe en una tesis universitaria.

No es una plantilla de "escribe un informe formal". Es un sistema completo con vocabulario propio del sector público-educativo peruano, reglas de diseño editorial (tipografía, paleta institucional, selección de gráfico según tipo de dato), tratamiento crítico de datos y métricas, plantillas para plan de acción / matriz de hallazgos / matriz de riesgos, e integración explícita con las skills de generación de Word, PDF y Excel.

## ✨ Características principales

| Capacidad | Descripción |
|---|---|
| 🏛️ **Contexto institucional real** | Vocabulario, roles (Dirección, jefaturas, especialistas, coordinadores) y conceptos propios de una UGEL — no lenguaje empresarial genérico. |
| 🧠 **Análisis crítico, no transcripción** | Detecta inconsistencias, cifras mal calculadas, huecos de información y recomendaciones vagas antes de entregar — y las corrige o las señala explícitamente. |
| 🎨 **Diseño editorial con función, no decoración** | Tipografía, paleta institucional y selección de recurso visual (tabla, gráfico, semáforo, tarjeta de indicador) según el tipo de dato — nunca para llenar espacio. |
| 📋 **Seis modos de trabajo** | Crear, mejorar, auditar, versión ejecutiva, rediseño visual y adaptación a presentación — cada uno con su propio proceso documentado. |
| 🔍 **Política de fuentes sin aparato APA** | Cita solo cuando hay una norma, resolución o fuente externa real de por medio — nunca por convención académica. |
| 📐 **8 plantillas reutilizables** | Estructura de informe, resumen ejecutivo, plan de acción, matriz de hallazgos, matriz de riesgos, índice de evidencias, portada y checklist de calidad final. |
| 🔗 **Integración con el resto del ecosistema** | Se apoya en `anthropic-skills:docx`, `anthropic-skills:pdf`, `anthropic-skills:xlsx`, `dataviz` y `humanizer` en vez de reimplementar lo que ya existe. |

## 🚀 Instalación

Esta skill funciona con [Claude Code](https://claude.com/claude-code). Instálala clonándola directamente en tu carpeta de skills:

### Instalación global (recomendada — disponible en todos tus proyectos)

```bash
# Windows
cd C:\Users\<tu-usuario>\.claude\skills
git clone https://github.com/darce07/ugel06-informes-claude-skill.git ugel06-informes

# macOS / Linux
cd ~/.claude/skills
git clone https://github.com/darce07/ugel06-informes-claude-skill.git ugel06-informes
```

### Instalación por proyecto (solo disponible en ese proyecto)

```bash
cd /ruta/a/tu/proyecto
mkdir -p .claude/skills
cd .claude/skills
git clone https://github.com/darce07/ugel06-informes-claude-skill.git ugel06-informes
```

Reinicia Claude Code (o abre una nueva sesión) y la skill `ugel06-informes` aparecerá automáticamente en el listado de skills disponibles. No requiere dependencias, claves de API ni configuración adicional.

## 🎯 Cómo se activa

No necesitas invocarla manualmente. Claude Code decide activarla solo cuando el pedido calza con su descripción — pero también puedes pedirla en lenguaje natural o con `/ugel06-informes`:

> "hazme el informe de avance del sistema de matrícula del segundo trimestre para la UGEL 06"

**Se activa automáticamente ante:** "hazme un informe para la UGEL", "mejora este informe de avance", "audita este informe de gestión", "convierte esto en un informe ejecutivo", "necesito un informe de monitoreo/seguimiento/cumplimiento", o al pegar datos/notas/capturas pidiendo un documento institucional presentable ante Dirección o jefatura — incluso sin mencionar "UGEL 06" explícitamente, si el contexto es gestión educativa peruana.

**No se activa (y no debería) ante:** tesis, artículos académicos o trabajos universitarios centrados en normas APA 7, documentos comerciales sin naturaleza institucional/pública, o generación pura de gráficos sin propósito de informe.

## 🏗️ Arquitectura

```
                    🏫  UGEL 06 — Arquitecto de Informes
                                      │
                    ┌─────────────────┴─────────────────┐
                    │     Flujo obligatorio de 15 pasos  │
                    │  (propósito → público → estructura │
                    │   → contenido → control de calidad)│
                    └─────────────────┬─────────────────┘
                                      │
        ┌───────────┬────────────┬───┴────┬────────────┬────────────┐
        │           │            │        │            │            │
      Crear      Mejorar      Auditar  Ejecutivo      Visual    Presentación
        │           │            │        │            │            │
        └───────────┴─────┬──────┴────────┴─────┬──────┴────────────┘
                           │                     │
                🏛️  Contexto institucional   🎨  Diseño editorial
                (vocabulario, roles UGEL)    (tipografía, paleta,
                                               gráfico según dato)
                           │                     │
                           └──────────┬──────────┘
                                      │
                         🧠  Análisis crítico de datos
                    (hechos vs. interpretaciones vs. supuestos)
                                      │
                              📋  Informe entregado
                        (con supuestos declarados y
                         checklist de calidad resuelto)
                                      │
                    🔗  Integración con docx / pdf / xlsx / dataviz
```

### Estructura del repositorio

```
ugel06-informes/
├── SKILL.md                       # Punto de entrada operativo, compacto
├── README.md                      # Este archivo
├── CHANGELOG.md                   # Historial de versiones (semver)
├── LICENSE                        # MIT
├── references/                    # Conocimiento profundo por dominio (7)
│   ├── institutional-context.md   # Vocabulario y roles propios de la UGEL 06
│   ├── editorial-design.md        # Tipografía, paleta, selección de gráfico
│   ├── data-and-metrics.md        # Validación de datos, hechos vs. hallazgos
│   ├── writing-style.md           # Tono institucional, prueba "¿suena a tesis?"
│   ├── sources-and-citations.md   # Cuándo citar (poco) y cómo, sin aparato APA
│   ├── critical-analysis.md       # Flujo de 15 pasos + checklist de detección
│   └── tooling-integration.md     # Cómo se apoya en docx/pdf/xlsx/dataviz
├── workflows/                     # Proceso paso a paso por modo de trabajo (6)
│   ├── create.md
│   ├── improve.md
│   ├── audit.md
│   ├── executive.md
│   ├── visual.md
│   └── presentation.md
├── templates/                     # Plantillas reutilizables listas para usar (8)
│   ├── report-structure.md        # Menú de 20 secciones, no todas obligatorias
│   ├── executive-summary.md
│   ├── action-plan.md
│   ├── findings-matrix.md
│   ├── risk-matrix.md
│   ├── annex-index.md
│   ├── cover-page.md
│   └── quality-checklist.md
└── knowledge/
    └── lessons.md                 # Base de conocimiento evolutiva y gobernada
```

## 🧩 Modos de trabajo

| Modo | Cuándo usarlo | Workflow |
|---|---|---|
| **Crear** | Elaborar un informe completo desde datos, notas o capturas sueltas | [`workflows/create.md`](workflows/create.md) |
| **Mejorar** | Reescribir redacción, estructura o diseño de un informe ya existente | [`workflows/improve.md`](workflows/improve.md) |
| **Auditar** | Evaluar si un informe está listo para presentarse, sin reescribirlo | [`workflows/audit.md`](workflows/audit.md) |
| **Ejecutivo** | Convertir un informe extenso en un resumen de una página para Dirección | [`workflows/executive.md`](workflows/executive.md) |
| **Visual** | Rediseñar tipografía, paleta, tablas y gráficos sin tocar el contenido | [`workflows/visual.md`](workflows/visual.md) |
| **Presentación** | Adaptar el informe a un guion para una reunión o exposición | [`workflows/presentation.md`](workflows/presentation.md) |

## 🔄 Cómo evoluciona

`knowledge/lessons.md` es la **única memoria persistente real** de esta skill — nace vacía. Cuando surge un aprendizaje confirmado y reutilizable (terminología propia de la UGEL 06, paleta institucional oficial, estructura preferida por una jefatura específica), la skill lo propone al usuario y **solo lo escribe tras aprobación explícita**. Nunca se guardan ahí cifras de un solo informe, datos personales ni información sin verificar. Cada cambio de comportamiento relevante se documenta en [`CHANGELOG.md`](CHANGELOG.md) con versionado semántico.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si encuentras un caso donde la estructura recomendada no calza con un tipo de informe real, un vocabulario institucional que falta, o una regla de diseño editorial que no aplica bien, abre un *issue* o un *pull request*.

## 👤 Autor

**darce07**

- GitHub: [@darce07](https://github.com/darce07)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT — consulta [LICENSE](LICENSE) para más detalles. Eres libre de usar, copiar, modificar y distribuir esta skill, incluso con fines comerciales, dando el crédito correspondiente.

---

<div align="center">

*Entiende el encargo antes de redactar. Sé crítico con los datos. Nunca inventes.*

</div>
