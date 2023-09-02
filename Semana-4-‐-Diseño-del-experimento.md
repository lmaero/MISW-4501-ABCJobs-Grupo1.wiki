# Diseño del experimento

| Titulo del experimento                 | Latencia en múltiples zonas geográficas |
| -------------------------------------- | --- |
| Propósito del experimento              | Validar la latencia máxima esperada (300ms) definida en la historia de arquitectura [ABC-31](https://misw4501-grupo1.atlassian.net/browse/ABC-31?atlOrigin=eyJpIjoiZGJhYTA5ZmMyOTZhNGFmZDg5YTUxMWUzMjczNGZmMzMiLCJwIjoiaiJ9), relacionada con la retroalimentación de la respuesta a una prueba presentada por uno o varios aspirantes en simultáneo.<br /> <br /> Para ejecutar el experimento se desplegará la solución en una **única zona** AWS definida en Estados Unidos, y  se ejecutarán las pruebas desde 3 locaciones geográficas distintas (Colombia, Chile y México).<br /> <br /> Las pruebas a ejecutar son las siguientes:<br /> <br /> - 30 usuarios envían la prueba al mismo tiempo. Esta prueba se relaciona con la HU [ABC-73](https://misw4501-grupo1.atlassian.net/browse/ABC-73?atlOrigin=eyJpIjoiYzYyMWE3NTMxMjQyNDY4NGE1YWY5YjA5OTNmODM2NzciLCJwIjoiaiJ9)<br /> - 100 usuarios envían la prueba al mismo tiempo. Esta prueba se relaciona con la HU [ABC-74](https://misw4501-grupo1.atlassian.net/browse/ABC-74?atlOrigin=eyJpIjoiNmMyNjkzMjIwZTY2NGVmMWIwYWIzMzI0MjUxMzY2ZDEiLCJwIjoiaiJ9). |
| Resultados esperados                   | Independientemente de la zona geográfica desde donde se generen las peticiones, y su distancia a la zona de despliegue, dado que usamos los patrones fachada (API Gateway), responsabilidad única (Evaluator) y a su vez utilizamos el estilo N-Niveles para los diferentes módulos con el fin de reducir el acoplamiento, se espera que la latencia sea menor a 300ms. |
| Recursos requeridos                    |  |
| Elementos de arquitectura involucrados |     |
| Esfuerzo estimado                      |     |

| Hipótesis de diseño               |     |
| --------------------------------- | --- |
| Punto de sensibilidad             |     |
| Historia de arquitectura asociada |     |
| Nivel de incertidumbre            |     |

| Estilos de arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
| ------------------------------------------------ | ---------------------------------------------------------- |
|                                                  |                                                            |

| Tácticas de arquitectura asociadas al experimento | Descripción |
| ------------------------------------------------- | ----------- |
|                                                   |             |
|                                                   |             |
|                                                   |             |

| Listado de componentes involucrados en el experimento |                                         |                         |
| ----------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Componente**                                        | **Propósito y comportamiento esperado** | **Tecnología asociada** |
|                                                       |                                         |                         |
|                                                       |                                         |                         |

| Listado de conectores involucrados en el experimento |                                              |                         |
| ---------------------------------------------------- | -------------------------------------------- | ----------------------- |
| **Conector**                                         | **Comportamiento deseado en el experimento** | **Tecnología asociada** |
|                                                      |                                              |                         |
|                                                      |                                              |                         |

| Tecnología asociada con el experimento | Justificación |
| -------------------------------------- | ------------- |
|                                        |               |
|                                        |               |
|                                        |               |

| Distribución de actividades por integrante |                       |                       |
| ------------------------------------------ | --------------------- | --------------------- |
| **Integrante**                             | **Tareas a realizar** | **Esfuerzo estimado** |
|                                            |                       |                       |
|                                            |                       |                       |
