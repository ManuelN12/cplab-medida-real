# Lógica de la estación real, GRAFCET a GRAFCET

En las condiciones, `·` es Y, `+` es O, `¬` es NO y `↑` es el flanco de subida (el instante en que se pulsa).

**Cómo leer las tablas:** cada fila es una regla. *Si* estás en esa etapa *y* se cumple la condición, *entonces* pasas a la etapa indicada. La columna «Mientras está activa» dice lo que hace la etapa: lo que enciende o la orden que da.

Esta es la versión que funciona en la **máquina real**. `FB_Modos` y `FB_Estacion` son idénticos a los de la simulación. `FB_Cinta`, `FB_RFID` y `FB_Medida` tienen cambios para adaptarse al hardware real; en cada apartado se explica qué cambió y por qué.

![Cómo se comunican los GRAFCET](grafcet/00_vision_general.png)

## Qué tiene que hacer el palet

1. Entra por la izquierda de la cinta, con una tapa encima. Lo detecta `iPaletIzq`.
2. La cinta lo lleva hacia la derecha hasta el stopper. Lo detecta `iInd_0`, y la cinta sigue 250 ms más para que se apoye bien.
3. Se queda quieto en el stopper, justo debajo de los dos medidores de altura, mientras:
   - se lee el tag (`DatoLeido`);
   - se mide la tapa durante 400 ms con el piloto amarillo encendido;
   - se decide si la tapa está bien o mal (piloto verde o rojo parpadeando);
   - se graba en el tag la diferencia de alturas y si la pieza está bien o mal.
4. Baja el stopper (se espera 500 ms, porque no hay sensor que lo confirme) y la cinta lo lleva a la salida: lo ve `iPaletDer` y después deja de verlo. Ha salido.

## Qué comprueba el programa

| Qué se comprueba | Señal | Para qué |
| --- | --- | --- |
| La seta no está pulsada | `iSeta` = 1 (contacto NC) | Si vale 0 es emergencia: todo se para y vuelve a reposo |
| El operario ha rearmado | flanco de `iRearme` con `iSeta` = 1 | Que nada se mueva al encender o tras una emergencia sin que alguien lo confirme |
| Hay palet para trabajar | `iPaletIzq` o `iInd_0` / `iPaletPosicionado` | En manual no se arranca sin palet; en automático se espera a que llegue uno |
| El palet ha llegado al stopper | `iInd_0` | Saber cuándo dejar de moverlo |
| El palet está bien apoyado | 250 ms desde `iInd_0` | Que el lector y los medidores trabajen con el palet en su sitio |
| El tag está delante del lector | `iRF_TagPresente` = 1 | No leer ni escribir «al aire» |
| El lector está libre | `iRF_Listo` = 1 | No dar una orden mientras está ocupado |
| El lector ha aceptado la orden | `iRF_Listo` baja a 0 | Saber que ya está leyendo o escribiendo, y quitar la orden |
| El lector ha terminado bien | `iRF_Listo` vuelve a 1 y `iRF_DirConf` = `oRF_Dir` | Confirmar que ha terminado y en la dirección del tag que se pidió |
| El lector no tiene error | `iRF_Error` = 0 | Si hay error: rearmar el lector y sacar el palet sin medir |
| Hay tapa bajo los medidores | `iPiezaEnPosicion` (fibra óptica BG1) | Sin tapa, la pieza es mala |
| La medida es estable | 400 ms en la etapa de medida | Que el valor de los sensores no esté cambiando todavía |
| La tapa está bien puesta | `1,0 ≤ Dif ≤ 2,2` | Decidir pieza bien o mal |
| El stopper ha tenido tiempo de bajar | 500 ms desde la orden | No empujar el palet contra el stopper (la máquina no tiene sensor de stopper abajo) |
| El palet ha salido | `iPaletDer` = 1 y después 0 | Dar el ciclo por terminado |
| Se ha pulsado paro | `iParo` = 0 (contacto NC) | En automático: acabar el palet en curso y parar |

## Modos (`FB_Modos`)

