
## ResembleJs
| **PROS**                                                                   | **CONTRAS**                                                                            |
|------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Facil de realizar el setup y comparacion de imagenes de la herramienta | Es dificil ver el detalle de las diferencias, en especial cuando es texto          |
| Comparacion rapida de imagenes                                         | Necesario tener conocimiento de modulos del core de nodejs (File System)           |
| Threshold configurable                                                 | Para generar un reporte toca hacerlo a mano, la herramienta solo compara imagenes. |
| Buena documentacion                                                    | Poco mantenimiento del la herramienta por la comunidad.                            |

## BackstopJs

| **PROS**                                                                           | **CONTRAS**                                                                                                                   |
|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| La integracion es mas rapida, ya que se pueden hacer las pruebas directamente. | Instala puppeter para steps adicionales requeridos en las pruebas                                                         |
| Permite configurar diferentes viewports para visualizar la interfaz            | Requiere de un servidor para realizar la prueba, fue necesario la instalacion de un http server para servir las imagenes. |
| Incluye un reporte HTML muy facil de entender.                                 | Dificil de instrumentar con el framework/libreria de pruebas diferente de puppeter.                                       |
| Permite generar baselines automaticamente mediante el la herramienta de CLI    |                                                                                                                           |
| Buen mantenimiento y documentacion por parte de la comunidad.                  |                                                                                                                           |