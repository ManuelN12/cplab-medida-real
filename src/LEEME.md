# Código fuente

Código de los bloques exportado desde TIA Portal V20 (*Generar fuente a partir de bloques*) y tabla de variables exportada (*Variables PLC → Exportar*). Es el mismo programa que hay en `tia/`, pero en texto, para poder leerlo sin abrir TIA Portal.

| Archivo | Contenido | Respecto a la versión de simulación |
| --- | --- | --- |
| `FB_Modos.scl` | GRAFCET de Modos | Igual |
| `FB_Estacion.scl` | GRAFCET de Estación (orquestador) | Igual |
| `FB_Cinta.scl` | GRAFCET de Cinta | `T_Stopper` de 500 ms en vez del sensor de stopper abajo |
| `FB_RFID.scl` | GRAFCET de RFID | Dirección 20, orden mantenida, dato al terminar, copia `PEEK`/`POKE` antes de escribir |
| `FB_Medida.scl` | GRAFCET de Medida | 12 bits, fibra en la decisión, dato × 100, pilotos que se apagan al salir el palet |
| `DB_Senales.db` | DB global con las señales entre bloques | Igual |
| `PLCTags.xlsx` | Tabla de variables con las direcciones reales | Direcciones de la máquina real |

Para volver a crear los bloques en otro proyecto: *Fuentes externas → Agregar nuevo archivo externo* → elegir el archivo → clic derecho → *Generar bloques a partir de la fuente*. Las variables se importan con *Variables PLC → Mostrar todas las variables → Importar*.
