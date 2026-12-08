# IMT-221 E4 — Paquete LaTeX Revisión R7 (8 dic 2026)

## Archivos LaTeX generados (compilar con `pdflatex` en TeX Live / MacTeX)
1. `IMT221_E4_R7_Lamina_M1_A3.tex` — Lámina maestra A3 horizontal en `circuitikz` nativo (mando manual `J_TEST`/`S_TEST_H`/`S_TEST_L`, 4x `PC817` pin 3=C / pin 4=E, `U1`/`U2` `74HC14` pin a pin, 4 jumpers, vistas mutuamente excluyentes de Config. A y B, 4 drivers completos sin cajas negras, puente H con 4x `SS34` externos, carga `RL=100 Ohm >=5W` y alimentación R7).
2. `IMT221_E4_R7_GUIA_MAESTRA_CONSTRUCCION.tex` — Guía completa de construcción, evaluación y puesta en marcha (Bloques 1–4, ampliaciones de opto, 4 drivers, alimentación, evidencias históricas `pgfplots` de bancos 07/08, consignas F0–F3/G4, Apéndice A Control opcional +10, Apéndice B Rúbrica y Actas íntegras, Apéndice C BOM 33 ítems y Apéndice D 287 conexiones).
3. `IMT221_E4_R7_RUBRICA_Y_ACTA.tex` — Rúbrica y actas imprimibles por grupo (base /100 + bonificación lazo cerrado +10 con tope 100).

## Compilación recomendada
```bash
pdflatex IMT221_E4_R7_Lamina_M1_A3.tex
pdflatex IMT221_E4_R7_GUIA_MAESTRA_CONSTRUCCION.tex
pdflatex IMT221_E4_R7_GUIA_MAESTRA_CONSTRUCCION.tex
pdflatex IMT221_E4_R7_RUBRICA_Y_ACTA.tex
```
