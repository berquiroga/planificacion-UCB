# IMT-221 — Circuitos Electrónicos III — E4 R7
8 diciembre 2026. Guía de construcción, evaluación y puesta en marcha. Diseño de potencia caracterizado en simulación; interfaz integrada y montaje R7 pendientes de ensayo. R7 reemplaza R6 para estudiantes. Fuente académica: rúbrica R3 de 3/12/2026 y decisión docente de reducir alcance. Conservar 100 puntos base y hasta +10 opcionales por control en lazo cerrado, con nota final limitada a 100; aplicar la rúbrica 02 íntegra. No se exige control digital ni PWM ni motor para alcanzar 100. No energizar sin procedimiento docente.

# Session Technical Narrative
Construir y validar cuatro canales de mando optoaislados, cuatro drivers discretos, puente H, alimentación y recirculación. Demostrar ambas polaridades en pruebas resistivas separadas. Explicar estados prohibidos, niveles de compuerta, corriente, pérdidas y energía inductiva. El mando manual sustituye la lógica adicional R6; PWM y control P son ampliaciones.

# Content Blocks
## 1. Interfaz de mando
Cuatro canales PH_A, NL_A, PH_B, NL_B. TEST_k → RLED 560 Ω → PC817 pin 1; pin 2 a GND_MCU. 47k de TEST_k a GND_MCU; DREV 1N4148 ánodo GND_MCU cátodo LED_A_k. Pin 3 colector OPTO_k; pin 4 emisor GND_PWR. ROP 10k a +5B; RB0 10k OPTO a base Q0 2N3904; emisor masa local, colector RAW_k con 1k a +5B. Dos inversores Schmitt consecutivos restauran polaridad; ISO_k activo alto. U1 entradas/salidas 1→2→3→4 PH_A, 5→6→9→8 NL_A, 11→10→13→12 PH_B; U2 1→2→3→4 NL_B. U2 entradas 5,9,11,13 a GND_PWR; salidas 6,8,10,12 sin conexión. Ambos CI pin14 +5B, pin7 GND_PWR, 100n por CI. No unir GND_MCU con GND_PWR. Fuente de mando aislada 5V limitada, dos interruptores normalmente abiertos S_TEST_H y S_TEST_L; ver configuración en bloque 4. El 74HC14 es acondicionamiento, no lógica de control adicional.
Banco 03C con fuente GPIO ideal y Schmitt funcional: IF 6.739–7.004mA; RAW bajo 0.054V y alto 5V; ISO alto 4.998V, bajo 0; retardos subida 2.4–8.1us, bajada 13.2–13.5us. No demuestra salida HC14 bajo carga real. En banco 05 R7 corriente de mando N hasta ~4.13mA; comprobar nivel y carga real sin puente energizado; SN74HC14 especifica VOH a 4mA con VCC 4.5V, no asumir ideal. Si nivel o compuerta no cumplen, detener y corregir con docente; no puentear el acondicionamiento.
## 2. Drivers P y N, cada uno duplicado A/B
Nodos +12B=V12 de simulación, GND_PWR=0. CSV define terminales eléctricos, no numeración física de BJT; consultar datasheet del fabricante y encapsulado adquirido antes de insertar. Sufijo k=A/B en todos los nodos internos.
### P (IRF4905)
| Elemento | Conexión |
|---|---|
| RBP 2.2k | IN_P_k–BP_k |
| RPD_BP 10k | BP_k–GND_PWR |
| QP 2N3904 | C=CP_k B=BP_k E=GND_PWR |
| RPU_CP 1k | +12B–CP_k |
| QUP 2N3904 | C=+12B B=CP_k E=OUT_P_k |
| QDN 2N3906 | C=GND_PWR B=CP_k E=OUT_P_k |
| RGP 22 Ω | OUT_P_k–G_PH_k |
| RSP 2.2k | +12B–G_PH_k |
| PH IRF4905 | D=k G=G_PH_k S=+12B |
Comando alto activa QP, reduce CP, baja gate mediante QDN; comando bajo permite pull-up y QUP acelera apagado. VSG = VS−VG; no representar el driver antiguo con resistencia directamente CP–gate.
### N (IRLZ44N)
| Elemento | Conexión |
|---|---|
| RIN1 2.2k | IN_N_k–B1_k |
| RPD1 10k | B1_k–GND_PWR |
| Q1 2N3904 | C=C1_k B=B1_k E=GND_PWR |
| RBH 2.2k | C1_k–BH_k |
| RPUH 10k | +12B–BH_k |
| QH 2N3906 | C=CH_k B=BH_k E=+12B |
| RGUP 1k | CH_k–G_NL_k |
| RIN2 2.2k | IN_N_k–B2_k |
| RPD2 10k | B2_k–GND_PWR |
| Q2 2N3904 | C=LCTL_k B=B2_k E=GND_PWR |
| RPU2 1k | +12B–LCTL_k |
| RBL 1k | LCTL_k–BL_k |
| QL 2N3904 | C=CL_k B=BL_k E=GND_PWR |
| RGDN 100 Ω | G_NL_k–CL_k |
| RPDG 100k | G_NL_k–GND_PWR |
| NL IRLZ44N | D=k G=G_NL_k S=GND_PWR |
Comando alto activa Q1/QH y Q2 inhibe QL. Comando bajo activa QL para descargar gate; RPDG asegura referencia pasiva. Fuentes 0 V y monitores B son instrumentos SPICE, no componentes de montaje. Simulación incorpora ROUT=100 Ω como impedancia equivalente lógica, no resistencia física prescrita.

