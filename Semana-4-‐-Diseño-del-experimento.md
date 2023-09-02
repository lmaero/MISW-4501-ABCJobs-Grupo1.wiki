# Diseño del experimento

| Titulo del experimento                 | Latencia en múltiples zonas geográficas |
| -------------------------------------- | --- |
| Propósito del experimento              | Validar la latencia máxima esperada (300ms) definida en la historia de arquitectura [ABC-31](https://misw4501-grupo1.atlassian.net/browse/ABC-31?atlOrigin=eyJpIjoiZGJhYTA5ZmMyOTZhNGFmZDg5YTUxMWUzMjczNGZmMzMiLCJwIjoiaiJ9), relacionada con la retroalimentación de la respuesta a una prueba presentada por uno o varios aspirantes en simultáneo.<br /> <br /> Para ejecutar el experimento se desplegará la solución en una **única zona** AWS definida en Estados Unidos, y  se ejecutarán las pruebas desde 3 locaciones geográficas distintas (Colombia, Chile y México).<br /> <br /> Las pruebas a ejecutar son las siguientes:<br /> <br /> - 30 usuarios envían la prueba al mismo tiempo. Esta prueba se relaciona con la HU [ABC-73](https://misw4501-grupo1.atlassian.net/browse/ABC-73?atlOrigin=eyJpIjoiYzYyMWE3NTMxMjQyNDY4NGE1YWY5YjA5OTNmODM2NzciLCJwIjoiaiJ9)<br /> - 100 usuarios envían la prueba al mismo tiempo. Esta prueba se relaciona con la HU [ABC-74](https://misw4501-grupo1.atlassian.net/browse/ABC-74?atlOrigin=eyJpIjoiNmMyNjkzMjIwZTY2NGVmMWIwYWIzMzI0MjUxMzY2ZDEiLCJwIjoiaiJ9). |
| Resultados esperados                   | Independientemente de la zona geográfica desde donde se generen las peticiones, y su distancia a la zona de despliegue, dado que usamos los patrones fachada (API Gateway), responsabilidad única (Evaluator) y a su vez utilizamos el estilo N-Niveles para los diferentes módulos con el fin de reducir el acoplamiento, se espera que la latencia sea menor a 300ms. |
| Recursos requeridos                    | AWS Free Tier (RDS, EC2, ECR), Postman, JMeter, Express (Node.js), JsonWebToken (JWT) |
| Elementos de arquitectura involucrados | Vista funcional, modelo de componentes. Componentes involucrados en el flujo de evaluador: API Gateway, Authorizer (Authentication and Authorization), Candidate Management, Evaluator, y Database (DB) |
| Esfuerzo estimado                      | 192 horas. 96 horas para el planteamiento y diseño del experimento. 96 horas para el desarrollo, ejecución y análisis de los resultados. (12h/semanales/miembro) para un equipo de 4 miembros.  |

| Hipótesis de diseño               |     |
| --------------------------------- | --- |
| Punto de sensibilidad             | La comunicación entre el componente Candidate Management y el componente Evaluator frente a la alta tasa de solicitudes en simultáneo. <br /><br />La ejecución del algoritmo de evaluación respecto de las consultas a base datos en búsqueda de la respuesta correcta a las preguntas enviadas por el(los) aspirante(s)  |
| Historia de arquitectura asociada | [ABC-31](https://misw4501-grupo1.atlassian.net/browse/ABC-31?atlOrigin=eyJpIjoiZGJhYTA5ZmMyOTZhNGFmZDg5YTUxMWUzMjczNGZmMzMiLCJwIjoiaiJ9): Como aspirante, cuando presento una prueba, dado que el sistema opera normalmente, quiero que la retroalimentación de la pregunta sea devuelta en menos de 0.3 segundos <br /><br /> [ABC-73](https://misw4501-grupo1.atlassian.net/browse/ABC-73?atlOrigin=eyJpIjoiYzYyMWE3NTMxMjQyNDY4NGE1YWY5YjA5OTNmODM2NzciLCJwIjoiaiJ9): Como administrador del sistema, cuando múltiples usuarios están enviando una prueba, dado que el sistema opera normalmente, quiero el sistema soporte un mínimo de 30 usuarios <br /><br /> [ABC-74](https://misw4501-grupo1.atlassian.net/browse/ABC-74?atlOrigin=eyJpIjoiNmMyNjkzMjIwZTY2NGVmMWIwYWIzMzI0MjUxMzY2ZDEiLCJwIjoiaiJ9): Como administrador del sistema, cuando múltiples usuarios están enviando una prueba, dado que el sistema opera con alto tráfico, quiero el sistema soporte hasta 100 usuarios |
| Nivel de incertidumbre            | Muy bajo<br />Bajo<br />Medio<br />**➡️Alto**<br />Muy alto |

| Estilos de arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
| ------------------------------------------------ | ---------------------------------------------------------- |
| N-Niveles | Favorece la alta cohesión, el bajo acoplamiento y la facilidad de modificación, delegando responsabilidades definidas a cada módulo, por ejemplo el nivel de presentación solo es accesible por el cliente y a su vez éste nivel solo puede acceder al API expuesta por el Gateway.<br /><br />Adicionalmente la seguridad limita el acceso de los niveles superiores a los niveles inferiores. A su vez, al modularizar los niveles, los componentes pueden ser reutilizados en distintas partes de la aplicación o incluso en otros proyectos.<br /><br />Atributos de calidad como la latencia se ven desfavorecidos puesto que la velocidad de las operaciones mediante interfaces definidas entre los niveles puede disminuir.<br /><br />El rendimiento del sistema puede verse afectado debido a que se introducen interfaces de comunicación adicionales. |

| Tácticas de arquitectura asociadas al experimento | Descripción |
| ------------------------------------------------- | ----------- |
| Monitor | Se utilizará la táctica de monitoreo para hacer una observación constante y registrar métricas respecto del sistema de autenticación como punto de entrada general de la aplicación. Esto permitirá detectar fallas tempranas de disponibilidad de la misma. |

| Listado de componentes involucrados en el experimento |                                         |                         |
| ----------------------------------------------------- | --------------------------------------- | ----------------------- |
| **Componente**                                    | **Propósito y comportamiento esperado**                                                                                                                                                                                                                                                                                                                                                                                         | **Tecnologia asociada**          |
| API Gateway                                   | Recibir de manera centralizada y servir como unico punto de entrada para las peticiones originadas por los clientes.<br><br>Se espera que no tenga cambios en su comportamiento puesto que es un componente mediador, en contraste a los componentes que resuelven la problematica del sistema.                                                                                                                             | Express (JavaScript)         |
| Authorizer (Authentication and Authorization) | Autenticar y autorizar las peticiones realizadas por parte del cliente, actuando como un middleware previo al acceso a la logica de negocio.<br><br>Se espera que introduzca una latencia insignificante por el uso del algoritmo de validacion del token enviado por el cliente.                                                                                                                                           | Express (JavaScript) and JWT |
| Candidate Management                          | Valida el perfil del usuario y determina si tiene pruebas disponibles a ser evaluadas y posteriormente envia al componente evaluador en caso de ser necesario.<br><br>Se espera que las consultas que realice a la base de datos sean de un grado de complejidad bajo e introduzca la menor cantidad de latencia posible.                                                                                                   | Express (JavaScript)         |
| Evaluator                                     | Realizar consultas a la base de datos para contrastar las respuestas de las pruebas enviadas por los aspirante. Adicionalmente, asignar un puntaje basado en la dificultad de la pregunta, ponderando y retornando el resultado de la prueba.<br><br>Se espera que este componente sea el que aumenta en mayor medida la latencia, dada la complejidad de la consulta y el tiempo de ejecucion del algoritmo de evaluacion. | Express (JavaScript)         |
| Database (DB)                                 | Recibir consultas por parte del nivel de logica de negocio y retornar la informacion con base en la consulta realizada.<br><br>Se espera que en base al diseno de la consulta introduzca o no una cantidad considerable o minima de latencia.                                                                                                                                                                               | PostgreSQL (AWS RDS)         |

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
