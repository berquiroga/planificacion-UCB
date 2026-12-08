# IMT-221 Circuitos Electrónicos III — E4 R7
UCB Sede Tarija — rúbrica adaptada de R3. Base 100 puntos; bonificación por control en lazo cerrado hasta +10 con tope 100. Sin control, PWM ni compuertas adicionales se puede obtener 100.

| Criterio | Desglose verificable | Máx. |
|---|---|---:|
| Ingeniería, nodos y BOM | esquema completo y coherencia de nodos 6; BOM real y pinouts 5; cálculos y fuente/carga identificadas 4 |15|
| Drivers y aislamiento | dos P y dos N (2 puntos por driver) 8; cuatro PC817 y acondicionamiento (1 por canal) 4; niveles VGS/ISO y retardos sustentados 8 |20|
| Seguridad y estados | tabla y explicación shoot-through 6; continuidad, separación de masas y polaridades 6; selección física de diagonal y OFF 7; procedimiento, protección y evidencias F0–F3 6 |25|
| Simulaciones | archivos reproducibles y modelos declarados 5; driver y diagonal con niveles/transitorios 6; interpretación y límites 4 |15|
| Montaje y demostración | montaje completo e inspección 6; reposo y parada 4; diagonal A físicamente demostrada 4; diagonal B físicamente demostrada 4; medición VAB/I y coherencia 2 |20|
| Informe y defensa individual | informe IEEE ≤4 páginas y trazabilidad 2; respuestas individuales 3 |5|
| Total | |100|

En cada subcriterio asignar 100% si evidencia completa, correcta y trazable; 75% si casi completa con fallas menores; 50% si parcial y técnicamente interpretable; 25% si incipiente; 0 si ausente o incorrecta. Los puntos de demostración física requieren prueba real autorizada y registrada; no sustituir con SIM. G4 es puerta de seguridad, no calificación; si no se autoriza registrar BLOQ y calificar evidencias documentales por separado. No penalizar ausencia de PWM, motor o control. La seguridad se evalúa por evidencia, no por mera firma.

## Acta por grupo
Grupo ____ Integrantes ____ Fuente ____ Carga ____ Fecha ____ Revisión ____
| Prueba | Evidencia/medición | Estado |
|---|---|---|
| F0 continuidad, polaridades, aislamiento | | OK / OBS / PEND |
| F1 lógica, PC817, pérdida de mando, carga salida | | OK / OBS / PEND |
| F2 cuatro VGS y transitorios | | OK / OBS / PEND |
| F3 fuente limitada, carga resistiva, ambas diagonales, inactivos | | OK / OBS / PEND |
| G4 docente | Firma ____ fecha ____ modo/carga ____ | AUT / NO AUT |
| P1 reposo OFF | | OK / OBS / BLOQ |
| P2 diagonal A | | OK / OBS / BLOQ |
| P3 parada | | OK / OBS / BLOQ |
| P4 reconfiguración desenergizada | | OK / OBS / BLOQ |
| P5 diagonal B | | OK / OBS / BLOQ |
| P6 parada final y mediciones VAB/I | | OK / OBS / BLOQ |
| P7 defensa individual | | OK / OBS / PEND |
Nota base ____ /100. Observaciones ____.

## Bonificación por control en lazo cerrado (opcional, +10)
Solo si MVP base completado (todas pruebas requeridas satisfactorias), G4 vigente y permiso docente adicional firmado para motor y modo de control. No se exige PID ni inversión automática. El PWM manual no equivale a control en lazo cerrado y no recibe una bonificación independiente.

| Criterio | Evidencia verificable | Máx. |
|---|---|---:|
| Generación PWM | Frecuencia y ciclo de trabajo medidos, variación verificable | 1 |
| Instrumentación | Sensor identificado, calibración y medición reproducible de velocidad | 2 |
| Implementación del controlador | Error calculado y ajuste automático del PWM; saturación, parada y pérdida de sensor verificadas | 3 |
| Seguimiento de referencia | Registros de al menos dos referencias de velocidad autorizadas, con error estacionario cuantificado | 2 |
| Rechazo de perturbaciones | Registro de respuesta ante variación pequeña de carga autorizada, sin sobrepasar límites | 1 |
| Análisis y defensa | Explicación del algoritmo, resultados, comparación con lazo abierto y limitaciones | 1 |
| Total adicional | | 10 |

Aplicar los mismos niveles de logro que en la rúbrica base. Sin demostración real de actuación automática en lazo cerrado, no conceder bonificación; una prueba PWM aislada no basta. No ejecutar perturbaciones ni ensayos de fallo si el docente no los autoriza; la evidencia no obtenida no se puntúa. Nota final = min(100, nota base + bonificación).

### Acta adicional
Permiso docente ____ Fecha ____ Motor ____ Fuente/protección ____ Diagonal ____ Límites corriente/duty ____.
| Criterio | Evidencia/observaciones | Puntos |
|---|---|---:|
| PWM | | /1 |
| Instrumentación | | /2 |
| Controlador y seguridad | | /3 |
| Dos referencias | | /2 |
| Perturbación | | /1 |
| Análisis y defensa | | /1 |
| Total adicional | | /10 |

Nota base ____ /100. Bonificación ____ /10. Nota final (tope 100) ____ /100.