## 3. Potencia y alimentación
PH_A/NL_A drenajes unidos a A; PH_B/NL_B drenajes unidos a B. Carga entre A y B (no a masa). Diodos intrínsecos de los cuatro MOSFET: en altos ánodo salida, cátodo +12B; en bajos ánodo GND_PWR, cátodo salida. Agregar cuatro SS34 externos en paralelo con los diodos intrínsecos: DFAH A→+12B, DFBH B→+12B, DFAL GND_PWR→A, DFBL GND_PWR→B (flechas indican ánodo a cátodo). Marcar banda de cátodo y distinguir diodos internos de externos. No dibujar un diodo único en paralelo al motor bidireccional. Tab de MOSFET: verificar aislamiento entre encapsulados/disipadores antes de montaje.
CBULK candidato 470 µF, 25 V o superior (verificar ESR, ripple, temperatura, tolerancia); positivo +12B, negativo GND_PWR. Mantener cerámicos 100 nF locales por rama de guía previa; banco usa uno equivalente ideal. 7805 de guía previa aún no modelado (en R7 su entrada es +12_RAW, antes de S_PWR); verificar disipación, caída, pinout y estabilidad con sus condensadores según fabricante. La fuente de 12 V y +5B ideal del banco no prueban arranque/apagado, inrush ni limitación de corriente.
Protección adicional de bus: bloque pendiente entre +12B y GND_PWR, no dibujar como TVS con número de parte definitivo. Banco 07: fuente unilateral funcional BFEED, absorbedor funcional I=max((Vbus−15)/0.5,0). No equivalente a componente físico. Validar fuente, protección de sobrecorriente, fusible, apagado, desacoplo, absorción real y energía del motor antes de energizar. No instalar puente de seguridad provisional.


