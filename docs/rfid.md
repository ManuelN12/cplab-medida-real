# RFID: protocolo del lector y memoria del tag

## El lector Siemens RF210R por IO-Link

El lector va en el puerto 1 del maestro IO-Link, en modo «datos de usuario». Intercambia 32 bytes en cada sentido (en el PLC, bytes 10–41):

| Byte del puerto | Salidas (PLC → lector) | Entradas (lector → PLC) |
| --- | --- | --- |
| 0 (%B10) | **Orden**: bit 0 escribir, bit 1 leer, bit 4 apagar antena | **Estado**: bit 7 RDY, bit 6 error, bit 5 tag presente, bit 4 antena apagada, bits 0–1 orden ejecutada |
| 1 (%B11) | — | Código de error |
| 2–3 (%W12) | Dirección del tag | Dirección con la que ha trabajado |
| 4–31 (%B14–%B41) | 28 bytes de datos a escribir | 28 bytes de datos leídos |

Una orden ha terminado bien cuando **RDY = 1** y la dirección confirmada es **igual a la pedida**. Es la condición que usa `FB_RFID` en sus etapas 2 y 5. Los errores se rearman apagando la antena (etapas 7 y 8).

### Diferencias con el lector simulado en CIROS

| | CIROS | Lector real |
| --- | --- | --- |
| Dato leído | Aparece mientras el lector está ocupado y se borra al terminar | Es válido **cuando termina** (RDY = 1) |
| Orden | Se puede quitar en cuanto el lector la acepta | Se mantiene hasta que termina |
| Direcciones del tag | Solo la 0 | Toda la memoria del tag |
| Bytes por orden | Un word | Bloque de datos de 28 bytes |

Por eso `FB_RFID` cambió para la máquina real: mantiene la orden en las etapas 1–2 y 4–5, y copia el dato en la transición 2 → 3.

## Memoria del tag compartida entre estaciones

Todas las estaciones de la línea usan el mismo tag del palet. La memoria está repartida en **bloques de 10 bytes (5 words) por estación**, con la regla **word *n* = byte 2·*n***:

| Bytes | Words | Bloque | Contenido conocido |
| --- | --- | --- | --- |
| 0–9 | 0–4 | Genérico | Estaciones que se van a usar, última estación y siguiente estación, fecha y hora |
| 10–19 | 5–9 | Front Cover | Fecha y hora de su operación |
| **20–29** | **10–14** | **Measuring (esta estación)** | **Bytes 20–21: diferencia × 100** |
| 30–39 | 15–19 | Drilling | Número y posición de los agujeros, estación de origen (los escribe Front Cover) |
| 40–49 | 20–24 | Branch | Salida por la cinta principal o lateral, estación de origen (los escribe Front Cover) |
| 50… | 25… | Camera, BackCover, Press, Out | — |

## Qué lee y escribe esta estación

- **Dirección:** `oRF_Dir := 16#0014` (byte 20), el primer word del bloque de Measuring.
- **Dato:** la diferencia de alturas × 100 como **Int de 16 bits**, con el **byte alto primero** (byte 20 = parte alta, byte 21 = parte baja). Los negativos van en complemento a 2.

| Medida | Dato | Byte 20 | Byte 21 |
| --- | --- | --- | --- |
| +2,04 (pieza bien) | 204 = 16#00CC | `00` | `CC` |
| +1,53 (pieza bien) | 153 = 16#0099 | `00` | `99` |
| +0,07 (sin tapa) | 7 = 16#0007 | `00` | `07` |
| −2,35 (pieza mal) | −235 = 16#FF15 | `FF` | `15` |

Para leerlo, otra estación toma los bytes 20–21 como **Int** (no como entero sin signo) y divide entre 100. La pieza es buena si el resultado está entre 1,0 y 2,2.

### Por qué se lee antes de escribir

El lector graba el bloque de datos de 28 bytes desde la dirección pedida: desde el byte 20 llega hasta el **47**, que incluye los bloques de **Drilling** y casi todo **Branch**. Front Cover deja ahí datos que esas estaciones necesitan, y el palet pasa por Medida antes de llegar a ellas.

Si solo se preparase el word propio, los otros 26 bytes se grabarían con ceros y se borrarían esos datos. Para evitarlo, `FB_RFID`:

1. **Lee** 28 bytes desde el byte 20 (bytes 20–47 del tag → %IB14–%IB41).
2. Al terminar la lectura, **copia** los bytes leídos 16–41 a las salidas 16–41 con `PEEK`/`POKE`.
3. Pone su dato en %QW14 y **escribe**.

Resultado: en el tag solo cambian los **bytes 20 y 21**; del 22 al 47 se vuelve a grabar exactamente lo que había. Los bytes 0–19 y del 48 en adelante no se tocan nunca.

```
FOR #i := 16 TO 41 DO
    POKE(area := 16#82, dbNumber := 0, byteOffset := #i,
         value := PEEK(area := 16#81, dbNumber := 0, byteOffset := #i));
END_FOR;
```

`16#81` es el área de entradas (%I) y `16#82` la de salidas (%Q).
