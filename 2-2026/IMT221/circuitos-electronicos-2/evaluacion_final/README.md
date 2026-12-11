# IMT-221 — Paquete LaTeX: Evaluación Final Integradora (A1–A5)

**Asignatura:** IMT-221 Circuitos Electrónicos II · Universidad Católica Boliviana ``San Pablo'' — Sede Tarija  
**Versión:** Desarrollo 02/12/2026 (borrador docente sujeto a confirmación institucional).  
**Decisión docente vigente:** examen individual, **100\% escrito**, integrador, con calculadora científica y formulario común idéntico (A3). Sin montaje físico ni simulación durante la prueba.

## Estructura del paquete

```text
IMT221_EvalFinal/
├── study_guide/
│   ├── guia_estudio_final_IMT221_A1.tex / .pdf            # A1: Guía de estudio autónoma (5 ejercicios, sin soluciones)
│   └── solucionario_guia_final_IMT221_A2.tex / .pdf       # A2: Solucionario desarrollado de la práctica A1
├── common/
│   └── formulario_comun_final_IMT221_A3.tex / .pdf        # A3: Formulario común único (práctica y examen, con V6)
├── exam_student/
│   └── examen_final_IMT221_A4_estudiantes.tex / .pdf      # A4: Cuadernillo estudiantil (E1-E5, 100 pts, 120 min propuestos, V1/V3/V5/V6)
├── exam_instructor/
│   └── examen_final_IMT221_A5_solucionario_CONFIDENCIAL.tex / .pdf  # A5: Solucionario y rúbrica confidencial (V7 Bode + V8)
├── README.md
└── MATRIZ_COBERTURA.md
```

## Compilación y verificación

- **Fuentes `.tex` listas para compilación local (MacTeX / TeX Live / Overleaf):** utilizan `\documentclass[10pt, a4paper]{article}`, `tgpagella`, `[spanish, es-noshorthands]{babel}`, `tcolorbox`, `tikz`, `[american]{circuitikz}` y `pgfplots` (en A5). Se auditó automáticamente la ausencia de `10.5pt` y de `\%` en modo matemático para evitar el error `\es@sppercent`.
- **PDFs precompilados incluidos:** como `circuitikz`, `tikz`, `pgfplots`, `tcolorbox` y `spanish.ldf` no están instalados en este entorno remoto, los cinco PDFs incluidos fueron compilados a doble pasada con `pdflatex` usando figuras vectoriales equivalentes (`V1`, `V3`, `V5`, `V6`, `V7`, `V8`) y verificados visualmente sin recortes ni filtración de respuestas en `A1`, `A3` y `A4`.

## Pendientes administrativos y limitaciones de fuentes

1. Confirmar fecha, aula, lista de habilitados, duración oficial (120 min de diseño; si fuese 105 min, comprimir cálculos sin retirar competencias) y restricción precisa de calculadora.
2. Conciliar administrativamente el reemplazo de la parte física por instrumento 100\% escrito dentro del bloque final (50\% de la nota de curso; esquema previo 40\% físico / 60\% escrito).
3. Las cuatro guías originales de Hito 1, Hito 2, Lab 5 y Lab 6 (`01_guia_laboratorio(3).pdf`, `w12_s01_guia_construccion_fisica_hito_2(1).pdf`, `guia_completa_lab5_IMT221(1).pdf`, `guia_completa_lab6_IMT221(3).pdf`), `state`, `session` y programa oficial no fueron adjuntados en esta entrega; cotejar concordancia textual si es requisito.
4. Las cifras numéricas de E1–E5 son modelos hipotéticos/predicciones ideales y no certifican desempeño real del LM358N a $10\,\mathrm{kHz}$.