## 4. Mando manual y exclusión física de diagonales
Dos cables de mando, cuatro terminales TEST y cuatro jumpers ISO→IN. Solo se conectan los dos jumpers de la diagonal seleccionada; otros dos abiertos, entradas de drivers inactivos con 47k a GND_PWR y sus resistencias de base. No conectar cuatro mandos independientes con potencia presente. No es un enclavamiento automático ni un sistema certificado.
| Configuración | Cable TEST_H a | Cable TEST_L a | Jumpers cerrados | Jumpers abiertos |
|---|---|---|---|---|
| A | TEST_PH_A | TEST_NL_B | J_PH_A, J_NL_B | J_PH_B, J_NL_A |
| B | TEST_PH_B | TEST_NL_A | J_PH_B, J_NL_A | J_PH_A, J_NL_B |
| OFF/inspección | ninguno | ninguno | ninguno | todos |
Cambiar configuración exclusivamente con ambas fuentes desconectadas, motor ausente, bus descargado y comprobado. Fuente mando 5V aislada → dos SPST → TEST_H/TEST_L; salida abierta queda baja por pull-down de canal; ambos OFF al arrancar. En cada diagonal encender alto y luego bajo; apagar bajo y luego alto. STOP normal: ambas abiertas; S_PWR desconecta fuente del bus (no descarga instantáneamente). No invertir con energía presente. Tabla lógica PH_A,NL_A,PH_B,NL_B: reposo 0000; A 1001; B 0110; A PWM OFF 1000; B PWM OFF 0010. Prohibido P y N de misma rama simultáneos. Verificar inactivos con osciloscopio antes de G4. Ningún software sustituye la selección física.
Alimentación: J12+→F1→+12_RAW→S_PWR→+12B. 7805 IN a +12_RAW, OUT +5B, GND GND_PWR; CIN5 330n, COUT5 100n, C5B 10u; resistencia 10k 0.25W de +12B a GND_PWR, tau 4.7s nominal; esperar y medir <0.5V antes de tocar, no confiar solo en tiempo. Fusible DC, fuente y protección real de bus dimensionados por docente según carga. Motor opcional solo tras validación de bloqueo, alimentación y regeneración.
# Worked Examples
1. Carga R=12 Ω: VAB=11.8643 V, I=V/R=0.98869 A, P=VI=11.730 W (ventana conducción). PWM OFF R7 ~6.66 µA en ventana. Potencia media durante secuencia completa 3.311 W, no equivale a PWM permanente.
2. R-L 12 Ω, 5 mH: tau=L/R=416.7 µs; corriente pico 0.90136 A; energía 0.5 L I²=2.031 mJ. La corriente no desaparece instantáneamente al cortar PWM. Ventana PWM OFF: 0.541 A máximo. Segunda inversión: 0.177 A residual. No confundir tiempo muerto con frenado mecánico.
3. Si toda la energía instantánea se transfiere al condensador inicialmente a 12 V, Vf=sqrt(12²+LI²/C): para 470 µF ~12.35 V; hipótesis ideal no acumulativa. Simulación 07 alcanza 12.044 V para su secuencia concreta.

# Exercises / Questions
- Identificar las diagonales activas y trayectos de recirculación con I positiva y negativa.
- Calcular I y P para 12 Ω y comparar con banco R7.
- Interpretar por qué la corriente no es cero en PWM OFF y por qué el bus puede subir.
- Localizar pin 3/4 PC817 y C/B/E de BJT con datasheet del lote antes de insertar.
- Explicar diferencia entre comando, VGS y corriente de terminal.
No añadir criterios de calificación distintos de la rúbrica previamente aprobada.


# Code / Computational Material
Bancos 05 R7, 06, 07, 08 son referencia histórica docente; usan lógica funcional ideal y modelos MOSFET externos. No corresponden a netlist integrado R7, no se fabrican fuentes B, timers, RFLY ni monitores. Requieren standard.bjt, irlz44n.spi, irf4905.spi autorizados por el fabricante/instalación. Estudiante reproduce un driver y una prueba de diagonal o adapta banco de referencia identificando supuestos; documenta curvas y no atribuye simulación a montaje real. Control opcional: ver 03_CONTROL_OPCIONAL.md.

# Visual Specifications
Lámina A3 de conexión total, con cuatro PC817, U1/U2, los cuatro drivers completos, buses +12B/+5B, dos masas separadas, cuatro SS34 y carga 100 Ω entre A/B. Incluir tabla con pines de U1/U2 y terminales C/B/E, G/D/S; identificar tab y banda de cátodo. Mostrar arnés/mandos y dos configuraciones A/B en vistas separadas (no representar ambos pares cerrados). Mostrar F1, S_PWR, 7805, capacitor y descarga. Detalles ampliados de drivers, opto y corriente/recirculación. No incorporar compuertas o temporizadores R6.

