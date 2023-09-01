# Modelo de componentes

## Diagramas

### Componentes
![Components Diagram](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/2825ca0a-0465-4f88-982e-4722d3d1a28b)

### Despliegue
![Deployment Diagram drawio](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/237dcf57-420f-4658-9d65-ecab9a13f8dc)

### Información
![Information Diagram - Send Answer](https://github.com/lmaero/MISW-4501-ABCJobs-Grupo1/assets/60992168/2a4ad394-2cc5-4571-9683-3bbf2bdfeb89)

## Estilos

### N-Niveles
#### Razonamiento
En este estilo, la aplicación se divide en varios niveles, cada una con una responsabilidad específica: 'Nivel de Presentación', 'Nivel de Acceso y Autorización', 'Nivel de Lógica de Negocio' y 'Nivel de Persistencia de Datos'. Cada nivel sólo puede interactuar con el nivel inmediatamente inferior, y se comunican a través de interfaces bien definidas. Esta restricción ayuda a mantener la separación de responsabilidades y hace que el sistema sea más modular, promoviendo una alta cohesión y un bajo acoplamiento, que consecuentemente favorece el rendimiento del sistema. El 'Nivel de Presentación' se encarga de la interfaz de usuario, el 'Nivel de Acceso y Autorización' se encarga de permitir o rechazar las solicitudes de acuerdo a los permisos y accesos definidos, el 'Nivel de Lógica de Negocio' contiene las reglas de negocio de la aplicación, y el 'Nivel de Persistencia de Datos' se encarga de almacenar y recuperar los datos.

## Tácticas

### Monitoring

#### Razonamiento
Dado que el punto inicial de la aplicación es el middleware de autenticación y que todas las solicitudes pasarán por este punto, decidimos implementar el **monitoring** para verificar el estado general de la aplicación en cualquier momento, aportándonos también la facilidad de introducir al sistema la detección de fallas, la congestión del sistema o incluso ataques de denegación de servicios, que aunque no está dentro de los ASR priorizados en nuestro diseño queremos tenerlo en cuenta dentro de la solución.

El objetivo principal de este componente es aportar a la mitigación o cumplimiento de los ASR relacionados con disponibilidad, en este caso:

  * Como administrador del sistema, cuando quiero saber el estado del sistema, dado que el sistema opera normalmente, quiero recibir una alerta en caso de que el componente de monitoreo detecte una falla en un tiempo no mayor a 10 segundos, teniendo en cuenta que el componente de monitoreo estará verificando el estado del sistema de autenticación en un intervalo de 5 segundos.

## Patrones

### Facade
#### Razonamiento
Se utiliza el patron de diseño facade para proveer una interfaz unica (API Gateway) que sirve como intermediador para la comunicación con los subsistemas de autenticación, lógica de negocio y persistencia. En este caso, se crearon tres 'Routers': 'CandidateRouter', 'ProjectRouter' y 'CompanyRouter', que se encargan de administrar los diferentes componentes del sistema relacionados con los candidatos, los proyectos y las compañías, respectivamente. Esto se llevó a cabo debido a que se busca introducir un único punto de entrada al sistema mediante el cual los clientes se van a comunicar con los subsistemas mediante diferentes peticiones realizadas exclusivamente al API Gateway. El patrón Facade sirve como punto de protección a los subsistemas o componentes al reducir el numero de objetos con los cuales el cliente tiene que lidiar, por lo cual facilita la interacción con el sistema. Por último promueve un bajo acoplamiento entre el subsistema y los clientes que realizan las peticiones.

### Patrón MVC
#### Razonamiento
El patrón MVC (Modelo-Vista-Controlador) es un patrón de diseño que separa la lógica de negocio de la interfaz de usuario. En este patrón, el 'Modelo' representa la base de datos y la lógica de negocio, y estará encapsulado en el componente 'DB'. La 'Vista' representa la interfaz de usuario y será el 'Front' de la aplicación web. El 'Controlador' contiene la lógica de negocio y actúa como intermediario entre la 'Vista' y el 'Modelo'. Se encargará de manejar las interacciones del usuario, procesarlas y actualizar la 'Vista' y el 'Modelo' en consecuencia.
