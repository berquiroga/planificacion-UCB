# IMT-221 (Circuitos Electrónicos III) — E4 Revisión R3: Manual Maestro de Construcción y Rúbrica (04/12/2026)

**Estado eléctrico:** MONTAJE SIN TENSIÓN; G4 NO CONCEDIDA. F1–F3 requieren procedimiento liberado y supervisión docente; F4 (ensayo con motor) requiere autorización G4 firmada.

## Contenido del paquete

```text
IMT221_E4_R3/
├── student/
│   ├── IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.tex   # Fuente LaTeX del manual autocontenido (12 secciones + anexos CSV)
│   ├── IMT221_E4_R3_GUIA_MAESTRA_CONSTRUCCION.pdf   # Manual compilado (12 págs.; pág. 2 en formato apaisado grande M1)
│   └── figs/                                        # 8 láminas vectoriales (M1 A3, M1a–M1d, M2, M3, M4)
├── rubric/
│   ├── IMT221_E4_R3_RUBRICA_Y_ACTA.tex              # Rúbrica /100, acta F0–F3/G4/P1–P9 y bonus P (+5)
│   └── IMT221_E4_R3_RUBRICA_Y_ACTA.pdf              # Rúbrica y acta imprimible (2 págs.)
├── reference/
│   ├── CONEXIONES_E4.csv                            # Tabla autoritativa terminal a terminal (297 conexiones)
│   ├── BOM_E4.csv                                   # BOM maestro E4 (35 partidas)
│   ├── IMT221_E2_ORIGINAL.asc                       # Esquema E2 original sin alterar
│   └── irlz44n.spi                                  # Modelo MOSFET sin alterar
├── README.md
└── MATRIZ_COBERTURA.md
```

## Características técnicas verificadas

- **Lámina Maestra M1 (A3 horizontal, página 2 nativa del PDF y también independiente en `student/figs/fig_M1_maestro_A3.pdf`):** representa simultáneamente con símbolos eléctricos reales (sin cajas negras para los drivers) los 4 receptores ópticos (`PC817` + `Q0` + `2×74HC14`), alimentación y `7805`, lógica funcional (`AND1–AND8` + `NOT`), puertos abiertos `PEND` de seguridad/interbloqueo, los **componentes internos completos de los 4 drivers** (`DRV_PH_A/B` y `DRV_NL_A/B`) y el puente H con 4 MOSFET y diodos intrínsecos.
- **Trazabilidad 100\% CSV:** todas las 35 partidas de `BOM_E4.csv` y las 297 filas de `CONEXIONES_E4.csv` se integraron automáticamente en tablas `longtable` con encabezado repetido.
- **Ampliación opcional Control P (+5):** sección completa + Lámina M2 (realimentación negativa + esquema eléctrico candidato del encoder colector abierto, ecuaciones `rpm`/`ω`, ley `duty[k]`, ejemplos `CALC`, pseudocódigo con `timeout`, criterios de evaluación y tope institucional 100/100).
- **Codificación dual de estados (`DEF`, `REF`, `CAND`, `PEND`):** diferenciados por etiqueta de texto, estilo de línea (sólida / discontinua / punteada con borne abierto) y color.

## Pendientes antes de G4 (no cerrados por suposición)

Interfaz física `SAFE_OUT_* → IN_*`, circuito interno definitivo de interbloqueo dinámico, `ARM` físico, supervisor `POR`, `watchdog`, corte de sobrecorriente/fusible, `CBUS`/absorción de energía regenerada, bibliotecas LTspice faltantes (`LM7805_E2.lib`, símbolos `LM7805_E2` y `Optos\PC817C`, modelo `IRF4905`), variante exacta de motor `JGA25-370` y sensor/encoder real.