# Artifact Content Map
Guía → bloques 1–4, ejemplos, consignas y puesta en marcha. Lámina global → CSV R7. BOM → CSV R7. Acta/rúbrica → 02_RUBRICA_Y_ACTA.md íntegro; apéndice control → 03_CONTROL_OPCIONAL.md. Renderizar sin añadir requisitos.

# Missing / Unverified Information
Pinout de lotes BJT/regulador, disponibilidad y encapsulado HC14, niveles HC14 cargado, arranque/retardos reales, temperatura y sobrecorriente, protección real de bus/motor pendiente. No existe validación dinámica integrada R7. R7 libera documentación, no energización autónoma.
# Source Map
R3 rúbrica y acta (ponderaciones); decisión docente de simplificación; logs 01–08 y CSV R6 (potencia); TI SN74HC14 https://www.ti.com/lit/ds/symlink/sn74hc14.pdf; Infineon IRF4905 https://www.infineon.com/assets/row/public/documents/24/49/infineon-irf4905-datasheet-en.pdf; Tektronix https://www.tek.com/en/documents/application-note/probing-techniques-accurate-voltage-measurements-power-converters-oscillos (medición flotante). Explicaciones y arnés R7 son síntesis de ingeniería, no resultados de ensayo.
## Adenda R5 — Banco 08, flybacks externos
Fuente: LOG_08.txt (LTspice 26.0.2, 8/12/2026), netlist 08 incluido. Cuatro casos completados en 110.409 s, Gmin exitoso. Carga 12 ohm, bus 12 V/470 uF, L=1/5 mH, FLY=0/1. Modelo SS34 de copia publicada de standard.dio (Fairchild, https://www.ltwiki.org/index.php?title=Standard.dio), identidad del lote no garantizada.
| Indicador | 1mH sin | 1mH con | 5mH sin | 5mH con |
|---|---:|---:|---:|---:|
| V carga max (V) |13.316|12.856|13.327|12.847|
| V bus max (V) |11.999|11.999|12.044|12.047|
| I carga pico (A) |0.989|0.989|0.902|0.902|
| I PH_B inversa pico (A) |0.984|0.252|0.900|0.246|
| I NL_B inversa pico (A) |0.956|0.107|0.511|0.102|
| GOVERLAP A/B tiempo (ns) |0/0|0/0|111.7/114.2|0/0|
| IOVERLAP A/B pico (A) |0.185/0.185|0.182/0.182|0.218/0.227|0.251/0.202|
| I residual REV2 max (A) |0.00578|0.00732|0.17742|0.19278|
Conclusión: incorporar 4 SS34 como candidato de montaje. Pico externo 0.973 A, RMS máximo 0.184 A; energía neta de cuatro diodos 0.417/0.763 mJ en 14 ms, no representa régimen térmico permanente. El indicador GOVERLAP es umbral diagnóstico, no prueba de ausencia de shoot-through; corrientes terminales incluyen desplazamiento y canal. Con 5mH sube el IOVERLAP A, y la corriente residual aumenta por menor caída de recirculación. No reducir tiempo muerto. Fuente no regenerativa (corriente inversa cero por construcción), absorbedor funcional inactivo. Pendientes de R4 siguen vigentes.
Proveedor: Sawers código 03562, SS34 3A 40V SMD, pack 2, listado disponible en Tarija al consultarlo (stock real por confirmar). https://tienda.sawers.com.bo/diodos-ir-y-led/1n5822-smd-diodo-schottky-3a-40v2-piezas ; 1N5822 axial código 00379 sin stock en consulta. Cuatro diodos por equipo; prever adaptador SMD o placa soldada con pistas cortas. No confundir RFLY del banco con resistencia física: es recurso numérico de conmutación de escenarios.
Visual: mostrar los cuatro SS34 en lámina global, tabla de polaridad y recorrido PWM OFF y apagado total para ambas direcciones. Gráfica de barras de corrientes inversas terminales por MOSFET con y sin SS34, para cada L. Ejercicio: calcular reducción relativa para PH_B y explicar por qué corriente residual puede aumentar aunque tensión máxima disminuya. Solución: (0.984-0.252)/0.984=74.4%; menor caída directa reduce la tensión opuesta a la corriente durante recirculación, prolongando decaimiento.

