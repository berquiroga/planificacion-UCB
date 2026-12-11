# IMT-121 — Paquete LaTeX: Evaluación Final Integradora y Guía de Estudio

**Asignatura:** IMT-121 Circuitos Electrónicos I · Universidad Católica Boliviana ``San Pablo'' — Sede Tarija · Gestión 2-2026  
**Estado:** Borrador técnico para revisión y aprobación docente (no presupone fecha, ponderación institucional ni sustitución formal del PFI).  
**Decisión docente confirmada:** se autoriza el formulario matemático común **A3** y calculadora científica sin conexión a Internet ni CAS.

## Estructura del paquete

```text
IMT121_EvalFinal/
├── exam_student/
│   ├── evaluacion_final_IMT121_A1_examen.tex / .pdf      # A1: Examen estudiantil (P1-P5, 100 pts, 90 min, sin soluciones)
│   └── evaluacion_final_IMT121_A3_formulario.tex / .pdf  # A3: Formulario común autorizado (1 pág.)
├── exam_instructor/
│   ├── evaluacion_final_IMT121_A2_solucionario_DOCENTE.tex / .pdf  # A2: Clave desarrollada, V2 y rúbrica (EXCLUSIVO DOCENTE)
│   └── evaluacion_final_IMT121_A4_matriz_y_acta_DOCENTE.tex / .pdf # A4: Matriz de especificaciones, planilla, checklist y acta
├── study_guide/
│   ├── guia_estudio_evaluacion_final_IMT121.tex / .pdf   # G1: Guía de estudio estudiantil (E1-E7, ensayo y autorrevisión)
│   └── solucionario_guia_estudio_IMT121.tex / .pdf       # G2: Solucionario desarrollado de autoestudio (E1-E7)
├── README.md
└── MATRIZ_COBERTURA.md
```

## Compilación y verificación

- **Fuentes `.tex` listas para compilación local (MacTeX / TeX Live / Overleaf):** utilizan `\documentclass[10pt, a4paper]{article}`, `tgpagella`, `[spanish, es-noshorthands]{babel}`, `tcolorbox`, `tikz` y `[american]{circuitikz}` siguiendo las convenciones de IMT-121. Se auditó automáticamente la ausencia de la opción `10.5pt` y de `\%` en modo matemático (previniendo el error `\es@sppercent` de `babel`).
- **PDFs precompilados incluidos:** dado que `circuitikz`, `tcolorbox` y `spanish.ldf` no están instalados en el entorno de compilación remoto, los seis PDFs incluidos fueron compilados a doble pasada con `pdflatex` empleando figuras vectoriales equivalentes (`V1`–`V4`, `E1`, `E4`, `E5`) y verificados visualmente sin recortes ni filtración de respuestas en los documentos estudiantiles (`A1`, `A3`, `G1`). Al recompilar los `.tex` en tu máquina local con TeX Live completo, se renderizarán los esquemas nativos en `circuitikz` y las cajas `tcolorbox`.

## Asuntos administrativos pendientes

1. Ratificar fecha, horario, ponderación institucional y resolución formal sobre PFI no ejecutado (no trasladar automáticamente reparto 40/60).
2. Cotejar continuidad notacional con los archivos curriculares no adjuntos (`course`, `state`, `session`, guías W04/W07/W08/W13/W16/W17S1) antes de la distribución definitiva.
3. Confirmar maqueta impresa y carga temporal estimada (80 min de resolución + 10 min lectura/revisión).