![GRAFCET de Modos](grafcet/01_modos.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Sin rearmar | Enciende la luz de rearme (`oRearmeLuz`) | Pulsas rearme y la seta no está pulsada (`↑iRearme · iSeta`) | 1 |
| 1 Preparado | Enciende la luz de marcha si el selector está en Auto o hay palet (`iAutoMan + iPaletIzq + iPaletPosicionado`) | Pulsas marcha, el selector está en Manual y hay palet (`↑iMarcha · ¬iAutoMan · (iPaletIzq + iPaletPosicionado)`) | 2 |
| 1 Preparado | (la misma) | Pulsas marcha y el selector está en Auto (`↑iMarcha · iAutoMan`) | 3 |
| 2 Ciclo manual | Da la orden `CicloManual` a la Estación | La Estación avisa de que ha terminado (`FinCiclo`) | 1 |
| 3 Ciclo automático | Da la orden `CicloAuto` y enciende Q1 | Pulsas paro (`¬iParo`) | 4 |
| 4 Parando | Mantiene Q1 encendida; ya no da `CicloAuto` | La Estación avisa de que está en reposo (`FinCiclo`) | 1 |
| 5 Emergencia | Enciende Q2 y lleva a su etapa 0 a Estación, Cinta, RFID y Medida | Sueltas la seta (`iSeta`) | 0 |
| Cualquiera | — | Pulsas la seta (`¬iSeta`) | 5 |

Sin rearme no se puede hacer nada. En manual, cada marcha es un solo ciclo y solo arranca si hay palet. En automático, la estación trabaja sola hasta que pulsas paro, y entonces termina el palet que tiene antes de pararse. La seta gana siempre.

## Estación (`FB_Estacion`)

![GRAFCET de Estación](grafcet/02_estacion.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | Avisa `FinCiclo` si no hay ciclo manual | Hay ciclo (manual o automático) y hay palet en la entrada o en el stopper (`(CicloManual + CicloAuto) · (iPaletIzq + iInd_0)`) | 1 |
| 0 Reposo | (lo mismo) | Hay ciclo manual pero no hay palet (`CicloManual · ¬iPaletIzq · ¬iInd_0`) | 6 |
| 1 Posicionar | Da la orden `Posicionar` a la Cinta | La Cinta responde `PaletPosicionado` | 2 |
| 2 Leer | Da la orden `Leer` al RFID | El RFID responde `Leido` | 3 |
| 2 Leer | (lo mismo) | El RFID responde `ErrorRFID` | 5 |
| 3 Trabajar | Da la orden `Trabajar` a Medida (medir) | Medida responde `TrabajoHecho` | 4 |
| 4 Escribir | Da la orden `Escribir` al RFID. El dato (`DatoEscribir`) ya lo ha dejado preparado Medida | El RFID responde `Escrito` | 5 |
| 4 Escribir | (lo mismo) | El RFID responde `ErrorRFID` | 5 |
| 5 Evacuar | Da la orden `Evacuar` a la Cinta | La Cinta responde `PaletEvacuado` | 6 |
| 6 Fin de ciclo | Avisa `FinCiclo` a Modos | Modos ha quitado el ciclo manual (`¬CicloManual`) | 0 |
| Cualquiera | — | Emergencia (etapa 5 de Modos) | 0 |

La Estación no toca ninguna salida física: da una orden cada vez y no pasa a la siguiente hasta recibir la respuesta. Si el RFID falla, el palet se saca sin medirlo.

**Único cambio respecto a la estación manual:** se han quitado las líneas que calculaban `DatoEscribir := DatoLeido + 2` en la etapa 4. Las etapas y las transiciones son las mismas, y la señal entre Estación y Medida se sigue llamando `Trabajar` / `TrabajoHecho` para no tocar el DB.

## Cinta (`FB_Cinta`)

![GRAFCET de Cinta](grafcet/03_cinta.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | Cinta parada, stopper arriba | La Estación ordena `Posicionar` | 1 |
| 1 Hacia el stopper | Cinta hacia la derecha (`oCintaDer`) | El inductivo ve el palet (`iInd_0`) | 2 |
| 2 Asentar palet | Sigue la cinta (`oCintaDer`) | Han pasado 250 ms en esta etapa (`250 ms/X2`) | 3 |
| 3 Palet en posición | Cinta parada; responde `PaletPosicionado` | La Estación ordena `Evacuar` | 4 |
| 4 Bajar stopper | Baja el stopper (`oStopperAbajo`) | Han pasado 500 ms en esta etapa (`500 ms/X4`) | 5 |
| 5 Pasar el stopper | `oCintaDer` + `oStopperAbajo` | El palet ya no está en el stopper (`¬iInd_0`) | 6 |
| 6 Stopper arriba | `oCintaDer` (el stopper sube y para al palet siguiente) | El palet llega a la salida (`iPaletDer`) | 7 |
| 7 Saliendo | `oCintaDer` | El palet deja de verse en la salida (`¬iPaletDer`) | 8 |
| 8 Palet fuera | Cinta parada; responde `PaletEvacuado` | La Estación quita la orden `Evacuar` | 0 |
| Cualquiera | — | Emergencia | 0 |

El stopper solo está abajo mientras el palet lo pasa (etapas 4 y 5). En cuanto el palet lo ha dejado atrás, el stopper sube y la cinta sigue hasta que el palet sale. Así, si había un segundo palet detrás, se queda esperando en el stopper en vez de salir sin medir.

**Cambio para la máquina real:** en simulación la etapa 4 esperaba el sensor `iStopperAbajo`. La máquina real no tiene ese sensor (los dos módulos de 8 entradas están completos), así que se espera un tiempo fijo con el temporizador `T_Stopper` de 500 ms. El inductivo `iInd_0` es el mismo sensor que `iPaletPosicionado` (%I1.4).

## RFID (`FB_RFID`)

![GRAFCET de RFID](grafcet/04_rfid.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | — | Hay orden `Leer`, antena encendida, tag delante y lector libre (`Leer · ¬iRF_AntenaOff · iRF_TagPresente · iRF_Listo`) | 1 |
| 1 Orden leer | Da la orden al lector (`oRF_Leer`) | El lector la ha aceptado (`¬iRF_Listo · iRF_TagPresente`) | 2 |
| 2 Leyendo | Mantiene la orden `oRF_Leer` | El lector termina y confirma la dirección (`iRF_Listo · (iRF_DirConf = oRF_Dir)`). Al pasar: `DatoLeido := iRF_Datos` y copia de los bytes leídos 16–41 a las salidas | 3 |
| 3 Leído | Responde `Leido` a la Estación | Hay orden `Escribir` y el lector está libre (`Escribir · iRF_Listo`) | 4 |
| 4 Orden escribir | `oRF_DatosEscribir := DatoEscribir` y orden `oRF_Escribir` | El lector la ha aceptado (`¬iRF_Listo · iRF_TagPresente`) | 5 |
| 5 Escribiendo | Mantiene la orden `oRF_Escribir` | El lector vuelve a estar libre y confirma la dirección | 6 |
| 6 Escrito | Responde `Escrito` a la Estación | La Estación quita la orden `Escribir` | 0 |
| 7 Error | Apaga la antena (`oRF_AntenaOff`), responde `ErrorRFID`, guarda `CodigoError` | Antena apagada y sin error (`iRF_AntenaOff · ¬iRF_Error`) | 8 |
| 8 Esperar rearme | Sigue respondiendo `ErrorRFID` | Antena encendida y sin órdenes (`¬iRF_AntenaOff · ¬Leer · ¬Escribir`) | 0 |
| Cualquiera menos la 7 | — | El lector da error (`iRF_Error`) | 7 |
| Cualquiera | — | Emergencia | 0 |

El bloque no sabe en qué estación está: lee el tag en `DatoLeido` y escribe lo que haya en `DatoEscribir`. Una orden ha terminado bien cuando `iRF_Listo` (RDY) vuelve a 1 y la dirección confirmada es igual a la pedida.

**Cambios para la máquina real** (lector Siemens RF210R por IO-Link):

- **Dirección 20** (`oRF_Dir := 16#0014`): el primer word del bloque de Measuring en la memoria del tag. En el simulador solo existía la dirección 0, que en la línea real es el bloque Genérico.
- **La orden se mantiene** hasta que el lector termina (`oRF_Leer` en las etapas 1–2 y `oRF_Escribir` en las 4–5).
- **El dato se toma al terminar**: el lector real solo da el dato válido cuando RDY = 1. En CIROS aparecía mientras estaba ocupado.
- **Leer antes de escribir**: el lector graba un bloque de 28 bytes. Al terminar la lectura se copian los bytes leídos 16–41 a las salidas 16–41 con `PEEK`/`POKE`, de modo que al escribir se vuelve a grabar lo que había y solo cambian los bytes 20–21 del tag. Así no se borran los datos que Front Cover deja para Drilling y Branch.

Más detalle en [rfid.md](rfid.md).

## Medida (`FB_Medida`)

![GRAFCET de Medida](grafcet/05_medida.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | — | La Estación ordena `Trabajar` | 1 |
| 1 Midiendo | Piloto amarillo (`oLuzAmarilla`); borra el resultado anterior; convierte BG2 y BG3 a altura y calcula `Dif = AlturaBG3 − AlturaBG2` | Han pasado 400 ms en la etapa (`400 ms/X1`) | 2 |
| 2 Medida hecha | Guarda `PiezaOK := iPiezaEnPosicion · (1,0 ≤ Dif ≤ 2,2)` y `PiezaMal`, prepara `DatoEscribir := INT(Dif · 100)` y responde `TrabajoHecho` | La Estación quita la orden (`¬Trabajar`) | 0 |
| Cualquiera | — | Emergencia (y se borran `PiezaOK` y `PiezaMal`) | 0 |

Los pilotos verde y rojo no dependen de la etapa sino del resultado guardado: `oLuzVerde = PiezaOK` y `oLuzRoja = PiezaMal · Clock_1Hz` (parpadea a 1 Hz). El color se mantiene mientras se escribe el tag y el palet sale, y se borra cuando la Cinta responde `PaletEvacuado` (o con la emergencia).

**Cambios para la máquina real:**

- **La fibra óptica detecta la tapa, no el palet.** Con un palet sin tapa vale 0. Si la etapa 0 esperase la fibra, un palet sin tapa bloquearía la estación; por eso se mide siempre y la fibra entra en la decisión: sin tapa, pieza mala.
- **Valores de 12 bits**: la interfaz IO-Link de Festo envía BG2 y BG3 en los 12 bits bajos de un word, así que se leen con `AND 16#0FFF`.
- **Pilotos que se apagan al salir el palet**, con `PaletEvacuado`.
- **Dato del tag = diferencia × 100**, como pidió el profesor (antes era un código con desplazamiento y bit de estado).

### De valor RAW a altura

Los medidores llegan al PLC como un entero (RAW) por IO-Link, sin la escala típica de 27648. La documentación de la estación da varias medidas de ejemplo; con dos de ellas se saca la recta de cada sensor:

| Punto | BG2 RAW → altura | BG3 RAW → altura |
| --- | --- | --- |
| Solo palet | 780 → 8,08 | 780 → 8,08 |
| Palet + doble tapa | 2541 → 26,40 | 2551 → 26,78 |

```
AlturaBG2 = 8,08 + (RAW_BG2 − 780) · (26,40 − 8,08) / (2541 − 780)
AlturaBG3 = 8,08 + (RAW_BG3 − 780) · (26,78 − 8,08) / (2551 − 780)
```

En SCL hay que pasar el `Word` a `Int` y luego a `Real` (`INT_TO_REAL(WORD_TO_INT(...))`) para no perder los decimales. El script de CIROS usa la misma recta para escribir en su consola la «Diferencia alturas», lo que permitió comprobar el cálculo durante las pruebas.

### Bien o mal

Con la tapa bien puesta, BG3 mide más alto que BG2 y la diferencia es positiva, en torno a +1,5 a +1,7. Con la tapa al revés o mal colocada la diferencia es negativa o casi cero, y con doble tapa o sin tapa también queda lejos de ese valor. Por eso basta un solo rango:

```
PiezaOK  := (Dif ≥ 1,0) · (Dif ≤ 2,2)
PiezaMal := ¬PiezaOK
```

### Dato que se graba en el tag

Se graba en los **bytes 20–21** del tag la diferencia × 100 como **Int de 16 bits** (2 decimales; los negativos en complemento a 2):

```
Codigo       := REAL_TO_INT(Dif · 100)
DatoEscribir := INT_TO_WORD(Codigo)
```

La estación que lo lea toma los bytes 20–21 como **Int** y divide entre 100.

| Ejemplo (máquina real) | Dif | DatoEscribir | Bytes 20 / 21 |
| --- | --- | --- | --- |
| Pieza bien | +2,04 | 204 = 16#00CC | `00` / `CC` |
| Pieza mal (tapa al revés) | −2,35 | −235 = 16#FF15 | `FF` / `15` |
| Palet sin tapa | +0,07 | 7 = 16#0007 | `00` / `07` |

### Calibración comprobada en la máquina

| Caso | BG2 (RAW) | BG3 (RAW) | Dif |
| --- | --- | --- | --- |
| Palet sin tapa | 780 | 780 | 0,00 |
| Tapa bien | 1222 | 1360 | +1,53 |
| Tapa al revés | 1417 | 1191 | −2,29 |

Sin tapa los dos sensores dan exactamente 780, el punto «solo palet» de la recta, así que la conversión de la documentación vale para esta máquina. Las piezas buenas medidas en los ciclos de prueba quedaron entre +1,5 y +2,0 aproximadamente; si alguna pieza buena superase 2,2, se puede subir el límite superior (por ejemplo a 3,0) sin dejar pasar las piezas malas.
