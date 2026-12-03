# Estación CP-Lab · Medida en la máquina real (TIA Portal)

Programa de la **estación de Medida** de la CP-Lab de Festo, funcionando en la **maqueta real** del laboratorio: un PLC **SIMATIC ET 200SP (CPU 1512SP F-1 PN)** con entradas y salidas digitales y un maestro **IO-Link** al que van el lector RFID y los sensores de altura. Programado en **TIA Portal V20**, en **SCL**.

Proyecto de la asignatura de Automatización (Universidad de Deusto, semestre 1). Es la tercera parte del proyecto:

1. [Estación manual con RFID](https://github.com/ManuelN12/cplab-estacion-manual), en simulación (CIROS).
2. [Estación de Medida](https://github.com/ManuelN12/cplab-estacion-medida), en simulación (CIROS).
3. **Estación de Medida en la máquina real** (este repositorio).

## Qué hace la estación

Cada palet que llega:

1. Entra por la izquierda y la cinta lo lleva hasta el **stopper**, debajo de los dos medidores de altura.
2. Se **lee su tag RFID**.
3. Se **mide la tapa** durante 400 ms (piloto **amarillo**): BG2 y BG3 miden la altura en dos puntos y se calcula `Dif = BG3 − BG2`.
4. Se **decide**: la tapa está bien si la fibra óptica la detecta y `1,0 ≤ Dif ≤ 2,2`. Piloto **verde** si está bien, **rojo parpadeando** si está mal.
5. Se **escribe en el tag** la diferencia × 100 (bytes 20–21), **sin borrar** los datos que otras estaciones han dejado en el tag.
6. Baja el stopper y el palet **sale**. El piloto se apaga cuando el palet ha salido.

Funciona en **manual** (un palet por cada marcha) y en **automático** (hasta pulsar paro, que termina el palet en curso). La **seta** lo para todo y obliga a rearmar.

## Programa

Cinco GRAFCET, uno por bloque de función, que se comunican por el DB global `DB_Senales`. **`FB_Estacion` es el orquestador**: da una orden cada vez y espera la respuesta.

![Cómo se comunican los GRAFCET](docs/grafcet/00_vision_general.png)

| Bloque | Qué hace | Cambios respecto a la versión de simulación |
| --- | --- | --- |
| `FB_Modos` | Rearme, manual/automático, paro, emergencia y luces | Ninguno |
| `FB_Estacion` | Orquestador: posicionar → leer → medir → escribir → evacuar | Ninguno |
| `FB_Cinta` | Lleva el palet al stopper y lo evacua | El stopper se da por bajado a los **500 ms** (la máquina no tiene sensor de stopper abajo) |
| `FB_RFID` | Lee y escribe el tag del lector Siemens RF210R | Dirección **20**; la orden se mantiene hasta que el lector termina; el dato se toma al terminar; **lee antes de escribir** para no borrar los datos de otras estaciones |
| `FB_Medida` | Mide, decide y prepara el dato del tag | Valores de **12 bits** (`AND 16#0FFF`); la fibra forma parte de la decisión; dato = diferencia × 100; pilotos que se apagan al salir el palet |
| `DB_Senales` | Órdenes y respuestas entre bloques | Ninguno |

`Main [OB1]` llama a los cinco FB en este orden: Modos → Estación → Cinta → RFID → Medida. Gracias a que todos los bloques usan **nombres simbólicos**, pasar de la simulación a la máquina real ha sido sobre todo cambiar las direcciones de la tabla de variables.

## Hardware

| Slot | Módulo | Referencia | Direcciones | Qué lleva |
| --- | --- | --- | --- | --- |
| 1 | **CPU 1512SP F-1 PN** (FW V2.8) | 6ES7512-1SK01-0AB0 | IP **172.21.2.1** | Nombre en el proyecto: `PLC_MEDIDA` |
| 2 | DI 8×24VDC HF | 6ES7131-6BF00-0CA0 | %I0 | Fibra óptica (BG1) y salidas de conmutación de BG2/BG3 |
| 3 | DI 8×24VDC HF | 6ES7131-6BF00-0CA0 | %I1 | Botonera, palet en el stopper, palet en la entrada y en la salida |
| 4 | DQ 8×24VDC/0.5A HF | 6ES7132-6BF00-0CA0 | %Q0 | Pilotos rojo, amarillo y verde |
| 5 | DQ 8×24VDC/0.5A HF | 6ES7132-6BF00-0CA0 | %Q1 | Luces de la botonera, cinta y stopper |
| 6 | CM 4×IO-Link ST (V2.2) | 6ES7137-6BD00-0BA0 | %I/%Q 10–73 | Puerto 1: lector **RF210R** (32 bytes, 10–41). Puerto 2: interfaz de Festo Didactic (8 bytes, 42–49) con BG2 y BG3 |

Los puertos IO-Link están configurados con **S7-PCT** (clic derecho en el módulo → *Iniciar Device Tool*). Las marcas de ciclo están en **MB0** (`Clock_1Hz` = %M0.5) y las de sistema en MB100.

Todas las direcciones: [docs/senales.md](docs/senales.md).

## La medida

```
Altura = 8,08 + (RAW − 780) · (altura_max − 8,08) / (RAW_max − 780)     (recta por dos puntos)
BG2: RAW_max = 2541 → 26,40      BG3: RAW_max = 2551 → 26,78
Dif = AlturaBG3 − AlturaBG2
Pieza bien  ⇔  fibra ve la tapa  ·  1,0 ≤ Dif ≤ 2,2
Tag (bytes 20–21) = INT(Dif · 100)
```

| Medida en la máquina | BG2 (RAW) | BG3 (RAW) | Dif | Resultado |
| --- | --- | --- | --- | --- |
| Palet sin tapa | 780 | 780 | 0,00 | Mala (la fibra no ve tapa) |
| Tapa bien | 1222 | 1360 | +1,53 | **Buena** |
| Tapa al revés | 1417 | 1191 | −2,29 | Mala |

Sin tapa los sensores dan exactamente 780, el valor de la tabla de calibración, así que la recta de la documentación vale para esta máquina. En los ciclos de prueba, las piezas buenas dieron entre +1,5 y +2,0 aproximadamente; si alguna pieza buena superase 2,2, habría que subir el límite superior (por ejemplo a 3,0), lo que seguiría separando la tapa al revés (≈ −2,3), la falta de tapa (0) y la doble tapa (≈ 0,4).

Explicación completa: [docs/logica.md](docs/logica.md). Tag RFID y relación con las demás estaciones: [docs/rfid.md](docs/rfid.md).

## Contenido del repositorio

```
cplab-medida-real/
├── README.md
├── tia/Proyecto_estacion_medida_real/   proyecto de TIA Portal V20 (abrir el .ap20)
├── src/                                 código de los bloques en texto y tabla de variables
└── docs/
    ├── logica.md     los 5 GRAFCET regla a regla y el cálculo de la medida
    ├── senales.md    direcciones reales de entradas y salidas
    ├── rfid.md       protocolo del lector, memoria del tag y estaciones vecinas
    └── grafcet/      GRAFCET (imágenes)
```

## Cómo abrirlo y cargarlo

1. Abre `tia/Proyecto_estacion_medida_real/Proyecto_estacion_medida_real.ap20` con **TIA Portal V20**. Si avisa de que falta la librería del profesor, se puede ignorar: el programa no la usa.
2. Pon la tarjeta de red del PC en la red **172.21.2.x** (por ejemplo 172.21.2.100 / 255.255.255.0).
3. *Cargar en dispositivo → Hardware y software* en el PLC 172.21.2.1.
4. Prueba por partes: primero las entradas con una tabla de observación, después un ciclo en manual con alguien junto a la seta, luego paro, seta y automático.

## Créditos y material no incluido

- La configuración de hardware de partida se tomó del proyecto de un compañero (estación de Taladrado) y se comprobó en la máquina señal por señal y con S7-PCT.
- Los GRAFCET comunes vienen de la primera parte, cuya estructura se basó en el diseño de una compañera de clase, revisado por el profesor.
- **No se incluye** el material del profesor ni de terceros: librería LibCECC, documentación de la estación, mapa de memoria RFID, archivos IODD ni modelos de CIROS.
