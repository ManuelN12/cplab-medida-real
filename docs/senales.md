# Tabla de variables de la máquina real

Direcciones de la estación de Medida real (ET 200SP, IP 172.21.2.1). Los nombres son los mismos que en la versión de simulación, así que los bloques no cambian: solo cambian las direcciones. La tabla del proyecto se sigue llamando `Simulador_2_Medida`.

Las direcciones se comprobaron en la máquina una a una con una tabla de observación: pulsando cada botón, moviendo palets por cada sensor y mirando qué bit cambiaba. Las del IO-Link salen de la configuración de S7-PCT y de los archivos IODD de cada aparato.

El paro y la seta son contactos normalmente cerrados (NC): valen 1 en reposo y 0 al pulsarlos.

## Entradas digitales

| Nombre | Dirección | Módulo | Comentario |
| --- | --- | --- | --- |
| iPiezaEnPosicion | %I0.0 | DI slot 2 | BG1, fibra óptica. **Detecta la tapa**, no el palet: sin tapa vale 0 |
| iBG2_EnRango | %I0.3 | DI slot 2 | Salida de conmutación de BG2 (no se usa) |
| iBG3_EnRango | %I0.5 | DI slot 2 | Salida de conmutación de BG3 (no se usa) |
| iMarcha | %I1.0 | DI slot 3 | Botón de marcha |
| iParo | %I1.1 | DI slot 3 | Botón de paro (NC) |
| iAutoMan | %I1.2 | DI slot 3 | Selector: 0 = Manual, 1 = Auto |
| iRearme | %I1.3 | DI slot 3 | Botón de rearme |
| iPaletPosicionado | %I1.4 | DI slot 3 | Inductivo 0: palet en el stopper |
| iInd_0 | %I1.4 | DI slot 3 | El mismo sensor que `iPaletPosicionado` (lo usa `FB_Cinta`) |
| iSeta | %I1.5 | DI slot 3 | Seta de emergencia (NC) |
| iPaletIzq | %I1.6 | DI slot 3 | Palet en la entrada |
| iPaletDer | %I1.7 | DI slot 3 | Palet en la salida |

Variables que existen en la tabla pero **no tienen señal física** en esta máquina: `iInd_1`, `iInd_2`, `iInd_3` (no se usan) e `iStopperAbajo` (no hay sensor; `FB_Cinta` espera 500 ms en su lugar).

## Salidas digitales

| Nombre | Dirección | Módulo | Comentario |
| --- | --- | --- | --- |
| oLuzRoja | %Q0.0 | DQ slot 4 | Piloto rojo: pieza mal (parpadea) |
| oLuzAmarilla | %Q0.1 | DQ slot 4 | Piloto amarillo: midiendo |
| oLuzVerde | %Q0.2 | DQ slot 4 | Piloto verde: pieza bien |
| oMarchaLuz | %Q1.0 | DQ slot 5 | Luz del botón de marcha |
| oRearmeLuz | %Q1.1 | DQ slot 5 | Luz del botón de rearme |
| oQ1 | %Q1.2 | DQ slot 5 | Luz Q1: ciclo automático |
| oQ2 | %Q1.3 | DQ slot 5 | Luz Q2: emergencia |
| oCintaDer | %Q1.4 | DQ slot 5 | Cinta hacia la derecha |
| oCintaIzq | %Q1.5 | DQ slot 5 | Cinta hacia la izquierda (no se usa) |
| oCintaLenta | %Q1.6 | DQ slot 5 | Velocidad baja (no se usa) |
| oStopperAbajo | %Q1.7 | DQ slot 5 | Bajar el stopper |

## Lector RFID (IO-Link, puerto 1: bytes 10–41)

El lector Siemens RF210R funciona en modo «datos de usuario»: 32 bytes de entrada y 32 de salida. Explicación del protocolo en [rfid.md](rfid.md).

| Nombre | Dirección | Comentario |
| --- | --- | --- |
| iRF_Escrito | %I10.0 | Estado: orden ejecutada = escribir |
| iRF_Leido | %I10.1 | Estado: orden ejecutada = leer |
| iRF_AntenaOff | %I10.4 | Estado: antena apagada |
| iRF_TagPresente | %I10.5 | Estado: hay tag en el campo de la antena |
| iRF_Error | %I10.6 | Estado: error |
| iRF_Listo | %I10.7 | Estado: RDY, orden terminada y datos válidos |
| iRF_CodError | %IB11 | Código de error del lector |
| iRF_DirConf | %IW12 | Dirección del tag con la que ha trabajado el lector |
| iRF_Datos | %IW14 | Datos 1–2 leídos (bytes 20–21 del tag) |
| (sin nombre) | %IB16–%IB41 | Datos 3–28 leídos (bytes 22–47 del tag) |
| oRF_Escribir | %Q10.0 | Orden: escribir |
| oRF_Leer | %Q10.1 | Orden: leer |
| oRF_AntenaOff | %Q10.4 | Orden: apagar la antena |
| oRF_Dir | %QW12 | Dirección del tag: **16#0014 (20)** |
| oRF_DatosEscribir | %QW14 | Datos 1–2 a escribir (bytes 20–21 del tag) |
| (sin nombre) | %QB16–%QB41 | Datos 3–28 a escribir: copia de lo leído |

## Sensores de altura (IO-Link, puerto 2: bytes 42–49)

BG2 y BG3 dan una señal analógica que entra en la interfaz IO-Link de Festo Didactic («MPS D IOLINK»). Según su archivo IODD, la interfaz envía 8 bytes: 8 entradas digitales en el primero y cuatro canales analógicos, dos de ellos de **12 bits**.

| Nombre | Dirección | Comentario |
| --- | --- | --- |
| iwBG2 | %IW43 | Canal analógico 0: BG2, valor RAW en los 12 bits bajos |
| iwBG3 | %IW46 | Canal analógico 2: BG3, valor RAW en los 12 bits bajos |
| (sin nombre) | %I42.0–%I42.7 | Entradas digitales de la interfaz (no se usan) |

Para comprobar qué canal es cada sensor se acercó la mano solo a BG2: cambió %IW43. Como el valor ocupa 12 bits, `FB_Medida` lo lee con `AND 16#0FFF`.

## Marcas de sistema y de ciclo

| Nombre | Dirección | Uso |
| --- | --- | --- |
| Clock_1Hz | %M0.5 | Hace parpadear el piloto rojo (byte de marcas de ciclo en MB0) |

Las marcas de sistema están en MB100 y el programa no las usa.

## Señales internas (`DB_Senales`)

Igual que en la versión de simulación.

| Nombre | Tipo | Quién la escribe → quién la lee |
| --- | --- | --- |
| Emergencia | Bool | Modos → todos |
| CicloManual, CicloAuto | Bool | Modos → Estación |
| FinCiclo | Bool | Estación → Modos |
| Posicionar / PaletPosicionado | Bool | Estación → Cinta / Cinta → Estación |
| Evacuar / PaletEvacuado | Bool | Estación → Cinta / Cinta → Estación y Medida |
| Leer / Leido | Bool | Estación → RFID / RFID → Estación |
| Escribir / Escrito | Bool | Estación → RFID / RFID → Estación |
| ErrorRFID, CodigoError | Bool, Byte | RFID → Estación |
| DatoLeido | Word | RFID (bytes 20–21 del tag) |
| DatoEscribir | Word | Medida → RFID (diferencia × 100) |
| Trabajar / TrabajoHecho | Bool | Estación → Medida / Medida → Estación |
