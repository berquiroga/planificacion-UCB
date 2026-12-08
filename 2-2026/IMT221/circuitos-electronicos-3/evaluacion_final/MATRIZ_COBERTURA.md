# Matriz de Cobertura — IMT-221 E4 Revisión R3 (Manual Maestro y Rúbrica)

| Contenido del paquete R3 | Artefacto destino | Ubicación | Estado |
|---|---|---|---|
| **Seguridad y estado eléctrico** (sin tensión, G4 no concedida, F1–F3 supervisadas, F4 tras G4) | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Inicio, Parada MVP, Parada Final y M1 | Completo |
| **Sec. 1** — Convenciones, discrepancias R2 vs. 03/12, equivalencias `QH=Q4`, `QL=Q3`, etiquetas `DEF/REF/CAND/PEND` | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 1 | Completo |
| **Lámina M1 (A3 horizontal)** — Esquema eléctrico maestro a nivel de componente (4 optos, 4 drivers completos, lógica, seguridad PEND abierta, puente H, alimentación 7805) | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.pdf` (pág. 2 nativa) + `student/figs/fig_M1_maestro_A3.pdf` | Sección 2 / Pág. 2 | Completo |
| **Sec. 3** — Alimentación, bus `+12B/+5B/GND_PWR`, `7805`, desacoplos y verificación de terminales | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 3 | Completo |
| **Sec. 4 + M1a** — 4 receptores ópticos completos (`RLED`, `RPD_PWM`, `DREV`, `PC817`, `ROP`, `RB0`, `Q0`, `RPU0`, `2×74HC14`), cálculo `ILED` (`6.8/6.4 mA`) | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 4 + M1a | Completo |
| **Sec. 5 + M1b** — 2 drivers N completos (sin cajas negras: `Q1, Q2, QH, QL` + 11 resistencias), `RPU2` `0.144 W`, entrada `3.91 mA` | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 5 + M1b | Completo |
| **Sec. 6 + M1c + M4** — 2 drivers P completos (`4.88 mA`, `VGS ≈ -10.73 V`, `1.57 mA`), puente H, diodos intrínsecos y recirculación PWM OFF | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 6 + M1c + M4 | Completo |
| **Sec. 7 + M1d + M3** — Lógica funcional (`AND1–AND8` + `NOT`), puertos abiertos `E_REQ/E_SAFE/SAFE_OUT_*`, tabla de estados, `CONTENT-SPEC ISSUE`, cronograma M3 y pseudocódigo MVP | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 7 + M1d + M3 | Completo |
| **Sec. 8 + M2** — Ampliación opcional Control P (+5): sensor colector abierto candidato, `rpm`/`ω` (`270 rpm`), ley `duty[k]` (`0.52`, saturación `0.80`), pseudocódigo con `timeout`, criterios bonus | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 8 + M2 | Completo |
| **Sec. 9–10** — Procedimiento numerado 1–7, simulación LTspice (dependencias faltantes), fases F0–F4, modelo motor, informe IEEE ≤4 págs. y 5 preguntas de defensa | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Secciones 9–10 | Completo |
| **Sec. 11 — BOM completo** (`BOM_E4.csv`, 35 filas íntegras con columnas de registro) | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 11 (`longtable`) | Completo |
| **Sec. 12 — Tabla maestra terminal a terminal** (`CONEXIONES_E4.csv`, 297 filas íntegras agrupadas por bloque) | `IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex` / `.pdf` | Sección 12 (`longtable`) | Completo |
| **Rúbrica y acta independiente** (`02_RUBRICA_Y_CHECKLIST.md`: /100, F0–F3/G4/P1–P9, bonus P +5, techo 100) | `IMT221_E4_R3_RUBRICA_Y_ACTA.tex` / `.pdf` | Documento separado (2 págs.) | Completo |
